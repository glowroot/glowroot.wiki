## Notes

* Upgrade the central collector before upgrading any agents.  The central collector supports agents from earlier versions.

## Upgrade central collector

1. Make a copy of your `glowroot-central.properties`

2. Stop Glowroot Central

3. Unzip the new `glowroot-central-<version>-dist.zip` on top of your existing `glowroot-central` folder (replacing the existing glowroot-central.jar, glowroot-central.properties, LICENSE and NOTICE files)

4. Merge your `glowroot-central.properties` into the new `glowroot-central.properties`

5. Re-start Glowroot Central

6. Upgrades sometimes create and drop temporary tables which leaves behind Cassandra table snapshots (Cassandra does this for safety). After confirming successful upgrade, you may want to reclaim disk space by running `nodetool clearsnapshot <keyspace>`.

## Central Cluster?

Some central upgrades perform schema changes on the Cassandra database the first time the new version is started up. Because of this, it is safest to stop all nodes, then start one node and let it update the schema. Once the UI is available for the first node, it is safe to start the remaining nodes.