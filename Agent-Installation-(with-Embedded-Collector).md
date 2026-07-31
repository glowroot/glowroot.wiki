# Agent Installation (with Embedded Collector)

## Requirements

* **Java 8+** for the agent / embedded collector

## Installation

1. Download and unzip the latest agent distribution from [GitHub Releases](https://github.com/glowroot/glowroot/releases)  
   (latest stable example: [glowroot-0.14.7-dist.zip](https://github.com/glowroot/glowroot/releases/download/v0.14.7/glowroot-0.14.7-dist.zip)).  
   **Use the Releases `*-dist.zip`**, not a jar built from `agent/shaded/…` (that is not the distribution layout).
2. Add `-javaagent:path/to/glowroot.jar` to your application's JVM args [[where are my application server's JVM args?](https://github.com/glowroot/glowroot/wiki/Where-are-my-application-server's-JVM-args%3F)].  
   For executable jars, put `-javaagent:…` **before** `-jar`.
3. Check that the user account that runs the JVM has write access to the glowroot directory [if you are running on Windows and don't know how to check this, it probably means you can skip this step safely].
4. Start your application.
5. Point your browser to `http://localhost:4000`.

Current agent requires **Java 8+** (not Java 6/7). On modern JDKs (including 21), use a clean current release if an old agent fails with class-file / ASM errors.

## Optional post-installation steps

* By default, the Glowroot UI binds to `127.0.0.1` and is only accessible from localhost. If you wish to access the Glowroot UI from remote machines, change the bind address to `0.0.0.0` under Glowroot UI → Configuration → Web. Alternatively, edit `admin.json` (same directory as `glowroot.jar`), e.g.

  ```json
  {
    "web": {
      "bindAddress": "0.0.0.0"
    }
  }
  ```

* The UI port can be changed under Configuration → Web, or in `admin.json`:

  ```json
  {
    "web": {
      "port": 12345
    }
  }
  ```

* Authentication for the Glowroot UI can be configured under Configuration → Users / Roles.

* Storage retention, capped detail sizes, and (when available) H2 cache controls: see [Administration → Storage](https://github.com/glowroot/glowroot/wiki/Administration-Storage).

## Changing directory locations

Create `glowroot.properties` next to `glowroot.jar`:

```properties
conf.dir=
log.dir=
tmp.dir=
# only for embedded mode
data.dir=
```

Or on the JVM command line:

```text
-javaagent:/path/to/glowroot.jar \
-Dglowroot.conf.dir=/path/to/glowroot/confdir \
-Dglowroot.data.dir=/path/to/glowroot/datadir \
-Dglowroot.log.dir=/path/to/glowroot/logdir \
-Dglowroot.tmp.dir=/path/to/glowroot/tmpdir
```

## Running multiple agents on a single box

In `glowroot.properties`:

```properties
multi.dir=true
```

And add `-Dglowroot.agent.id=...` to each JVM so each agent gets its own subdirectory under the glowroot directory (config + data). Each agent also needs a unique UI port (Configuration → Web, or `admin.json` under that agent subdirectory).

Embedded H2 locks the data directory: two JVMs sharing the same `data.dir` fail with “Locked by another process”. Use separate dirs / `multi.dir` + unique `agent.id`, or send agents to Central.

When the agent starts, if there is no `config.json`, it looks for `config-default.json` in:

* The agent configuration directory (where `config.json` would be created)
* The parent of that directory if you are [running multiple agents on a single box](#running-multiple-agents-on-a-single-box)
* The glowroot installation directory if it differs from the above

If found, that file seeds the initial `config.json`; otherwise factory defaults are used.
