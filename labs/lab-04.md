# Cassandra: Query Options in CQL (5 Steps)

This lab explores options available on CQL `SELECT`, `INSERT`, and `UPDATE` commands. You’ll practice using `WHERE`, setting timestamps, applying TTL, and working with JSON data.

------

## Step 1 of 5 — Creating a Simple Schema

First, create a keyspace and table:

```sql
CREATE KEYSPACE my_keyspace
WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};

CREATE TABLE my_keyspace.users (
  first_name text,
  last_name  text,
  title      text,
  PRIMARY KEY (last_name, first_name)
);

USE my_keyspace;
```

This creates a table partitioned by `last_name` and clustered by `first_name`.

------

## Step 2 of 5 — The `SELECT WHERE` Clause

Insert a row:

```sql
INSERT INTO users (first_name, last_name, title)
VALUES ('Ethan', 'Nguyen', 'Mr.');
```

Select by partition key:

```sql
SELECT * FROM users WHERE last_name = 'Nguyen';
```

Result: row for `Ethan Nguyen`.

Insert another user with the same last name:

```sql
INSERT INTO users (first_name, last_name, title)
VALUES ('Wanda', 'Nguyen', 'Mrs.');
```

Query again:

```sql
SELECT * FROM users WHERE last_name = 'Nguyen';
```

Now two rows appear. To target one row, use the full primary key:

```sql
SELECT * FROM users
WHERE last_name = 'Nguyen' AND first_name = 'Ethan';
```

### Missing values

Insert a row without `title`:

```sql
INSERT INTO users (first_name, last_name)
VALUES ('Mary', 'Rodriguez');
```

Query:

```sql
SELECT * FROM users WHERE last_name = 'Rodriguez';
```

The `title` is returned as `null`.

### Altering schema

Add a new column:

```sql
ALTER TABLE users ADD middle_initial text;
DESCRIBE TABLE users;
```

### Upserts (insert vs. update)

Insert two rows with the same primary key:

```sql
INSERT INTO users (first_name, middle_initial, last_name, title)
VALUES ('Ethan', 'S', 'Nguyen', 'Mr.');

INSERT INTO users (first_name, middle_initial, last_name, title)
VALUES ('Ethan', 'R', 'Nguyen', 'Mr.');
```

Query:

```sql
SELECT * FROM users WHERE first_name = 'Ethan' AND last_name = 'Nguyen';
```

Only one row is returned, with `middle_initial = 'R'`. Cassandra overwrote the previous row because both inserts used the same primary key. This illustrates **upsert** behavior: inserts and updates are treated the same.

------

## Step 3 of 5 — Using `writetime` on SELECT, INSERT, and UPDATE

Every write in Cassandra has a timestamp (microseconds). Cassandra uses this to resolve conflicts (last-write-wins).

Check write times:

```sql
SELECT first_name, last_name, title, writetime(title)
FROM users;
```

You cannot call `writetime()` on primary key columns:

```sql
SELECT writetime(first_name) FROM users;
```

Manually set a timestamp during a write:

```sql
UPDATE users USING TIMESTAMP 1714378200000000
SET middle_initial = 'Q'
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Verify:

```sql
SELECT first_name, middle_initial, last_name,
       writetime(middle_initial)
FROM users
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

------

## Step 4 of 5 — Time to Live (TTL)

TTL allows automatic expiration of column values.

Check TTL for a column:

```sql
SELECT first_name, last_name, ttl(title)
FROM users
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Update with TTL:

```sql
UPDATE users USING TTL 3600
SET middle_initial = 'Z'
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Verify:

```sql
SELECT first_name, middle_initial, last_name,
       ttl(middle_initial)
FROM users
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Insert with TTL:

```sql
INSERT INTO users (first_name, last_name)
VALUES ('Jeff', 'Carpenter')
USING TTL 60;
```

Check immediately:

```sql
SELECT * FROM users WHERE first_name = 'Jeff' AND last_name = 'Carpenter';
```

After 60 seconds, querying returns no rows.

------

## Step 5 of 5 — Writing and Reading in JSON Format

CQL supports JSON for reading and writing.

Select as JSON:

```sql
SELECT JSON * FROM users WHERE last_name = 'Nguyen';
```

Result: a JSON string representing rows.

Insert using JSON:

```sql
INSERT INTO users JSON '{
  "first_name": "Juana",
  "last_name": "Ramirez",
  "title": "Ms."
}';
```

Select normally:

```sql
SELECT * FROM users WHERE last_name = 'Ramirez';
```

JSON support makes Cassandra more convenient for applications that exchange data in JSON, but remember: every field must exist in the table schema.

------

## Key Takeaways

- Queries require at least the partition key.
- Inserts and updates behave the same (upserts).
- Every write carries a timestamp; you can override it.
- TTL lets you expire values or rows automatically.
- JSON support simplifies integration with web and document-oriented applications.

