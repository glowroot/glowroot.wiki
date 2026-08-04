**Glowroot** — easy-to-use, very low overhead Java APM.

## Start here

Pick how you run Glowroot:

* **Not sure?** → [[Choosing Embedded vs Central]]
* **Embedded** — agent + local H2 in the same JVM → [[Agent Installation (with Embedded Collector)]]
* **Central** — agents send data to a collector (Cassandra) → [[Agent Installation (for Central Collector)]] then [[Central Collector Installation]] (or [[Central Collector with Docker]])

## Download

* [GitHub Releases](https://github.com/glowroot/glowroot/releases) — prefer **latest stable** for production (`glowroot-*-dist.zip` / `glowroot-central-*-dist.zip`).
* If a wiki download link ever looks wrong, **ignore it** and use Releases.

## Stuck?

* [[Troubleshooting Tips]]
* [[What Glowroot does not do]]
* [[Multiple JVMs and agent.id]]
* [[HTTP API and export]]

## For contributors

* [[For contributors]] — modules + where to start
* [[Agent data path]] — weave → collector → store
* [[Embedded vs Central in code]] — which tree for which bug

## Browse all

### Agent

* [[Choosing Embedded vs Central]]
* [[Agent Installation (with Embedded Collector)]]
* [[Agent Installation (for Central Collector)]]
* [[Agent Upgrade]]
* [[Multiple JVMs and agent.id]]
* [[Where are my application server's JVM args?]]
* [[Plugins]]
* [[Instrumentation]]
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
* [[HTTP API and export]]
* [[What Glowroot does not do]]
* [[Private key and X.509 certificate chain tips]]

### Legal / third party

* [[Third Party Software]]
