# Administration → Storage

This page explains **Configuration → Administration → Storage** for Glowroot agents.

**Embedded** (agent with local H2) and **Central** (Cassandra) share the same menu, but the controls differ. Use the sections that match how you run Glowroot.

---

## Quick mental model

| What you want | Where to look |
| --- | --- |
| How long to keep charts / traces (time) | **data.mv.db** (embedded) or the Central TTL sections |
| How much **detail** history to keep on disk | **\*.capped.db** sizes (embedded only) |
| H2 memory / I/O for the local DB | **H2 cache** (embedded only) |
| Shrink or wipe local H2 data | **Maintenance** (embedded only) |

Important distinctions:

- **Days** = time retention (expire old data).
- **MB** on capped files = fixed ring-buffer size (oldest detail overwritten when full), **not** “keep N days”.
- Changing retention usually affects **new** data going forward; reclaiming disk on embedded H2 often needs **Analyze / Compact**.

---

## Embedded: `data.mv.db`

Main H2 file under the agent `data/` directory. Settings are **days** (time retention), not a max file size.

| Setting | What it controls |
| --- | --- |
| **1 min → 4 hour aggregates** | How long to keep response-time and JVM gauge charts at each resolution. Finer intervals use more disk for the same history. (1-minute also covers the finer gauge samples Glowroot collects.) |
| **Trace data** | Days to keep trace points / headers (Traces tab). |
| **Full query text** | Days for full SQL text on the Queries tab. Truncated text and query stats follow **\*.capped.db** size limits. |

If `data.mv.db` is large: lower retention where appropriate, then use **Maintenance → Analyze H2 disk space** and **Compact** (see below). Lowering days alone does not always shrink the file immediately.

Related: data directory location is configured via `glowroot.properties` / `-Dglowroot.data.dir=…` — see [Agent Installation (with Embedded Collector)](https://github.com/glowroot/glowroot/wiki/Agent-Installation-(with-Embedded-Collector)#changing-up-the-directory-locations).

---

## Embedded: `*.capped.db`

Fixed-size **detail** files (**MB**), not day retention. When a file fills up, the oldest detail is overwritten (ring buffer).

| Setting | What it controls |
| --- | --- |
| **Queries / profiles (1 min → 4 hour)** | Detail under Queries, service calls, and continuous profiling at each aggregate interval. |
| **Trace detail** | Entries, query stats, and profiles **inside** individual traces. |

Larger MB ≈ longer detail history and more disk. Trace **headers/points** still follow **Trace data** days under `data.mv.db`.

---

## Embedded: H2 cache

In-memory H2 **page cache** (same JVM heap as the application). This is **not** disk storage and does not replace retention or capped sizes.

| Mode | Behavior |
| --- | --- |
| **Auto** | Targets **128 MB**. |
| **Fixed MB** | Your target in megabytes (before clamping). |
| **% of -Xmx** | Your target as a percent of max heap (before clamping). |

**Clamp (always applied):** effective size is between **16** and **256** MB, and at most **5% of `-Xmx`**.

Optional JVM override (wins over the UI when set):

```text
-Dglowroot.internal.h2.cacheSize=<kilobytes>
```

Clear that property to use Administration → Storage again.

Raise the cache only if H2 looks I/O-bound and the heap can spare the memory. Too large steals heap from the monitored application.

---

## Embedded: Maintenance

| Group | Action | Notes |
| --- | --- | --- |
| **Analyze** | Analyze H2 disk space | Scans `data.mv.db` for live vs reclaimable bytes. Capture may be impacted; large files can take several minutes. |
| **Analyze** | Analyze trace counts | Counts stored traces by type (same impact/duration caveats). |
| **Reclaim space** | Compact H2 data | Runs H2 `shutdown compact` to shrink `data.mv.db`. No new capture while it runs. |
| **Reclaim space** | Defrag H2 data | Today runs the **same** `shutdown compact` as Compact (same effect). Kept for operators looking for a “defrag” action. |
| **Danger** | Delete all data | Permanently removes captured data (aggregates, traces, gauges). Configuration is kept. **Cannot be undone.** |

---

## Central (Cassandra)

On Central, Storage configures **TTL / retention in days** for four accordion sections (same UI pattern as embedded: one-line blurb + **?** help):

| Section | What it controls |
| --- | --- |
| **Response time and JVM gauge data** | Chart aggregates (1 min → 4 hour). 1-minute also covers finer gauge samples. |
| **Query and service call data** | Queries / service-call aggregates at each rollup interval. |
| **Profile data** | Continuous profiling aggregates. |
| **Trace data** | Individual traces and error message data. |

Also:

- **Save changes** — new TTLs apply to data collected **from this point forward**. Existing cells keep the TTL they were written with.
- **Update TWCS window sizes** — recalculates TWCS windows (~TTL/24). Can trigger heavy compaction; run intentionally after TTL changes.
- Prefer changing TTLs in the UI rather than hand-editing Cassandra table `default_time_to_live`.
- See also [Agent Installation (for Central Collector)](https://github.com/glowroot/glowroot/wiki/Agent-Installation-(for-Central-Collector)).

---

## Practical tips

1. **Disk growing on embedded?** Check retention days + capped MB first; avoid capturing huge full query text / attributes; then Analyze → Compact if reclaimable space is high.
2. **Charts empty further back than you expect?** Aggregate days may be shorter than you think, or capped detail may have been overwritten.
3. **UI “Effective” H2 cache smaller than you set?** Clamping (16–256 MB and ≤5% of `-Xmx`) is intentional.
4. **Presets:** if your build includes **Configuration → Deployment profile**, Dev/Prod presets can set leaner storage defaults in one place (embedded).

---

## See also

- [Agent Installation (with Embedded Collector)](https://github.com/glowroot/glowroot/wiki/Agent-Installation-(with-Embedded-Collector))
- [Agent Installation (for Central Collector)](https://github.com/glowroot/glowroot/wiki/Agent-Installation-(for-Central-Collector))
- Glowroot UI: **Configuration → Administration → Storage** (use the **?** help buttons next to each section for a short in-product summary)
