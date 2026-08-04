How to **add or change shipped instrumentation** in the Glowroot tree.  
Operators configuring the UI: use [[Plugins]] and [[Instrumentation]] instead.

## Mental model

A **plugin** is a small JAR under `agent/plugins/<name>-plugin/` that:

1. Declares metadata in `src/main/resources/META-INF/glowroot.plugin.json` (`id`, `name`, optional `properties`, list of **aspect** class names).
2. Implements **aspect** classes with nested types annotated `@Pointcut` that advise matching methods (`@OnBefore` / `@OnReturn` / `@OnThrow` / `@IsEnabled`, ...).
3. Calls **plugin-api** types (`ThreadContext`, `TraceEntry`, `Timer`, `QueryEntry`, `MessageSupplier`, ...) to start transactions, timers, queries, or service-call entries.

The agent weaver loads those aspects and rewrites application bytecode at class load / retransform time. Capture still runs in the **app JVM** whether you use embedded or Central ([[Agent data path]]).

## Layout (copy an existing plugin)

| Piece | Where |
| --- | --- |
| Maven module | `agent/plugins/<id>-plugin/pom.xml` (wired from the plugins reactor / parent) |
| Descriptor | `.../src/main/resources/META-INF/glowroot.plugin.json` |
| Aspects | `.../src/main/java/org/glowroot/agent/plugin/<...>/...Aspect.java` |
| IT | `.../src/test/java/.../*IT.java` via `agent/it-harness` |

Good small references: **jdbc-plugin** (queries), **servlet-plugin** / **jakarta-servlet-plugin** (HTTP transactions), **http-client-plugin** (outbound Service Calls), **executor-plugin** (async context).

## `glowroot.plugin.json`

Minimum shape:

```json
{
  "name": "Example Plugin",
  "id": "example",
  "aspects": [
    "org.glowroot.agent.plugin.example.ExampleAspect"
  ]
}
```

* **`id`** — stable key in Configuration → Plugins and in config JSON.
* **`properties`** — optional UI-tunable booleans / lists / strings (see jdbc / servlet descriptors).
* **`collocate`** — some plugins set this so advice classes stay with the shaded agent (see http-client).

The UI only lists plugins whose JARs are actually on the agent classpath for that build.

## `@Pointcut` (short)

Declared on a **nested static class** inside an aspect. Important attributes:

* **`className`** / **`classAnnotation`** / **`superTypeRestriction`** / **`subTypeRestriction`** — what types match (`*` / `|` shortcuts, or `/regex/`).
* **`methodName`** — use `"<init>"` for constructors; patterns never match constructors.
* **`methodParameterTypes`** — overload disambiguation (empty `{}` = no-arg).
* **`nestingGroup`** — suppress nested duplicate capture for the same logical library (e.g. `"http-client"`, `"jdbc"`).

Advice methods use plugin-api bind annotations (`@BindReceiver`, `@BindParameter`, `@BindTraveler`, ...) and lifecycle annotations (`@OnBefore`, `@OnReturn`, `@OnThrow`, `@IsEnabled`).

API source of truth: `agent/plugin-api/.../weaving/Pointcut.java` and siblings.

## Capture APIs (pick the right one)

| Goal | Typical API | Shows up as |
| --- | --- | --- |
| Top-level request / job | `ThreadContext.startTransaction(...)` (via helpers in existing aspects) | Transactions charts / dropdown |
| Timer band inside a txn | `startTimer` / timer travelers | Breakdown |
| SQL | query entry helpers in **jdbc** | **Queries** tab |
| Outbound HTTP / similar | `startServiceCallEntry` / async variants | **Service Calls** |
| Detail line on a trace | `startTraceEntry` / markers | Trace entries |

Custom **Configuration → Instrumentation** rules are a parallel path (config JSON, not a plugin JAR). Prefer a plugin when the weave should ship with Glowroot for everyone; prefer UI Instrumentation for one app’s private classes ([[Instrumentation]]).

## Common mistakes

* Expecting a new `@Pointcut` to fill the **Queries** tab — only JDBC-style weaves of `java.sql.*` (etc.) do that ([[Plugin coverage gaps]]).
* Weaving a framework entry that never runs on the request thread and forgetting **Executor** / aux context — async work detaches.
* Matching the wrong servlet stack (`javax.*` vs `jakarta.*`) — two different plugins.
* Adding heavy advice on hot `equals`/`hashCode`/logging paths — overhead shows up as agent cost, not “more useful traces.”
* Forgetting an IT under `it-harness` — weave bugs often only show with `-javaagent` mode.

## Where to look

* `agent/plugin-api/src/main/java/org/glowroot/agent/plugin/api/weaving/Pointcut.java`
* `agent/plugins/jdbc-plugin/` (descriptor + `StatementAspect`)
* `agent/plugins/http-client-plugin/` (many client variants in one plugin)
* `agent/it-harness/`
* [[Agent data path]] · [[Embedded vs Central in code]] · [[Plugin coverage gaps]]

## See also

* [[For contributors]]
* [[Plugins]] (operator view)
* [[Instrumentation]] (UI custom pointcuts)
* [[What Glowroot does not do]]
