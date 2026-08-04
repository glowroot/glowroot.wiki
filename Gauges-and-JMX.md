Glowroot exposes JVM and custom JMX metrics in two related places. They answer different questions: **trends over time** vs **what is true right now**.

## Configuration → Gauges

**Configuration → Gauges** defines which MBean attributes are collected on an interval and stored as **historical time series**. Those series appear on **JVM → Gauges** charts (and related dashboard views) for the selected agent and time range.

Typical uses:

- Heap and non-heap memory pools
- GC counters
- Custom application MBeans you register at startup

Add an object name pattern and attribute; after save, new points appear on the next collection cycle. Collection is per agent — on Central, select the leaf agent first ([[Agents and rollups]]).

## JVM → MBean tree (live browse)

Under **JVM**, the **MBean tree** is a **live** JMX browser for the connected agent. It reflects the current MBean server state: object names, attributes, and operations available at query time.

Use this to discover object names before adding them to **Configuration → Gauges**, or to inspect a value once without waiting for chart history.

Live browse does **not** by itself create historical charts — you still need a gauge definition for trending.

## Capabilities page

The agent **Capabilities** view (linked from JVM / agent status areas) summarizes optional collectors: e.g. **thread CPU**, availability of JMX, and other features that depend on JVM version and permissions. If a gauge or JVM chart is empty, check Capabilities for disabled or unsupported probes before debugging MBean names.

## Relationship to transactions

Gauges are **JVM-scoped**, not tied to [[Transaction tabs]] or slow traces. They complement APM data when diagnosing memory, GC, or pool exhaustion alongside slow requests.

## See also

- [[Agents and rollups]] — pick the correct JVM on Central
- [[Choosing Embedded vs Central]] — where gauge data is stored
- [[Transaction configuration]] — separate from JVM gauge collection
