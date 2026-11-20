# Synthetic monitors

**Synthetic monitors** are **Central-only** HTTP / browser-style checks run by the **collector** — not by application agents. They answer “is this URL / flow reachable from Central?” independent of in-app instrumentation.

| Configure | **Configuration → Synthetic monitors** (per agent / rollup in the tree) |
| --- | --- |
| View charts | Navbar **Synthetic monitors** (Central UI) |
| Alert on them | **Configuration → Alerts** → condition **Based on: Synthetic monitor** — see [[Alerts and incidents]] |

They do **not** run in embedded-only deployments (need Central + Cassandra).

---

## Quick mental model

| Goal | Use |
| --- | --- |
| Cheap “is it up?” from the collector | **Ping** (HTTP GET) |
| Multi-step HTTP or browser flow | **Java** (`test(CloseableHttpClient)` or `test(WebDriver)`) |
| Page when slow / failing | Alert on the synthetic (duration threshold + consecutive count) |
| App latency *inside* the JVM | Agent transactions / plugins — not synthetics |

Synthetics measure the path **Central → target**. They can fail for DNS, TLS, network ACLs, or the target being down even when agents look healthy.

---

## Types

### Ping

Simple **HTTP or HTTPS GET** to a URL (`http://` or `https://` required).

| Field | Notes |
| --- | --- |
| **Ping URL** | Target of the GET |
| **Display name** | Optional label (defaults can include the URL) |
| **ID** | Optional on create — auto-generated if blank; fixed after create |

Central’s ping client uses a **60 second** timeout and is configured to tolerate cert issues for pings (see charts below).

### Java

A Java class compiled and run on Central. The class name can be anything. You must provide an entry method named **`test`** with **one** of:

| Signature | Use |
| --- | --- |
| `test(CloseableHttpClient httpClient)` | HTTP client flows (do **not** close the shared client) |
| `test(WebDriver driver)` | Selenium-style browser flows |

Throwing an exception fails the run (used for status / alerting).

#### `ENCRYPT:` secrets

Any string constant that begins with **`ENCRYPT:`** is encrypted at save time (two-way) and decrypted when the monitor runs. The key is unique to that Central instance and lives in the file named **`secret`** in the Glowroot Central directory.

If encryption is needed and the key is missing, the UI tells you how to generate it.

---

## Scheduling and results

Central schedules synthetic runs on a **~1 minute** cadence (aligned to minute boundaries). Results are stored as rollups and charted like other Central metrics.

Latency is in **milliseconds**.

### Reading the charts

A **flat line near 60000 ms** usually means **timeout** (ping timeout = **60 s**), not “the app is consistently 60 s slow”. Check network, DNS, TLS, firewalls, or a dead target before tuning application performance.

---

## Alerts

Create an alert with **Based on → Synthetic monitor** ([[Alerts and incidents]]):

| Field | Meaning |
| --- | --- |
| **Synthetic monitor** | Which probe |
| **Duration threshold (ms)** | Duration at/above this counts as failure |
| **Consecutive count** | Failures in a row before the alert fires |
| **Severity / email / PagerDuty / Slack** | Same notification model as metric alerts |

Heartbeat alerts are separate (agent heartbeats), not synthetic URL checks.

---

## Embedded vs Central

| Mode | Synthetics? |
| --- | --- |
| **Embedded** | No |
| **Central** | Yes — config per agent/rollup; execution on the collector |

HTTP proxy / SMTP / PagerDuty for notifications are Central **Administration** settings; the monitor definition itself is under **Configuration → Synthetic monitors**.

---

## Pitfalls

| Symptom | Check |
| --- | --- |
| Chart stuck ~60 000 ms | Timeout / unreachable target, not app p95 |
| Java compile errors | `test` method signature; imports; ENCRYPT key present if used |
| Alert never fires | Duration threshold + consecutive count; monitor actually selected |
| Works in browser, fails from Central | Path from **collector host** (egress, DNS, private URLs) |
| Expecting embedded synthetics | Not supported — need Central |

---

## See also

- [[Alerts and incidents]]
- [[Agents and rollups]]
- [[Central Collector Installation]]
- [[Central Collector with Docker]]
- [[Administration-Web]] — bind / access to Central UI
- [[What Glowroot does not do]]
