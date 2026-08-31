Glowroot has **two deployment modes**. Same agent JAR idea; different place where data lives.

## Quick pick

| You want… | Use |
| --- | --- |
| One app JVM, local UI, simplest setup | **Embedded** |
| Many app JVMs, one shared UI / history | **Central** (+ Cassandra) |
| Several JVMs on one box, still local DBs | **Embedded** with `multi.dir` + unique `agent.id` — **not** Central |
| No Cassandra / “just write to my SQL DB” | **Embedded** only (or a custom Collector SPI). Central **requires** Cassandra |

## Embedded

* Agent runs **inside** the application JVM.
* Data in local **H2** under the glowroot data directory.
* UI usually on that same JVM (default `http://localhost:4000`).
* Best for: single host, demos, small installs, offline viewer of an H2 data dir.

Start: [[Agent Installation (with Embedded Collector)]]

## Central

* Agent still runs in each application JVM, but sends data to a **central collector**.
* Collector stores data in **Cassandra** (standalone Cassandra required — not optional).
* Humans use the **Central UI** (default port **4000**); agents use **gRPC** (default **8181**). Do not mix those ports.
* Best for: fleets, K8s pods, shared rollups, one place to look.

Start: [[Central Collector Installation]] (or [[Central Collector with Docker]]), then [[Agent Installation (for Central Collector)]].

## Common mix-ups

* **“Monitor server”** = Central (+ Cassandra) on the monitor host; **agent** still on each app JVM with `collector.address` → gRPC.
* **`multi.dir` / per-JVM H2** is still **Embedded**. It does not turn a box into Central.
* **glowroot.org / demo** may lag; always download from [GitHub Releases](https://github.com/glowroot/glowroot/releases).

## See also

* [[Multiple JVMs and agent.id]]
* [[Kubernetes]]
* [[Troubleshooting Tips]]
* [[Administration-Storage]]
