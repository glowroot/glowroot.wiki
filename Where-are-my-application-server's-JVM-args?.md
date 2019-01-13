Collected tips for adding `-javaagent:path/to/glowroot.jar` to your application server's JVM args.


* [JBoss EAP 7](#jboss-eap-7)
* [Jetty 9](#jetty-9)
* [Payara 5](#payara-5)
* [Tomcat 8 (Linux)](#tomcat-8-linux)
* [Tomcat 8 (Windows)](#tomcat-8-windows)
* [WebSphere 8](#websphere-8)
* [OpenLiberty 18](#openliberty-18)
* [Spring Boot](#spring-boot)


# JBoss EAP 7

## Standalone server

Add `-javaagent:path/to/glowroot.jar` to the existing `JAVA_OPTS` environment variable in the file `JBOSS_HOME/bin/standalone.conf` (Linux) or `JBOSS_HOME/bin/standalone.conf.bat` (Windows), e.g.

<pre><code>    ...
    JAVA_OPTS="<b>-javaagent:path/to/glowroot.jar</b> -Xms1303m -Xmx1303m ..."
    ...
</code></pre>

## Domain server

Add `-javaagent:path/to/glowroot.jar` to the existing `jvm-options` in `JBOSS_HOME/domain/configuration/host.xml`, e.g.

<pre><code>    ...
    &lt;jvms&gt;
        &lt;jvm name="default"&gt;
            &lt;heap size="64m" max-size="256m"/&gt;
            &lt;jvm-options&gt;
                &lt;option value="-server"/&gt;
                <b>&lt;option value="-javaagent:path/to/glowroot.jar"/&gt;</b>
                &lt;option value="-XX:MetaspaceSize=96m"/&gt;
                &lt;option value="-XX:MaxMetaspaceSize=256m"/&gt;
            &lt;/jvm-options&gt;
        &lt;/jvm&gt;
    &lt;/jvms&gt;
    ...
</code></pre>

If you are running multiple managed servers on a single host, you will need to add `glowroot.agent.id` to the `system-properties` for each `server`, e.g.

<pre><code>    ...
    &lt;servers&gt;
        &lt;server name="server-one" group="main-server-group"&gt;
            <b>&lt;system-properties&gt;  
                &lt;property name="glowroot.agent.id" value="..."/&gt;  
            &lt;/system-properties&gt;</b>
        &lt;/server&gt;
        &lt;server name="server-two" group="main-server-group"&gt;
            &lt;socket-bindings port-offset="150"/&gt;
            <b>&lt;system-properties&gt;  
                &lt;property name="glowroot.agent.id" value="..."/&gt;  
            &lt;/system-properties&gt;</b>
        &lt;/server&gt;
    &lt;/servers&gt;
    ...
</code></pre>

The specified `glowroot.agent.id` value (which must be unique) is used to create a subdirectory under the glowroot directory, as each JVM process needs its own local glowroot config and local glowroot log file. Also, if reporting to the central collector, the `glowroot.properties` file is shared by the multiple managed servers, and so the specified `glowroot.agent.id` is needed to override the `agent.id` setting in that shared file. `glowroot.agent.rollup.id` can be similarly specified in the server's `system-properties` if you need to override the `agent.rollup.id` setting per managed server.


# Jetty 9

Add these lines to `start.ini`

```
--exec
-javaagent:path/to/glowroot.jar
```


# Payara 5

Add `-javaagent:path/to/glowroot.jar` to the existing `jvm-options` in `glassfish/domains/domain1/config/domain.xml`, e.g.

<pre><code>    ...
    &lt;java-config ...&gt;
        <b>&lt;jvm-options&gt;-javaagent:path/to/glowroot.jar&lt;/jvm-options&gt;</b>
        ...
    &lt;/java-config&gt;
    ...
</code></pre>


# Tomcat 8 (Linux)

## Tomcat installed via `apt-get` or `yum`

If you installed Tomcat via `apt-get` or `yum`, then you should have a file `/etc/tomcat8/tomcat8.conf`.  Add this line to the end of that file:

```
JAVA_OPTS="$JAVA_OPTS -javaagent:path/to/glowroot.jar"
```

## Tomcat installed via download and unzip

If you installed Tomcat via download and unzip from [https://tomcat.apache.org](https://tomcat.apache.org), then you should have a file `<tomcat>/bin/catalina.sh`.  Create a new file in the same directory named `<tomcat>/bin/setenv.sh` with the following content:

```
CATALINA_OPTS="$CATALINA_OPTS -javaagent:path/to/glowroot.jar"
```

If the file `<tomcat>/bin/setenv.sh` already exists, then modify that file and add `-javaagent:path/to/glowroot.jar` to `CATALINA_OPTS`.


# Tomcat 8 (Windows)

## Running Tomcat from the command line

You should have a file `<tomcat>/bin/catalina.bat`.  Create a new file in the same directory named `<tomcat>/bin/setenv.bat` with the following content:

```
set CATALINA_OPTS=%CATALINA_OPTS% -javaagent:path/to/glowroot.jar
```

Quotes are not necessary, but if you want to include them, the proper placement is:

```
set "CATALINA_OPTS=%CATALINA_OPTS% -javaagent:path/to/glowroot.jar"
```

If the file `<tomcat>/bin/setenv.bat` already exists, then modify that file and add `-javaagent:path/to/glowroot.jar` to `CATALINA_OPTS`.

## Running Tomcat as a Windows service

You should have a file `<tomcat>/bin/tomcat8w.exe`.  Run that executable and add `-javaagent:path/to/glowroot.jar` to the `Java Options` under the `Java` tab.


# WebSphere 8

Open Management Console
go to servers > WebSphere application servers > Application servers
chooose the appropiate application servers
click on : 
```
Java and Process Management > Process definition >  Java Virtual Machine
```
add 
```
-javaagent:path/to/glowroot.jar
```
in "Generic JVM arguments".

Then save and restart the application server.


# OpenLiberty 18

Create a new file `jvm.options` in the server directory (e.g. <openliberty>/usr/servers/defaultServer), and add this line:
```
-javaagent:path/to/glowroot/glowroot.jar
```


# Spring Boot

Add the JVM arg `-javaagent:path/to/glowroot.jar` somewhere before `-jar <myapp.jar>`, e.g.

```
java -javaagent:path/to/glowroot.jar -jar myapp.jar
```

(args placed after `-jar <myapp.jar>` are passed to the app as program args).