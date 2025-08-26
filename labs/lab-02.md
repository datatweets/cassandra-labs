# Cassandra: Get to Know CQL (7 Steps)

This hands-on lab introduces core CQL (Cassandra Query Language) operations you’ll use every day: creating a keyspace, describing schema, switching keyspaces, creating a table, inserting, selecting, deleting, and cleaning up. Commands are written for Cassandra 4.x running locally (for example via Docker from Part 1).

> Tip on identifiers: avoid naming a table `user` (it’s a CQL keyword). Use `users`. If you must use `user`, quote it as `"user"` everywhere.

------

## Step 1 of 7 — The `CREATE KEYSPACE` command

A **keyspace** is the top-level container for your tables (similar to a database in an RDBMS). Creating a keyspace requires choosing a **replication strategy** and **replication factor**.

Create a development keyspace (single node, simple replication):

```sql
CREATE KEYSPACE my_keyspace
WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};
```

- `SimpleStrategy` is fine for **single-DC dev**.
- For production and/or multiple data centers, prefer `NetworkTopologyStrategy` and RF ≥ 3 per data center.

> About tab-completion: some `cqlsh` builds offer limited tab completion, but it may not expand full templates. Use the explicit statement above for reliability.

------

## Step 2 of 7 — `DESCRIBE KEYSPACE` and `USE`

Describe the keyspace you created:

```sql
DESCRIBE KEYSPACE my_keyspace;
```

You’ll see CQL that mirrors creation options plus defaults, for example:

- `replication = {'class': 'SimpleStrategy', 'replication_factor': '1'}`
- `durable_writes = true` (default)

Switch your session to the keyspace:

```sql
USE my_keyspace;
```

Your `cqlsh` prompt now shows the active keyspace.

> Naming convention: Cassandra stores unquoted identifiers in lowercase. Prefer **snake_case** (e.g., `my_keyspace`). Mixed case requires quoting (e.g., `"MyKeyspace"`) and then must be quoted everywhere—easy to forget.

------

## Step 3 of 7 — `CREATE TABLE` and `DESCRIBE TABLE`

Create a simple table named `users` with a composite primary key:

```sql
CREATE TABLE users (
  first_name text,
  last_name  text,
  title      text,
  PRIMARY KEY (last_name, first_name)
);
```

- **Partition key**: `last_name`
- **Clustering column**: `first_name` (rows with the same partition key are ordered by clustering columns)

If you had not switched keyspaces, you could have used a fully qualified name:

```sql
CREATE TABLE my_keyspace.users ( ... );
```

Describe the table to see all effective options (including defaults you didn’t specify):

```sql
DESCRIBE TABLE users;
```

------

## Step 4 of 7 — `INSERT`

Insert a row:

```sql
INSERT INTO users (first_name, last_name, title)
VALUES ('David', 'Johnson', 'Mr.');
```

You can insert more rows to experiment:

```sql
INSERT INTO users (first_name, last_name, title) VALUES ('Sarah', 'Johnson', 'Dr.');
INSERT INTO users (first_name, last_name, title) VALUES ('Alex',  'Garcia',  'Mr.');
INSERT INTO users (first_name, last_name, title) VALUES ('Emma',  'Wong',    'Ms.');
```

> CQL is **upsert-by-primary-key**: inserting with the same primary key overwrites existing values for that row’s columns.

------

## Step 5 of 7 — `SELECT`

Query by **full primary key** (partition + clustering):

```sql
SELECT * FROM users
WHERE last_name = 'Johnson' AND first_name = 'David';
```

Query by **partition key only** (valid):

```sql
SELECT * FROM users
WHERE last_name = 'Johnson';
```

Attempting to query by **clustering column only** (invalid; missing partition key) results in an error:

```sql
SELECT * FROM users
WHERE first_name = 'David';
```

Why? Cassandra routes reads by **partition key**. You must provide it, optionally followed by a prefix of clustering columns (in order) for efficient lookups and ranges.

Counting rows:

```sql
SELECT COUNT(*) FROM users;
```

`cqlsh` will return a count but may warn you that this is a full table scan. On large, multi-node clusters, `COUNT(*)` can be expensive; model queries to hit specific partitions instead.

> Avoid `ALLOW FILTERING`. It forces server-side scans to satisfy predicates your schema doesn’t support and can be very slow. If you think you “need” it, revisit your data model.

------

## Step 6 of 7 — `DELETE`

Delete a **column** (non-key columns only):

```sql
DELETE title
FROM users
WHERE last_name = 'Johnson' AND first_name = 'David';
```

Verify:

```sql
SELECT * FROM users
WHERE last_name = 'Johnson' AND first_name = 'David';
```

Delete the **entire row**:

```sql
DELETE FROM users
WHERE last_name = 'Johnson' AND first_name = 'David';
```

Verify the row is gone:

```sql
SELECT * FROM users
WHERE last_name = 'Johnson' AND first_name = 'David';
```

> Deleting requires the full primary key identifying the row (partition + clustering). Partition-only deletes affect all rows in that partition.

------

## Step 7 of 7 — `TRUNCATE` and `DROP`

Remove **all data** from a table but keep its schema:

```sql
TRUNCATE users;
```

Drop the table schema entirely:

```sql
DROP TABLE users;
```

If you used a quoted table name earlier, remember to quote it consistently:

```sql
TRUNCATE "user";
DROP TABLE "user";
```

------

## Quick reference

- Show keyspaces/tables:

  ```sql
  DESCRIBE KEYSPACES;
  DESCRIBE TABLES;
  ```

- Switch keyspace:

  ```sql
  USE my_keyspace;
  ```

- Help inside `cqlsh`:

  ```sql
  HELP;
  ```

This completes the core CQL workflow: define a keyspace, create and inspect tables, write rows, read them back using primary-key rules, delete data, and clean up.



