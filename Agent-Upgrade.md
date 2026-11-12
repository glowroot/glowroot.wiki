## From 0.9.1 or newer

1. Stop the JVM that runs the agent.
2. Download the new agent zip from [GitHub Releases](https://github.com/glowroot/glowroot/releases) (`glowroot-<version>-dist.zip`).
3. Unzip **on top of** your existing glowroot folder (replace `glowroot.jar`, `LICENSE`, `NOTICE`, and `lib/*`). Keep your `config.json`, `admin.json`, `glowroot.properties`, and data/log dirs.
4. Start the JVM again.

There is **no** upgrade path from versions prior to **0.9.1**.

## Tips

* Prefer a **clean** current release (e.g. **0.14.8+**) over mixing jars from different builds — partial upgrades often show odd errors (`NoSuchMethodError`, weave/class-file issues).
* Agent requires **Java 8+**. Very old agents on modern JDKs (21+) can fail with unsupported class-file / ASM errors — upgrade the agent, don’t assume “no JDK 21 support.”
* **0.14.8+:** if probes used `GET /health` for Cassandra/H2 readiness, switch to `/readiness` or `/ready` — [[Health endpoints]].
* If you also run **Central**, upgrade Central **before** agents ([[Central Collector Upgrade]]).
* Use the Releases **`*-dist.zip`**, not a jar from `agent/shaded/…`.

## See also

* [[What's new]]
* [[Agent Installation (with Embedded Collector)]]
* [[Agent Installation (for Central Collector)]]
* [[Troubleshooting Tips]]
