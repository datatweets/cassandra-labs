# Cassandra Labs

Learn Apache Cassandra with Docker through hands-on tutorials.

## Prerequisites

- Docker Desktop or Docker Engine
- Terminal with Docker permissions


## Labs

### [Lab 01: Run Cassandra in Docker](labs/lab-01.md)
- Start single-node Cassandra container
- Connect with `cqlsh` and create keyspace/table
- Form a 3-node cluster using Docker network
- Check cluster health with `nodetool status`
- Clean up containers and resources

### [Lab 02: Get to Know CQL](labs/lab-02.md)
- Create keyspaces with replication strategies
- Design tables with primary keys (partition + clustering)
- INSERT, SELECT, UPDATE, DELETE operations
- Use DESCRIBE commands to inspect schema
- Understand CQL naming conventions

### [Lab 03: Types in CQL](labs/lab-03.md)
- Text types: `text`, `varchar`, `ascii`
- Numeric types: `int`, `bigint`, `float`, `double`, `decimal`
- Time types: `timestamp`, `date`, `time`
- UUID types: `uuid`, `timeuuid`
- Collections: `set`, `list`, `map`
- User-Defined Types (UDTs) with `frozen` keyword

### [Lab 04: Query Options in CQL](labs/lab-04.md)
- WHERE clauses and partition key requirements
- Write timestamps with `writetime()` function
- Time-to-Live (TTL) for automatic expiration
- JSON support: SELECT JSON and INSERT JSON
- Understanding upsert behavior

## Cleanup

```bash
# Stop and remove containers
docker stop my-cassandra my-cassandra-2 my-cassandra-3
docker rm my-cassandra my-cassandra-2 my-cassandra-3
docker network rm cass-network
```

**Total Duration:** ~1.5 hours
