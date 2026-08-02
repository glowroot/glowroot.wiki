Glowroot’s UI is an Angular app on top of JSON endpoints under **`/backend/…`**. There is **no** separate public SDK, **no** native Prometheus exporter, and **H2 / Cassandra are not supported integration APIs**.

## Auth

If anonymous access is disabled, obtain a **session cookie** first:

```bash
curl -c cookies.txt -H "Content-Type: application/json" \
  -d "{\"username\":\"admin\",\"password\":\"…\"}" \
  http://localhost:4000/backend/login
```

Then reuse the cookie on later calls (`curl -b cookies.txt …`). **HTTP Basic auth is not** how the UI API works.

Default installs may allow anonymous UI access until you configure Users / Roles.

## Calling the API

* Same host/port as the UI (embedded or Central), path prefix `/backend/…`.
* Prefer the same endpoints the UI uses (browser Network tab is the practical catalog).
* Traces: prefer `/backend/trace/…` over digging in Cassandra (`*_slow_point` tables are indices; detail is protobuf — see Central DAO internals if you must).

Example shape (after login):

```bash
curl -b cookies.txt "http://localhost:4000/backend/…"
```

Exact paths and query params change with UI features — treat the live UI as source of truth for your version.

## What this is not

* **Not** a Prometheus/Grafana plug-in — scrape `/backend` yourself or write a custom Collector.
* **Not** “point BI at H2/Cassandra” — schema and blobs are internal.
* **Not** agent→Central over the UI port — agents use **gRPC** (`collector.address`, default **8181**). See [[Troubleshooting Tips]].

## See also

* [[What Glowroot does not do]]
* [[Troubleshooting Tips]]
* [GitHub Discussions](https://github.com/glowroot/glowroot/discussions)
