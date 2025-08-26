# Cassandra: Types in CQL (10 Steps)

This lab introduces the data types available in Cassandra Query Language (CQL). You’ll extend your `users` table step by step, experiment with different types, and learn when to use them.

------

## Step 1 of 10 — Textual Data Types

Create a keyspace and table if you haven’t already:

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

CQL provides two main textual types:

- `text` and `varchar` — synonyms, stored as UTF-8 (recommended).
- `ascii` — ASCII-only strings (legacy use cases).

UTF-8 supports internationalization and should be your default.

Insert and query text values:

```sql
INSERT INTO users (first_name, last_name, title)
VALUES ('Bill', 'Nguyen', 'Mr.');

SELECT * FROM users WHERE last_name = 'Nguyen';
```

------

## Step 2 of 10 — Numeric Types

Cassandra supports a variety of numeric types:

- `int` (32-bit signed)
- `bigint` (64-bit signed, like Java `long`)
- `smallint` (16-bit)
- `tinyint` (8-bit)
- `varint` (arbitrary precision)
- `float` (32-bit IEEE 754)
- `double` (64-bit IEEE 754)
- `decimal` (arbitrary precision decimal)

Add an integer column:

```sql
ALTER TABLE users ADD logins int;
```

Update a record:

```sql
UPDATE users
SET logins = 1
WHERE first_name = 'Bill' AND last_name = 'Nguyen';
```

Query:

```sql
SELECT * FROM users WHERE last_name = 'Nguyen';
```

------

## Step 3 of 10 — Time Data Types

Cassandra provides:

- `date` — date only (no time).
- `time` — time of day.
- `timestamp` — date and time, stored as 64-bit integer, input in ISO-8601 formats.

Common formats include:

```
2015-06-15 20:05-0700
2015-06-15 20:05:07-0700
2015-06-15T20:05:07.013-0700
```

Always specify time zones.

Add a timestamp column:

```sql
ALTER TABLE users ADD account_created timestamp;
```

Update using explicit value:

```sql
UPDATE users
SET account_created = '2015-06-15T20:05:07-0700'
WHERE first_name = 'Bill' AND last_name = 'Nguyen';
```

Or use current time:

```sql
UPDATE users
SET account_created = currentTimestamp()
WHERE first_name = 'Bill' AND last_name = 'Nguyen';
```

Query:

```sql
SELECT * FROM users WHERE last_name = 'Nguyen';
```

Convert to date only:

```sql
SELECT toDate(account_created) FROM users WHERE last_name = 'Nguyen';
```

------

## Step 4 of 10 — Identity Data Types

Cassandra supports **UUIDs**:

- `uuid` — random type-4 UUID (use `uuid()`).
- `timeuuid` — time-based type-1 UUID (use `now()`, `dateOf()`, `unixTimestampOf()`).

Add an ID column:

```sql
ALTER TABLE users ADD id uuid;
```

Update Mary’s row with a generated UUID:

```sql
UPDATE users
SET id = uuid()
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Query:

```sql
SELECT first_name, id
FROM users
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

------

## Step 5 of 10 — Miscellaneous Data Types

Cassandra also provides:

- `boolean` — true/false.
- `blob` — binary data, stored as hex (e.g., `0x0010abcf`). Use functions like `textAsBlob()` for conversion.
- `inet` — IPv4 or IPv6 addresses.
- `counter` — distributed counters (64-bit signed), only incremented or decremented.

Example counter table:

```sql
CREATE TABLE user_visits (
  user_id uuid PRIMARY KEY,
  visits counter
);
```

Increment Mary’s visits:

```sql
UPDATE user_visits
SET visits = visits + 1
WHERE user_id = ebf87fee-b372-4104-8a22-00c1252e3e05;
```

Read counter:

```sql
SELECT visits FROM user_visits
WHERE user_id = ebf87fee-b372-4104-8a22-00c1252e3e05;
```

> Counters are not idempotent—repeating the same statement twice changes the value twice.

------

## Step 6 of 10 — Collection Type: Set

A **set** stores unique, unordered values, returned sorted.

Add a set column:

```sql
ALTER TABLE users ADD emails set<text>;
```

Add an email:

```sql
UPDATE users
SET emails = { 'mary@example.com' }
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Append another:

```sql
UPDATE users
SET emails = emails + { 'mary.rodriguez.AZ@gmail.com' }
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Remove an item:

```sql
UPDATE users
SET emails = emails - { 'mary@example.com' }
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Clear entire set:

```sql
UPDATE users
SET emails = {}
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

------

## Step 7 of 10 — Collection Type: List

A **list** preserves insertion order and allows duplicate values.

Add a list:

```sql
ALTER TABLE users ADD phone_numbers list<text>;
```

Insert a number:

```sql
UPDATE users
SET phone_numbers = ['1-800-999-9999']
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Append another:

```sql
UPDATE users
SET phone_numbers = phone_numbers + ['480-111-1111']
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Prepend to the front:

```sql
UPDATE users
SET phone_numbers = ['480-123-4567'] + phone_numbers
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Update by index:

```sql
UPDATE users
SET phone_numbers[1] = '480-111-1111'
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Remove by value:

```sql
UPDATE users
SET phone_numbers = phone_numbers - ['480-111-1111']
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Delete by index:

```sql
DELETE phone_numbers[0]
FROM users
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

------

## Step 8 of 10 — Collection Type: Map

A **map** stores key–value pairs.

Add a map for login sessions:

```sql
ALTER TABLE users ADD login_sessions map<timeuuid, int>;
```

Insert values:

```sql
UPDATE users
SET login_sessions = { now(): 13, now(): 18 }
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Query:

```sql
SELECT login_sessions FROM users
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

You can also reference individual entries by key.

------

## Step 9 of 10 — User-Defined Types (UDTs)

UDTs let you define structured types with named fields.

Create an address type:

```sql
CREATE TYPE address (
  street   text,
  city     text,
  state    text,
  zip_code int
);
```

UDTs belong to a keyspace. `DESCRIBE KEYSPACE my_keyspace;` will show your `address` type.

Add a map of named addresses to `users`. Because collections inside collections must be frozen, declare it this way:

```sql
ALTER TABLE users
ADD addresses map<text, frozen<address>>;
```

Insert an address:

```sql
UPDATE users
SET addresses = addresses + {
  'home': { street: '7712 E. Broadway', city: 'Tucson',
            state: 'AZ', zip_code: 85715 }
}
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

Query:

```sql
SELECT addresses FROM users
WHERE first_name = 'Mary' AND last_name = 'Rodriguez';
```

------

## Step 10 of 10 — Reviewing Types

See how your `users` table has evolved:

```sql
DESCRIBE TABLE users;
```

It should now show:

- Simple scalar types (`text`, `int`, `timestamp`, `uuid`, `boolean`)
- Collection types (`set`, `list`, `map`)
- A user-defined type (`frozen<address>`)

------

## Summary

- **Scalar types**: text, numbers, time, UUIDs, booleans, blobs, inet, counters
- **Collections**: set, list, map
- **UDTs**: define your own structured types
- **Frozen** keyword: required when nesting collections or collections of UDTs

By practicing inserts, updates, and queries, you’ve seen how Cassandra handles a wide range of data types natively in CQL.



