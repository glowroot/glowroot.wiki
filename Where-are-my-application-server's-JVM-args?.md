Tips for adding `-javaagent:path/to/glowroot.jar` to your application server's JVM args.

## Jetty 9.x

Add these lines to `start.ini`

```
--exec
-javaagent:/path/to/glowroot/glowroot.jar
```
# WebSphere 8 +
Open Management Console
go to servers > WebSphere application servers > Application servers
chooose the appropiate application servers
click on : 
```
Java and Process Management > Process definition >  Java Virtual Machine
```
add 
```
-javaagent:path/to/glowroot.jar in "Generic JVM arguments " 
```
save and restart the application server. 


## TODO

Tips for

* Tomcat
* TomEE
* JBoss EAP
* Wildfly
* Jetty (other versions)
* Glassfish
