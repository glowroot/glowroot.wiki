Simple Docker Compose example for Glowroot central + Cassandra:

```yaml
version: '3.7'

services:

  glowroot:
    image: glowroot/glowroot-central:0.14.7
    ports:
      - "8181:8181/tcp"
      - "4000:4000/tcp"
    environment:
      CASSANDRA_CONTACT_POINTS: cassandra
    networks:
      - glowroot_net

  cassandra:
    image: cassandra:4.1.5
    ports:
      - "7000:7000/tcp"
      - "9160:9160/tcp"
      - "9042:9042/tcp"
    volumes:
      - cassandra_data:/var/lib/cassandra
    networks:
      - glowroot_net

networks:
  glowroot_net:

volumes:
  cassandra_data:
    driver: local
```

Check [Docker Hub glowroot/glowroot-central tags](https://hub.docker.com/r/glowroot/glowroot-central/tags) and [GitHub Releases](https://github.com/glowroot/glowroot/releases) if you want a newer tag.

Also note: for Docker versions below 20.10.10, it may be required to define a specific `seccomp` policy for `glowroot-central`:

```yaml
  security_opt:
    - seccomp:unconfined
```

See also [[Central Collector Installation]].
