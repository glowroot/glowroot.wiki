# Cassandra Client Configuration

Starting with glowroot 0.14.2, the cassandra client must be configured using a file named `datastax-driver.conf`.
The absolute path of this file can be specified in the glowroot-central.properties like the example below:

```
# default is datastax-driver.conf
cassandra.configurationFile=/etc/glowroot/datastax-driver.conf
```

If this property can be left blank, the default `datastax-driver.conf` present in the classpath will be used.

The content of this file must be comply with the official datastax cassandra driver. The documentation can be found here:

https://docs.datastax.com/en/developer/java-driver/4.17/manual/core/configuration/reference/

Here is the default content of this file for glowroot-central:

```
datastax-java-driver {
  advanced.protocol.version = V4
  basic.request {
    default-idempotence = true
    consistency = LOCAL_QUORUM
    serial-consistency = LOCAL_SERIAL
  }
  advanced.reconnection-policy.class = ConstantReconnectionPolicy
  advanced.reconnection-policy.base-delay = 1 second
  advanced.connection {
    pool {
      local.size = 2
      remote.size = 1
    }
    max-requests-per-connection = 1024
  }
  advanced.request.warn-if-set-keyspace = false
  advanced.throttler {
    class = RateLimitingRequestThrottler
    max-requests-per-second = 10000
    max-queue-size = 10000
    drain-interval = 10 milliseconds
  }
  advanced.timestamp-generator.class = ServerSideTimestampGenerator
  profiles {
    slow {
      basic.request.timeout = 300 seconds
    }
    collector {
      basic.request.timeout = 30 seconds
    }
    rollup {
      basic.request.timeout = 20 seconds
    },
    web {
      basic.request.timeout = 20 seconds
    }
  }
}
```

Four profiles are defined:

* **slow**: used for schema upgrade during glowroot startup;
* **collector**: used to insert the data coming from agents in cassandra;
* **rollup**: used by background threads to compute various metrics and alerts;
* **web**: used to execute queries coming from the web ui of glowroot

Each of these profiles can be now customized by redefining `datastax-driver.conf`.



