## Table of contents

* [Central collector configuration](#central-collector-configuration)
  * [Option 1: Using TCP for discovery and communication](#option-1-using-tcp-for-discovery-and-communication)
  * [Option 2: Using UDP for discovery and communication](#option-2-using-udp-for-discovery-and-communication)
  * [Option 3: Custom jgroups configuration](#option-3-custom-jgroups-configuration)
  * [For glowroot-central version 0.14 and above](#for-glowroot-central-version-014-and-above)
* [Load balancing for the UI](#load-balancing-for-the-ui)
* [Load balancing for the agents](#load-balancing-for-the-agents)
  * [Option 1: Client side load balancing (if using gRPC over HTTP)](#option-1-client-side-load-balancing-if-using-grpc-over-http)
  * [Option 2: Client side load balancing (if using gRPC over HTTPS)](#option-2-client-side-load-balancing-if-using-grpc-over-https)
  * [Option 3: Proxy load balancing (server-side load balancing)](#option-3-proxy-load-balancing-server-side-load-balancing)

## Central collector configuration

The central collector uses [jgroups](http://www.jgroups.org) to coordinate communication across multiple collector nodes (e.g. for session replication and cache invalidation).

You configure jgroups in `glowroot-central.properties`.

Starting from glowroot-central version 0.14 or above, please have a look at this section too.

### Option 1: Using TCP for discovery and communication

Assuming your nodes are `glowroot1` and `glowroot2`:

on glowroot1:

```
jgroups.configurationFile=jgroups-tcp.xml
jgroups.localAddress=glowroot1
jgroups.localPort=7800
jgroups.initialNodes=glowroot1:7800,glowroot2:7800
jgroups.password=
```

on glowroot2:

```
jgroups.configurationFile=jgroups-tcp.xml
jgroups.localAddress=glowroot2
jgroups.localPort=7800
jgroups.initialNodes=glowroot1:7800,glowroot2:7800
jgroups.password=
```

`jgroups.password` is required and can be set to any text. It is used by the glowroot central nodes to authenticate with one another and prevent rogue nodes from joining the cluster.

### Option 2: Using UDP for discovery and communication

On all nodes:

```
jgroups.configurationFile=jgroups-udp.xml
jgroups.multicastAddress=228.6.7.8
jgroups.multicastPort=46655
jgroups.password=
```

`jgroups.password` is required and can be set to any text. It is used by the glowroot central nodes to authenticate with one another and prevent rogue nodes from joining the cluster.

### Option 3: Custom jgroups configuration

For more control, the `jgroups.configurationFile` property can point to your own jgroups configuration file (under your `glowroot-central` directory). See the [JGroups documentation](http://www.jgroups.org/manual4/index.html#_transport_protocols) for details on the jgroups configuration file format, and see the glowroot provided jgroups configuration files used above, [jgroups-tcp.xml](https://github.com/glowroot/glowroot/blob/v0.14.6/central/src/main/resources/jgroups-tcp.xml) and [jgroups-udp.xml](https://github.com/glowroot/glowroot/blob/v0.14.6/central/src/main/resources/jgroups-udp.xml).

### For glowroot-central version 0.14 and above

Starting with version 0.14, the property `jgroups.password` have been removed. Instead of using a password, the jgroups is now secured using a symmetric key stored in a java keystore. 

To generate such a key, you can use the command below:

`keytool -genseckey -alias mykey -keypass changeitagain -storepass changeit -keyalg AES -keysize 256 -keystore jgroups.keystore -storetype JCEKS`

Then, to use this symmetric key, glowroot-central.properties must define these entries:

```
jgroups.symEncryptAlgorithm=AES/CBC/PKCS5Padding
jgroups.symEncryptKeystoreName=/path/to/jgroups.keystore
jgroups.symEncryptKeystorePassword=changeit
jgroups.symEncryptKeyAlias=mykey
jgroups.symEncryptKeyPassword=changeitagain
```

### For glowroot-central version 0.14.1 and above

Starting with version 0.14.1, the keystore has to be stored in format PKCS12. So to generate the key for glowroot 0.14.1+, the command is:

```
keytool -genseckey -alias mykey -keypass changeitagain -storepass changeit -keyalg AES -keysize 256 -keystore jgroups.keystore -storetype PKCS12
```


If you already have a keystore in JCEKS format, you can convert it to PKCS12 using this command:
```
keytool -importkeystore -srckeystore jgroups.keystore -srcstoretype JCEKS -deststoretype PKCS12 -destkeystore keystore.p12 
```

## Load balancing for the UI

Pretty much any load balancing configuration should work, as there is minimal server-side session state which is replicated via the jgroups configuration above.

## Load balancing for the agents

### Option 1: Client side load balancing (if using gRPC over HTTP)

`collector.address` in the `glowroot.properties` file must be set to `http://hostname1:port1,http://hostname2:port2,...` in order to perform client side load balancing across the cluster.

### Option 2: Client side load balancing (if using gRPC over HTTPS)

`collector.address` in the `glowroot.properties` file must be set to `https://hostname1:port1,https://hostname2:port2,...` in order to perform client side load balancing across the cluster.

Also, all of the central collector certificates used for gRPC must have the same [Common Name](https://en.wikipedia.org/wiki/Public_key_certificate#TLS.2FSSL_server_certificate), and `collector.authority` in the `glowroot.properties` file must be set to this Common Name.

### Option 3: Proxy load balancing (server-side load balancing)

TODO (see https://grpc.io/blog/loadbalancing)
