## Table of contents

* [Requirements](#requirements)
* [Central collector installation](#central-collector-installation)
  * [Option 1: Running as a standalone executable jar](#option-1-running-as-a-standalone-executable-jar)
  * [Option 2: Running in your favorite servlet container](#option-2-running-in-your-favorite-servlet-container)
* [Agent installation](#agent-installation)
* [Multiple agents on one box?](#multiple-agents-on-one-box)
* [Central collector cluster?](#central-collector-cluster)
  * [Option 1: Using TCP for discovery and communication](#option-1-using-tcp-for-discovery-and-communication)
  * [Option 2: Using UDP for discovery and communication](#option-2-using-udp-for-discovery-and-communication)
  * [Option 3: Custom jgroups configuration](#option-3-custom-jgroups-configuration)

## Requirements

* Java 8 for running the central collector itself (agents can still be running under Java 6+)
* Cassandra 2.1 or later

## Central collector installation

You can install the central collector as either a standalone executable jar file, or as a war file deployed in your favorite servlet container

### Option 1: Running as a standalone executable jar

1. Download and unzip [glowroot-central-0.9.18-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.9.18/glowroot-central-0.9.18-dist.zip)

2. Configure the Cassandra connection in `glowroot-central/glowroot-central.properties`

3. The first time the central collector connects to Cassandra it will create the keyspace and schema. The keyspace will be created with `replication = { 'class' : 'SimpleStrategy', 'replication_factor' : 1 }`. If you are running a Cassandra cluster and wish to change this, either create the keyspace before starting the central collector for the first time, or alter the replication strategy after the central collector creates the keyspace.

4. From inside the glowroot-central directory, run `java -jar glowroot-central.jar`

The central UI will be available at [http://localhost:4000](http://localhost:4000).  This port is configurable under Glowroot UI > Configuration > Web

The central collector will listen for HTTP/2 connections from agents on port 8181 by default (this port is configurable in `glowroot-central.properties`)

### Option 2: Running in your favorite servlet container

1. Download [glowroot-central-0.9.18-dist.war](https://github.com/glowroot/glowroot/releases/download/v0.9.18/glowroot-central-0.9.18-dist.war) and drop it into your servlet container

2. Create a directory, e.g. `path/to/glowroot-central`

3. Copy `glowroot-central.properties` from inside the war file under `META-INF/glowroot-central.properties` to the directory you created above

4. Configure the Cassandra connection in `path/to/glowroot-central/glowroot-central.properties`

5. Add the JVM arg `-Dglowroot.central.dir=path/to/glowroot-central` to your servlet container startup

6. The first time glowroot-central connects to Cassandra it will create the keyspace and schema.  The keyspace will be created with `replication = { 'class' : 'SimpleStrategy', 'replication_factor' : 1 }`. If you are running a Cassandra cluster and wish to change this, either create the keyspace before starting the central collector for the first time, or alter the replication strategy after the central collector creates the keyspace.

7. Start your servlet container

The central UI will be available via your servlet container

The central collector will listen for HTTP/2 connections from agents on port 8181 by default (this port is configurable in `glowroot-central.properties`)

## Agent installation

1. Download and unzip [glowroot-0.9.18-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.9.18/glowroot-0.9.18-dist.zip)

2. Add `-javaagent:path/to/glowroot.jar` to your JVM args [[where are my application server's JVM args?](https://github.com/glowroot/glowroot/wiki/Where-are-my-application-server's-JVM-args%3F)]

3. Check that the user account that runs the JVM has write access to the glowroot folder

4. Create a file named `glowroot.properties` in the agent directory (the same directory where `glowroot.jar` resides):

```
agent.id=
agent.rollup.id=
collector.address=
```

where

* `agent.id` defaults to the hostname where the agent is running. It can be set to any text, and should be unique across all agents. This is also the default display name for the agent in the central UI. The display name for the agent can be modified later in the central UI if needed, without affecting the `agent.id` which is used for storing and querying the agent's data.

* `agent.rollup.id` can be used to roll up data across multiple agents (e.g. across a cluster). It can be set to any text (except cannot contain the '/' character, which is reserved for multi-level rollups). This is also the display name for the rolled up data in the central UI. The display name for the rolled up data (e.g. cluster) can be modified later in the central UI if needed, without affecting the `agent.rollup.id` which is used for storing and querying the roll up data.

* `collector.address` must be set to `hostname:port`, where `hostname` is the hostname (or IP address) of the central collector, and `port` is the central collector's `grpc.port` (as configured in the central collector's `glowroot-central.properties`).

## Multiple agents on one box?

If you want to run multiple agents on one box from the same agent installation, you need to add `-Dglowroot.agent.id=...` to your JVM args. The agent will create a subdirectory based on the `glowroot.agent.id` property (under the glowroot directory) to store the agent's configuration and data.

The specified `glowroot.agent.id` is then used instead of the `agent.id` property in the `glowroot.properties` file. 

`agent.rollup.id` and `collector.address` are still read from the `glowroot.properties` file, but can be overridden per agent if needed by adding `-Dglowroot.agent.rollup.id=...` and/or `-Dglowroot.collector.address=...` to your JVM args.

## Central collector cluster?

The central collector uses [jgroups](http://www.jgroups.org) to coordinate communication across multiple collector nodes (e.g. for session replication and cache invalidation).

You configure jgroups in `glowroot-central.properties`.

### Option 1: Using TCP for discovery and communication

Assuming your nodes are `glowroot1` and `glowroot2`:

on glowroot1:

```
jgroups.configurationFile=jgroups-tcp.xml
jgroups.localAddress=glowroot1
jgroups.localPort=7800
jgroups.initialNodes=glowroot1:7800,glowroot2:7800
jgroups.password=
```

on glowroot2:

```
jgroups.configurationFile=jgroups-tcp.xml
jgroups.localAddress=glowroot2
jgroups.localPort=7800
jgroups.initialNodes=glowroot1:7800,glowroot2:7800
jgroups.password=
```

`jgroups.password` is required and can be set to any text. It is used by the glowroot central nodes to authenticate with one another and prevent rogue nodes from joining the cluster.

### Option 2: Using UDP for discovery and communication

On all nodes:

```
jgroups.configurationFile=jgroups-udp.xml
jgroups.multicastAddress=228.6.7.8
jgroups.multicastPort=46655
jgroups.password=
```

`jgroups.password` is required and can be set to any text. It is used by the glowroot central nodes to authenticate with one another and prevent rogue nodes from joining the cluster.

### Option 3: Custom jgroups configuration

For more control, the `jgroups.configurationFile` property can point to your own jgroups configuration file (under your `glowroot-central` directory). See the [JGroups documentation](http://www.jgroups.org/manual4/index.html#_transport_protocols) for details on the jgroups configuration file format, and see the glowroot provided jgroups configuration files used above, [jgroups-tcp.xml](https://github.com/glowroot/glowroot/blob/v0.9.18/central/src/main/resources/jgroups-tcp.xml) and [jgroups-udp.xml](https://github.com/glowroot/glowroot/blob/v0.9.18/central/src/main/resources/jgroups-udp.xml).
