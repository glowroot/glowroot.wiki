**Instrumentation** is the UI for **custom** pointcuts stored in agent config. Use it when shipped [[Plugins]] do not cover your classes (private APIs, batch entry points, odd frameworks).

UI: **Configuration → Instrumentation**.

This is **not** the same as writing a new plugin JAR. For batch / worker patterns, also read [[Batch application instrumentation]].

## Embedded vs Central

Same as plugins: config is **per agent**.

| Mode | Where you edit |
| --- | --- |
| **Embedded** | Local UI → Configuration → Instrumentation |
| **Central** | Select the agent → Configuration → Instrumentation |

## Mental model

Each rule roughly says: **when this method runs**, do one or more of:

* Start / name a **transaction** (type + name — drives charts and the transaction dropdown)
* Record a **timer** (breakdown colors — only useful **inside** an active transaction)
* Add a **trace entry** (detail on the trace timeline)

### Already inside a transaction?

By default, starting a transaction while already inside another often becomes a **nested trace entry**, not a second top-level transaction. For “one message / one item” visibility, configure the rule as a **new transaction** when called inside another transaction (see the Batch page for volume trade-offs).

## Plugins vs Instrumentation

| Need | Prefer |
| --- | --- |
| Servlet / JDBC / Spring / Kafka / … | [[Plugins]] (usually already on) |
| Private service method as a transaction | **Instrumentation** |
| Quartz / JMS / Kafka job shaping | Plugin first; Instrumentation to refine naming / nesting |
| Batch worker without HTTP | [[Batch application instrumentation]] + Instrumentation |

## Volume

Too many **top-level** transactions (e.g. one per tiny loop item) increases storage and UI noise. Prefer: outer job = transaction, inner items = entries — or sample carefully.

## Common mistakes

* Custom Instrumentation **≠** **Queries** tab — Queries come from **Jdbc** (and similar) weaves ([[What Glowroot does not do]] · [[Plugin coverage gaps]]).
* Timers **outside** a transaction do not show useful breakdown bands — start or join a transaction first.
* Alerting on a transaction name that does not match what the rule actually sets.
* Expecting Instrumentation to replace disabling a noisy plugin — turn the plugin down/off, or narrow its properties, instead of stacking conflicting pointcuts.

## See also

* [[Plugins]]
* [[Plugin coverage gaps]]
* [[Batch application instrumentation]]
* [[What Glowroot does not do]]
* [[Plugin and Pointcut basics]] — shipped plugin JARs (not UI rules)
* [[Choosing Embedded vs Central]]
