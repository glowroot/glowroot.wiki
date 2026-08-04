Shipped **plugins** are bundled bytecode advice (`agent/plugins/*`). They turn common frameworks (Servlet, JDBC, …) into transactions, timers, queries, and errors **without** writing custom pointcuts.

UI: **Configuration → Plugins**.

## Embedded vs Central

Capture always runs inside the **application JVM** (the agent). Plugin config is **agent config**.

| Mode | Where you edit |
| --- | --- |
| **Embedded** | Same UI as the app (`http://localhost:4000` by default) → Configuration → Plugins |
| **Central** | Open the **agent** (needs config edit permission) → Configuration → Plugins |

Central does **not** run a second plugin engine for your app traffic. See [[Choosing Embedded vs Central]].

## Enable / disable

Each plugin can be turned off. Typical fallout:

* **Jdbc** off → **Queries** tab stays empty (custom [[Instrumentation]] does not replace it).
* **Logger** off → far fewer log-driven events on the **Errors** tab (Errors are still not a full `catalina.out` mirror — [[What Glowroot does not do]]).
* **Servlet** / **Jakarta Servlet** off → weaker HTTP transaction naming / request attributes unless something else starts transactions (Spring, JAX-RS, custom Instrumentation, …).
* **Executor** off → async work may **detach** from the parent trace (broken context across thread pools).

## Properties (examples)

Open a plugin in the UI for the full list. High-traffic examples:

* **Servlet / Jakarta Servlet** — session user attribute, capture/mask request parameters and headers, treat 4xx as trace errors.
* **Jdbc** — bind-parameter include/exclude regexes, ResultSet navigation timing, connection-pool leak capture, stack-trace threshold.
* **Logger** — whether error/warn log lines (with/without throwable) mark the trace as an error.

## Shipped plugins

| Name | id | Captures |
| --- | --- | --- |
| Camel Plugin | `camel` | Apache Camel route / exchange work |
| Cassandra Plugin | `cassandra` | DataStax Cassandra driver calls |
| EJB Plugin | `ejb` | EJB business method invocations |
| Elasticsearch Plugin | `elasticsearch` | Elasticsearch client requests |
| Executor Plugin | `executor` | Async handoff (`Executor` / `Runnable` / `Callable`) so work stays in the parent trace |
| Grails Plugin | `grails` | Grails controllers |
| Hibernate Plugin | `hibernate` | Hibernate session / query activity |
| HTTP Client Plugin | `http-client` | Outbound HTTP client calls (Service Calls) |
| Jakarta Servlet Plugin | `jakartaservlet` | Jakarta Servlet HTTP requests (transaction naming, headers, session attrs) |
| Java HTTP Server Plugin | `java-http-server` | `com.sun.net.httpserver` exchanges |
| JAX-RS Plugin | `jaxrs` | JAX-RS resource methods |
| JAX-WS Plugin | `jaxws` | JAX-WS endpoint methods |
| Jdbc Plugin | `jdbc` | JDBC / `java.sql.*` → **Queries** tab and SQL timers |
| JMS Plugin | `jms` | JMS send / receive |
| JSF Plugin | `jsf` | JSF lifecycle / views |
| JSP Plugin | `jsp` | JSP compilation / service |
| Kafka Plugin | `kafka` | Kafka produce / consume |
| Logger Plugin | `logger` | Logging frameworks → often **Errors** tab events |
| Mail Plugin | `mail` | JavaMail send |
| MongoDB Plugin | `mongodb` | MongoDB driver commands |
| Netty Plugin | `netty` | Netty channel / pipeline |
| Play Plugin | `play` | Play Framework actions |
| Quartz Plugin | `quartz` | Quartz job execution |
| Redis Plugin | `redis` | Redis / Jedis commands |
| Servlet Plugin | `servlet` | `javax.servlet` HTTP requests (transaction naming, headers, session attrs) |
| Spring Plugin | `spring` | Spring MVC / Web controllers |
| Struts Plugin | `struts` | Struts actions |

Ids match `glowroot.plugin.json`. Your build may omit a plugin jar; the UI lists what is actually loaded.

## Common mistakes

* Expecting the **Queries** tab from custom Instrumentation alone — needs **Jdbc** (or similar SQL weaves), not a random pointcut — [[Plugin coverage gaps]].
* Using **Logger** as a full application log viewer — it annotates **traced** work; it is not a second copy of every container log line.
* Mixing **Servlet** vs **Jakarta Servlet** — pick the plugin that matches your stack (`javax.*` vs `jakarta.*`).
* Disabling **Executor** to “reduce noise” and then wondering why async traces look empty.
* Assuming **every** HTTP client appears under Service Calls — see [[Plugin coverage gaps]] (JDK `HttpClient`, some async overloads).

## See also

* [[Instrumentation]] — custom UI pointcuts
* [[Plugin coverage gaps]] — empty tabs / unwoven stacks
* [[Batch application instrumentation]] — jobs / workers
* [[What Glowroot does not do]]
* [[Plugin and Pointcut basics]] — writing / changing plugin code
* [[For contributors]]
