## Table of contents

* [Central collector configuration](#central-collector-configuration)
  * [Option 1: TCP discovery](#option-1-tcp-discovery)
  * [Option 2: UDP discovery](#option-2-udp-discovery)
  * [Option 3: Custom jgroups configuration](#option-3-custom-jgroups-configuration)
  * [Secure the cluster (0.14.1+)](#secure-the-cluster-0141)
* [Load balancing for the UI](#load-balancing-for-the-ui)
* [Load balancing for the agents](#load-balancing-for-the-agents)
* [Ops notes](#ops-notes)

## Central collector configuration

The central collector uses [JGroups](http://www.jgroups.org) so multiple Central nodes can coordinate (session / cache invalidation, etc.).

Configure JGroups in each node’s `glowroot-central.properties`.

**Current releases (0.14.1+):** do **not** use `jgroups.password`. Use the [symmetric keystore](#secure-the-cluster-0141) settings below. The stock `jgroups-tcp.xml` / `jgroups-udp.xml` expect `SYM_ENCRYPT` + keystore properties.

### Option 1: TCP discovery

Assuming nodes `glowroot1` and `glowroot2`:

On glowroot1:

```properties
jgroups.configurationFile=jgroups-tcp.xml
jgroups.localAddress=glowroot1
jgroups.localPort=7800
jgroups.initialNodes=glowroot1:7800,glowroot2:7800
```

On glowroot2:

```properties
jgroups.configurationFile=jgroups-tcp.xml
jgroups.localAddress=glowroot2
jgroups.localPort=7800
jgroups.initialNodes=glowroot1:7800,glowroot2:7800
```

Plus the [keystore properties](#secure-the-cluster-0141) on **every** node.

### Option 2: UDP discovery

On all nodes:

```properties
jgroups.configurationFile=jgroups-udp.xml
jgroups.multicastAddress=228.6.7.8
jgroups.multicastPort=46655
```

Plus the [keystore properties](#secure-the-cluster-0141) on every node. Multicast must work on your network (often blocked in cloud VPCs — prefer TCP there).

### Option 3: Custom jgroups configuration

Point `jgroups.configurationFile` at your own XML under the `glowroot-central` directory. See the [JGroups manual](http://www.jgroups.org/manual4/index.html#_transport_protocols) and the Glowroot templates:

* [jgroups-tcp.xml](https://github.com/glowroot/glowroot/blob/v0.14.8/central/src/main/resources/jgroups-tcp.xml)
* [jgroups-udp.xml](https://github.com/glowroot/glowroot/blob/v0.14.8/central/src/main/resources/jgroups-udp.xml)

### Secure the cluster (0.14.1+)

Generate a PKCS12 keystore (required from **0.14.1** onward; JCEKS was only for early 0.14.0):

```bash
keytool -genseckey -alias mykey -keypass changeitagain -storepass changeit \
  -keyalg AES -keysize 256 -keystore jgroups.keystore -storetype PKCS12
```

In `glowroot-central.properties` on each node:

```properties
jgroups.symEncryptAlgorithm=AES/CBC/PKCS5Padding
jgroups.symEncryptKeystoreName=/path/to/jgroups.keystore
jgroups.symEncryptKeystorePassword=changeit
jgroups.symEncryptKeyAlias=mykey
jgroups.symEncryptKeyPassword=changeitagain
```

Convert an old JCEKS store if needed:

```bash
keytool -importkeystore -srckeystore jgroups.keystore -srcstoretype JCEKS \
  -deststoretype PKCS12 -destkeystore keystore.p12
```

#### Pre-0.14 only (historical)

Very old docs used `jgroups.password=…`. That property is **removed** in 0.14+. Do not copy password-based examples into current installs.

## Load balancing for the UI

Almost any HTTP(S) load balancer works. Server-side session state is minimal and is coordinated via JGroups.

## Load balancing for the agents

Agents talk **gRPC** to Central (`collector.address` → `grpc.httpPort` / `grpc.httpsPort`), **not** the UI port.

### Option 1: Client-side load balancing (gRPC over HTTP)

```properties
collector.address=http://hostname1:8181,http://hostname2:8181
```

### Option 2: Client-side load balancing (gRPC over HTTPS)

```properties
collector.address=https://hostname1:port1,https://hostname2:port2
collector.authority=<Common-Name-shared-by-all-certs>
```

All central gRPC certificates must share the same Common Name; set `collector.authority` to that name.

### Option 3: Proxy / server-side load balancing

Prefer client-side lists when you can. A TCP/L4 (or gRPC-aware) load balancer in front of `grpc.httpPort` can work if it preserves HTTP/2 and does not terminate incorrectly as plain HTTP/1 UI traffic.

There is still no first-class Glowroot “set this one LB URL” guide beyond client-side addresses; see [gRPC load balancing](https://grpc.io/blog/loadbalancing) for proxy patterns. Do **not** put agents behind the UI (`:4000`) balancer.

## Ops notes

* **Cassandra capacity** usually limits a Central cluster more than JGroups — watch write timeouts / `RESOURCE_EXHAUSTED` (see [[Troubleshooting Tips]]).
* **Upgrades:** stop all Central nodes, start **one** node first so it can apply Cassandra schema changes, then start the rest ([[Central Collector Upgrade]]).
* Unique `agent.id` per JVM; use rollup ids (`Cluster::instance`) when you want rolled-up views ([[Agent Installation (for Central Collector)]]).
