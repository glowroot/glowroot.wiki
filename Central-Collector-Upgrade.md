## Notes

* Upgrade the central collector before upgrading any agents.  The central collector supports agents from earlier versions.

## Upgrade central collector

1. Make a copy of your `glowroot-central.properties`

2. Stop your Glowroot server

3. Unzip the new `glowroot-central-<version>-dist.zip` on top of your existing `glowroot-central` folder (replacing the existing glowroot-central.jar, glowroot-central.properties, LICENSE and NOTICE files)

4. Merge your `glowroot-central.properties` into the new `glowroot-central.properties`

5. Re-start Glowroot Central
