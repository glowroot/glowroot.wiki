Same agent core captures data in both deployment modes. The **collector** implementation decides where bytes go.

## Pipeline

1. **Weave / plugins** — `@Pointcut` advice in `agent/plugins/*` (and core weaver) instruments app bytecode.
2. **Live capture** — traces, timers, queries, gauges accumulate in the agent runtime (`agent/core`).
3. **Collector handoff** — agent calls `org.glowroot.agent.collector.Collector` (SPI).
4. **Persist** — either local **H2** (embedded) or **gRPC** to Central → **Cassandra**.
5. **Read path** — UI / `/backend/…` JSON services read stored aggregates and traces (same AngularJS app in both modes).

```text
app JVM
  plugins/weave → agent core capture
       │
       ▼
  Collector SPI
       ├── EmbeddedCollector → H2 (+ embedded UI)
       └── CentralCollector  → gRPC → Central (CollectorService) → Cassandra (+ Central UI)
```

## Bifurcation

| Mode | Collector impl | Wire | Store |
| --- | --- | --- | --- |
| Embedded | `EmbeddedCollector` | in-process | H2 under glowroot data dir |
| Central | `CentralCollector` | gRPC (`CollectorService`) | Cassandra on Central |

Agent config for Central: `collector.address` → Central **gRPC** (default **8181**), not the UI port (**4000**). Ops detail: [[Choosing Embedded vs Central]], [[Troubleshooting Tips]].

## Not public APIs

* Raw **H2** / **Cassandra** schemas and blobs — internal.
* Wire **protobuf** on the agent↔Central path — internal protocol, not a supported integration SDK.
* For HTTP export patterns, see [[HTTP API and export]].

## Where to look

* `agent/core/src/main/java/org/glowroot/agent/MainEntryPoint.java`
* `agent/core/src/main/java/org/glowroot/agent/collector/Collector.java`
* `agent/embedded/src/main/java/org/glowroot/agent/embedded/init/EmbeddedCollector.java`
* `agent/core/src/main/java/org/glowroot/agent/central/CentralCollector.java`
* `central/src/main/java/org/glowroot/central/CollectorServiceImpl.java`
* `wire-api/src/main/protobuf/CollectorService.proto` (and `Trace.proto`)

## Common mistakes

* Pointing `collector.address` at the **UI** port (`4000`) instead of **gRPC** (`8181`).
* Expecting the **Queries** tab from custom Instrumentation alone — Queries come from JDBC (and similar) weaves, not every custom pointcut.
