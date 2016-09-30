## Notes

* Upgrade the central collector before upgrading any agents.  The central collector supports agents from earlier versions.

## Upgrade central collector

1. Make a copy of your `glowroot-server.properties`

2. Stop your Glowroot server

3. Unzip the new `glowroot-server-<version>-dist.zip` on top of your existing `glowroot-server` folder (replacing the existing glowroot-server.jar, glowroot-server.properties, LICENSE and NOTICE files)

4. Merge your `glowroot-server.properties` into the new `glowroot-server.properties`

5. Re-start your Glowroot server
