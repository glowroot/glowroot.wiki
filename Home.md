**Glowroot** — easy-to-use, very low overhead Java APM.

## Start here

Pick how you run Glowroot:

* **Embedded** — agent + local H2 in the same JVM → [[Agent Installation (with Embedded Collector)]]
* **Central** — agents send data to a collector (Cassandra) → [[Agent Installation (for Central Collector)]] then [[Central Collector Installation]] (or [[Central Collector with Docker]])

## Download

* [GitHub Releases](https://github.com/glowroot/glowroot/releases) — prefer **latest stable** for production (`glowroot-*-dist.zip` / `glowroot-central-*-dist.zip`).
* If a wiki download link ever looks wrong, **ignore it** and use Releases.

## Stuck?

* [[Troubleshooting Tips]]

## Browse all

### Agent

* [[Agent Installation (with Embedded Collector)]]
* [[Agent Installation (for Central Collector)]]
* [[Agent Upgrade]]
* [[Where are my application server's JVM args?]]
* [[Batch application instrumentation]]

### Central collector

* [[Central Collector Installation]]
* [[Central Collector with Docker]]
* [[Central Collector Upgrade]]
* [[Central Collector Cluster]]
* [[Cassandra Client Configuration]]

### Administration / ops

* [[Administration-Storage]]
* [[Troubleshooting Tips]]
* [[Private key and X.509 certificate chain tips]]

### Legal / third party

* [[Third Party Software]]
