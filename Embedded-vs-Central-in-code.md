Operator choice (one JVM + H2 vs fleet + Cassandra) maps to **different modules**, not a different agent capture engine.

## Comparison

| | Embedded | Central |
| --- | --- | --- |
| Processes | App JVM (+ agent + embedded collector + UI) | App JVM(s) with agent + separate Central JVM (+ Cassandra) |
| Primary modules | `agent/embedded`, `agent/core`, `ui` | `central`, `agent/core` (via `CentralCollector`), `ui` |
| Storage | H2 | Cassandra |
| Agent→collector | in-process `EmbeddedCollector` | gRPC `CentralCollector` → `CollectorServiceImpl` |
| Typical debug | local data dir, embedded UI `:4000` | Central UI `:4000`, gRPC `:8181`, Cassandra `:9042` |

## Shared UI

The AngularJS app under `ui/` is shared. Backend JSON sets `layout.central`; the SPA gates Central-only routes/screens with `$rootScope.layout.central` (see `ui/app/scripts/routes.js`).

## Fixing X → look in Y

| Symptom / change | Start here |
| --- | --- |
| Weave / VerifyError / plugin behavior | `agent/core` + relevant `agent/plugins/*` |
| H2 growth, embedded retention, local storage UI | `agent/embedded` (+ [[Administration-Storage]]) |
| Rollups, Cassandra TTL, agent rollup tree, Central gRPC | `central/` |
| UI-only (Angular templates/controllers) | `ui/app/…` |
| `/backend/…` JSON contract | `ui/src/main/java/org/glowroot/ui/…` |
| Agent↔Central protobuf | `wire-api/src/main/protobuf/…` |
| Shaded dependency clash | `agent/shaded/*` (do not “unshade” casually) |

## Local sandboxes

* **Embedded UI sandbox:** `agent/ui-sandbox/…/UiSandboxMain.java` (sample traces; UI often on `:4000` or a custom agent port).
* **Agent → Central:** run Central (Cassandra + `glowroot-central.jar`), then an agent/sandbox with `collector.address` pointing at gRPC **8181**. Keep embedded and Central data dirs separate so locks do not collide.

Build/run details stay in the [README](https://github.com/glowroot/glowroot/blob/main/README.md); this page is only the map.

## Where to look

* `agent/embedded/` (start: `…/embedded/init/EmbeddedCollector.java`)
* `central/src/main/java/org/glowroot/central/Main.java`
* `ui/src/main/java/org/glowroot/ui/LayoutService.java`
* `ui/app/scripts/routes.js`
* `agent/ui-sandbox/src/test/java/org/glowroot/agent/ui/sandbox/UiSandboxMain.java`
