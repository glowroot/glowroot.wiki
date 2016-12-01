Tips for adding `-javaagent:path/to/glowroot.jar` to your application server's JVM args.

## Jetty 9.x

Add these lines to `start.ini`

```
--exec
-javaagent:/path/to/glowroot/glowroot.jar
```

## TODO

Tips for

* Tomcat
* TomEE
* JBoss EAP
* Wildfly
* Jetty (other versions)
* Glassfish
