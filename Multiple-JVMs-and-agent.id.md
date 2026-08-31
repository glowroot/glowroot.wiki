One Glowroot agent **per JVM**. Shared install directories need unique identity (and usually unique writable state).

## Rules of thumb

* **Unique `agent.id` per JVM** (Central and Embedded).
* Embedded H2 is **exclusive**: two JVMs on the same `data.dir` → “Locked by another process”.
* One shared `glowroot.jar` on disk is fine; **config / data / logs** must not collide.

## Embedded: several JVMs on one host

In `glowroot.properties` next to the jar:

```properties
multi.dir=true
```

Give each JVM a unique id:

```text
-Dglowroot.agent.id=app-a
```

Each agent gets its own subdirectory under the glowroot folder (config + data). Each also needs its **own UI port** (Configuration → Web or that agent’s `admin.json`).

Alternatively set separate `data.dir` / `conf.dir` / `log.dir` per JVM — see [[Agent Installation (with Embedded Collector)]].

## Central: fleets and Kubernetes

In agent `glowroot.properties`:

```properties
agent.id=my-service::pod-a
collector.address=http://glowroot-central:8181
```

* Full `agent.id` must be unique across all agents talking to that Central.
* Roll up a cluster with a rollup prefix, e.g. `My App::instance-1` — see [[Agent Installation (for Central Collector)]].
* In K8s: `collector.address` = Central **Service DNS + gRPC port** from the **app** pod (not `localhost` inside the app container). Unique `agent.id` per pod; group with `App::pod` style ids.

`-Dglowroot.agent.id=…` overrides `agent.id` from the properties file (useful when the file is shared).

## Shared library / image

* Bake or mount one agent dist; set `agent.id` (and dirs / `multi.dir`) per process.
* There is **no** bulk installer and **no** auto-attach Maven — copy + `-javaagent` + your config management.

## See also

* [[Choosing Embedded vs Central]]
* [[Agent Installation (with Embedded Collector)]]
* [[Agent Installation (for Central Collector)]]
* [[Kubernetes]]
* [[Troubleshooting Tips]]
