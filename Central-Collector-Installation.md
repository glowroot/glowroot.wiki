## Table of contents

* [Requirements](#requirements)
* [Central collector installation](#central-collector-installation)
  * [Option 1: Running as a standalone executable jar](#option-1-running-as-a-standalone-executable-jar)
  * [Option 2: Running in your favorite servlet container](#option-2-running-in-your-favorite-servlet-container)
  * [Option 3: Running in a docker container](#option-3-running-in-a-docker-container)
* [UI over HTTPS?](#ui-over-https)
* [Agent installation](#agent-installation)
* [Roll up data across multiple agents?](#roll-up-data-across-multiple-agents)
* [Agent communication over HTTPS?](#agent-communication-over-https)
* [Multiple agents on one box?](#multiple-agents-on-one-box)

## Requirements

* Java 8 for running the central collector itself (agents can still be running under Java 6+)
* Cassandra 2.1 or later

## Central collector installation

You can install the central collector as either a standalone executable jar file, as a war file deployed in your favorite servlet container, or as a docker container.

### Option 1: Running as a standalone executable jar

1. Download and unzip [glowroot-central-0.10.7-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.10.7/glowroot-central-0.10.7-dist.zip).

2. Configure the Cassandra connection in the `glowroot-central.properties` file.

3. The first time the central collector connects to Cassandra it will create the keyspace and schema. The keyspace will be created with `replication = { 'class' : 'SimpleStrategy', 'replication_factor' : 1 }`. If you are running a Cassandra cluster and wish to change this, either create the keyspace before starting the central collector for the first time, or alter the replication strategy after the central collector creates the keyspace.

4. From inside the glowroot-central directory, run `java -jar glowroot-central.jar`.

   The central UI will be available at [http://localhost:4000](http://localhost:4000).  This port is configurable under Glowroot UI > Configuration > Web.

   The central collector will listen for HTTP/2 connections from agents on port 8181 by default (this port is configurable in the `glowroot-central.properties` file).

### Option 2: Running in your favorite servlet container

1. Download [glowroot-central-0.10.7-dist.war](https://github.com/glowroot/glowroot/releases/download/v0.10.7/glowroot-central-0.10.7-dist.war) and drop it into your servlet container.

2. Create a directory, e.g. `path/to/glowroot-central`.

3. Copy the `glowroot-central.properties` file from inside the war file at `META-INF/glowroot-central.properties` to the directory you created above.

4. Configure the Cassandra connection in the `glowroot-central.properties` file.

5. Add the JVM arg `-Dglowroot.central.dir=path/to/glowroot-central` to your servlet container startup.

6. The first time glowroot-central connects to Cassandra it will create the keyspace and schema.  The keyspace will be created with `replication = { 'class' : 'SimpleStrategy', 'replication_factor' : 1 }`. If you are running a Cassandra cluster and wish to change this, either create the keyspace before starting the central collector for the first time, or alter the replication strategy after the central collector creates the keyspace.

7. Start your servlet container.

   The central UI will be available via your servlet container.

   The central collector will listen for HTTP/2 connections from agents on port 8181 by default (this port is configurable in the `glowroot-central.properties` file).

### Option 3: Running in a docker container

1. Run Cassandra, e.g.

   ```
   docker run --name mycassandra -d cassandra
   ```

2. Run the central collector, e.g.

   ```
   docker run --name myglowroot \
              --link mycassandra:cassandra \
              --publish 0.0.0.0:4000:4000 \
              --publish 0.0.0.0:8181:8181 \
              glowroot/glowroot-central:0.10.7
   ```

## UI over HTTPS?

1. Set `ui.https=true` in the `glowroot-central.properties` file.

2. Place your certificate and private key in the `glowroot-central` directory, with filenames `ui-cert.pem` and `ui-key.pem`, where `ui-cert.pem` is a PEM encoded X.509 certificate chain, and `ui-key.pem` is a PEM encoded PKCS#8 private key without a passphrase.

   _Note:_ A private key and self signed certificate can be generated at the command line meeting these requirements using OpenSSL 1.0.0 or later: `openssl req -new -x509 -nodes -days 365 -out ui-cert.pem -keyout ui-key.pem`.

   _Note:_ For tips on converting an existing private key and X.509 certificate chain to the required format, see [Private key and X.509 certificate chain tips](https://github.com/glowroot/glowroot/wiki/Private-key-and-X.509-certificate-chain-tips).

   _Note:_ If you want to use the same certificate and private key files for both the UI and agent communication, name them `cert.pem` and `key.pem`.

## Agent installation

1. Download and unzip [glowroot-0.10.7-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.10.7/glowroot-0.10.7-dist.zip).

2. Add `-javaagent:path/to/glowroot.jar` to your JVM args [[where are my application server's JVM args?](https://github.com/glowroot/glowroot/wiki/Where-are-my-application-server's-JVM-args%3F)].

3. Check that the user account that runs the JVM has write access to the glowroot directory [if you are running on Windows and don't know how to check this, it probably means you can skip this step safely].

4. Create a file named `glowroot.properties` in the agent directory (the same directory that contains the `glowroot.jar` file):

   ```
   agent.id=
   collector.address=
   ```

   where:

   `agent.id` defaults to the hostname where the agent is running. It can be set to any text, and must be unique across all agents. This is also the default display name for the agent in the central UI. The display name for the agent can be modified later in the central UI if needed, without modifying the `agent.id` which is used for storing and querying the agent's data.

    `collector.address` must be set to `http://hostname:port`, where `hostname` is the hostname (or IP address) of the central collector, and `port` is the central collector's `grpc.httpPort` (as configured in the `glowroot-central.properties` file).

5. If you want to minimize disk space (e.g. for a container image), you can delete `lib/glowroot-embedded-collector.jar`. You can also delete the `lib/glowroot-central-collector-https-<osname>.jar` files that are not applicable to your O/S (if you are not connecting to the central collector over https then you don't need any of them).

## Roll up data across multiple agents?

If you want to roll up data across multiple agents (e.g. across a cluster), you need to prefix the `agent.id` with a _rollup id_, e.g. `agent.id=My Cluster::ABC`. The _rollup id_ portion of the `agent.id` can be set to any text. The _rollup id_ portion of the `agent.id` will also be the display name for the rolled up data in the central UI. The display name for the rolled up data can be modified later in the central UI if needed, without modifying the _rollup id_ portion of the `agent.id` which is used for storing and querying the roll up data.

The uniqueness requirement for `agent.id` applies to the full `agent.id` (including the _rollup id_ portion), e.g. it's fine to have one agent `My Cluster::ABC` and another agent `My Other Cluster::ABC`.

Specifying a _rollup id_ only, e.g. `agent.id=My Cluster::`, will cause the hostname where the agent is running to be dynamically appended to form the full `agent.id`.

Multiple rollup levels are supported, e.g. `My Cluster::Amazon West (Oregon)::ABC` or `My Cluster::Amazon West (Oregon)::`.

## Agent communication over HTTPS?

_Note: This is only supported from agents running under Java 7 or later._

1. Set `grpc.httpsPort` in the `glowroot-central.properties` file.

2. Place your certificate and private key in the `glowroot-central` directory, with filenames `grpc-cert.pem` and `grpc-key.pem`, where `grpc-cert.pem` is a PEM encoded X.509 certificate chain, and `grpc-key.pem` is a PEM encoded PKCS#8 private key without a passphrase.

   _Note:_ A private key and self signed certificate can be generated at the command line meeting these requirements using OpenSSL 1.0.0 or later: `openssl req -new -x509 -nodes -days 365 -out grpc-cert.pem -keyout grpc-key.pem`.

   _Note:_ For tips on converting an existing private key and X.509 certificate chain to the required format, see [Private key and X.509 certificate chain tips](https://github.com/glowroot/glowroot/wiki/Private-key-and-X.509-certificate-chain-tips).

   _Note:_ If you want to use the same certificate and private key files for both the UI and agent communication, name them `cert.pem` and `key.pem`.

3. Set `collector.address` to `https://hostname:port` in the agent `glowroot.properties` file, where `port` is the central collector's `grpc.httpsPort` (as configured in step 1 above).

4. If the certificate's [Common Name](https://en.wikipedia.org/wiki/Public_key_certificate#TLS.2FSSL_server_certificate), is different from the `hostname` used in the `collector.address`, then add `collector.authority` to the agent `glowroot.properties` file and set it to the Common Name.

5. If the certificate is self-signed, or signed by a Certificate Authority that is not in the JVM's cacerts file, then you will need to do one of the following:

   * Create a file named `trusted-root-certs.pem` in the glowroot agent directory that contains the certificate (or the CA certificate), or

   * Import the certificate (or the CA certificate) into the JVM's default trust store (e.g. `keytool -import -alias glowroot-grpc -file grpc-cert.pem -keystore "$JAVA_HOME/jre/lib/security/cacerts" -storepass changeit`, where the alias can be anything you want).  See 

## Multiple agents on one box?

If you want to run multiple agents on one box from the same agent installation, you need to add `-Dglowroot.agent.id=...` to your JVM args. The agent will create a subdirectory based on the `glowroot.agent.id` property (under the glowroot directory) to store the agent's configuration and data.

The specified `glowroot.agent.id` is then used instead of the `agent.id` property in the agent `glowroot.properties` file. 

`collector.address` is still read from the agent `glowroot.properties` file, but can be overridden per agent if needed by adding `-Dglowroot.collector.address=...` to your JVM args.