## Install the central collector / central UI

1. Download and unzip [glowroot-server-0.9.1-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.9.1/glowroot-server-0.9.1-dist.zip)

2. Configure the Cassandra connection in `glowroot-server/glowroot-server.properties`

3. The first time glowroot-server connects to Cassandra it will create the keyspace and schema

4. From inside the glowroot-server directory, run `java -jar glowroot-server.jar`

The central UI will be available at [http://localhost:4000](http://localhost:4000)

The central collector will listen for HTTP/2 connections from glowroot agents on port 8081 (port is configurable in glowroot-server.properties)

## Configure each glowroot agent to send data to the central collector

Create a file named `glowroot.properties` in the same directory as glowroot.jar:

```
agent.id=
collector.host=
collector.port=
```

`agent.id` defaults to the hostname where the agent is running, and is used when displaying the agent's data in the central UI

`collector.host` and `collector.port` must be set to the hostname (or IP address) and port where the central collector is listening
