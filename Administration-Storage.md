This page explains **Configuration → Administration → Storage**.

**Embedded** (agent with local H2) and **Central** (Cassandra) share the same menu, but the controls differ. Use the sections that match how you run Glowroot.

---

## Quick mental model

| What you want | Where to look |
| --- | --- |
| How long to keep charts / traces (time) | **data.mv.db** (embedded) or the Central TTL sections |
| How much **detail** history to keep on disk | **\*.capped.db** sizes (embedded only) |
| H2 memory / I/O for the local DB | **H2 cache** (embedded; **0.14.8-beta.4+** UI — see below) |
| Shrink or wipe local H2 data | **Maintenance** (embedded) |
| H2 **1.x → 2.x** file format (≤0.14.4 → ≥0.14.5) | [[Embedded H2 upgrade]] (recreate; optional offline `import-script`) |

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

If `data.mv.db` is large: lower retention where appropriate, then use **Maintenance → Analyze H2 disk space** and **Compact**. Lowering days alone does not always shrink the file immediately.

Related: data directory location via `glowroot.properties` / `-Dglowroot.data.dir=…` — see [Agent Installation (with Embedded Collector)](https://github.com/glowroot/glowroot/wiki/Agent-Installation-(with-Embedded-Collector)#changing-directory-locations).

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

> **Availability:** Storage UI controls for H2 cache ship in **0.14.8-beta.4+** (and current `main`). **0.14.7** stable does **not** have this UI — it keeps the historical small default H2 cache unless you set the JVM property below.

In-memory H2 **page cache** (same JVM heap as the application). This is **not** disk storage and does not replace retention or capped sizes.

| Mode | Behavior |
| --- | --- |
| **Fixed MB** (default) | **32 MB** on new installs (before clamping). |
| **Auto** | Targets **128 MB**. |
| **% of -Xmx** | Your target as a percent of max heap (before clamping). |

**Clamp (always applied when the UI control is present):** effective size is between **16** and **256** MB, and at most **5% of `-Xmx`**.

Optional JVM override (wins over the UI when set):

```text
-Dglowroot.internal.h2.cacheSize=<kilobytes>
```

Clear that property to use Administration → Storage again (on builds that have the UI control).

Raise the cache only if H2 looks I/O-bound and the heap can spare the memory. Too large steals heap from the monitored application.

---

## Embedded: Maintenance

| Group | Action | Notes |
| --- | --- | --- |
| **Analyze** | Analyze H2 disk space | Scans `data.mv.db` for live vs reclaimable bytes (live/reclaimable chart in **0.14.8-beta.4+**). Capture may be impacted; large files can take several minutes. |
| **Analyze** | Analyze trace counts | Counts stored traces by type (same impact/duration caveats). |
| **Reclaim space** | Compact H2 data | Runs H2 `shutdown compact` to shrink `data.mv.db`. No new capture while it runs. |
| **Reclaim space** | Defrag H2 data | Today runs the **same** `shutdown compact` as Compact (same effect). |
| **Danger** | Delete all data | Permanently removes captured data (aggregates, traces, gauges). Configuration is kept. **Cannot be undone.** |

---

## Central (Cassandra)

On Central, Storage configures **TTL / retention in days** for rollup, query, profile, and trace data.

| Section | What it controls |
| --- | --- |
| **Response time and JVM gauge data** | Chart aggregates (1 min → 4 hour). |
| **Query and service call data** | Queries / service-call aggregates. |
| **Profile data** | Continuous profiling aggregates. |
| **Trace data** | Individual traces and error message data. |

Also:

- **Save changes** — new TTLs apply to data collected **from this point forward**. Existing cells keep the TTL they were written with.
- **Update TWCS window sizes** — recalculates TWCS windows (~TTL/24). Can trigger heavy compaction; run intentionally after TTL changes.
- Prefer changing TTLs in the UI rather than hand-editing Cassandra table `default_time_to_live`.
- See also [Agent Installation (for Central Collector)](https://github.com/glowroot/glowroot/wiki/Agent-Installation-(for-Central-Collector)).

---

## Practical tips

1. **Disk growing on embedded?** Check retention days + capped MB first; avoid capturing huge full query text / attributes; then Analyze → Compact if reclaimable space is high. Capped files do **not** replace H2 retention.
2. **Charts empty further back than you expect?** Aggregate days may be shorter than you think, or capped detail may have been overwritten.
3. **UI “Effective” H2 cache smaller than you set?** On **0.14.8-beta.4+**, clamping (16–256 MB and ≤5% of `-Xmx`) is intentional.
4. **Central TTL “didn’t change” in `DESCRIBE TABLE`?** Glowroot uses **per-insert** Cassandra TTL, not table `default_time_to_live`. Raising days is **not retroactive**. Prefer the Storage UI over hand `ALTER`.
5. **H2 “Locked by another process”?** One embedded JVM per data directory — see agent install multi-dir notes.
6. **Upgrading from Glowroot ≤0.14.4 (H2 1.x `data.h2.db`) to ≥0.14.5 (H2 2.x `data.mv.db`)?** There is **no** in-place engine migrate — see [[Embedded H2 upgrade]].
7. **Presets (not released yet):** open PR [#1188](https://github.com/glowroot/glowroot/pull/1188) may add **Configuration → Deployment profile** (Dev/Prod) for leaner embedded defaults — ignore until merged/released.

### Central ops extras

* Optional purge of old **rollup** rows: `java -jar glowroot-central.jar delete-old-data <partialTable> <rollupLevel 0..3>` then Cassandra compaction (does **not** cover all trace tables). Destructive full wipe: `truncate-all-data`.
* Capacity errors (`RESOURCE_EXHAUSTED`, busy pool, QUORUM write failures) are usually Cassandra/Central sizing or capture volume — see [Troubleshooting Tips](https://github.com/glowroot/glowroot/wiki/Troubleshooting-Tips).

---

## See also

- [[Embedded H2 upgrade]]
- [Agent Installation (with Embedded Collector)](https://github.com/glowroot/glowroot/wiki/Agent-Installation-(with-Embedded-Collector))
- [Agent Installation (for Central Collector)](https://github.com/glowroot/glowroot/wiki/Agent-Installation-(for-Central-Collector))
- Glowroot UI: **Configuration → Administration → Storage**
