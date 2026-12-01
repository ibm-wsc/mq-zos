# Using SSL/TLS with IBM MQ for z/OS

### Audience Level
Intermediate to Advanced — z/OS Systems Programmers, MQ Administrators, Application Developers.

### Prerequisites
- Access to z/OS with TSO/ISPF and RACF permissions (`IRR.DIGTCERT.*` in class `FACILITY`).
- Access to z/OS OpenSSH (sftp).
- Workstation with Java JDK 17+ (`keytool`, `javac`, `java`).
- `com.ibm.mq.allclient.jar` (or Jakarta client Maven dependency).

---

## Overview of Architecture

```
+--------------------------------------------------------------------------+
| z/OS (RACF)                                                              |
|                                                                          |
|  [ CERTAUTH: 'MQ CA' ] (Root CA, self-signed)                            |
|       |                                                                  |
|       +---> Signs CHINIT Cert:  'ZQS1 CHIN'  --> connected to KeyRing    |
|       |                                                                  |
|       +---> Signs Client Cert:  'USER1'      --> exported back to client |
|                                                                          |
|  Key Ring: 'ZQS1.KeyRing' (owned by CHINIT user ID, e.g. SYSPROG)        |
|    - 'ZQS1 CHIN' (USAGE PERSONAL, DEFAULT)                               |
|    - 'MQ CA'     (USAGE CERTAUTH)                                        |
+--------------------------------------------------------------------------+
                                    |
            TLS Handshake (Cipher: ECDHE_RSA_AES_128_CBC_SHA256)
            Mutual Authentication (SSLCAUTH=REQUIRED)
                                    |
+--------------------------------------------------------------------------+
| Client Workstation (USER1.jks)                                           |
|                                                                          |
|  Keystore / Truststore: USER1.jks                                        |
|    - 'mq ca' (trustedCertEntry, imported from RACF CERTAUTH)             |
|    - 'user1' (PrivateKeyEntry, signed by 'MQ CA' via CSR)                |
+--------------------------------------------------------------------------+
```

---

## Part I: Configure Certificates on z/OS using RACF

Run all RACDCERT commands from TSO/E or an authorized batch job.

> **Tech-Tip:** RACF labels, ring names, and certificate DN attributes are **case-sensitive**. Use straight ASCII quotes (`'`), not curly/smart quotes (`‘ ’`).

### 1. Generate the Certificate Authority (CA) Signer Certificate

```text
RACDCERT CERTAUTH GENCERT -
  SUBJECTSDN(CN('MQ CA') OU('WSC') O('IBM') C('US')) -
  WITHLABEL('MQ CA') -
  KEYUSAGE(CERTSIGN) -
  NOTAFTER(DATE(2030/12/31))
```

### 2. Generate the MQ Channel Initiator (CHINIT) Personal Certificate

Create the queue manager's certificate, signed by the CA created in step 1.

```text
RACDCERT ID(SYSPROG) GENCERT -
  SUBJECTSDN(CN('ZQS1 CHIN') OU('ATS') O('IBM') C('US')) -
  WITHLABEL('ZQS1 CHIN') -
  SIGNWITH(CERTAUTH LABEL('MQ CA')) -
  NOTAFTER(DATE(2029/12/31))
```

> **Tech-Tip:** `ID(SYSPROG)` must specify the user ID that the MQ CHINIT started task runs under. The CA must expire **after** any certificates it signs.

### 3. Verify the CA Certificate

```text
RACDCERT CERTAUTH LIST(LABEL('MQ CA'))
```

Verify that `Status` is `TRUST`, `Key Usage` includes `CERTSIGN`, and `Private Key: YES`.

### 4. Create the RACF Key Ring for the CHINIT ID

```text
RACDCERT ID(SYSPROG) ADDRING(ZQS1.KeyRing)
```

> **Tech-Tip:** The key ring must be owned by the CHINIT user ID (`SYSPROG`). If multiple queue managers share an ID, create distinct ring names (e.g. `ZQS1.KeyRing`, `ZQS2.KeyRing`).

### 5. Connect the CA Certificate to the Key Ring

```text
RACDCERT ID(SYSPROG) CONNECT(RING(ZQS1.KeyRing) CERTAUTH LABEL('MQ CA') USAGE(CERTAUTH))
```

### 6. Connect the CHINIT Personal Certificate to the Key Ring

```text
RACDCERT ID(SYSPROG) CONNECT(RING(ZQS1.KeyRing) ID(SYSPROG) LABEL('ZQS1 CHIN') USAGE(PERSONAL) DEFAULT)
```

> **Tech-Tip:** The `DEFAULT` parameter designates this certificate as the default presented by CHINIT when no channel-specific `CERTLABL` overrides it.

### 7. Refresh RACF In-Storage Profiles

```text
SETROPTS RACLIST(DIGTCERT, DIGTRING) REFRESH
```

> **Critical:** Always run `SETROPTS REFRESH` after creating, altering, or connecting certificates/rings, otherwise RACF will serve stale in-memory data to the queue manager.

### 8. Verify Key Ring Contents

```text
RACDCERT ID(SYSPROG) LISTRING(ZQS1.KeyRing)
```

Confirm that:
- `ZQS1 CHIN` is listed with `Usage: PERSONAL` and `Default: YES`.
- `MQ CA` is listed with `Usage: CERTAUTH`.

### 9. Export the CA Signer Certificate to a Sequential Dataset

```text
RACDCERT CERTAUTH EXPORT(LABEL('MQ CA')) DSN('USER1.MQ.CACERT.CER') FORMAT(CERTB64)
```

---

## Part II: Configure Local Client Key Store & Mutual Authentication

### 1. Download the CA Certificate to Your Workstation

Open an `sftp` session to z/OS:

```text
sftp user1@zos-ip-address
sftp> cd //'USER1'
sftp> ls /+mode=text
sftp> get MQ.CACERT.CER mq.cacert.cer
sftp> exit
```

> **Tech-Tip (PEM Line Breaks):** If `keytool` fails with `Input not an X.509 certificate`, the Base64 lines may have lost line breaks during transfer. Run this one-liner on macOS/Linux to normalize the PEM:
> ```bash
> { echo "-----BEGIN CERTIFICATE-----"
>   sed -e 's/-----BEGIN CERTIFICATE-----//' -e 's/-----END CERTIFICATE-----//' mq.cacert.cer | tr -d ' \r\n' | fold -w 64
>   echo "-----END CERTIFICATE-----"
> } > mq.cacert.pem
> ```

### 2. Import the CA Certificate into the Client Truststore

```bash
keytool -importcert -v -trustcacerts -alias "MQ CA" -file mq.cacert.pem -keystore USER1.jks
```
*(Enter a new keystore password when prompted, and type `yes` to trust the certificate).*

### 3. Generate a Client Key Pair in the Keystore

```bash
keytool -genkeypair -alias "USER1" -dname "CN=USER1, OU=WSC, O=IBM, C=US" -keystore USER1.jks -keyalg RSA -keysize 2048 -validity 365
```

### 4. Create a Certificate Signing Request (CSR)

```bash
keytool -certreq -alias "USER1" -file certreq.cer -keystore USER1.jks
```

### 5. Upload the CSR to a z/OS Sequential Dataset

```text
sftp user1@zos-ip-address
sftp> cd //'USER1'
sftp> ls /+mode=text,lrecl=256,recfm=vb,blksize=0
sftp> put certreq.cer CERTREQ.CER
sftp> exit
```

*(Alternatively, if uploading into USS, convert with `iconv -f ISO8859-1 -t IBM-1047 certreq.cer > certreq.ebc` and copy with `cp -T certreq.ebc "//'USER1.CERTREQ.CER'"`).*

### 6. Sign the Client Certificate with RACF CA

Run the following in TSO:

```text
RACDCERT ID(USER1) GENCERT('USER1.CERTREQ.CER') -
  SIGNWITH(CERTAUTH LABEL('MQ CA')) -
  WITHLABEL('USER1') -
  NOTAFTER(DATE(2029/12/31))
```

### 7. Export the Signed Client Certificate

```text
RACDCERT ID(USER1) EXPORT(LABEL('USER1')) DSN('USER1.CERT.CER') FORMAT(CERTB64)
```

### 8. Download the Signed Certificate to Your Workstation

```text
sftp user1@zos-ip-address
sftp> cd //'USER1'
sftp> ls /+mode=text
sftp> get CERT.CER user1.signed.cer
sftp> exit
```

*(Format line breaks if needed as in Step 1 to produce `user1.signed.pem`).*

### 9. Import the Signed Certificate Back into the Client Keystore

```bash
keytool -importcert -v -alias "USER1" -file user1.signed.pem -keystore USER1.jks
```

Verify that keytool displays: **`Certificate reply was installed in keystore`**.

---

## Part III: Configure Queue Manager and Channel Settings on z/OS

Issue these MQSC commands via ISPF (e.g. CSQOREXX), batch SQSAMP(CSQ4INP2), or MQ Explorer:

### 1. Configure the Key Ring and Certificate Label on the Queue Manager

```text
ALTER QMGR SSLKEYR('ZQS1.KeyRing') CERTLABL('ZQS1 CHIN') SSLTASKS(5)
```

> **Tech-Tip:** If the key ring is owned by a different ID than the CHINIT default, specify `'USERID/ZQS1.KeyRing'`. Setting `CERTLABL('ZQS1 CHIN')` ensures MQ uses the exact certificate label created in RACF rather than defaulting to `ibmWebSphereMQ<QMGR>`.

### 2. Configure the SVRCONN Channel for TLS

```text
DEFINE CHANNEL('JAK.SVRCONN') CHLTYPE(SVRCONN) +
  TRPTYPE(TCP) +
  SSLCIPH(ECDHE_RSA_AES_128_CBC_SHA256) +
  SSLCAUTH(REQUIRED) +
  CERTLABL('ZQS1 CHIN') +
  REPLACE
```

> **Tech-Tip (Cipher Mapping):**
> | MQ `SSLCIPH` Value | Java JSSE `SSL_CIPHER_SUITE` Value |
> |---|---|
> | `ECDHE_RSA_AES_128_CBC_SHA256` | `TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256` |
> | `ECDHE_RSA_AES_256_CBC_SHA384` | `TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384` |
> | `TLS_RSA_WITH_AES_128_CBC_SHA256` | `TLS_RSA_WITH_AES_128_CBC_SHA256` |
> | `TLS_RSA_WITH_AES_256_CBC_SHA256` | `TLS_RSA_WITH_AES_256_CBC_SHA256` |

### 3. Refresh Security Settings on the Channel Initiator

```text
REFRESH SECURITY TYPE(SSL)
```

*(If modifying `SSLTASKS` for the first time, restart CHINIT with `/ZQS1 STOP CHINIT` followed by `/ZQS1 START CHINIT`).*

---

## Part IV: Test with a Java Application

### 1. Java Test Application (`TlsCheck.java`)

```java
import java.util.Hashtable;
import com.ibm.mq.MQQueueManager;
import com.ibm.mq.constants.MQConstants;

public class TlsCheck {
    public static void main(String[] args) {
        if (args.length < 5) {
            System.err.println("Usage: java TlsCheck <host> <port> <channel> <qmgr> <ciphersuite> [user] [password]");
            System.exit(1);
        }

        String host = args[0];
        int port = Integer.parseInt(args[1]);
        String channel = args[2];
        String qmgr = args[3];
        String cipherSuite = args[4];

        Hashtable<String, Object> props = new Hashtable<>();
        props.put(MQConstants.TRANSPORT_PROPERTY, MQConstants.TRANSPORT_MQSERIES_CLIENT);
        props.put(MQConstants.HOST_NAME_PROPERTY, host);
        props.put(MQConstants.PORT_PROPERTY, port);
        props.put(MQConstants.CHANNEL_PROPERTY, channel);
        props.put(MQConstants.SSL_CIPHER_SUITE_PROPERTY, cipherSuite);

        if (args.length >= 7) {
            props.put(MQConstants.USE_MQCSP_AUTHENTICATION_PROPERTY, true);
            props.put(MQConstants.USER_ID_PROPERTY, args[5]);
            props.put(MQConstants.PASSWORD_PROPERTY, args[6]);
        }

        System.out.printf("Connecting to %s(%d) QMGR=%s Channel=%s Cipher=%s...%n",
                host, port, qmgr, channel, cipherSuite);

        try {
            MQQueueManager qm = new MQQueueManager(qmgr, props);
            System.out.println("SUCCESS: TLS connection established to " + qm.getName());
            qm.disconnect();
        } catch (Exception e) {
            System.err.println("FAILED: " + e.getMessage());
            e.printStackTrace();
            System.exit(1);
        }
    }
}
```

### 2. Compile the Application

```bash
javac -cp com.ibm.mq.allclient.jar TlsCheck.java
```

### 3. Run the Test Application

Because `SSLCAUTH(REQUIRED)` is enabled on the channel, you **must** supply both the truststore (containing `MQ CA`) and the keystore (containing `USER1` with its private key):

```bash
java -cp .:com.ibm.mq.allclient.jar \
     -Djavax.net.ssl.trustStore=USER1.jks \
     -Djavax.net.ssl.trustStorePassword=changeit \
     -Djavax.net.ssl.keyStore=USER1.jks \
     -Djavax.net.ssl.keyStorePassword=changeit \
     TlsCheck zos-ip-address 1414 JAK.SVRCONN ZQS1 TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256
```

---

## Troubleshooting Guide

| Symptom / Error | Root Cause | Resolution |
|---|---|---|
| `keytool error: Input not an X.509 certificate` | Missing newline characters after EBCDIC/ASCII dataset transfer. | Format with `fold -w 64` and add explicit `-----BEGIN/END CERTIFICATE-----` headers. |
| `Illegal option: –genkeypair` or `–certreq` | Typographic en-dashes (`–`) or smart quotes (`“ ”`) pasted into terminal. | Replace with standard ASCII hyphens (`-`) and straight quotes (`"`). |
| `MQRC 2397` (`MQRC_JSSE_ERROR`) / `Remote host terminated the handshake` | Queue manager cannot find or read its personal certificate (`CERTLABL`), or `SETROPTS REFRESH` was omitted. | 1. Check `DISPLAY QMGR CERTLABL SSLKEYR`.<br>2. Run `RACDCERT ID(SYSPROG) LISTRING(ZQS1.KeyRing)`.<br>3. Run `SETROPTS RACLIST(DIGTCERT, DIGTRING) REFRESH` and `/ZQS1 REFRESH SECURITY TYPE(SSL)`.<br>4. Check CHINIT job log for `CSQX635E` / `CSQX637E`. |
| `PKIX path building failed: unable to find valid certification path` | Client truststore does not contain the root CA (`MQ CA`), or certificate validity dates are invalid. | Import `mq.cacert.pem` into `USER1.jks` with `-trustcacerts`. Verify clock sync between z/OS and client. |
| `AMQ9641: Remote CipherSpec error` / `CSQX641E` | Mismatch between MQ `SSLCIPH` and Java `SSL_CIPHER_SUITE`. | Ensure Java uses the `TLS_...` name matching the channel's `SSLCIPH` (see mapping table in Part III). |
