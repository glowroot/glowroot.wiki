Short list of **common expectations that are not product features** (today). Prefer [[Troubleshooting Tips]] for misconfig; open a Discussion/enhancement only if you want a product change.

## Naming / capture

* **No URL → transaction-name regex.** Servlet naming uses `requestURI` (etc.). Workarounds: [[Batch application instrumentation]] / custom Instrumentation, or the `Glowroot-Transaction-Name` request header where the servlet/HTTP plugins honor it.
* **No trace sampling percentage.** Aggregates already cover all traffic; lower the **slow threshold** if you want more stored traces.
* **Queries tab ≠ custom Instrumentation.** Queries come from JDBC (and similar) weaving of `java.sql.*`. Vert.x / reactive SQL clients often bypass that → empty Queries even if you added pointcuts. Detail: [[Plugin coverage gaps]].
* **Service Calls ≠ local `@Service` beans.** Outbound HTTP-ish plugins only — and not every client API (e.g. JDK `HttpClient`). Detail: [[Plugin coverage gaps]].
* **Gauges without Web** on non-Servlet stacks (Vert.x / custom Netty, …) — agent alive; HTTP transaction naming needs a weave or [[Instrumentation]]. Detail: [[Plugin coverage gaps]].
* **Errors tab ≠ `catalina.out` / full server log.** Errors are tied to **traced transactions**, not a second copy of every container log line.
* **No filter “exclude this logger name”** from traces while keeping the Logger plugin — it weaves broadly; disable the plugin or keep audit logs outside woven loggers.

## Control plane / ops

* **No “mute send to Central” without restart** (wishlist). Reduce volume in UI, fix network, or remove `-javaagent`.
* **No global “disable Errors capture” switch** — Logger plugin + Roles.
* **No cron / maintenance window to mute alerts.**
* **No agent↔Central authentication** built in — use network ACL / VPN / reverse proxy / HTTPS.
* **No HTTP proxy setting** on the agent for reaching Central — needs a reachable TCP/gRPC path.
* **Cannot turn off the UI listen port** as “disabled”; `port=0` means ephemeral. Use localhost bind or offline viewer patterns instead.

## Platform

* **No Java 6/7 agent** on current releases — **Java 8+** agent, **Java 17+** Central.
* **No Lambda / agentless** attach API.
* **Central requires Cassandra** — not “embedded JSON storage on the monitor host.”
* **No official embedded CLI** to delete H2 while the JVM is running — stop the process first.

## Integrations

* **No native Prometheus exporter** — see [[HTTP API and export]].
* **glowroot.org / demo** can show an old build — download from [GitHub Releases](https://github.com/glowroot/glowroot/releases).

## See also

* [[Plugin coverage gaps]] — empty Queries / Service Calls / WebFlux / async HTTP
* [[Plugins]] · [[Instrumentation]]
* [[Choosing Embedded vs Central]]
* [[HTTP API and export]]
* [[Troubleshooting Tips]]
* [Discussions](https://github.com/glowroot/glowroot/discussions)
