## Requirements

* Java 6+

## Installation

1. Download and unzip [glowroot-0.9.10-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.9.10/glowroot-0.9.10-dist.zip)
2. Add `-javaagent:path/to/glowroot.jar` to your JVM args [[where are my application server's JVM args?](https://github.com/glowroot/glowroot/wiki/Where-are-my-application-server's-JVM-args%3F)]
3. Check that the user account that runs the JVM has write access to the glowroot folder
4. Start your application
5. Point your browser to `http://localhost:4000`

## Optional post-installation steps:

* By default, the Glowroot UI binds to `127.0.0.1` and is only accessible from localhost. If you wish to access the Glowroot UI from remote machines, change the bind address to `0.0.0.0` under Glowroot UI > Configuration > Web. Alternatively, the bind address can be changed directly in `admin.json` (in the same directory as `glowroot.jar`) after this file is created on first startup.
* The port that the Glowroot UI listens on can be configured under Glowroot UI > Configuration > Web. Alternatively, the port can be changed directly in `admin.json` (in the same directory as `glowroot.jar`) after this file is created on first startup.
* Authentication for the Glowroot UI can be configured under Glowroot UI > Configuration > Users/Roles
