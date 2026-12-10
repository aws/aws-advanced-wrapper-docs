---
title: Automatic Read/Write Splitting Plugin
---

The Automatic Read/Write Splitting Plugin (`auto_read_write_splitting`) routes
individual statements to the writer or to a reader instance of an Aurora
cluster, based on an analysis of the SQL being executed. No application code
changes are needed: the plugin reads each statement and decides where to run it.

The routing rules are:

- A statement made only of reads (`SELECT`, `VALUES`, and read-only common table
  expressions) is routed to a reader, chosen by the configured
  [host selection strategy](../host-selection-strategies).
- `INSERT`, `UPDATE`, `DELETE`, `MERGE`, DDL, and every other statement that
  writes are routed to the writer.
- `SELECT ... FOR UPDATE` and `SELECT ... FOR SHARE` are routed to the writer,
  because they take row locks.
- Transaction control (`BEGIN`, `COMMIT`, `ROLLBACK`), session statements (`SET`,
  `SHOW`, `USE`), and any statement the plugin cannot parse are routed to the
  writer.
- While a transaction is open, nothing is re-routed: every statement runs on the
  instance the connection is already using.

When the cluster has a single instance, every statement runs on it.


:::info Available since
Version 1.0.0
:::

![Flowchart of how the Automatic Read/Write Splitting Plugin routes a statement: an open transaction or keep hint stays put, a reader or writer hint wins next, and otherwise read-only statements go to a reader and everything else to the writer.](/img/rust/read-write-splitting.svg#gh-light-mode-only)
![Flowchart of how the Automatic Read/Write Splitting Plugin routes a statement: an open transaction or keep hint stays put, a reader or writer hint wins next, and otherwise read-only statements go to a reader and everything else to the writer.](/img/rust/read-write-splitting-dark.svg#gh-dark-mode-only)

*The plugin never switches inside an open transaction, and a `/*@keep*/` hint also keeps the current instance. Otherwise a `/*@reader*/` or `/*@writer*/` hint decides, and without a hint a read-only statement goes to a reader chosen by the host selection strategy while everything else goes to the writer.*

## Prerequisites

:::warning
The plugin decides from the SQL analysis that the `sql_parser` plugin produces,
so list both: `wrapper_plugins=sql_parser,auto_read_write_splitting`. With
`auto_sort_wrapper_plugin_order` on (the default), `sql_parser` is placed first.
Without `sql_parser`, the plugin cannot classify statements and does not send
any of them to a reader.
:::

The plugin needs the cluster topology to find the writer and the readers. The
topology comes from the database dialect, so connect through an endpoint the
wrapper recognizes as part of a cluster: an Aurora cluster endpoint, an Aurora
instance endpoint, an Aurora Global Database endpoint, or an
[RDS Multi-AZ DB cluster](../multi-az-db-clusters) endpoint. When you connect
through an IP address or your own domain name, set
`cluster_instance_host_pattern` so the wrapper can reach the instances. Against a
database with no cluster topology, every statement runs on the one instance
there is. When the topology is available but names no writer, the plugin
cannot route, and every statement outside a transaction fails; see
[Errors when the plugin cannot switch](#errors-when-the-plugin-cannot-switch).

The plugin does not need the failover plugin. Load both to survive a failover
as well as split reads. Plugins are sorted by weight, so `failover` runs ahead
of `auto_read_write_splitting` whatever order you list them in.


## How to enable

Add the plugin code `auto_read_write_splitting` to the `wrapper_plugins` parameter.

```rust
let conn_str = "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb sslmode=require \
                wrapper_plugins=initial_connection,failover,sql_parser,auto_read_write_splitting";
let mut client = connect(&app, conn_str, tls).await?;

// Runs on a reader.
let rows = client.query("SELECT * FROM orders WHERE status = $1", &[&"open"]).await?;
// Runs on the writer.
client.execute("UPDATE orders SET status = $1 WHERE id = $2", &[&"shipped", &42]).await?;

```

Verify plugin compatibility within your Rust configuration using the [compatibility guide](../compatibility).

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `reader_host_selector_strategy` | String | No | `random` | The strategy used to select a reader host when routing a read-only query: `random`, `round_robin`, `weighted_random`, or `highest_weight`. It is separate from `initial_connection_host_selector_strategy`, which applies only when a connection is opened. See [host selection strategies](../host-selection-strategies).<br/><br/>Example: `round_robin` |
| `verify_initial_connection_role` | Boolean | No | `true` | Whether to verify the role of the initial connection by querying the database, so the plugin knows whether it starts on the writer or a reader. See [Initial connection role verification](#initial-connection-role-verification).<br/><br/>Example: `false` |
| `cached_reader_keep_alive_timeout_ms` | Integer | No | `0` | How long a reader connection that the plugin switched away from is kept for reuse. `0` keeps it for as long as the wrapper connection is open. An expired connection is closed the next time the plugin would have reused it. The writer connection kept aside does not expire. *(ms)*<br/><br/>Example: `300000` |

## Routing hints

To override the routing decision for one statement, put a hint comment in its
SQL. A hint takes priority over the plugin's analysis of the statement.

| Hint          | Effect                                                                 |
|---------------|------------------------------------------------------------------------|
| `/*@reader*/` | Run the statement on a reader.                                         |
| `/*@writer*/` | Run the statement on the writer.                                       |
| `/*@keep*/`   | Run the statement on the current connection, writer or reader, without re-routing. |

Hints are matched without regard to case, and spaces are allowed inside the
comment, so `/* @Writer */` works. The `@` is required: `/* reader */` is an
ordinary comment. Only block comments are read, not `--` line comments.

```rust
// Read your own recent write from the writer.
let row = client
    .query_one("/*@writer*/ SELECT * FROM orders WHERE id = $1", &[&42])
    .await?;

// Report the instance the connection is on, without switching.
let row = client.query_one("/*@keep*/ SELECT aurora_db_instance_identifier()", &[]).await?;
```

:::warning
Routing hints are read from SQL text. If your application builds SQL by
concatenating user-supplied input, an attacker could inject a routing hint.
Bind user input as parameters so that hints cannot be injected through it.
:::


## Transactions

A connection is not switched while a transaction is open, because switching
the physical connection in the middle of a transaction would break it. Every
statement in a transaction runs on the instance the transaction started on.

After a write, the next read goes to a reader again, and a reader can lag the
writer by a few milliseconds. To read your own write, send the read to the
writer with `/*@writer*/`, or run both in one transaction.

:::warning Driver transactions start where the connection is
`client.transaction()` and `build_transaction()` on
`aws-advanced-rust-wrapper-tokio-postgres`, and `begin()` on the `sqlx` crates, are not
routed: the transaction starts on the instance the connection is on. If the
last statement was a read, that is a reader, and a write in the transaction
fails there. Before you start a transaction that writes, move the connection
to the writer, for example with `/*@writer*/ SELECT 1`, or start it with a SQL
`BEGIN` through `execute` or `batch_execute`, which the plugin routes to the
writer.
:::


## Initial connection role verification

When the plugin opens the initial connection, it queries the database to
verify whether the connected host is the writer or a reader, so that it
routes from the host's actual role. On PostgreSQL the query is
`SELECT pg_catalog.pg_is_in_recovery()`; on MySQL it reads `@@read_only`, or
`@@innodb_read_only` on Aurora MySQL. When the role differs from the one the
endpoint suggests, the plugin records the actual role and routes from it; it
does not move the connection. If the query itself fails, the connection fails
to open.

Setting `verify_initial_connection_role=false` skips this query, which saves time
on every new connection, but the plugin then trusts the role it assumes from
the endpoint type.

Keep the check for endpoints whose role can differ from the assumed one: an
Aurora custom endpoint (which can route to the writer or a reader), an
instance endpoint (whose role can change after a failover), and an IP address
or your own domain name. For endpoints whose role is reliably known, such as a
cluster writer or reader endpoint, you can turn it off. You can also turn it
off when the [Initial Connection Strategy Plugin](./initial-connection-strategy)
is loaded and verifies the role with `verify_opened_connection_type`.


## Reader selection and connection reuse

When the plugin switches a connection to a reader, it picks the reader with
`reader_host_selector_strategy`.

When the plugin switches a connection from the writer to a reader, or back,
it keeps the connection it switched away from and reuses it the next time it
switches back to that role, instead of opening a new one. Before reusing a
connection, it checks that the instance still has that role in the current
topology. It keeps at most one writer connection and one reader connection
aside, so one wrapper connection holds up to three database connections. A
reader connection kept aside is closed when
`cached_reader_keep_alive_timeout_ms` expires. Both are dropped when a failover
or a role change replaces the connection. When the wrapper
connection comes from a pool (`deadpool-internal-pooling`), each connection kept aside also
holds a pool slot.


## Limitations

### Prepared statements are bound to a connection

A statement from `prepare` belongs to the database connection it was prepared
on. If the plugin switches the connection afterward, prepare the statement
again.

### Statements the plugin cannot classify

A statement whose SQL cannot be parsed runs on the writer to be safe. So does
a stored procedure `CALL`, even when the procedure only reads, because the
plugin sees only the call. PostgreSQL `FOR NO KEY UPDATE` and `FOR KEY SHARE`,
and MySQL `LOCK IN SHARE MODE`, are not parsed, so those statements also run
on the writer, which is where they belong.

### Errors when the plugin cannot switch

When a statement needs a different instance and the plugin cannot get there,
the statement is not run and the call returns an error. The connection stays
on the instance it was using, so you can retry the call:

- The topology lists no hosts, or no writer: the error is a
  `Error::Configuration` with the message
  `read/write splitting: host list is empty after refresh` or
  `read/write splitting: no writer found in the host list`. This applies to
  reads as well as writes.
- The topology lists several instances but none is an available reader: the
  read fails with `No plugin supports the requested host selection strategy: <strategy>`.
- The writer cannot be opened: the error from the failed connection attempt is
  returned.
- A reader rejects the login, for example because of wrong credentials: the
  login error is returned, and no other reader is tried.

With the `sqlx` crates, the configuration error arrives as a
`sqlx::Error::Protocol` carrying the same message.

A read is more lenient about other connection failures. When the chosen reader
cannot be opened, the plugin tries another reader. When no reader can be
opened, the read runs on the writer, and when the writer cannot be opened
either, it runs on the current connection. The plugin logs each fallback.
Inside a transaction the plugin never switches, so none of these errors occur
there.

### Errors when the connection opens

When `verify_initial_connection_role` is on, these errors stop the connection
from opening:

- The role query fails: its error is returned.
- The role query returns no usable answer:
  `Could not verify the role of the initial connection to <host>:<port>.`
- The host's role is unknown, or the selection strategy does not accept it:
  `The host selector strategy '<strategy>' is not supported for host <host>:<port> with role <role>.`

