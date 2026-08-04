Two related power-user surfaces: **Configuration → Advanced** (form) and **Configuration → config.json** (raw JSON).

---

## Configuration → Advanced

Controls **capture limits** and low-level agent behavior. Values affect **memory use**, trace size, and storage volume — change carefully.

| Setting (examples) | What it limits |
| --- | --- |
| **Max transaction aggregates** | In-memory aggregate keys per transaction type |
| **Max query / service call aggregates** | Query and external-call aggregate cardinality |
| **Max trace entries per transaction** | Span/timer entries inside one trace |
| **Max profile samples per transaction** | Continuous profiling samples per trace |
| **Immediate partial store threshold** | Seconds before a long-running trace is partially persisted |
| **MBean gauge not found delay** | Back-off when a configured gauge MBean is missing |

Raising limits helps busy apps with many distinct transaction names, queries, or deep traces. Lowering limits reduces heap pressure and stored detail.

Prefer small, measured changes. Pair with [[Administration-Storage]] if disk or retention becomes an issue.

---

## Configuration → config.json

Raw view/edit of the agent **`config.json`** file — the full configuration tree (plugins, transactions, gauges, alerts, advanced block, etc.).

**When to use:** bulk edits, copy/paste between environments, or settings with no dedicated UI field.

**When to avoid:** routine changes — use the structured Configuration pages so validation and help text apply.

Invalid JSON or incompatible values can break capture or prevent startup until corrected.

---

## Embedded vs Central

| Mode | Scope |
| --- | --- |
| **Embedded** | One agent — Advanced and config.json apply to that JVM. |
| **Central** | Per **agent rollup leaf** — select the agent in the tree, then open Advanced or config.json for that agent’s config pushed to collectors. |

Central-wide settings (Cassandra TTL, UI port, etc.) are **not** in agent config.json — see [[Administration-Storage]] and [[Administration-Web]].

---

## See also

- [[Administration-Storage]]
- [[UI Defaults]]
- [[Plugins]]
- [[Instrumentation]]
