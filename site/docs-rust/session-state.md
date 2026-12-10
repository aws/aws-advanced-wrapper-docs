---
title: Session State
---

A connection keeps session settings such as the PostgreSQL `search_path` or the MySQL
current database. When the wrapper replaces the physical connection, for example during
a [failover](enhanced-failover), it re-applies the settings you changed to the new
connection, so your code keeps running against the same schema, database, isolation
level, and read-only mode.

## How the wrapper learns your settings

Rust drivers have no setter API for session settings, so the wrapper reads the SQL you
run. It recognizes these statements when you run them through the connection's query
methods:

| Setting | PostgreSQL | MySQL |
| --- | --- | --- |
| Schema search path | `SET search_path TO ...`, `RESET search_path` | Not tracked |
| Current database | Not tracked | `USE mydb` |
| Default isolation level | `SET SESSION CHARACTERISTICS AS TRANSACTION ISOLATION LEVEL ...`, `SET default_transaction_isolation = ...` | `SET SESSION TRANSACTION ISOLATION LEVEL ...`, `SET transaction_isolation = ...` |
| Default read-only mode | `SET SESSION CHARACTERISTICS AS TRANSACTION READ ONLY`, `SET default_transaction_read_only = on` | `SET SESSION TRANSACTION READ ONLY`, `SET transaction_read_only = 1` |

On PostgreSQL, `RESET ALL` and `DISCARD ALL` clear every tracked value. If a statement
fails, the change it would have made is discarded.

```rust
// main.rs
use aws_advanced_rust_wrapper_tokio_postgres::{App, AwsGenericClient, Error, connect};

let app = App::new();
let mut client = connect(
    &app,
    "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
     user=<username> password=<password> dbname=mydb",
    tls,
)
.await?;

// Tracked: re-applied to the new connection after a failover.
client.batch_execute("SET search_path TO tenant_a, public").await?;
```

## What the wrapper does not track

:::warning
These statements change the session, but the wrapper does not re-apply them after a
failover. Re-apply them yourself after `FailoverError::Success` or
`FailoverError::TransactionStateUnknown`.
:::

- Transaction-scoped and server-wide forms: `SET LOCAL`, `SET TRANSACTION` without
  `SESSION`, and `SET GLOBAL`.
- Every other variable, such as `TimeZone`, `statement_timeout`, `application_name`, or
  `sql_mode`.
- Temporary tables, advisory locks, prepared statements, and `LISTEN` subscriptions.
- Any statement in a batch that also contains `CREATE`.
- SQL you run inside `execute_with`.
- SQL the wrapper cannot parse.

## Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `transfer_session_state_on_switch` | Boolean | No | `true` | Re-apply the tracked settings to the new connection when the wrapper switches connections. With `false`, the new connection starts with the server defaults. The wrapper still tracks the settings. |
| `reset_session_state_on_close` | Boolean | No | `true` | Before the wrapper drops the connection it replaced, restore that connection's original settings. It does not run when your application drops its own connection. |

:::note
A setting that fails to apply to the new connection is logged as a warning and does not
stop the switch.
:::
