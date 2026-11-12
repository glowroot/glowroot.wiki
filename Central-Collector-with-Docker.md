Simple Docker Compose example for Glowroot central + Cassandra:

```yaml
services:

  glowroot:
    image: glowroot/glowroot-central:0.14.8
    ports:
      - "8181:8181/tcp"
      - "4000:4000/tcp"
    environment:
      CASSANDRA_CONTACT_POINTS: cassandra
    networks:
      - glowroot_net
    depends_on:
      - cassandra

  cassandra:
    image: cassandra:4.1.5
    ports:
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

For Docker versions below 20.10.10, `glowroot-central` may need:

```yaml
  security_opt:
    - seccomp:unconfined
```

## Cassandra baseline (small or shared hosts)

The minimal compose above is fine for a quick try. On a **small VM** (e.g. ~4 CPU / 16 GB) or when Cassandra **shares the host** with another database or heavy process, add heap caps, container limits, and gentler compaction so Cassandra does not starve neighbours via CPU, disk I/O, and Linux page cache.

### Recommended Compose fragment

Use this as the `cassandra` service baseline (adjust limits to leave headroom for Central and anything else on the box):

```yaml
  cassandra:
    image: cassandra:4.1.5
    ports:
      - "9042:9042/tcp"
    environment:
      # Keep heap modest; more heap is not always better on a shared box
      MAX_HEAP_SIZE: 1536M
      HEAP_NEWSIZE: 256M
    # Compose V2 applies deploy.resources on `docker compose up` (no Swarm required)
    deploy:
      resources:
        limits:
          cpus: "2.0"
          memory: 2G
    volumes:
      - cassandra_data:/var/lib/cassandra
      # Optional: mount a tuned yaml (see below)
      # - ./cassandra/cassandra.yaml:/etc/cassandra/cassandra.yaml:ro
    networks:
      - glowroot_net
```

Notes:

* `memory: 2G` must stay **above** `MAX_HEAP_SIZE` (off-heap + native + OS page cache inside the cgroup still need room).
* Prefer a **dedicated volume/disk** for `cassandra_data` when another database runs on the same host.
* Do **not** run heavy `nodetool repair` / forced major compaction during peak load on a shared host.

### Compaction settings (`cassandra.yaml`)

Official images do not expose every compaction knob as env vars. For a constrained single-node:

1. Copy the image default once:

```bash
mkdir -p cassandra
docker run --rm cassandra:4.1.5 cat /etc/cassandra/cassandra.yaml > cassandra/cassandra.yaml
```

2. Set (or confirm) at least:

```yaml
concurrent_compactors: 1
compaction_throughput_mb_per_sec: 32
# Optional on very tight disks / noisy neighbours:
# file_cache_size_in_mb: 256
# trickle_fsync: true
```

3. Mount that file in Compose (uncomment the volume line above) and recreate the container.

Start with `compaction_throughput_mb_per_sec: 16` if `iostat` still shows the disk saturated while another service slows down; raise toward `32`–`64` only if compaction falls behind (`nodetool compactionstats`).

### Quick health checks

```bash
docker stats
docker exec -it <cassandra-container> nodetool info
docker exec -it <cassandra-container> nodetool compactionstats
docker exec -it <cassandra-container> nodetool tpstats
```

If pending compactions climb forever, the box is undersized for the write rate — raise disk/CPU, lower Glowroot capture/retention ([[Administration-Storage]]), or move Cassandra off the shared host.

See also [[Central Collector Installation]] and [[Cassandra Client Configuration]] (Datastax driver on the Central side, not `cassandra.yaml`).
