**Configuration → UI Defaults** sets **display preferences** for the Glowroot UI — what you see first when opening charts and reports.

These defaults do **not** change how much data the agent captures or stores.

---

## Settings

| Setting | Effect |
| --- | --- |
| **Default transaction type** | Pre-selected transaction type on Transaction and related pages (e.g. `Web`). |
| **Default gauge names** | JVM/system gauges highlighted by default on gauge views. |
| **Default percentiles** | Percentile lines shown on percentile charts (e.g. 50, 95, 99). |

Adjust when your primary workload is not `Web`, or when standard percentile lines should match your SLOs.

---

## Embedded vs Central

| Mode | Scope |
| --- | --- |
| **Embedded** | One agent — UI Defaults apply globally in that UI. |
| **Central** | Per **agent rollup leaf** — select the agent, then set defaults for teams viewing that rollup. |

---

## See also

- [[Ad-hoc reports]]
- [[Advanced and config.json]]
- [[Administration-Storage]]
