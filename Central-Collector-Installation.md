## Requirements

* Java 8 for running the central collector itself (agents can still be running under Java 6+)
* Cassandra 2.1 or later

## Install central collector

1. Download and unzip [glowroot-central-0.9.11-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.9.11/glowroot-central-0.9.11-dist.zip) or [glowroot-central-0.9.11.war] (https://github.com/glowroot/glowroot/releases/download/v0.9.11/glowroot-central-0.9.11.war) if you need installation via servlet container.

2. Configure the Cassandra connection in `glowroot-central/glowroot-central.properties` (for WAR file located in `META-INF/glowroot-central.properties`)

3. The first time glowroot-central connects to Cassandra it will create the keyspace and schema

4. From inside the glowroot-central directory, run `java -jar glowroot-central.jar`

The central UI will be available at [http://localhost:4000](http://localhost:4000)

The central collector will listen for HTTP/2 connections from agents on port 8081 (port is configurable in glowroot-central.properties)

## Install agents

1. Download and unzip [glowroot-0.9.11-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.9.11/glowroot-0.9.11-dist.zip)

2. Add `-javaagent:path/to/glowroot.jar` to your JVM args [[where are my application server's JVM args?](https://github.com/glowroot/glowroot/wiki/Where-are-my-application-server's-JVM-args%3F)]

3. Check that the user account that runs the JVM has write access to the glowroot folder

Create a file named `glowroot.properties` in the agent directory (the same directory where glowroot.jar resides):

```
agent.id=
agent.rollup.id=
collector.host=
collector.port=
```

where

* `agent.id` defaults to the hostname where the agent is running. It can be set to any text, and should be unique across all agents. This is also the default display name for the agent in the central UI. The display name for the agent can be modified later in the central UI if needed, without affecting the `agent.id` which is used for storing and querying the agent's data.

* `agent.rollup.id` can be used to roll up data across multiple agents (e.g. across a cluster). It can be set to any text (except cannot contain the '/' character, which is reserved for multi-level rollups). This is also the display name for the rolled up data in the central UI. The display name for the rolled up data (e.g. cluster) can be modified later in the central UI if needed, without affecting the `agent.rollup.id` which is used for storing and querying the roll up data.

* `collector.host` and `collector.port` must be set to the hostname (or IP address) and the grpc port where the central collector is listening
