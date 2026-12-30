# Configuring Kafka Connect MQ Source Connector on z/OS

### Audience level
Experience with MQ administration and with z/OS USS

### Skillset
z/OS Systems Programming, MQ Administration

### Time estimate
1 hour

### Background

IBM MQ for z/OS Advanced VUE license supports the use of MQ-Kafka Connectors. The connectors allow you to send messages from an IBM MQ queue on z/OS to a Kafka topic using the **Kafka Connect framework** and **MQ Source Connector**. From MQ v10, you get access to an IBM provided, and supported Kafka Connect framework.

This lab tests a single broker, single Connect worker, one task, plaintext connections. Use this for learning, not production.

#### Overview of exercise

The lab contains the following sections:

      I. Setting variables
      II. Install the Kafka Broker (for the lab)
      III. Configure the broker
      IV. Format storage and start the broker
      V. Set up the connector as a plugin
      VI. Configure the Kafka Connect worker
      VII. Configure the connector
      VIII. Run and test
      IX. Restarting later
      X. Where to go next

### Prerequisites

| Item | Example in this lab | Notes |
|---|---|---|
| z/OS USS shell | z/OS 3.1 | A user ID with a home directory and enough disk |
| Java 17 or later | `/usr/lpp/java/J17.0_64` | Required by Kafka 4.x |
| Kafka broker | Apache Kafka 4.4.0 (Scala 2.13) | Lab broker and CLI tools only |
| IBM MQ with Connector Pack | `/usr/lpp/mqm/v1000` | Includes the MQ Source Connector and IBM's Kafka Connect runtime (4.0.0 when this lab was written). The runtime is a separate, older copy of Kafka that connects to the broker as a client. Your versions may differ |
| MQ load libraries | `MQ.V1000.SCSQAUTH`, `MQ.V1000.SCSQANLE` | Needed in `STEPLIB` for bindings mode |
| Queue manager and queue | `ZQSX`, `TO.KAFKA` | Use your own names. The queue manager must run on the **same LPAR** as Connect |
| GNU Bash | Bash 5.x | Needed by the Kafka scripts |
| A way to PUT a text message | Any MQ tool | |

Your user ID needs `connect` and `get` authority on the queue manager and queue. If your MQ is installed elsewhere, use your path wherever this lab says `/usr/lpp/mqm/v1000`.

**z/OS rules used in this lab**
- **Files are ASCII or EBCDIC, and the tag must match the content.** A wrong tag makes a file unreadable.
  - Check: `head -c 16 <file> | od -An -tx1`. For a line starting with `#`, `23` is ASCII and `7b` is EBCDIC (`IBM-1047`).
  - Tag: `chtag -tc ISO8859-1 <file>` (ASCII) or `chtag -tc IBM-1047 <file>` (EBCDIC). Check with `ls -T <file>`.
  - Garbled text in `cat` or `vi` can just be ASCII on an EBCDIC terminal. View it with `iconv -f ISO8859-1 -t IBM-1047 <file> | more`.
- **Do not edit files under `/usr/lpp/mqm`.** It is read-only product storage. Work on copies.
- **Write config files from scratch.** Tag an empty file, then append text, as the steps below do. Copying and appending to a shipped sample file can leave unreadable lines.
- **Check every change** with `grep -n . <file>`.

### Lab Begin:

#### I. Setting variables

1\. Save the variables in one file, once. Change the first five lines for your system:

```bash
cat > ~/kafka-lab.env <<'EOF'
export JAVA_HOME=/usr/lpp/java/J17.0_64
export MQ_HOME=/usr/lpp/mqm/v1000
export MQ_HLQ=MQ.V1000
export QM_NAME=ZQSX
export QUEUE_NAME=TO.KAFKA

export MQ_LIB=$MQ_HOME/java/lib
export PATH=$JAVA_HOME/bin:$PATH
export LIBPATH=$MQ_LIB:$LIBPATH
export STEPLIB=$MQ_HLQ.SCSQAUTH:$MQ_HLQ.SCSQANLE:$STEPLIB

export LAB=$HOME/kafka-broker
export KAFKA_HOME=$LAB/kafka_2.13-4.4.0
export MQ_KAFKA_CONNECT=$MQ_HOME/kafka-connect/kafka-connect
export MQ_CONNECTOR_SRC=$MQ_HOME/kafka-connect/source
export PLUGINS=$HOME/kafka-connect-plugins
EOF
```

2\. Load it and check it:

```bash
. ~/kafka-lab.env
echo $MQ_HOME $LAB $KAFKA_HOME $PLUGINS
java -version
```

- No path may be blank. A blank variable silently turns `$MQ_HOME/kafka-connect` into `/kafka-connect`.
- `java -version` must say 17 or later.
- **Run `. ~/kafka-lab.env` in every new session** (A, B and C below). A session keeps old values until you do.
- To load it at login, add `. ~/kafka-lab.env` to the end of `~/.profile`. If a new session still shows blank values, load it by hand, because some `.profile` setups stop early.

3\. Check that the MQ files exist:

```bash
ls -l $MQ_LIB/jms.jar $MQ_LIB/com.ibm.mq.allclient.jar $MQ_LIB/org.json.jar \
      $MQ_LIB/libmqjbnd64.so $MQ_CONNECTOR_SRC/kafka-connect-mq-source.jar \
      $MQ_KAFKA_CONNECT/bin/connect-standalone.sh
```

#### II. Install the Kafka Broker (for the lab)

*(Note: IBM MQ provides the Kafka Connect framework, not the Kafka broker. In production, point Connect at your existing brokers and skip Sections II-IV.)*

1\. Download and unpack Kafka in `$LAB`. Older releases are at `https://archive.apache.org/dist/kafka/`. If you change the version, change `KAFKA_HOME` too:

```bash
mkdir -p $LAB && cd $LAB
curl -O https://downloads.apache.org/kafka/4.4.0/kafka_2.13-4.4.0.tgz
gzip -dc kafka_2.13-4.4.0.tgz | tar -xf -
ls $KAFKA_HOME/config/server.properties
```

If `curl` cannot reach the internet, download elsewhere and upload in **binary** mode into `$LAB`. If `ls` fails, `KAFKA_HOME` does not match where the archive unpacked.

2\. Tag the Kafka scripts as ASCII so bash can read them:

```bash
chtag -R -tc ISO8859-1 $KAFKA_HOME/bin
```

If bash is not at `/bin/bash`, put its path (`which bash`) on the first line of the Kafka scripts you run. If a script still fails with syntax errors, convert it with `iconv -f ISO8859-1 -t IBM-1047`, tag it `IBM-1047` and `chmod +x` it.

#### III. Configure the broker

Keep the supplied KRaft `config/server.properties` and add three settings: `log.dirs` (where the broker stores data), and `offsets.topic.num.partitions` and `offsets.topic.replication.factor` set to 1 (single node).

```bash
cd $KAFKA_HOME
mkdir -p $LAB/kafka-data
chtag -tc ISO8859-1 config/server.properties
printf '\nlog.dirs=%s\noffsets.topic.num.partitions=1\noffsets.topic.replication.factor=1\n' "$LAB/kafka-data" >> config/server.properties
grep -n -E "log.dirs|offsets.topic" config/server.properties
```

You should see your three lines at the bottom. The original `log.dirs` line above them is fine.

#### IV. Format storage and start the broker

1\. Format once. `--standalone` is required for a single node:

```bash
cd $KAFKA_HOME
CLUSTER_ID=$(bin/kafka-storage.sh random-uuid)
bin/kafka-storage.sh format -t $CLUSTER_ID -c config/server.properties --standalone
```

2\. **Session A:** start the broker and leave it running. Wait for `Kafka Server started`. It listens on `localhost:9092`:

```bash
cd $KAFKA_HOME
bin/kafka-server-start.sh config/server.properties
```

3\. **Session B:** run `. ~/kafka-lab.env`, then create the topic:

```bash
cd $KAFKA_HOME
bin/kafka-topics.sh --bootstrap-server localhost:9092 --create --topic FROM.MQ
```

#### V. Set up the connector as a plugin

The connector JAR in the Connector Pack is **thin**: it has no `javax.jms` or `com.ibm.mq` classes. Put it in one plugin folder with the MQ client JARs. Each folder under `plugin.path` is a separate plugin, so keep everything together and do not leave a second copy of the connector JAR elsewhere.

```bash
mkdir -p $PLUGINS/mq-source-plugin
cp $MQ_CONNECTOR_SRC/kafka-connect-mq-source.jar $MQ_LIB/jms.jar \
   $MQ_LIB/com.ibm.mq.allclient.jar $MQ_LIB/org.json.jar $PLUGINS/mq-source-plugin/
ls -l $PLUGINS/mq-source-plugin
```

- `jms.jar` is the `javax.jms` API. Do **not** use `jakarta.jms-api.jar`.
- `com.ibm.mq.allclient.jar` is the MQ classes and JMS provider.
- `org.json.jar` is needed to create the MQ connection.
- The copies are read-only. To redo this step, run `chmod -R u+w $PLUGINS/mq-source-plugin` first.

#### VI. Configure the Kafka Connect worker

1\. Copy IBM's runtime. It is in read-only storage and its scripts are not executable. Copy the **whole** directory, because the scripts find their JARs relative to their own location:

```bash
cp -R $MQ_KAFKA_CONNECT $LAB/kafka-connect-runtime
chmod -R u+w $LAB/kafka-connect-runtime
chmod +x $LAB/kafka-connect-runtime/bin/*.sh
head -c 16 $LAB/kafka-connect-runtime/bin/connect-standalone.sh | od -An -tx1
```

The output starts `23 21` if the scripts are ASCII, or `7b 5a` if they are EBCDIC. Tag them to match. Run **only one** of these:

```bash
chtag -R -tc ISO8859-1 $LAB/kafka-connect-runtime/bin   # output started 23 21
chtag -R -tc IBM-1047 $LAB/kafka-connect-runtime/bin    # output started 7b 5a
```

2\. Write the worker config. The converters pass raw message bytes straight through, and Connect will not start without them:

```bash
mkdir -p $LAB/connect-data
rm -f $LAB/connect-data/connect-standalone.properties
touch $LAB/connect-data/connect-standalone.properties
chtag -tc ISO8859-1 $LAB/connect-data/connect-standalone.properties
cat >> $LAB/connect-data/connect-standalone.properties <<EOF
bootstrap.servers=localhost:9092
key.converter=org.apache.kafka.connect.converters.ByteArrayConverter
value.converter=org.apache.kafka.connect.converters.ByteArrayConverter
plugin.path=$PLUGINS
offset.storage.file.filename=$LAB/connect-data/connect.offsets
EOF
grep -n . $LAB/connect-data/connect-standalone.properties
```

You should see five lines with your real paths. The offsets file keeps its state in your home directory instead of `/tmp`.

#### VII. Configure the connector

Write the connector config. `bindings` is a local cross-memory connection. Do not set `mq.connection.name.list` or `mq.channel.name`, which are for `client` mode:

```bash
rm -f $LAB/connect-data/mq-source.properties
touch $LAB/connect-data/mq-source.properties
chtag -tc ISO8859-1 $LAB/connect-data/mq-source.properties
cat >> $LAB/connect-data/mq-source.properties <<EOF
name=mq-source
connector.class=com.ibm.eventstreams.connect.mqsource.MQSourceConnector
tasks.max=1
topic=FROM.MQ
mq.queue.manager=$QM_NAME
mq.queue=$QUEUE_NAME
mq.connection.mode=bindings
mq.record.builder=com.ibm.eventstreams.connect.mqsource.builders.DefaultRecordBuilder
EOF
grep -n . $LAB/connect-data/mq-source.properties
```

You should see eight lines. All options are in the [connector README](https://github.com/ibm-messaging/kafka-connect-mq-source#configuration).

#### VIII. Run and test

**Session A** is the broker from Section IV. It must still be running.

1\. **Session B:** start Connect from your copy of the runtime:

```bash
cd $LAB/kafka-connect-runtime
bin/connect-standalone.sh $LAB/connect-data/connect-standalone.properties $LAB/connect-data/mq-source.properties
```

2\. Near the end of the long log, look for `Connection to MQ established` and `Source task finished initialization and start`. If it fails, see the table at the end of this section.

3\. **Session C:** check the status. Both the connector and task `0` should show `"state":"RUNNING"`:

```bash
curl -s http://localhost:8083/connectors/mq-source/status
```

4\. Put some text messages on your queue with your MQ tool. They leave the queue as the connector reads them.

5\. Read them from Kafka. The `iconv` converts ASCII output for an EBCDIC terminal. If the text is garbled, run it again without it:

```bash
cd $KAFKA_HOME
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic FROM.MQ --from-beginning --timeout-ms 15000 | iconv -f ISO8859-1 -t IBM-1047
```

**If something fails**

| Error | Fix |
|---|---|
| `EDC5111I Permission denied` | Run from your copy (`$LAB/kafka-connect-runtime`), not `/usr/lpp`, and `chmod +x` its `bin/*.sh`. |
| `unexpected EOF` or syntax errors in a script | The script tag does not match its content. Check with `od` (see the z/OS rules) and re-run `chtag -R -tc <tag> bin`. |
| `Missing required configuration "key.converter"` | The worker config is missing or unreadable. Redo Section VI step 2 and check `grep -n .` shows five lines. |
| Connector class not found | Run `jar tf $PLUGINS/mq-source-plugin/kafka-connect-mq-source.jar \| grep MQSourceConnector` for the real class name. Check all four JARs are in the plugin folder. |
| `NoClassDefFoundError: org/json/JSONException` | `org.json.jar` is missing from the plugin folder. |
| MQ reason code `2059` or `2035` | Check `echo $STEPLIB $LIBPATH`, that the queue manager runs on this LPAR, and your authority on the queue manager and queue. |
| `vi`: `Unknown terminal` | Run `export TERM=xterm`. |

#### IX. Restarting later

All state is under your home directory, so you only restart the processes. Do not format storage or create the topic again. In each session run `. ~/kafka-lab.env` first, then:

1. Session A, broker: `cd $KAFKA_HOME && bin/kafka-server-start.sh config/server.properties`
2. Session B, Connect: `cd $LAB/kafka-connect-runtime && bin/connect-standalone.sh $LAB/connect-data/connect-standalone.properties $LAB/connect-data/mq-source.properties`
3. Check: `curl -s http://localhost:8083/connectors/mq-source/status`

Stop each one with Ctrl+C in its own session.

## X. Where to go next

- Switch to `client` connection mode for a queue manager on another system, with TLS and a user ID and password.
- Raise `tasks.max` or run Connect in distributed mode (`connect-distributed.sh`) for more throughput **(not tested here)**.
- Use a different record builder, a JSON converter, or the **Kafka Connect XML Converter** (`$MQ_HOME/kafka-connect/xml-converter/kafka-connect-xml-converter.jar`) for structured/XML messages. To use it with this plugin, copy the JAR into `$PLUGINS/mq-source-plugin/`.
- Keep your broker/Connect data somewhere that survives an IPL. Home directory data survives. `/tmp` may not.

---

## Appendix A: File tree and what we changed

Names in brackets are EDITED, COPIED, or NEW.

```
$HOME
├── kafka-lab.env                                 [NEW] lab variables
├── kafka-broker/                                 $LAB
│   ├── kafka_2.13-4.4.0/                         $KAFKA_HOME (broker + CLI tools)
│   │   ├── bin/                                  scripts, tagged ISO8859-1
│   │   └── config/server.properties              [EDITED] log.dirs, offsets.topic.*
│   ├── kafka-data/                               [NEW] broker data (log.dirs)
│   ├── kafka-connect-runtime/                    [COPIED] IBM's Connect runtime, bin tagged and executable
│   └── connect-data/                             [NEW]
│       ├── connect-standalone.properties         [NEW] worker config
│       ├── mq-source.properties                  [NEW] connector config
│       └── connect.offsets                       [NEW] created by Connect
└── kafka-connect-plugins/                        $PLUGINS (plugin.path)
    └── mq-source-plugin/                         [NEW] one folder = one plugin
        ├── kafka-connect-mq-source.jar           [COPIED] from the Connector Pack
        ├── jms.jar                               [COPIED] from MQ java/lib
        ├── com.ibm.mq.allclient.jar              [COPIED] from MQ java/lib
        └── org.json.jar                          [COPIED] from MQ java/lib

Read-only and shared (used, not changed)
├── Java 17 (JAVA_HOME)
├── MQ java/lib and libmqjbnd64.so (LIBPATH)
├── MQ load libraries SCSQAUTH, SCSQANLE (STEPLIB)
└── MQ kafka-connect directory (Connect runtime and connectors)
```

## Appendix B: List your real tree to compare

```bash
ls -l  $LAB $LAB/kafka-data $LAB/connect-data
ls -lT $KAFKA_HOME/config/server.properties $LAB/connect-data
ls -l  $PLUGINS $PLUGINS/mq-source-plugin
```

In the `ls -lT` output, `server.properties`, `connect-standalone.properties` and `mq-source.properties` should all show `t ISO8859-1`.

## Appendix C: Additional resources

[Connector docs](https://github.com/ibm-messaging/kafka-connect-mq-source)

[Running connectors on IBM z/OS](https://ibm.github.io/event-automation/es/connecting/mq/zos/)
