A **transaction** is an **aggregate** view of similar work over a time range (for example all `GET /api/orders` in the last hour): count, throughput, average / total time, error rate.

A **trace** is **one** execution of that transaction (one HTTP request, one batch run, and so on). Open it from the **Traces** tab after a request exceeds the slow threshold ([[Transaction configuration]]).

This page is about reading **one stored trace** so you can decide where time went and what to change. For a step-by-step fix workflow, see [[Re-engineering a slow call]]. For what each **transaction-level** aggregate tab means, see [[Transaction tabs]].

## What you open

In the UI: **Transactions** → pick a name → **Traces** → open a row.

Inside the trace you typically use:

| Area | Role |
| --- | --- |
| **Breakdown** | Timer tree — where instrumented time was spent (nested) |
| **Entries** | Timeline / tree of instrumented events for this execution |
| **Queries** | SQL captured via JDBC weaves (`java.sql.*`) |
| **Service Calls** | Outbound HTTP/RPC captured by client plugins |
| **Profile** | Stack samples during the slow request — fills gaps outside timers |

Exact labels can vary slightly by UI version; the ideas below stay the same.

## Breakdown — timer tree

**Breakdown** shows nested **timers**: counts and time for instrumented phases (servlet, JDBC, HTTP client, custom Instrumentation timers, and so on).

### How to read the numbers

* **Count** — how many times that timer fired in this trace (or in the aggregate view, across matching traffic). A high count with modest per-call time often means a loop or fan-out.
* **Total / self (when shown)** — total includes nested children; self is time attributed to this timer excluding children. Prefer **self** when hunting the hottest leaf; use **total** when judging a whole subtree.
* **Timers may not sum to the root duration** — remaining time is often outside instrumented timers. Use **Profile** for that gap ([[Transaction tabs]]).

Do **not** treat “Breakdown looks short” as proof the JVM was idle. Uninstrumented code, GC, lock contention, and waiting can sit outside the colored timers.

### Breakdown vs Entries

High **count** in Breakdown with few visible **Entries** rows is often **truncation**, not a bug: `max trace entries` can cut the Entries tree while aggregate counts stay fuller ([[Transaction tabs]] · issue discussion `#761`).

## Entries — timeline of this request

Each **entry** is one instrumented method / phase on this trace’s timeline.

**What you see:** order of work, nesting, and which custom or plugin pointcuts fired.

**What to watch for:**

* Truncated trees when the limit is hit — raise `max trace entries` or store fewer huge traces (higher slow threshold / fewer captures).
* Missing spans after thread-pool handoff if the Executor plugin is off — work can leave the parent trace ([[Plugin coverage gaps]]).

## Queries — JDBC only

**Queries** lists SQL captured by Glowroot’s JDBC weaves ([[Plugins]]).

**What you see:** statement text (subject to retention / length caps), counts, and timing useful for N+1 SQL and slow statements.

**What it is not:**

* Custom [[Instrumentation]] on a repository method does **not** by itself fill **Queries**. It can add timers / entries; Queries still need JDBC (or similar) weaving.
* Non-JDBC clients (for example Vert.x SQL Client, some reactive drivers) often leave **Queries** empty even when the database was hit ([[Plugin coverage gaps]] · [[What Glowroot does not do]]).

## Service Calls — outbound only

**Service Calls** are **outbound** HTTP-ish / RPC calls that shipped plugins recognize (Apache HttpClient, OkHttp, RestTemplate, and so on — coverage is incomplete; see [[Plugin coverage gaps]]).

**What you see on one trace:**

* **How many** outbound calls
* **Where** (host / URL pattern as captured)
* **Repetition** — same destination many times ⇒ fan-out or N+1 over HTTP

**What it is not:**

* Local Spring `@Service` / `@Component` method calls — those are in-process. Empty Service Calls with a busy `@Service` is often **expected** (`#746`), not a broken agent ([[What Glowroot does not do]]).

**Aggregates vs one trace:** transaction-level **Service Calls** summarize traffic over the time range; the tab **inside a trace** is the ground truth for “what did *this* request do?”

## Profile — fill the timer gaps

**Profile** is a flattened view of stack samples taken while the slow request was being traced (interval under [[Transaction configuration]]).

Use it when Breakdown does not account for wall time: look for hot methods, lock wait, GC-related frames, or code with no timer.

Lower profiling interval ⇒ finer Profile, more overhead on traced requests.

## Suggested reading order (one slow call)

1. Root duration and error markers on the trace header  
2. **Breakdown** — hottest timers and surprising counts  
3. **Entries** — sequence (mind truncation)  
4. **Queries** — repeated or slow SQL  
5. **Service Calls** — outbound count / destination / loops  
6. **Profile** — time outside timers  

Then follow [[Re-engineering a slow call]] to choose a code change, Instrumentation, or config tweak.

## Common misreads

| Misread | Reality |
| --- | --- |
| “Service Calls empty ⇒ agent broken” | Often uncovered client or local beans only — check [[Plugin coverage gaps]] |
| “Queries empty ⇒ no DB” | Often non-JDBC path — Instrumentation ≠ Queries |
| “Entries short ⇒ few calls” | Possible `max trace entries` truncation |
| “Breakdown shorter than root ⇒ Glowroot wrong” | Use **Profile** for the remainder |
| “I need sampling % to get more traces” | There is none — lower the slow threshold ([[Transaction configuration]]) |

## See also

* [[Re-engineering a slow call]] — playbook after you can read the tabs
* [[Transaction tabs]] — aggregate tabs vs Traces
* [[Transaction configuration]] — slow threshold, profiling interval
* [[Instrumentation]] — custom timers / entries / transactions
* [[Plugin coverage gaps]] · [[What Glowroot does not do]] · [[Plugins]]
