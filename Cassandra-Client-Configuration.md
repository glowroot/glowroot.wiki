Starting with Glowroot **0.14.2**, the Cassandra Java driver is configured with a Typesafe/HOCON file named `datastax-driver.conf`.

Set an absolute path in `glowroot-central.properties` if you want a custom file:

```properties
# default is datastax-driver.conf (from the Central classpath / dist)
cassandra.configurationFile=/etc/glowroot/datastax-driver.conf
```

If the property is blank / default, Central uses the bundled `datastax-driver.conf`.

The file must follow the official DataStax / Apache Cassandra Java driver configuration reference, e.g.:

https://apache.github.io/cassandra-java-driver/4.19.0/manual/core/configuration/reference/

## Default content (current Central)

This matches the defaults shipped with recent glowroot-central builds (pool / throttler values may change by release — always compare with the `datastax-driver.conf` inside **your** dist):

```hocon
# https://apache.github.io/cassandra-java-driver/4.19.0/core/configuration/#configuration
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
      local.size = 8
      remote.size = 1
    }
    max-requests-per-connection = 4096
  }
  advanced.request.warn-if-set-keyspace = false
  advanced.throttler {
    class = ConcurrencyLimitingRequestThrottler
    max-concurrent-requests = 10000
    max-queue-size = 100000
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
    }
    web {
      basic.request.timeout = 20 seconds
    }
  }
}
```

## Profiles

| Profile | Used for |
| --- | --- |
| **slow** | Schema upgrade / heavy work at Central startup |
| **collector** | Inserts from agents |
| **rollup** | Background rollups and alerts |
| **web** | UI / backend queries |

Override by placing your own `datastax-driver.conf` and pointing `cassandra.configurationFile` at it. Tune timeouts and pool sizes if you see Cassandra timeouts or `RESOURCE_EXHAUSTED` under load ([[Troubleshooting Tips]]).

Contact points, keyspace, SSL, Cosmos port, etc. stay in `glowroot-central.properties` — see [[Central Collector Installation]].
