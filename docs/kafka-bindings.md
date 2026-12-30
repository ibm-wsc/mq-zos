# Lab: Kafka Connect MQ Source Connector on z/OS (IBM MQ v10)

Send messages from an IBM MQ queue on z/OS to a Kafka topic using the IBM-provided and supported **Kafka Connect framework** and **MQ Source Connector** included in IBM MQ for z/OS v10.

In this demonstration, the Kafka broker runs from a downloaded Apache Kafka install, while **Kafka Connect** and the **MQ Source Connector** run from the IBM MQ v10 Connector Pack in z/OS UNIX System Services (USS).

This lab is written for z/OS 3.1 with IBM Semeru Java 17 (or 21), MQ v10 (`HAV1000` Connector Pack), `kafka-connect-mq-source` 3.0.0, and Kafka 4.2.0.

## 1. Prerequisites

| Item | What we used | Notes |
|---|---|---|
| z/OS USS shell | z/OS 3.1 | A user ID with a home directory and enough disk |
| Java 17 or later | `/usr/lpp/java/J17.0_64` (Semeru 17 or 21) | Kafka 4.x needs Java 17+ |
| Kafka Broker | Apache Kafka 4.2.0 (Scala 2.13) | Needed only for the lab broker + CLI tools (`kafka-topics.sh`, `kafka-console-consumer.sh`) |
| IBM MQ v10 + Connector Pack | `/usr/lpp/mqm/v1000` (FMID `HAV1000`) | Includes both the MQ Source Connector (`3.0.0`) and the IBM-supported Kafka Connect runtime (`4.2.0`) |
| Queue manager and queue | `ZQSX`, `TO.KAFKA` | Use your own names. The queue manager must run on the same LPAR as Connect (bindings mode) |
| A way to PUT a text message | Any | For example an MQ utility or an application of your choice |
| GNU Bash on z/OS | GNU Bash 5.2 (IBM Open Enterprise Foundation for z/OS v1.1 or zopen) | Required for Kafka startup scripts |

Check that the MQ Java/JNI files and the MQ v10 Connector Pack exist:

```bash
ls -l /usr/lpp/mqm/v1000/java/lib/jms.jar \
      /usr/lpp/mqm/v1000/java/lib/com.ibm.mq.allclient.jar \
      /usr/lpp/mqm/v1000/java/lib/org.json.jar \
      /usr/lpp/mqm/v1000/java/lib/libmqjbnd64.so

ls -l /usr/lpp/mqm/v1000/kafka-connect/source/kafka-connect-mq-source.jar \
      /usr/lpp/mqm/v1000/kafka-connect/sink/kafka-connect-mq-sink.jar \
      /usr/lpp/mqm/v1000/kafka-connect/xml-converter/kafka-connect-xml-converter.jar \
      /usr/lpp/mqm/v1000/kafka-connect/kafka-connect/bin/connect-standalone.sh
```

If your MQ is installed somewhere else, use that directory everywhere this lab says `/usr/lpp/mqm/v1000`.

Your user ID also needs authority on the queue manager and the queue (`connect` and `get`).

## 2. Variables

Set these at the top of every session. Change the first five to match your system.

```bash
export JAVA_HOME=/usr/lpp/java/J17.0_64
export MQ_HOME=/usr/lpp/mqm/v1000
export MQ_LIB=$MQ_HOME/java/lib
export QM_NAME=ZQSX
export QUEUE_NAME=TO.KAFKA

export PATH=$JAVA_HOME/bin:$PATH
export LIBPATH=$MQ_LIB:$LIBPATH

# Kafka Broker (downloaded separately for the lab)
export LAB=$HOME/kafka-broker
export KAFKA_HOME=$LAB/kafka_2.13-4.2.0

# IBM-provided Kafka Connect framework & Connector Pack
export MQ_KAFKA_CONNECT=$MQ_HOME/kafka-connect/kafka-connect
export MQ_CONNECTOR_SRC=$MQ_HOME/kafka-connect/source
export PLUGINS=$HOME/kafka-connect-plugins
```

Check Java:

```bash
java -version
```

It must say 17 or higher. If it says 1.8, the `JAVA_HOME` and `PATH` lines above did not take effect.

To avoid retyping, put these lines in `~/.profile`.

## 3. z/OS rules that cause most of the problems

Read these first.

1. **Know which files are EBCDIC vs. ASCII.**
   * Files in the **downloaded Apache Kafka broker** (`$KAFKA_HOME/config/server.properties`) are ASCII (`ISO8859-1`). Before appending to them, run:
     ```bash
     chtag -tc ISO8859-1 <file>
     ```
     Without the tag, appending with `printf >>` may write EBCDIC junk to the end of the file.
   * Files in **IBM MQ v10's Connector Pack** (`$MQ_KAFKA_CONNECT/config/connect-standalone.properties` and `$MQ_KAFKA_CONNECT/bin/*.sh`) are pre-converted to **EBCDIC (`IBM-1047`)** for z/OS USS. Do **not** tag an `IBM-1047` file as `ISO8859-1` without converting it first.
2. **Do not edit files under `/usr/lpp/mqm/v1000` directly.** `/usr/lpp/mqm/v1000` is an SMP/E-managed (often read-only) product directory. Copy `connect-standalone.properties` and `mq-source.properties` to `$LAB/connect-data/` and edit your copies there.
3. **Check what you wrote.** After any edit, run `ls -T <file>` (shows the tag) and `grep -n <key> <file>` to see the line.
4. **Each directory in `plugin.path` is a separate plugin.** Put the connector JAR and its dependency JARs together in one subdirectory.

## 4. Install the Kafka Broker (for the lab)

*(Note: IBM MQ v10 provides the Kafka Connect framework, not the Kafka broker itself. In production, point Connect to your existing Kafka/Confluent brokers and skip Sections 4–6.)*

Download and unpack Apache Kafka in `$LAB`. (Use the Apache Kafka downloads page for the current link.)

```bash
mkdir -p $LAB && cd $LAB
curl -O https://downloads.apache.org/kafka/4.2.0/kafka_2.13-4.2.0.tgz
gzip -dc kafka_2.13-4.2.0.tgz | tar -xf -
ls $KAFKA_HOME/bin | head
```

You should see scripts such as `kafka-server-start.sh` and `kafka-topics.sh`. If `curl` can't reach the internet from the LPAR, download on another machine and upload the file in **binary** mode.

## 5. Configure the broker

The Kafka package includes `config/server.properties` for a combined controller and broker (KRaft). Keep it and override three settings:

1. `log.dirs`: Tells the Kafka broker where to write persistent log segments for all topics.
2. `offsets.topic.num.partitions=1`: Sets the number of partitions for `__consumer_offsets` to 1.
3. `offsets.topic.replication.factor=1`: Sets the replication factor for `__consumer_offsets` to 1.

```bash
cd $KAFKA_HOME
mkdir -p $LAB/kafka-data
chtag -tc ISO8859-1 config/server.properties
printf '\nlog.dirs=%s\noffsets.topic.num.partitions=1\noffsets.topic.replication.factor=1\n' "$LAB/kafka-data" >> config/server.properties
grep -n -E "log.dirs|offsets.topic" config/server.properties
```

`grep` should show your three new lines at the bottom (and the old `log.dirs` line above them, which is fine).

## 6. Format storage and start the broker

Format once:

```bash
cd $KAFKA_HOME
CLUSTER_ID=$(bin/kafka-storage.sh random-uuid)
bin/kafka-storage.sh format -t $CLUSTER_ID -c config/server.properties --standalone
```

`--standalone` is required for a single node. Without it you get: `Because controller.quorum.voters is not set on this controller, you must specify one of the following: --standalone, --initial-controllers, or --no-initial-controllers.`

Check:

```bash
ls -l $LAB/kafka-data
cat $LAB/kafka-data/meta.properties
```

You should see `meta.properties` with a `cluster.id`.

Start the broker in its own session (**Session A**, with the variables from Section 2 set). Leave it running:

```bash
cd $KAFKA_HOME
bin/kafka-server-start.sh config/server.properties
```

Wait for `Kafka Server started`. The broker listens on `localhost:9092`.

In a second session (**Session B**), create the topic:

```bash
cd $KAFKA_HOME
bin/kafka-topics.sh --bootstrap-server localhost:9092 --create --topic FROM.MQ
bin/kafka-topics.sh --bootstrap-server localhost:9092 --list
```

## 7. Set up the connector as a plugin

The MQ Source Connector JAR shipped in `/usr/lpp/mqm/v1000/kafka-connect/source` is **thin** (it contains no `javax.jms` and no `com.ibm.mq` classes). You must place the local MQ Java/JMS dependencies next to it in your plugin directory.

```bash
mkdir -p $PLUGINS/mq-source-plugin
cp $MQ_CONNECTOR_SRC/kafka-connect-mq-source.jar $PLUGINS/mq-source-plugin/
cp $MQ_LIB/jms.jar                               $PLUGINS/mq-source-plugin/
cp $MQ_LIB/com.ibm.mq.allclient.jar              $PLUGINS/mq-source-plugin/
cp $MQ_LIB/org.json.jar                          $PLUGINS/mq-source-plugin/
ls -l $PLUGINS/mq-source-plugin
```

What each dependency is for:
- `jms.jar` is the `javax.jms` API. Do **not** use `jakarta.jms-api.jar`. The connector needs the `javax.*` package.
- `com.ibm.mq.allclient.jar` is the MQ classes, including the JMS provider.
- `org.json.jar` is needed when the MQ connection is created (`NoClassDefFoundError: org.json.JSONException`).

Don't leave another copy of the connector JAR directly in `$PLUGINS`. A duplicate causes two plugins with the same class.

## 8. Configure IBM's Kafka Connect worker

Copy `connect-standalone.properties` from the read-only IBM MQ v10 directory into a writable `$LAB/connect-data` directory. Because IBM's shipped file is already `IBM-1047` (EBCDIC), tag it as `IBM-1047` and append:

```bash
mkdir -p $LAB/connect-data
cp $MQ_KAFKA_CONNECT/config/connect-standalone.properties $LAB/connect-data/connect-standalone.properties
chtag -tc IBM-1047 $LAB/connect-data/connect-standalone.properties
printf '\nplugin.path=%s\noffset.storage.file.filename=%s\n' "$PLUGINS" "$LAB/connect-data/connect.offsets" >> $LAB/connect-data/connect-standalone.properties
grep -n -E "bootstrap.servers|plugin.path|offset.storage" $LAB/connect-data/connect-standalone.properties
```

`bootstrap.servers` should already be `localhost:9092` in the shipped file. The default offsets file is under `/tmp`, so our appended line overrides it.

Optional: add `plugin.discovery=only_scan` the same way to remove a cosmetic warning about the connector having no ServiceLoader manifest.

## 9. Configure the connector

Copy the sample `mq-source.properties` shipped with IBM MQ v10 into `$LAB/connect-data`:

```bash
cp $MQ_CONNECTOR_SRC/mq-source.properties $LAB/connect-data/mq-source.properties
```

Open `$LAB/connect-data/mq-source.properties` in `vi`:

```bash
vi $LAB/connect-data/mq-source.properties
```

Locate and update the following settings:

```properties
# Kafka topic to publish messages to
topic=FROM.MQ

# Target MQ Queue Manager and Queue
mq.queue.manager=ZQSX
mq.queue=TO.KAFKA

# Connection mode: 'bindings' for local z/OS cross-memory, or 'client' for TCP/IP
mq.connection.mode=bindings
```

*(Ensure `mq.connection.name.list` and `mq.channel.name` are blank or commented out when using `bindings` mode.)*

Save and exit `vi` (`:wq`).

For full list of parameters, see: [Event Automation docs](https://ibm.github.io/event-automation/es/connecting/mq/)

## 10. Run and test

**Session A**: broker (already running from Section 6).

**Session B**: Start Kafka Connect using **IBM's shipped runtime** (`$MQ_KAFKA_CONNECT/bin/connect-standalone.sh`) and your writable config files. Variables from Section 2 must be set, including `LIBPATH`:

```bash
cd $MQ_KAFKA_CONNECT
bin/connect-standalone.sh $LAB/connect-data/connect-standalone.properties $LAB/connect-data/mq-source.properties
```

The log is long. Look for these two lines near the end:

```
Connection to MQ established
Source task finished initialization and start
```

**Session C**: check the connector and task:

```bash
curl -s http://localhost:8083/connectors/mq-source/status
```

Expect `"state":"RUNNING"` for both the connector and task `0`.

Now put some text messages on `TO.KAFKA` with your MQ tool of choice. The connector reads them destructively, so each message leaves the queue.

You should see lines like `Committing offsets for 1 acknowledged messages` in the Connect log.

Read them from Kafka. Because the terminal and Java disagree about ASCII and EBCDIC, convert the output:

```bash
cd $KAFKA_HOME
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic FROM.MQ --from-beginning --timeout-ms 15000 | iconv -f ISO8859-1 -t IBM-1047
```

Success: your messages appear in the consumer output.

## 11. Troubleshooting

When asking someone for help, paste only the `ERROR` and `WARN` lines and the first 5 to 10 lines of the stack trace. The startup config dumps are very long and rarely useful.

## 12. Restarting later

All state is under your home directory, so you only need to restart processes. Don't format storage or create the topic again.

1. Session A, broker: `cd $KAFKA_HOME && bin/kafka-server-start.sh config/server.properties`
2. Session B, Connect: `cd $MQ_KAFKA_CONNECT && bin/connect-standalone.sh $LAB/connect-data/connect-standalone.properties $LAB/connect-data/mq-source.properties`
3. Check: `curl -s http://localhost:8083/connectors/mq-source/status`

Stop each one with Ctrl+C in its own session. Don't use `kill` or `pkill` by process name, as that can hit other people's Kafka processes on a shared LPAR. To see your own leftovers: `ps -u $USER -o pid,args | grep -i kafka | grep -v grep`.

## 13. Cleanup

Everything this lab created is under these paths. Remove them only when you are done:

```bash
rm -rf $LAB $PLUGINS
```

This deletes the lab broker install, broker data, Connect configs/offsets, and the plugin directory. It does not touch `/usr/lpp/mqm/v1000` or MQ. Messages the connector already consumed are not put back on the queue.

## 14. Where to go next

- Switch to `client` connection mode for a queue manager on another system, with TLS and a user ID and password.
- Raise `tasks.max` or run Connect in distributed mode (`connect-distributed.sh`) for more throughput **(not tested here)**.
- Use a different record builder, a JSON converter, or the **Kafka Connect XML Converter** (`/usr/lpp/mqm/v1000/kafka-connect/xml-converter/kafka-connect-xml-converter.jar`, also shipped in the MQ v10 Connector Pack) for structured/XML messages. To use the XML converter with this plugin, copy `kafka-connect-xml-converter.jar` into `$PLUGINS/mq-source-plugin/`.
- Keep your broker/Connect data somewhere that survives an IPL. Home directory data survives. `/tmp` may not.

## 15. Known limits of this lab

- Single broker, single Connect worker, one task, plaintext connections. Use this for learning, not production.
- Tested with the exact versions listed at the top. Other versions may need different dependency JARs.

---

## Appendix A: File tree and what we changed

Paths use `$HOME` as in the lab. Names in brackets are EDITED, COPIED, or NEW.

```
$HOME
├── kafka-broker/                                 Lab broker & writable Connect configs
│   ├── kafka_2.13-4.2.0/                         KAFKA_HOME (broker + CLI tools only)
│   │   ├── bin/                                  scripts, not edited
│   │   ├── libs/                                 Kafka JARs, not edited
│   │   └── config/
│   │       └── server.properties                 [EDITED] log.dirs, offsets.topic.*
│   ├── kafka-data/                               [NEW] broker data (log.dirs)
│   │   ├── meta.properties
│   │   ├── __cluster_metadata-0/
│   │   ├── FROM.MQ-0/
│   │   └── __consumer_offsets-0/
│   └── connect-data/                             [NEW]
│       ├── connect-standalone.properties         [COPIED from MQ v10 & EDITED]
│       ├── mq-source.properties                  [COPIED from MQ v10 & EDITED]
│       └── connect.offsets                       [NEW]
└── kafka-connect-plugins/                        plugin.path
    └── mq-source-plugin/                         [NEW] one folder = one plugin
        ├── kafka-connect-mq-source.jar           [COPIED] from MQ v10 Connector Pack
        ├── jms.jar                               [COPIED] from MQ v10 java/lib
        ├── com.ibm.mq.allclient.jar              [COPIED] from MQ v10 java/lib
        └── org.json.jar                          [COPIED] from MQ v10 java/lib

Read-only and shared (used, not changed)
├── /usr/lpp/java/J17.0_64/                       Java 17 via JAVA_HOME and PATH
├── /usr/lpp/mqm/v1000/java/lib/                  MQ v10 JARs and libmqjbnd64.so (via LIBPATH)
└── /usr/lpp/mqm/v1000/kafka-connect/             IBM-supported Kafka Connect runtime & MQ connectors
```

## Appendix B: List your real tree to compare

```bash
ls -l  $HOME/kafka-broker $HOME/kafka-broker/kafka-data $HOME/kafka-broker/connect-data
ls -lT $HOME/kafka-broker/kafka_2.13-4.2.0/config/server.properties
ls -lT $HOME/kafka-broker/connect-data
ls -l  $HOME/kafka-connect-plugins $HOME/kafka-connect-plugins/mq-source-plugin
```

In the `ls -lT` output:
- `server.properties` should show `t ISO8859-1`.
- `connect-standalone.properties` should show `t IBM-1047`.
- The plugin JARs copied from the MQ directory are read-only (`-r--------`). That's fine, because Connect only reads them.

## Appendix C: Additional resources

[Connector docs](https://github.com/ibm-messaging/kafka-connect-mq-source)

[Event Automation docs](https://ibm.github.io/event-automation/es/connecting/mq/)

