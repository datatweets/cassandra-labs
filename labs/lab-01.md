# Cassandra: Run Cassandra in Docker (5 Steps)

This lab walks through spinning up Cassandra in Docker, connecting with `cqlsh`, adding nodes to form a small cluster, checking cluster health with `nodetool`, and shutting everything down. Commands are validated for Cassandra 4.x and a recent Docker release.

------

## Prerequisites

- Docker Desktop or Docker Engine running locally.
- A terminal with permission to run Docker commands.

> Tip: To avoid surprises from the moving `latest` tag, this guide uses the explicit image tag `cassandra:4.1`. You may omit the tag to pull `latest`, but versions can change over time.

------

## Step 1 of 5 — Start a single-node Cassandra container

1. **Pull the image**

```bash
docker pull cassandra:4.1
```

1. **Create a user-defined bridge network**
    Not strictly required for one node, but necessary when you add more nodes.

```bash
docker network create cass-network
```

1. **Run Cassandra**
    Expose the CQL native transport port (9042) so tools on your host can connect.

```bash
docker run -d \
  --name my-cassandra \
  --network cass-network \
  -p 9042:9042 \
  cassandra:4.1
```

- `-d` runs in the background.
- `--name` gives a stable container name.
- `--network` joins the container to the network you created.
- `-p 9042:9042` publishes the CQL port to your host.

> Note: Port mappings must be specified at **`docker run`** time. `docker start` does not accept `-p`.

1. **Verify it’s running**

```bash
docker ps
```

1. **Wait for startup to finish**
    Cassandra needs ~30–90 seconds on first boot.

```bash
docker logs -f my-cassandra
```

Proceed once you see a “Startup complete” message. Press `Ctrl+C` to exit the log stream.

------

## Step 2 of 5 — Use `cqlsh` inside the container

1. **Open the CQL shell**

```bash
docker exec -it my-cassandra cqlsh
```

If you get a connection error, the node is still starting. Recheck logs (previous step) and retry.

1. **Create a keyspace (development settings)**

```sql
CREATE KEYSPACE my_keyspace
WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};
```

> For production, prefer `NetworkTopologyStrategy` with RF ≥ 3 per DC.

1. **Create a simple table**
    Avoid the identifier `user` (it can conflict with role/user statements). Use `users`.

```sql
CREATE TABLE my_keyspace.users (
  first_name text,
  last_name  text,
  title      text,
  PRIMARY KEY (last_name, first_name)
);
```

- Partition key: `last_name`
- Clustering column: `first_name` (sorted ASC by default)

1. **Verify the schema**

```sql
DESCRIBE KEYSPACE my_keyspace;
```

1. **Explore built-ins and exit**

```sql
HELP;
EXIT;
```

------

## Step 3 of 5 — Form a 3-node cluster (single host)

Add two more containers on the same Docker network and point them at the seed node (`my-cassandra`). On a user-defined bridge network, containers can resolve each other by name.

1. **Start two additional nodes**

```bash
docker run -d --name my-cassandra-2 \
  --network cass-network \
  -e CASSANDRA_SEEDS=my-cassandra \
  cassandra:4.1

docker run -d --name my-cassandra-3 \
  --network cass-network \
  -e CASSANDRA_SEEDS=my-cassandra \
  cassandra:4.1
```

- `CASSANDRA_SEEDS` helps new nodes discover the cluster via the first node.
- Only the first node publishes `-p 9042:9042` for host access; the others can stay internal.

> Optional hardening (helps in some environments):
>
> - `-e CASSANDRA_CLUSTER_NAME=demo`
> - `-e CASSANDRA_LISTEN_ADDRESS=my-cassandra-2` (and `-3` for the third)
> - `-e CASSANDRA_BROADCAST_ADDRESS=my-cassandra-2` (and `-3`)
>
> These are not strictly required on a single Docker host with a shared bridge network, but can be useful when networking is less predictable.

1. **Watch a node join**

```bash
docker logs -f my-cassandra-2
```

You’ll see it contact the seed and join the ring. Press `Ctrl+C` to stop streaming.

1. **Schema availability**
    Cassandra propagates schema changes via gossip. The `my_keyspace.users` table created earlier will be visible cluster-wide shortly after nodes are up.

------

## Step 4 of 5 — Check cluster health with `nodetool`

Run `nodetool` inside any node container.

1. **Cluster summary**

```bash
docker exec -it my-cassandra nodetool status
```

- Look for each node in state `UN` (Up/Normal).
- You should see three entries with token ownership percentages summing to ~100%.

1. **Node details**

```bash
docker exec -it my-cassandra nodetool info
```

1. **Token/ring overview**
    `nodetool ring` shows a distribution view; `status` is generally preferred in 4.x.

```bash
docker exec -it my-cassandra nodetool ring
```

1. **Discover available commands**

```bash
docker exec -it my-cassandra nodetool help
```

> If a node shows `UJ` (Up/Joining) or `DN` (Down), give it more time or check logs with `docker logs -f <container>`.

------

## Step 5 of 5 — Stop (and optionally remove) containers

1. **Stop containers**

```bash
docker stop my-cassandra my-cassandra-2 my-cassandra-3
```

1. **Optional: remove containers and network**

```bash
docker rm my-cassandra my-cassandra-2 my-cassandra-3
docker network rm cass-network
```

1. **Optional: persistent data**
    If you want data to persist across container recreation, use a named volume:

```bash
docker volume create cassandra-data
docker run -d --name my-cassandra \
  --network cass-network \
  -p 9042:9042 \
  -v cassandra-data:/var/lib/cassandra \
  cassandra:4.1
```

Remove it later with:

```bash
docker volume rm cassandra-data
```

------

## Quick reference

- Connect to CQL:
  - Inside container: `docker exec -it my-cassandra cqlsh`
  - From host (since we mapped 9042): `cqlsh localhost 9042` (if you have `cqlsh` installed locally)
- Logs: `docker logs -f my-cassandra`
- Health: `docker exec -it my-cassandra nodetool status`

This completes a clean, reproducible Cassandra setup in Docker, ready for schema work and application development.
