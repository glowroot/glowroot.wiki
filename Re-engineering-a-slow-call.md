Practical playbook: use Glowroot like a **call profiler** to understand one slow (or suspicious) request and decide what to change.

This is not a substitute for a full JVM profiler (allocation, sampling every thread forever). Glowroot shines at **request-shaped** work: timers, SQL, outbound calls, and stack samples **on slow traces**.

Related reading: [[How to read a Trace]] · [[Transaction tabs]] · [[Transaction configuration]] · [[Instrumentation]] · [[Plugin coverage gaps]]

## Goal

Answer, with evidence from **one Trace**:

1. Where did wall time go?
2. How many outbound calls / SQL statements ran, to where, and were they repeated?
3. Is the fix **application code**, **missing visibility** (plugin / Instrumentation), or **capture config** (slow threshold)?

## Prerequisites

* Agent running (Embedded UI or Central + agent selected).
* You can find the transaction name Glowroot actually reports (often `requestURI` or a plugin-derived name).
* Relevant [[Plugins]] enabled for your stack (Servlet/Jakarta, JDBC, HTTP client, …).

## Step 1 — Find the transaction

1. Open **Transactions** for a sensible time range.
2. Sort by average time, total time, or error rate — depending on the question.
3. Note the **transaction type** and **name**.

If the name is wrong or missing for non-HTTP entry points, fix naming with [[Instrumentation]] or [[Batch application instrumentation]] before deep-diving traces.

## Step 2 — Capture a useful Trace

Stored traces appear under **Traces** only when wall time exceeds the **slow threshold** ([[Transaction configuration]]). There is **no** trace sampling percentage.

**Profiling workflow:**

1. Optionally **lower** the slow threshold (or add a per-transaction override) while you reproduce.
2. Hit the endpoint / job once or a few times.
3. Open a fresh **Trace**.
4. **Raise** the threshold again when done so you do not flood storage.

If Traces stays empty: nothing crossed the threshold, tracing disabled, retention, or agent connectivity — check [[Transaction configuration]] and [[Troubleshooting Tips]].

## Step 3 — Read the Trace (order matters)

Follow [[How to read a Trace]]. Short form:

| Order | Look at | Ask |
| --- | --- | --- |
| 1 | Header / root duration | How slow? Error? |
| 2 | **Breakdown** | Which timers dominate? Surprising **counts**? |
| 3 | **Entries** | Sequence; truncation? |
| 4 | **Queries** | N+1 SQL? Slow statements? Empty because non-JDBC? |
| 5 | **Service Calls** | How many outbound? Same host looped? |
| 6 | **Profile** | Time outside timers? |

Write down one sentence: *“Most time is in X; we also see N repeated calls to Y.”*

## Step 4 — Classify the problem

Pick the primary bucket (you can have a secondary):

### A. Too much remote work (Service Calls)

* High count to one or many backends on **this** Trace.
* Same URL/host repeated in a loop (HTTP N+1 / fan-out).
* Fix ideas: batch APIs, cache, collapse chats, async with care, stop calling inside tight loops.

If Service Calls is empty but you know the app calls HTTP: check client coverage ([[Plugin coverage gaps]]). JDK `HttpClient` and some async overloads may not appear. Workaround: [[Instrumentation]] on *your* wrapper, or use a covered client.

Local `@Service` methods never appear here — expected (`#746`).

### B. Too much SQL (Queries)

* Same query many times; missing batching; chatty ORM.
* Fix ideas: fetch strategy, batch inserts/updates, fewer round-trips.

Empty Queries with a busy DB: often non-JDBC ([[Plugin coverage gaps]]). Custom Instrumentation times your method but does **not** invent JDBC Query rows.

### C. Slow local / uninstrumented code (Profile / Breakdown gaps)

* Breakdown does not explain root duration; Profile shows hot methods.
* Fix ideas: algorithm, allocation, lock contention; optionally add an Instrumentation **timer** on the hot method (only useful **inside** an active transaction).

### D. Missing visibility (config / Instrumentation)

* No useful transaction boundary for a batch worker.
* Critical private API invisible in Breakdown.
* Fix ideas: [[Instrumentation]] to start/name a transaction, add a timer, or add a trace entry — see cookbook on [[Instrumentation]]. Prefer [[Plugins]] when they already cover the framework.

### E. Capture / volume issue

* You cannot get a Trace at all, or you get noise.
* Fix ideas: slow threshold / overrides; `max trace entries`; do not create one top-level transaction per tiny loop item ([[Instrumentation]] volume notes).

## Step 5 — Change the smallest thing, then re-measure

1. Make **one** change (code or config).
2. Reproduce under the same threshold.
3. Compare **count** and time on Breakdown / Queries / Service Calls, and transaction **Average** / **Percentiles**.
4. Keep a threshold that still catches regressions without filling the disk.

## Quick decision table

| Evidence on the Trace | Prefer |
| --- | --- |
| Many identical Service Calls | Reduce outbound fan-out in code |
| Many identical Queries | Fix SQL / ORM chatty access |
| Profile hot, Breakdown thin | Optimize or timer-instrument that code |
| No transaction for the job | Instrumentation / batch entry |
| Service Calls empty, known HTTP | Plugin gap → covered client or wrapper Instrumentation |
| Queries empty, known JDBC-less client | Expected gap — do not expect Instrumentation to fill Queries |
| Cannot capture Trace | Lower slow threshold temporarily |

## What this playbook does not claim

* Cross-JVM distributed trace IDs — Glowroot is primarily **per JVM** ([[What Glowroot does not do]]).
* Full log shipping — **Errors** is not `catalina.out`.
* Replacing load tests — still validate under realistic concurrency.

## See also

* [[How to read a Trace]]
* [[Transaction tabs]] · [[Transaction configuration]]
* [[Instrumentation]] · [[Plugins]] · [[Plugin coverage gaps]]
* [[What Glowroot does not do]] · [[Troubleshooting Tips]]
