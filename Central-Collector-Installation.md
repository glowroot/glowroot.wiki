## Table of contents

* [Requirements](#requirements)
* [Central collector installation](#central-collector-installation)
  * [Option 1: Running as a standalone executable jar](#option-1-running-as-a-standalone-executable-jar)
  * [Option 2: Running in your favorite servlet container](#option-2-running-in-your-favorite-servlet-container-jakarta-ee-9)
  * [Option 3: Running in a docker container](#option-3-running-in-a-docker-container)
* [UI over HTTPS?](#ui-over-https)
* [Architecture reminder](#architecture-reminder)

## Requirements

* **Java 17+** for current glowroot-central (0.14.3+). Agents can still run on **Java 8+**.
* Cassandra **3.1+** (3.11+ recommended for smoother schema upgrades). Cassandra is often easier on Linux / Docker / WSL even when Central runs on Windows.

For driver tuning see [[Cassandra Client Configuration]]. For multi-node Central see [[Central Collector Cluster]].

## Central collector installation

You can install the central collector as a standalone executable jar, as a war in a servlet container, or as a Docker image.

### Option 1: Running as a standalone executable jar

1. Download and unzip from [GitHub Releases](https://github.com/glowroot/glowroot/releases)  
   (latest stable example: [glowroot-central-0.14.8-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.14.8/glowroot-central-0.14.8-dist.zip)).

2. Configure Cassandra in `glowroot-central.properties` (`cassandra.contactPoints`, `cassandra.localDatacenter`, etc.).

3. First connect creates the keyspace/schema with `SimpleStrategy` / `replication_factor: 1`. For a Cassandra cluster, create/alter the keyspace before or after first start as needed.

4. Optional admin user before first UI login:  
   `java -jar glowroot-central.jar setup-admin-user <username> <password>`

5. From the glowroot-central directory: `java -jar glowroot-central.jar`

   * UI: [http://localhost:4000](http://localhost:4000) (configurable under Configuration → Web / `ui.port`)
   * Agents: gRPC HTTP/2 on **8181** by default (`grpc.httpPort`) — **not** the UI port

### Option 2: Running in your favorite servlet container (Jakarta EE 9+)

1. Download [glowroot-central-0.14.8-dist.war](https://github.com/glowroot/glowroot/releases/download/v0.14.8/glowroot-central-0.14.8-dist.war) (Jakarta Servlet 5+).

2. Create a directory, e.g. `path/to/glowroot-central`.

3. Copy `META-INF/glowroot-central.properties` from the war into that directory and configure Cassandra.

4. Add `-Dglowroot.central.dir=path/to/glowroot-central` to the servlet container JVM.

5. First connect creates keyspace/schema as above.

6. Start the container. UI is via the servlet container; agents still need gRPC (`grpc.httpPort`, default 8181).

### Option 3: Running in a docker container

1. Run Cassandra, e.g. `docker run --name mycassandra -d cassandra`

2. Run Central, e.g.

   ```bash
   docker run --name myglowroot \
              --link mycassandra:cassandra \
              --publish 0.0.0.0:4000:4000 \
              --publish 0.0.0.0:8181:8181 \
              glowroot/glowroot-central:0.14.8
   ```

Compose example: [[Central Collector with Docker]].

### Cosmos DB (Cassandra API)

Supported with `cassandra.port=10350` and `cassandra.ssl=true` (and related contact points). See Microsoft’s Cosmos Cassandra docs and Central properties comments.

## UI over HTTPS?

1. Set `ui.https=true` in `glowroot-central.properties`.

2. Place `ui-cert.pem` / `ui-key.pem` (or shared `cert.pem` / `key.pem`) as described in [[Private key and X.509 certificate chain tips]].

## Architecture reminder

* Put the **agent** on each application JVM (`-javaagent`).
* Put **Central + Cassandra** on your monitoring hosts.
* Agents connect with `collector.address` → Central **gRPC** (8181), while humans use the **UI** (4000). Mixing those ports is the most common connection mistake — see [[Troubleshooting Tips]].
