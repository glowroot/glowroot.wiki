Glowroot alerts fire on metric conditions (latency, error rate, throughput, etc.) and surface as **incidents** until resolved or the condition clears.

## Configuration → Alerts

Create and edit alert definitions here. Each alert has:

- A **metric** and threshold (e.g. 95th percentile response time over a rolling window).
- A **transaction name** filter when the alert is transaction-scoped.

### Transaction name must match exactly

The transaction name in the alert must **exactly match** the name Glowroot uses — often the HTTP `requestURI`, sometimes a plugin-derived name. Partial matches, wildcards, and "contains" semantics are not supported on this field. When an alert never fires, compare the configured name character-for-character with the Transactions list.

### Save and delete

**Save after every edit** — navigating away without saving loses changes. Deleting alerts can be quirky in the UI; if delete appears to fail, refresh and confirm the alert id is gone before recreating.

### No cron mute window

Glowroot does **not** provide a built-in cron-style mute or maintenance window for alerts. To suppress noise during planned work, disable the alert temporarily or fix thresholds; external notification routing (PagerDuty, etc.) may handle silencing on the receiver side.

## Synthetic alert conditions

Transaction metrics are not the only alert source. **Synthetic monitors** (heartbeat, multi-metric conditions) have their own alert types — see [[Synthetic monitors]] for probe setup and condition semantics.

## Incidents page

**Incidents** lists open and recently firing alerts: which condition breached, when it started, and linked context. Use it as the ops landing page during an outage rather than re-checking each alert definition.

Resolved incidents drop off the open list when the metric returns below threshold (subject to evaluation interval).

## SMTP (email notifications)

Outbound email is configured under **Administration** (SMTP host, port, credentials, from address). Alerts reference notification channels configured there. If mail never arrives, verify SMTP from Administration first, then the alert's recipient list.

## See also

- [[Synthetic monitors]] — non-transaction alert conditions
- [[Transaction tabs]] — metrics alerts typically reference
- [[What Glowroot does not do]] — no alert muting schedules, no built-in on-call rotation
