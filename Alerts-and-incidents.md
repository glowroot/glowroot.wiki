# Alerts and incidents

Glowroot **alerts** evaluate conditions on an agent (or rollup). When a condition fires, Glowroot opens an **incident** and can notify by email / PagerDuty / Slack until the condition clears.

The modern UI (`/modern/config/alert`) uses short help and links here for detail (same pattern as [[Advanced and config.json]] / [[Administration-Storage]]).

---

## Quick mental model

| What you want | Where |
| --- | --- |
| Define “if X ≥ threshold for N minutes → notify” | **Configuration → Alerts** |
| See what is firing now | **Incidents** |
| SMTP host / from address | **Administration → SMTP** (not on the alert itself) |
| PagerDuty keys / Slack webhooks | **Administration →** PagerDuty / Slack integrations |
| Probe URLs / scripts that alerts can watch | [[Synthetic monitors]] |
| Keep / expire stored metrics | [[Administration-Storage]] (not alert thresholds) |

Glowroot has **no** built-in mute / maintenance cron. Silence via thresholds, deleting/disabling the alert, or mute on the receiver (PagerDuty, etc.).

---

## Condition types

| Based on | Typical use | Availability |
| --- | --- | --- |
| **Metric** | Response time, errors, counts, gauges | Embedded + Central |
| **Synthetic monitor** | Probe duration / consecutive failures | **Central** (needs synthetic monitors) |
| **Heartbeat** | Agent stopped sending heartbeats (~every 5s) | **Central** |

On Central, the New/edit form shows **Based on** (Metric / Synthetic / Heartbeat). Embedded is metric-only.

---

## Metric alerts — field reference

### Metric

What the alert watches. Built-in groups:

| Group | Examples |
| --- | --- |
| **Transactions** | Average / percentile response time, breakdown timer time or count, transaction count |
| **Errors** | Error rate (%), error count |
| **Gauges** | Any configured gauge (`gauge:…`) — unit follows the gauge (ms, bytes, …) |

### Transaction type / name

For transaction-scoped metrics: pick a **transaction type**, optionally filter by **transaction name**.

**Name must match exactly** — often the HTTP path / `requestURI`, sometimes a plugin name. No wildcards or “contains”. If an alert never fires, compare character-for-character with the Transactions list.

### Percentile

Only for **Response time (Xth percentile)** — which percentile to evaluate (e.g. 95).

### Error message filter

Optional on **Error count**: count only errors whose message contains this text. Wrap in `/…/` for regex.

### Threshold + time period

Fire when the metric over the **time period** (minutes) is **≥** the threshold (default).

Units follow the metric (ms, %, count, bytes with KB/MB/GB picker, …).

### Lower bound threshold

When checked: fire when the metric is **≤** the threshold instead of ≥ (useful for “throughput dropped” style alerts).

### Minimum transaction count

For some transaction metrics: skip windows with too few transactions so noisy sparse minutes do not page you.

---

## Heartbeat alerts (Central)

| Field | Meaning |
| --- | --- |
| **Time period (seconds)** | Fire if no heartbeat arrives within this window. Heartbeats are normally ~every **5** seconds. |

---

## Synthetic monitor alerts (Central)

Requires at least one [[Synthetic monitors|synthetic monitor]].

| Field | Meaning |
| --- | --- |
| **Synthetic monitor** | Which probe |
| **Duration threshold (ms)** | Duration at/above this counts as a failure |
| **Consecutive count** | Failures in a row before the alert fires |

---

## Severity & notification

| Field | Meaning |
| --- | --- |
| **Severity** | critical / high / medium / low (shown on incidents) |
| **Email addresses** | Comma-separated list on the alert |
| **PagerDuty key** | Pick an integration key configured under Administration |
| **Slack webhook + channels** | Webhook from Administration; channels e.g. `#alerts` |

### Email never arrives?

1. Fix **Administration → SMTP** first (host, auth, from).  
2. Then check the alert's recipient list.  
3. Check spam / corporate relay.

PagerDuty / Slack options appear only after you add keys/webhooks under Administration.

---

## Incidents

**Incidents** is the ops landing page: open (and recent) firings — which condition, when it started, context links.

When the metric returns under (or over, for lower-bound) the threshold, the incident resolves and drops off the open list (subject to evaluation interval).

Prefer Incidents during an outage instead of re-opening each alert definition.

---

## Embedded vs Central

| Mode | Notes |
| --- | --- |
| **Embedded** | Metric alerts on that JVM; email needs local SMTP admin config. |
| **Central** | Alerts per agent / rollup in the tree; metric + synthetic + heartbeat; shared SMTP / PagerDuty / Slack on the Central process. |

---

## Pitfalls

| Issue | Check |
| --- | --- |
| Alert never fires | Exact **transaction name**; threshold/period; metric matches what you see on charts |
| Too noisy | Raise threshold / period; use **minimum transaction count**; lower-bound only when intended |
| Save lost | Save before navigating away |
| Delete looks stuck | Refresh and confirm the alert is gone before recreating |
| Want a mute window | Not in Glowroot — mute on PagerDuty/Slack or remove/disable the alert |

---

## See also

- [[Synthetic monitors]]
- [[Transaction tabs]]
- [[Transaction configuration]]
- [[Advanced and config.json]]
- [[Administration-Storage]]
- [[What Glowroot does not do]] — no mute schedules, no built-in on-call rotation
