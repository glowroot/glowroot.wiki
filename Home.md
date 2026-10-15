**Glowroot** — easy-to-use, very low overhead Java APM.

## Start here

Pick how you run Glowroot:

* **Not sure?** → [[Choosing Embedded vs Central]]
* **Embedded** — agent + local H2 in the same JVM → [[Agent Installation (with Embedded Collector)]]
* **Central** — agents send data to a collector (Cassandra) → [[Agent Installation (for Central Collector)]] then [[Central Collector Installation]] (or [[Central Collector with Docker]])
* **Kubernetes** → [[Kubernetes]] (Central + agent patterns; no official Helm chart yet)

## Download

* [GitHub Releases](https://github.com/glowroot/glowroot/releases) — prefer **latest stable** for production (`glowroot-*-dist.zip` / `glowroot-central-*-dist.zip`).
* [[What's new]] — operator highlights since **0.14.0** (stables + betas); Releases stay the full changelog.
* If a wiki download link ever looks wrong, **ignore it** and use Releases.

## Stuck?

* [[Troubleshooting Tips]]
* [[What Glowroot does not do]]
* [[Plugin coverage gaps]]
* [[How to read a Trace]] — Breakdown, Entries, Queries, Service Calls, Profile
* [[Re-engineering a slow call]] — step-by-step playbook for one slow request
* [[Embedded H2 upgrade]] — H2 1.x → 2.x (≤0.14.4 → ≥0.14.5)
* [[Health endpoints]] — `/health` vs `/readiness` (0.14.8+)
* [[Multiple JVMs and agent.id]]
* [[Kubernetes]]
* [[HTTP API and export]]
* [[Transaction tabs]]
* [[Errors tab]]

## For contributors

* [[For contributors]] — modules + where to start
* [[Agent data path]] — weave → collector → store
* [[Embedded vs Central in code]] — which tree for which bug
* [[Plugin and Pointcut basics]] — plugin JAR + `@Pointcut`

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
* [[Plugin coverage gaps]]
* [[Batch application instrumentation]]

### UI / configuration

* [[How to read a Trace]]
* [[Re-engineering a slow call]]
* [[Transaction tabs]]
* [[Transaction configuration]]
* [[Alerts and incidents]]
* [[Agents and rollups]]
* [[Gauges and JMX]]
* [[Errors tab]]
* [[UI Defaults]]
* [[Advanced and config.json]]
* [[Synthetic monitors]]
* [[Ad-hoc reports]]

### Central collector

* [[Central Collector Installation]]
* [[Central Collector with Docker]]
* [[Central Collector Upgrade]]
* [[Central Collector Cluster]]
* [[Cassandra Client Configuration]]
* [[Kubernetes]]
* [[Agents and rollups]]
* [[Synthetic monitors]]

### Administration / ops

* [[What's new]]
* [[Administration-Storage]]
* [[Embedded H2 upgrade]]
* [[Administration-Web]]
* [[Health endpoints]]
* [[Users and Roles]]
* [[Troubleshooting Tips]]
* [[Kubernetes]]
* [[HTTP API and export]]
* [[What Glowroot does not do]]
* [[Plugin coverage gaps]]
* [[Private key and X.509 certificate chain tips]]

### Legal / third party

* [[Third Party Software]]
