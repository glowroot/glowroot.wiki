# Advanced and config.json

This page covers **Configuration → Advanced** (form) and **Configuration → config.json** (raw JSON).

The modern UI shows **short** field blurbs and links here for the full story (same idea as [[Administration-Storage]]).

---

## Quick mental model

| What you want | Where |
| --- | --- |
| Cap how many distinct transaction / query / service-call names stay in memory & storage | **Advanced** aggregate limits |
| Bound size of a single huge trace (batch / background) | **Max trace entries** / **Max profile samples** |
| Persist a hung / never-finishing transaction before it completes | **Immediate partial store threshold** |
| Edit the whole agent config tree (plugins, gauges, …) | **config.json** |
| How long to *keep* data on disk | [[Administration-Storage]] (not Advanced) |

Raising limits helps busy apps with many distinct names or deep traces. Lowering limits reduces heap pressure and stored detail.

Prefer **small, measured** changes. If disk or retention hurts, pair with [[Administration-Storage]].

---

## Defaults (typical new agent)

| Setting | Default |
| --- | --- |
| Immediate partial store threshold | **60** seconds |
| Max transaction aggregates per type | **500** |
| Max query aggregates per transaction aggregate | **500** |
| Max service call aggregates per transaction aggregate | **500** |
| Max trace entries per transaction | **2000** |
| Max profile samples per transaction | **50000** |
| MBean gauge not found delay | **60** seconds |
| Weaving timer | **off** |

On a **Central agent rollup** (folder, not a leaf agent), the form only exposes the query / service-call aggregate caps that apply to rolled-up data.

---

## Configuration → Advanced — field reference

### Immediate partial trace store threshold (seconds)

Any transaction that exceeds this duration gets a **partial** trace stored to disk **before** it finishes. Guards hung / never-completing work (or work that runs long enough to hang the JVM).

If that transaction also has a **very long slow threshold**, this partial-store rule waits until the slow threshold is exceeded too.

### Max transaction aggregates per type

Max distinct transaction names stored **per transaction type** for a given minute.

Names that miss the cut still roll into the **"Overall"** aggregate. Applied per transaction type.

### Max query aggregates per transaction aggregate

Max distinct queries (by query text) kept per transaction aggregate for a given minute.

During the minute, memory may hold up to **10×** this number for the overall aggregate and **2×** for named aggregates. At minute end, up to this number are written per aggregate.

Overflow lands under **"LIMIT EXCEEDED BUCKET"** (per query type). Same cap applies on **rollups** and when the UI shows queries over larger spans.

### Max service call aggregates per transaction aggregate

Same model as query aggregates, for service calls. Overflow → **"LIMIT EXCEEDED BUCKET"** (per service call type). Also applied on rollups and in the UI.

### Max trace entries per transaction

Caps entries on one transaction so huge batch / background work cannot capture hundreds of thousands of spans. The UI is not built for enormous entry lists.

### Max profile samples per transaction

Same memory-bound goal for profile samples. Samples **merge** when possible, so this can stay fairly high (default 50 000).

### MBean gauge not found delay (seconds)

Back-off before retrying a configured gauge whose MBean is missing.

### Weaving timer

When on, records time spent weaving classes (**diagnostic** — leave off unless debugging agent overhead).

---

## When to raise / lower

| Symptom | Try |
| --- | --- |
| Many names collapse into **LIMIT EXCEEDED BUCKET** / Overall | Raise the matching aggregate limit a bit |
| Agent heap pressure or huge traces | Lower max entries / profile samples / aggregates |
| Hung transactions never appear as traces | Check immediate partial store (and that transaction’s slow threshold) |
| Disk growth from detail | Limits here *and* [[Administration-Storage]] retention / capped sizes |

---

## Configuration → config.json

Raw view/edit of the agent **`config.json`** — full tree (plugins, transactions, gauges, alerts, `advanced`, …).

| Use | Avoid |
| --- | --- |
| Bulk edits, copy between environments, fields with no dedicated UI | Day-to-day tweaks — prefer structured Configuration pages (validation + short help) |

Invalid JSON or bad values can break capture or block startup until fixed.

### `advanced` block (example)

```json
{
  "advanced": {
    "immediatePartialStoreThresholdSeconds": 60,
    "maxTransactionAggregates": 500,
    "maxQueryAggregates": 500,
    "maxServiceCallAggregates": 500,
    "maxTraceEntriesPerTransaction": 2000,
    "maxProfileSamplesPerTransaction": 50000,
    "mbeanGaugeNotFoundDelaySeconds": 60,
    "weavingTimer": false
  }
}
```

Omit keys you leave at default if your tooling prefers sparse JSON; the agent fills defaults.

---

## Embedded vs Central

| Mode | Scope |
| --- | --- |
| **Embedded** | One agent — Advanced and config.json apply to that JVM. |
| **Central** | Per **agent** (leaf) — select it in the tree, then edit Advanced / config.json for that agent. |

Central-wide settings (Cassandra TTL, UI bind, …) are **not** in agent `config.json` — see [[Administration-Storage]] and [[Administration-Web]].

---

## See also

- [[Administration-Storage]]
- [[UI Defaults]]
- [[Plugins]]
- [[Instrumentation]]
- [[Gauges and JMX]]
