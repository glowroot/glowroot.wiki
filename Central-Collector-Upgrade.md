## Notes

* Upgrade the **central collector before** any agents. Central accepts agents from earlier versions.
* Current Central needs **Java 17+**. Agents can stay on **Java 8+**.
* Download from [GitHub Releases](https://github.com/glowroot/glowroot/releases) (`glowroot-central-<version>-dist.zip`).

## Upgrade the central collector (single node)

1. Copy your `glowroot-central.properties` (and any custom `datastax-driver.conf` / TLS / jgroups keystore paths) to a safe place.
2. Stop the Glowroot central collector.
3. Unzip the new `glowroot-central-<version>-dist.zip` on top of the existing `glowroot-central` folder (replace `glowroot-central.jar`, default `glowroot-central.properties`, `LICENSE`, `NOTICE`, `lib/` as shipped).
4. **Merge** your saved settings into the **new** `glowroot-central.properties` (new releases add properties — don’t blindly overwrite with only the old file).
5. Re-start Central; wait until the UI responds.
6. Upgrades may create/drop temporary Cassandra tables and leave **snapshots**. After a successful upgrade, reclaim disk with:
   `nodetool clearsnapshot <keyspace>`
   (default keyspace is often `glowroot`).

If schema upgrade fails with Cassandra assertion/contact errors, fix `cassandra.contactPoints` / datacenter / cluster health first (Cassandra **3.11+** is a safer baseline), then retry.

## Central collector cluster

Some upgrades change the Cassandra schema on first start of the new version. Also, intra-cluster libraries (e.g. Infinispan / JGroups) may require a clean cluster join.

1. Stop **all** Central nodes.
2. Start **one** node; wait until schema upgrade finishes and the UI is up.
3. Start the remaining nodes.

JGroups encrypt / keystore notes: [[Central Collector Cluster]].

## After upgrade

* Re-check Administration → Storage TTLs if you rely on retention ([[Administration-Storage]]).
* **0.14.8+:** if probes use `GET /health` for Cassandra readiness, switch to `/readiness` or `/ready` (`/health` is liveness only). See [[docs/health-endpoints.md]] in the repo / release notes.
* Roll out agent upgrades only after Central is healthy.

## See also

* [[What's new]]
* [[Central Collector Installation]]
* [[Troubleshooting Tips]]
