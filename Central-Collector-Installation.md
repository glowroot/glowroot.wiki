## Requirements

* Java 8 for running the central collector itself (agents can still be running under Java 6+)
* Cassandra 2.1 or later

## Install central collector

1. Download and unzip [glowroot-server-0.9.4-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.9.1/glowroot-server-0.9.4-dist.zip)

2. Configure the Cassandra connection in `glowroot-server/glowroot-server.properties`

3. The first time glowroot-server connects to Cassandra it will create the keyspace and schema

4. From inside the glowroot-server directory, run `java -jar glowroot-server.jar`

The central UI will be available at [http://localhost:4000](http://localhost:4000)

The central collector will listen for HTTP/2 connections from agents on port 8081 (port is configurable in glowroot-server.properties)

## Install agents

1. Download and unzip [glowroot-0.9.4-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.9.4/glowroot-0.9.4-dist.zip)

2. Add `-javaagent:path/to/glowroot.jar` to your application's JVM arguments

Create a file named `glowroot.properties` in the agent directory (the same directory where glowroot.jar resides):

```
agent.id=
collector.host=
collector.port=
```

where

* `agent.id` defaults to the hostname where the agent is running, and is used when displaying the agent's data in the central UI

* `collector.host` and `collector.port` must be set to the hostname (or IP address) and port where the central collector is listening
