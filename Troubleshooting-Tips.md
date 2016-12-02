## Agent is not connecting to central?

* Check that `collector.port` in the agent's `glowroot.properties` matches `grpc.port` in `glowroot-central.properties`
* Check that firewall is not blocking access from the agent box to `grpc.port` on the central box
* Check that the user account that runs the JVM has write access to the glowroot folder
