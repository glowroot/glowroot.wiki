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

## Cookbook — recipes and expected UI

Use these as starting patterns. Class/method names are examples — replace with your types.

### Recipe 1 — Batch / worker entry becomes a Transaction

**When:** A background job never appears under **Transactions** because there is no HTTP/Servlet entry.

**Rule idea:** On `com.example.jobs.ImportJob#run` → **start transaction** (type e.g. `Background`, name e.g. `import customers`).

**Expected UI:** A transaction name you can select; slow runs can produce a **Trace**. Breakdown shows time under that root.

**Avoid:** Starting a new top-level transaction for every tiny item inside a tight loop (see Volume).

### Recipe 2 — Timer on a hot private method

**When:** [[How to read a Trace]] / **Profile** points at `CustomerNormalizer.normalize`, but Breakdown has no useful band for it.

**Rule idea:** On that method → **timer** only (do **not** start a second transaction if you are already inside one).

**Expected UI:** A Breakdown timer for that method on the next Trace; counts become comparable across runs.

**Requires:** An active transaction already (HTTP plugin, Recipe 1, or similar). Timers outside a transaction do not produce useful breakdown bands.

### Recipe 3 — Trace entry for context, not a new Transaction

**When:** You need to see *which* batch item or message id ran inside an existing Trace timeline.

**Rule idea:** On `processOne(Item item)` → **trace entry** (optional timer). Capture a useful message template if the UI allows (e.g. item id).

**Expected UI:** Extra rows under **Entries** for that Trace; Breakdown may gain a timer if you enabled one.

**Avoid:** One top-level transaction per item unless you truly need separate transaction metrics (storage cost).

### Recipe 4 — Wrapper around an uncovered HTTP client

**When:** Outbound calls use a client [[Plugin coverage gaps]] does not weave (e.g. JDK `HttpClient`), so **Service Calls** stays empty.

**Rule idea:** On *your* facade `OutboundClient#get(String url)` → timer + trace entry (and keep a single outer transaction from the servlet/job).

**Expected UI:** Visibility in Breakdown / Entries for that wrapper. This still may **not** create a native **Service Calls** row the way covered HttpClient plugins do — you get *your* timer, not a full Service Calls inventory.

**Prefer:** A covered client when you need Service Calls semantics.

### Recipe 5 — Refine naming for an existing Plugin transaction

**When:** Servlet/Spring already starts a transaction, but the name is too coarse or noisy.

**Rule idea:** Prefer plugin properties / naming headers where documented; use Instrumentation mainly to add timers/entries, or see [[What Glowroot does not do]] for naming limits (no general URL→name regex).

**Expected UI:** Clearer dropdown names *only* if your rule actually sets the transaction name Glowroot stores — verify on a real Trace before alerting on that name.

## Volume

Too many **top-level** transactions (e.g. one per tiny loop item) increases storage and UI noise. Prefer: outer job = transaction, inner items = entries — or sample carefully.

## Common mistakes

* Custom Instrumentation **≠** **Queries** tab — Queries come from **Jdbc** (and similar) weaves ([[What Glowroot does not do]] · [[Plugin coverage gaps]]).
* Timers **outside** a transaction do not show useful breakdown bands — start or join a transaction first.
* Alerting on a transaction name that does not match what the rule actually sets.
* Expecting Instrumentation to replace disabling a noisy plugin — turn the plugin down/off, or narrow its properties, instead of stacking conflicting pointcuts.
* Expecting Instrumentation to list local `@Service` calls under **Service Calls** — Service Calls are outbound plugin captures only ([[Transaction tabs]] · [[How to read a Trace]]).

## See also

* [[How to read a Trace]] · [[Re-engineering a slow call]]
* [[Plugins]]
* [[Plugin coverage gaps]]
* [[Batch application instrumentation]]
* [[What Glowroot does not do]]
* [[Plugin and Pointcut basics]] — shipped plugin JARs (not UI rules)
* [[Choosing Embedded vs Central]]
