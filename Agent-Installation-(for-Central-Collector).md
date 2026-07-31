# Agent Installation (for Central Collector)

> **Wiki draft** — paste into https://github.com/glowroot/glowroot/wiki/Agent-Installation-(for-Central-Collector)  
> **Fixed (2026-07-31):** restore GitHub download URL; Java 8+; clarify `collector.address` / gRPC ports; trim broken HTTPS note.

## Requirements

* **Java 8+** for the agent  
* Java 7+ was historically required only for HTTPS agent↔central; current agents target Java 8+, so use Java 8+ for all central-agent setups.

Central collector itself requires **Java 17+** (see [Central Collector Installation](https://github.com/glowroot/glowroot/wiki/Central-Collector-Installation)).

## Installation

1. Download and unzip the latest agent distribution from [GitHub Releases](https://github.com/glowroot/glowroot/releases)  
   (latest stable example: [glowroot-0.14.7-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.14.7/glowroot-0.14.7-dist.zip)).

2. Add `-javaagent:path/to/glowroot.jar` to your JVM args [[where are my application server's JVM args?](https://github.com/glowroot/glowroot/wiki/Where-are-my-application-server's-JVM-args%3F)].

3. Check that the user account that runs the JVM has write access to the glowroot directory [if you are running on Windows and don't know how to check this, it probably means you can skip this step safely].

4. Create `glowroot.properties` in the agent directory (same directory as `glowroot.jar`):

   ```properties
   agent.id=
   collector.address=
   ```

   where:

   * `agent.id` defaults to the hostname where the agent is running. It can be any text and must be unique across all agents. This is also the default display name in the central UI (display name can be changed later in the UI without changing `agent.id`).

   * `collector.address` must point at the central collector **gRPC** endpoint, for example:
     * `http://hostname:8181` — gRPC over HTTP (default central `grpc.httpPort` is **8181**)
     * `https://hostname:port` — gRPC over HTTPS when central `grpc.httpsPort` is set
     * `hostname:8181` — host:port form is also accepted

   **Common mistakes (from support backlog):**
   * Pointing at the **UI** (`:4000`) instead of gRPC (`:8181`) — agents will not connect correctly.
   * Adding a URL **path** (e.g. `/collector`) — not supported.
   * Underscores in the hostname — invalid for URI/gRPC; use DNS or IP.
   * In Kubernetes: `collector.address` must be the Central Service from the **app** pod (not `localhost` inside the app container).

5. If you want to minimize disk space (e.g. for a container image), you can delete `lib/glowroot-embedded-collector.jar`. You can also delete the `lib/glowroot-central-collector-https-<osname>.jar` files that are not applicable to your OS (if you are not connecting over HTTPS you don't need any of them).

## Roll up data across multiple agents

To roll up data across multiple agents (e.g. a cluster), prefix `agent.id` with a *rollup id*, e.g. `agent.id=My Cluster::ABC`. The rollup id portion is also the default display name for rolled-up data in the central UI.

Uniqueness applies to the **full** `agent.id` (including rollup id). Specifying only a rollup id, e.g. `agent.id=My Cluster::`, appends the hostname dynamically.

Multiple rollup levels are supported, e.g. `My Cluster::Amazon West (Oregon)::ABC`.

## HTTPS between the agent and central collector

1. Set `grpc.httpsPort` in the central `glowroot-central.properties` file.

2. Place certificate and private key in the `glowroot-central` directory as `grpc-cert.pem` and `grpc-key.pem` (PEM X.509 chain + PEM PKCS#8 private key without passphrase).  
   Self-signed example: `openssl req -new -x509 -nodes -days 365 -out grpc-cert.pem -keyout grpc-key.pem`.  
   See [Private key and X.509 certificate chain tips](https://github.com/glowroot/glowroot/wiki/Private-key-and-X.509-certificate-chain-tips).  
   To share certs with the UI, name them `cert.pem` and `key.pem`.

3. Set `collector.address` to `https://hostname:port` in the agent `glowroot.properties` file (`port` = central `grpc.httpsPort`).

4. If the certificate Common Name differs from `hostname` in `collector.address`, set `collector.authority` to that Common Name.

5. If the certificate is self-signed or not in the JVM trust store, either:
   * Create `grpc-trusted-root-certs.pem` in the agent directory containing the cert (or CA cert), or  
   * Import into the JVM trust store with `keytool` (example):  
     `keytool -import -alias glowroot-grpc -file grpc-cert.pem -keystore "$JAVA_HOME/lib/security/cacerts" -storepass changeit`

## Changing directory locations

In agent `glowroot.properties`:

```properties
conf.dir=
log.dir=
tmp.dir=
```

(Embedded-only `data.dir` is not used when talking to central.)

## Running multiple agents on a single box

In `glowroot.properties`:

```properties
multi.dir=true
```

Add `-Dglowroot.agent.id=...` per JVM so each agent gets its own subdirectory. That system property overrides `agent.id` from the properties file. `collector.address` is still read from the file, and can be overridden with `-Dglowroot.collector.address=...`.

## config-default.json

Same lookup rules as embedded mode — see [Agent Installation (with Embedded Collector)](https://github.com/glowroot/glowroot/wiki/Agent-Installation-(with-Embedded-Collector)#config-defaultjson).

## Glowroot properties on the command line

```text
-javaagent:/path/to/glowroot.jar \
-Dglowroot.conf.dir=/path/to/glowroot/confdir \
-Dglowroot.log.dir=/path/to/glowroot/logdir \
-Dglowroot.tmp.dir=/path/to/glowroot/tmpdir \
-Dglowroot.multi.dir=true \
-Dglowroot.agent.id=web-service \
-Dglowroot.agent.rollup.id=production \
-Dglowroot.collector.address=central.example.org:8181
```
