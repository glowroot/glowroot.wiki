This section is for people **changing Glowroot** (agent, Central, UI, plugins).  
If you are **installing or operating** it, start at [[Home]] instead.

## Start coding

Build, Immutables/Eclipse APT, UI sandbox, Grunt, and the integration-test harness are documented in the repo [README](https://github.com/glowroot/glowroot/blob/main/README.md) (`Building`, `Contributing`, `Integration tests`). Prefer that over copying commands here.

## Module map (short)

* **`agent/api`**, **`agent/plugin-api`**, **`agent/bytecode-api`** — public surfaces for plugins / weaving hooks
* **`agent/core`** — agent runtime: weave, capture, config, collector handoff
* **`agent/plugins/*`** — `@Pointcut` instrumentation (Servlet, JDBC, …)
* **`agent/embedded`** — embedded collector + local **H2** storage + in-process UI wiring
* **`agent/shaded/*`** — third-party libs relocated under `org.glowroot.agent.shaded.*`
* **`agent/it-harness`** — IT harness (classloader weave vs real `-javaagent`)
* **`agent/dist`** — agent distribution zip
* **`central`** — Central collector (gRPC, Cassandra, rollups, serves UI)
* **`wire-api`** — Protobuf (traces, aggregates, `CollectorService`, …)
* **`ui`** — AngularJS SPA + Java JSON `/backend/…` services (shared by embedded and Central)
* **`common` / `common2`** — shared config/model/utilities

## Deep dives

* [[Agent data path]] — weave → capture → collector → store → UI
* [[Embedded vs Central in code]] — which tree to open for which bug
* [[Plugin and Pointcut basics]] — plugin JAR layout, `glowroot.plugin.json`, `@Pointcut`

## Later (titles only)

* UI & backend API
* Shading & Java compatibility

## Where to look

* [README](https://github.com/glowroot/glowroot/blob/main/README.md)
* `agent/core/src/main/java/org/glowroot/agent/MainEntryPoint.java`
* `central/src/main/java/org/glowroot/central/Main.java`
