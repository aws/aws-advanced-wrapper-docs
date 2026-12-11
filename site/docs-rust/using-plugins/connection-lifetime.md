---
title: Connection Lifetime Plugin
---

The Connection Lifetime Plugin limits how long the wrapper uses one database connection.
Once a connection has been open for the configured maximum lifetime, the next call that reaches the database either replaces it with a new connection to the host you configured, or closes it.

:::warning The plugin drops connections that still work
The plugin acts on the age of a connection alone and never checks whether the connection is healthy, so it closes or replaces connections that are fully usable.
The call that finds the connection expired is **not run**: it raises one of the [connection lifetime errors](#errors) instead, so your application sees an error on a connection that was working.
Enable the plugin only when a connection must not outlive a fixed age, such as behind an [Aurora DB cluster group routing endpoint](#aurora-db-cluster-group-routing-endpoints), and handle the errors it raises.
If your connection pool can retire connections by age, prefer that setting first.
:::


:::info Available since
Version 1.1.0
:::

## Use cases

### Aurora DB cluster group routing endpoints

The routing layer behind a [database cluster group for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/databaseclustergroups.html) routing endpoint closes every client connection 12 hours after it opened, even a connection in steady use.
A connection also stays on the router it opened on, so only new connections reach routers that the routing layer adds as it scales.
AWS recommends retiring connections well before the 12-hour limit, for example after 30 minutes, so that they pick up changes in the routing layer and in the member clusters.
The routing layer also closes a connection after 30 minutes without traffic.
See [Managing connections](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/databaseclustergroups-connection-management.html).

Set `connection_lifetime_ms` below the 12-hour limit, and set `wrapper_plugins` explicitly, because the default plugins, `initial_connection` and `failover`, read the cluster topology and are not compatible with a routing endpoint:

```rust
// main.rs
let conn_str = "host=<cluster-group-name>.rw-<XYZ>.db-cluster-group.<region>.rds.amazonaws.com \
                port=5432 user=<username> password=<password> dbname=mydb sslmode=require \
                wrapper_plugins=connection_lifetime connection_lifetime_ms=1800000";
let mut client = connect(&app, conn_str, tls).await?;
```

See [Plugin compatibility with endpoints](../compatibility/endpoints) for the rest of the plugins at this endpoint.

The plugin applies the same lifetime to every connection and adds no jitter, so connections that open together also expire together.
Stagger connections when many of them open at once, such as at application start, because the routing layer can reject bursts of new connections.

### With a connection pool

The internal connection pool, behind the `deadpool-internal-pooling` feature, returns a pooled connection to the pool when your application drops it rather than closing it.
The plugin therefore evicts an expired connection from the pool before dropping it, under both actions, so the physical connection is closed instead of being handed out again.

A connection that the pool hands out may already be older than `connection_lifetime_ms`, and the plugin measures the lifetime from the moment it receives the connection rather than from the moment the pool opened it.

:::tip Prefer a pool maximum lifetime where the pool has one
A pool that retires connections by age does it between checkouts, without returning an error on a call your application made.
Enable the plugin for connections held outside a pool, or held for longer than a pool setting can reach.
:::


## How to enable

Add the plugin code `connection_lifetime` to the `wrapper_plugins` parameter.

```rust
let conn_str = "host=<cluster-group-name>.rw-<XYZ>.db-cluster-group.<region>.rds.amazonaws.com \
                port=5432 user=<username> password=<password> dbname=mydb sslmode=require \
                wrapper_plugins=connection_lifetime connection_lifetime_ms=1800000";
let mut client = connect(&app, conn_str, tls).await?;

```

Verify plugin compatibility within your Rust configuration using the [compatibility guide](../compatibility).

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `connection_lifetime_ms` | Integer | Yes | none | Maximum age of a physical connection. The value is required and must be at least 1. A missing or invalid value fails the connect. *(ms)*<br/><br/>Example: `1800000` |
| `connection_lifetime_action` | String | No | `reconnect` | What the plugin does with an expired connection: `reconnect` replaces it with a new connection to the host in the original configuration, and `close` closes it for good. Letter case is ignored, and any other value fails the connect.<br/><br/>Example: `close` |

## How expiration works

- The lifetime starts when a physical connection is opened, including a connection that failover opens. A connection that becomes current without being opened through the plugin chain is timed from the moment the plugin first sees it.
- A connection is expired once its age is equal to or greater than `connection_lifetime_ms`.
- The plugin checks the age immediately before a network-bound call and runs no background timer, so an idle connection stays open, however old it is, until it is used again.
- The network-bound calls are queries and statement execution, statement preparation, `begin`, `commit` and `rollback`.
- The action runs instead of the pending call, so that call does not reach the database.
- Inside a transaction neither action runs, so `commit` and `rollback` reach the current connection. The action falls on the first network-bound call after the transaction ends, and the wait does not extend the lifetime.
- Dropping a connection does not trigger the action, so you can dispose of an expired connection at any time.
- The plugin runs first in the plugin chain, and the connections that the topology and Blue/Green monitors open are not tracked.

## Errors

A missing or invalid `connection_lifetime_ms`, or a `connection_lifetime_action` other than `reconnect` or `close`, fails the connect.

Each action returns an error instead of running the call that found the connection expired.
All three outcomes are variants of `ConnectionLifetimeError`.

| Variant | Connection valid? | Reusable? | What to do |
| --- | --- | --- | --- |
| `Success` | Yes | Yes | `reconnect` opened a new connection to the host in the original configuration, installed it in place of the expired one and closed the old one. Session state set on the old connection is gone, so set it again, re-create prepared statements and retry the operation. The replacement starts a new lifetime. |
| `Failed { cause }` | Yes | Yes | `reconnect` could not open the replacement, and `cause` holds the connect error. The expired connection stays attached and its lifetime is not reset, so the next network-bound call tries the reconnect again. |
| `Expired` | No | No | `close` closed the connection, and every later network-bound call on it returns the same error. Discard it and open a new connection. |

`is_connection_valid()` is `true` for `Success` and `Failed`, and `is_operation_retriable()` is `true` only for `Success`, because after `Failed` the next call attempts the reconnect before anything else runs.

:::warning These are not failover errors
`ConnectionLifetimeError::Success` is not a `FailoverError::Success`, so a retry handler that matches only the [failover errors](../enhanced-failover#handling-failover-errors-in-code) does not retry it.
Match `ConnectionLifetimeError` as well wherever you retry after failover.
:::

### Handling the errors in code

With `aws-advanced-rust-wrapper-tokio-postgres`, every call returns `Result<_, Error>`, and a lifetime outcome arrives as `Error::ConnectionLifetime(ConnectionLifetimeError)`.
Both types are exported by the crate:

```rust
use aws_advanced_rust_wrapper_tokio_postgres::{
    AwsGenericClient, ConnectionLifetimeError, Error, connect,
};

match client.query("SELECT * FROM orders WHERE id = $1", &[&order_id]).await {
    Ok(rows) => handle(rows),
    Err(Error::ConnectionLifetime(ConnectionLifetimeError::Success)) => {
        // Same client, now on a new connection. Re-apply session settings,
        // re-create prepared statements, then run the statement again.
    }
    Err(Error::ConnectionLifetime(ConnectionLifetimeError::Failed { .. })) => {
        // The replacement could not be opened. The next call tries again.
    }
    Err(Error::ConnectionLifetime(ConnectionLifetimeError::Expired)) => {
        // The connection is closed for good. Open a new one.
        client = connect(&app, &conn_str, tls.clone()).await?;
    }
    Err(other) => return Err(other),
}
```

With `aws-advanced-rust-wrapper-sqlx-postgres` and `aws-advanced-rust-wrapper-sqlx-mysql`, calls return `sqlx::Error`.
Pass the error to `as_connection_lifetime_error`, which both crates export along with `ConnectionLifetimeError`, to get the outcome back:

```rust
use aws_advanced_rust_wrapper_sqlx_postgres::{
    AwsPgConnection, ConnectionLifetimeError, as_connection_lifetime_error,
};

match sqlx::query("SELECT * FROM orders").fetch_all(&mut conn).await {
    Ok(rows) => handle(rows),
    Err(e) => match as_connection_lifetime_error(&e) {
        Some(ConnectionLifetimeError::Success) => { /* run the statement again */ }
        Some(ConnectionLifetimeError::Failed { .. }) => { /* the next call retries the reconnect */ }
        Some(ConnectionLifetimeError::Expired) => {
            conn = AwsPgConnection::connect(&app, &url).await?;
        }
        None => return Err(e),
    },
}
```

