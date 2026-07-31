Glowroot’s built-in plugins focus on common online stacks (servlet, JDBC, …). **Batch / worker** apps often need **Configuration → Instrumentation** (custom pointcuts) so units of work show up as transactions.

## Transactions

### Transaction type

**Transaction type** groups work in the top-of-UI dropdown (same response-time charts / rollups).

Pick a stable type for the batch world, e.g. `Batch`, `Job`, `Worker` — separate from `Web` if you also run HTTP on the same JVM.

### Transaction name

**Transaction name** is the next aggregation level (sidebar list under a type). Use something that identifies the job or unit of work, e.g. job name, step name, or message type.

For HTTP apps Glowroot often uses `requestURI`. Batch apps have no URI — you set the name via Instrumentation (or the `Glowroot-Transaction-Name` header pattern where applicable). There is **no** built-in “URL regex → name” feature.

## Timers

Timers only record time **inside an active transaction**. They appear as colored bands on the response-time / breakdown charts.

If your pointcut is not nested under a transaction, you will not see useful timer data — start (or join) a transaction first.

Breakdown timers **do not have to sum to the root** total; use the Profile tab for the rest of the time.

## Trace entries

Trace entries carry more detail than timers and show up in the trace timeline / entries UI.

By default, starting a transaction **while already inside** another transaction becomes a **trace entry** (nested), not a second top-level transaction. For batch “unit of treatment” work (e.g. one house in a volume job, one message in a consumer loop), configure the inner Instrumentation as a **new transaction** when called inside another transaction so each unit is visible on its own.

## Practical tips (batch)

* Capture the **outer job** as one transaction type/name, and optionally each **item/message** as nested entries or as separate transactions — depending on volume (too many top-level transactions can be expensive).
* Custom Instrumentation does **not** automatically fill the **Queries** tab; that tab comes from JDBC (and similar) weaving. Vert.x / reactive SQL clients often bypass `java.sql.*`.
* Prefer exact transaction names that match what you configured when creating alerts.
* Deep custom timer trees can hit protobuf nesting limits on very old agents — use a current 0.14.x release.

## See also

* UI: **Configuration → Instrumentation**
* [[Troubleshooting Tips]]
* [[Agent Installation (with Embedded Collector)]]
