Grounded in patterns that show up repeatedly on the issue tracker. Prefer [Discussions](https://github.com/glowroot/glowroot/discussions) for Q&A; open an issue for reproducible bugs.

## Agent is not connecting to central?

* Check `collector.address` in the agent's `glowroot.properties` (for example `http://central-host:8181` or `central-host:8181`).
* On central, confirm `grpc.httpPort` (default **8181**) or `grpc.httpsPort` if you use HTTPS — see `glowroot-central.properties`.
* **Do not** point `collector.address` at the **UI** port (`:4000`). Agents speak **gRPC** on **8181** (or your configured gRPC port). Pointing at `:4000` often yields cryptic `HTTP/` / SETTINGS errors.
* `collector.address` must be host (+ optional scheme) **without a URL path** (no `/collector`).
* Hostnames with underscores are invalid for URI/gRPC — use a valid DNS name or IP.
* There is **no** agent setting for HTTP proxy to Central; the path must be reachable at the TCP/gRPC layer (network proxy / mesh / firewall).
* In Kubernetes / Helm: use the Central **Service DNS** + gRPC port from the **app pod**, not `localhost`, and allow NetworkPolicy to that port — see [[Kubernetes]].
* Firewall: agent host → central gRPC port.
* Glowroot folder must be writable by the JVM user (config/logs).
* Check agent and central logs after restart.

### Legacy note

Older docs mentioned `collector.port` and `grpc.port`. Current agents use **`collector.address`**; central uses **`grpc.httpPort`** / **`grpc.httpsPort`**. Very old `collector.port=` lines may be migrated on startup; new installs should only use `collector.address`.

## Wrong download / “agent won’t start” after build

* Use the **GitHub Releases** zip (`glowroot-*-dist.zip`), not a random jar from `agent/shaded/…`. The shaded module jar is not the distribution.
* Prefer a **clean** current release (e.g. **0.14.8+**) if you see class-file / ASM errors on modern JDKs (`Unsupported class file major version …` on Java 21 with old agents).
* `-javaagent:…/glowroot.jar` must appear **before** `-jar` for executable jars.
* On Windows services (Procrun): truncated Java args / odd PATH with multiple JDKs often break startup — simplify PATH and the service’s Java options.

## JBoss / WildFly: `GeneratedMethodMeta*` / `NoClassDefFoundError`

JBoss Modules isolation: woven app classes get a `MetaHolder` in the deployment `ModuleClassLoader`, but `GeneratedMethodMeta*` / related weaving types live in the agent/bootstrap loader. Mark Glowroot as a system package:

```text
-Djboss.modules.system.pkgs=org.glowroot
```

If the property is already set (e.g. for Byteman), **append** `org.glowroot` to the comma-separated list. Keep using only `-javaagent:/path/to/glowroot.jar`. Do **not** ship `glowroot.jar` inside the EAR once `system.pkgs` is set. See [#1112](https://github.com/glowroot/glowroot/issues/1112) and [[Where are my application server's JVM args?]].

## Embedded UI not reachable?

* Default bind is often **localhost-only** (`127.0.0.1`). Change bind under Configuration → Web (or `admin.json`) for remote access — see [Agent Installation (Embedded)](https://github.com/glowroot/glowroot/wiki/Agent-Installation-(with-Embedded-Collector)).
* Confirm UI port (default **4000**).
* Embedded UI binds **after** the application `main` is running; if the app crashes immediately, there may be no listen line yet.
* Azure App Service + Docker: `EXPOSE` / `WEBSITES_PORT` in addition to bind `0.0.0.0`.

## H2 / disk (embedded)

* **Growth:** Administration → Storage retention (**days**) and full query text size matter. `*.capped.db` sizes are **separate** from `data.mv.db` growth — see [Administration → Storage](https://github.com/glowroot/glowroot/wiki/Administration-Storage).
* **Locked by another process:** embedded H2 is exclusive — one JVM per `data.dir`, or use `multi.dir` / unique `agent.id`, or Central.
* **H2 1.x → 2.x** (Glowroot ≤0.14.4 → ≥0.14.5): no in-place engine migrate — [[Embedded H2 upgrade]].
* **Hard kill / recover OOM:** stop the JVM; if H2 won’t recover, deleting the data directory loses history (no auto-heal).
* **No official CLI** to wipe H2 while the JVM is running — stop first, then remove data files if you accept data loss.
* Offline viewer: `java -Dglowroot.data.dir=… -jar glowroot.jar` against the same data directory.
* H2 credentials are effectively `sa` / empty password; there is no UI to change them.

## Central / Cassandra retention looks “wrong”

* Storage TTLs are applied as **Cassandra TTL on write**, not by changing table `default_time_to_live` (so `DESCRIBE TABLE` can look unchanged).
* Raising retention only affects **new** data; existing cells keep the TTL they were written with.
* After large TTL changes, use **Update TWCS window sizes** intentionally (can be heavy).
* Optional ops for old **rollup** data: `java -jar glowroot-central.jar delete-old-data <partialTable> <rollupLevel 0..3>` then Cassandra compaction — **does not** cover all trace tables. Full wipe: `truncate-all-data` (destructive).

## Central capacity / timeouts

* `RESOURCE_EXHAUSTED`, busy pool, write failures at QUORUM: usually Central↔Cassandra capacity or too much volume (agents, slow threshold) — size Cassandra and reduce capture pressure.
* Multi-node Central: see [Central Collector Cluster](https://github.com/glowroot/glowroot/wiki/Central-Collector-Cluster).
* Central on Windows is fine as Java; Cassandra is often happier on Linux / Docker / WSL.

## Still stuck?

* [[Choosing Embedded vs Central]] · [[Multiple JVMs and agent.id]] · [[HTTP API and export]] · [[What Glowroot does not do]]
* [GitHub Discussions](https://github.com/glowroot/glowroot/discussions)  
* [GitHub Issues](https://github.com/glowroot/glowroot/issues) for reproducible product bugs  
* Confirm you installed from [Releases](https://github.com/glowroot/glowroot/releases) (glowroot.org / third-party mirrors can lag)
