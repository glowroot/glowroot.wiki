Collected tips for adding `-javaagent:path/to/glowroot.jar` to your application server's JVM args.

* [JBoss EAP 7 / WildFly](#jboss-eap-7--wildfly)
* [Jetty 9 / 10+](#jetty-9--10)
* [Payara 5 / GlassFish](#payara-5--glassfish)
* [Tomcat 8 / 9 / 10 (Linux)](#tomcat-8--9--10-linux)
* [Tomcat 8 / 9 / 10 (Windows)](#tomcat-8--9--10-windows)
* [WebSphere](#websphere)
* [Open Liberty](#open-liberty)
* [Spring Boot](#spring-boot)

Also see [[Agent Installation (with Embedded Collector)]] and [[Agent Installation (for Central Collector)]].

# JBoss EAP 7 / WildFly

Same pattern applies to recent WildFly / EAP standalone and domain layouts (paths under `JBOSS_HOME` / `WILDFLY_HOME`).

## Standalone server

Add `-javaagent:path/to/glowroot.jar` to the existing `JAVA_OPTS` in `JBOSS_HOME/bin/standalone.conf` (Linux) or `JBOSS_HOME/bin/standalone.conf.bat` (Windows), e.g.

```
...
JAVA_OPTS=" -javaagent:path/to/glowroot.jar -Xms1303m -Xmx1303m ..."
...
```

## Domain server

Add `-javaagent:path/to/glowroot.jar` to `jvm-options` in `JBOSS_HOME/domain/configuration/host.xml`, e.g.

```
...
<jvms>
  <jvm name="default">
    <heap size="64m" max-size="256m"/>
    <jvm-options>
      <option value="-server"/>
      <option value="-javaagent:path/to/glowroot.jar"/>
      <option value="-XX:MetaspaceSize=96m"/>
      <option value="-XX:MaxMetaspaceSize=256m"/>
    </jvm-options>
  </jvm>
</jvms>
...
```

If you run multiple managed servers on one host, add a unique `glowroot.agent.id` under each server’s `system-properties`, e.g.

```
...
<servers>
  <server name="server-one" group="main-server-group">
    <system-properties>
      <property name="glowroot.agent.id" value="..."/>
    </system-properties>
  </server>
  <server name="server-two" group="main-server-group">
    <socket-bindings port-offset="150"/>
    <system-properties>
      <property name="glowroot.agent.id" value="..."/>
    </system-properties>
  </server>
</servers>
...
```

That unique `glowroot.agent.id` creates a subdirectory under the glowroot folder (each JVM needs its own local config and log). With Central, `glowroot.properties` is often shared, so the property overrides `agent.id` from that file. `glowroot.agent.rollup.id` can be set the same way per managed server.

## Module isolation (`GeneratedMethodMeta*`)

If you see `ClassNotFoundException` / `NoClassDefFoundError` for `GeneratedMethodMeta*` (or related weaving types), add:

```text
-Djboss.modules.system.pkgs=org.glowroot
```

Append `org.glowroot` if the property already exists. Do **not** put `glowroot.jar` inside the EAR. Details: [[Troubleshooting Tips]] · [#1112](https://github.com/glowroot/glowroot/issues/1112).

# Jetty 9 / 10+

## Jetty 9 (`start.ini`)

Add to `start.ini`:

```
--exec
-javaagent:path/to/glowroot.jar
```

## Jetty 10+ (`*.mod` / start.d)

Prefer a small custom module or an extra start file under `start.d/`, e.g. `start.d/glowroot.ini`:

```
--exec
-javaagent:path/to/glowroot.jar
```

Exact layout varies by distro; the important part is that `-javaagent:…` is passed to the **exec** JVM, not only as a Jetty XML property.

# Payara 5 / GlassFish

Add `-javaagent:path/to/glowroot.jar` to `jvm-options` in `glassfish/domains/domain1/config/domain.xml` (domain name may differ), e.g.

```
...
<java-config ...>
  <jvm-options>-javaagent:path/to/glowroot.jar</jvm-options>
  ...
</java-config>
...
```

# Tomcat 8 / 9 / 10 (Linux)

Package paths differ by version (`tomcat8`, `tomcat9`, `tomcat10`); the idea is the same.

## Installed via `apt` / `yum` / `dnf`

Use the distro config (examples):

* `/etc/tomcat8/tomcat8.conf`
* `/etc/tomcat9/tomcat9.conf`
* `/etc/tomcat10/tomcat10.conf`

or systemd drop-ins / `JAVA_OPTS` / `CATALINA_OPTS` as documented for your package. Add:

```
JAVA_OPTS="$JAVA_OPTS -javaagent:path/to/glowroot.jar"
```

(or the equivalent `CATALINA_OPTS` line if that is what the unit uses).

## Installed via download and unzip

Create or edit `$CATALINA_HOME/bin/setenv.sh`:

```
CATALINA_OPTS="$CATALINA_OPTS -javaagent:path/to/glowroot.jar"
```

Make it executable (`chmod +x setenv.sh`) if needed.

# Tomcat 8 / 9 / 10 (Windows)

## Command line

Create or edit `%CATALINA_HOME%\bin\setenv.bat`:

```
set CATALINA_OPTS=%CATALINA_OPTS% -javaagent:path/to/glowroot.jar
```

If you quote, place quotes like this:

```
set "CATALINA_OPTS=%CATALINA_OPTS% -javaagent:path/to/glowroot.jar"
```

## Windows service

Run the service manager (`tomcat8w.exe` / `tomcat9w.exe` / `tomcat10w.exe`), open the **Java** tab, and add `-javaagent:path/to/glowroot.jar` under **Java Options**.

# WebSphere

1. Open the Management Console.
2. Go to **Servers → Server Types → WebSphere application servers** and pick the server.
3. Open **Java and Process Management → Process definition → Java Virtual Machine**.
4. Add `-javaagent:path/to/glowroot.jar` to **Generic JVM arguments**.
5. Save and restart the application server.

# Open Liberty

Create (or edit) `jvm.options` in the server directory (e.g. `usr/servers/defaultServer`) and add:

```
-javaagent:path/to/glowroot/glowroot.jar
```

# Spring Boot

Put `-javaagent:path/to/glowroot.jar` **before** `-jar …`:

```
java -javaagent:path/to/glowroot.jar -jar myapp.jar
```

Arguments after `-jar myapp.jar` are passed to the application as program args, not as JVM options — so the agent must come first.
