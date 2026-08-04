This page describes the **Central** deployment model. Embedded mode has a single agent and no rollup hierarchy — see [[Choosing Embedded vs Central]].

## Agent dropdown

The top-left agent selector lists every known agent id plus **rollup** entries that aggregate metrics across child agents.

| Selection | What you see |
|-----------|----------------|
| **Leaf agent** | Metrics, traces, and config for one JVM |
| **Rollup** | Combined charts and totals across grouped agents — read-only aggregate view |

Rollups are useful for environment- or tier-wide dashboards; they are not a separate JVM.

## Where configuration applies

**Configuration → Plugins**, **Instrumentation**, and **Transactions** apply only when a **leaf agent** is selected. If the dropdown shows a rollup, those pages are not editable (or show rollup-inappropriate state). Switch to the target JVM, make changes, save, then verify on that agent's traffic.

Transaction and plugin settings do **not** automatically sync from rollup to children.

## "No active agents in past 7 days"

Central marks agents inactive when they have **not reported in the last seven days**. Inactive agents may disappear from default lists or show a warning. This is a connectivity/heartbeat signal — check the JVM is running, the agent jar is attached, and `collector.address` (or equivalent) reaches Central.

## agent.id uniqueness

Each JVM must use a **unique `agent.id`** (or distinct rollup grouping metadata). Duplicate ids cause merged metrics, config clashes, and confusing traces. See [[Multiple JVMs and agent.id]] for naming conventions and multi-instance layouts.

## Plugins at scale

Rollups inherit **aggregated** plugin-derived metrics from children; plugin **enable/disable** is still per leaf agent via [[Plugins]].

## See also

- [[Choosing Embedded vs Central]] — when rollups exist at all
- [[Multiple JVMs and agent.id]] — naming and duplicate-id failures
- [[Plugins]] — per-agent instrumentation toggles
- [[Transaction configuration]] — per-agent slow thresholds
