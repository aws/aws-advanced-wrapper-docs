---
title: Enhanced Failover Plugin
---

In an Amazon Aurora database (DB) cluster, [**failover**](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-failover.html) is the mechanism by which Aurora repairs cluster availability when a primary DB instance becomes unavailable. Aurora elects an Aurora Replica to become the new primary DB instance. The AWS Advanced Rust Driver Wrapper uses the **Enhanced Failover Plugin** to detect the topology change and reconnect with minimal downtime.

A connection returned by the wrapper is logical: the underlying physical connection is connected to one DB instance, but the application does not need to manage that instance directly. When the instance fails, Aurora starts its failover and the wrapper intercepts the resulting communication error. The wrapper discovers an available instance, reconnects the physical connection, and signals the application so it can reconfigure session state and replay work as needed.

![The failover plugin sits in the plugin chain between the connection and the default plugin, and replaces the physical connection to instance C with a candidate connection to instance A or B.](/img/rust/failover-overview.svg#gh-light-mode-only)
![The failover plugin sits in the plugin chain between the connection and the default plugin, and replaces the physical connection to instance C with a candidate connection to instance A or B.](/img/rust/failover-overview-dark.svg#gh-dark-mode-only)

*Your application holds a logical connection. The failover plugin intercepts communication errors on the physical connection to instance C, opens a candidate connection to instance A or B through the rest of the plugin chain, and swaps it in. Solid arrows are the current connection path; dashed arrows are candidate connections.*

:::info Available since
1.0.0 (default plugin)
:::

## How the enhanced failover process works

The host list provider delegates topology discovery to a cluster topology monitor that runs in its own background task, one per cluster, rather than repeating the work on each connection's failover path. Connections that encounter a communication error request a refresh and wait while the monitor detects and confirms the new writer. Once the topology is available, all waiting connections can resume and reconnect:

![Two connections hit errors at different times and both wait while the topology monitor detects the new writer, then both are notified together and reconnect.](/img/rust/failover-wait-timeline.svg#gh-light-mode-only)
![Two connections hit errors at different times and both wait while the topology monitor detects the new writer, then both are notified together and reconnect.](/img/rust/failover-wait-timeline-dark.svg#gh-dark-mode-only)

*Each connection that hits a communication error requests a topology refresh and waits. The topology monitor detects the new writer, notifies every waiting connection at once, and keeps monitoring at a high rate for 30 seconds. Relative time, not to scale.*

The monitor normally refreshes topology at a slow rate. During writer discovery it can enter a high-rate period, which typically also continues for 30 seconds after a new writer is detected, so that readers have time to return to the topology. This reduces duplicate work, allows multiple connections to share the result, and scales better when several connections fail together.

The monitor normally prefers a writer connection because a writer provides a current view of cluster topology. In exceptional cases it may temporarily use a reader, but it returns to a writer as soon as possible. Topology learned from a reader can be stale briefly after a failover.

When the topology must be confirmed, the monitor probes cluster instances in parallel and asks each connection whether it is a writer. It stops the probes when a writer is found. Reader results can also contribute to a stable topology before the monitor reports the refreshed topology:

![One task per instance checks its own role; the reader's report that the writer changed wakes waiting connections early, and the new writer's own role check confirms it.](/img/rust/failover-writer-probe.svg#gh-light-mode-only)
![One task per instance checks its own role; the reader's report that the writer changed wakes waiting connections early, and the new writer's own role check confirms it.](/img/rust/failover-writer-probe-dark.svg#gh-dark-mode-only)

*The monitor task starts one task per instance, and each task checks its own role. A reader that sees the writer change publishes that topology at once, which wakes waiting connections. The writer is confirmed only when instance-1's own role check says yes, so the old writer's stale topology is not used. Relative time, not to scale.*

This direct role check avoids relying solely on a reader's potentially stale topology information. The monitor stops unnecessary instance probes after a writer is confirmed and continues topology updates at the high refresh rate while the cluster stabilizes.

## How to enable

When `wrapper_plugins` is not specified, the wrapper loads `initial_connection,failover`, so the `failover` plugin is enabled by default. The `failover` plugin is the enhanced implementation described on this page. To select it explicitly, include `failover` in `wrapper_plugins`. Setting `wrapper_plugins` replaces the default list, so also list `initial_connection` if you want to keep it.

```rust
use aws_advanced_rust_wrapper_tokio_postgres::{App, connect};

let app = App::new();
let mut client = connect(
    &app,
    "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
     user=<username> password=<password> dbname=mydb \
     wrapper_plugins=initial_connection,failover failover_timeout_ms=300000",
    tls,
)
.await?;

```

Verify plugin compatibility within your Rust configuration using the [compatibility guide](./compatibility).

:::warning Only one failover plugin at a time
Only one failover plugin may be enabled per connection. Do not use `failover` together with the other `gdb_failover` plugin at the same time for the same connection.
:::

## Enhanced failover parameters

In addition to parameters for the underlying database driver, configure the following Rust properties to control enhanced failover behavior. Units and parameter spelling are wrapper-specific.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `failover_mode` | String | No | depends on URL | Defines the target role during failover: `strict_writer`, `reader_or_writer`, or `strict_reader`. A cluster reader endpoint defaults to `reader_or_writer`; every other URL defaults to `strict_writer`. |
| `cluster_instance_host_pattern` | String | Required for IP addresses and custom domains; otherwise No | derived from recognizable RDS endpoints | Pattern used to build instance endpoints when the connection host is not a recognizable RDS endpoint. Use `?` as the instance identifier placeholder. A pattern without `?`, or one that points at an RDS Proxy or a custom cluster endpoint, is rejected. |
| `cluster_topology_refresh_rate_ms` | Integer | No | `30000` | Regular interval at which the topology monitor refreshes the cluster when it is stable. *(ms)* |
| `failover_timeout_ms` | Integer | No | `300000` | Maximum time allowed to reconnect to a new writer or reader after failover starts. When it runs out, the call returns `FailoverError::Failed`. *(ms)* |
| `cluster_topology_high_refresh_rate_ms` | Integer | No | `100` | Interval between topology updates during the high-rate period after a new writer is detected. *(ms)* |
| `failover_reader_host_selector_strategy` | String | No | `random` | Strategy used to select a reader node during reader failover: `random`, `round_robin`, `weighted_random`, or `highest_weight`. See [Host Selection Strategies](./host-selection-strategies). |
| `cluster_id` | String | Required when one application uses multiple clusters; otherwise No | derived from the endpoint | Unique identifier for a cluster. Connections with the same identifier share one topology monitor and cache; different clusters must use different identifiers. When unset, the identifier is derived from the instance host pattern, which every cluster in the same account and region has in common, so set it whenever one application connects to more than one cluster. See [Cluster ID](./cluster-id). |
| `enable_connect_failover` | Boolean | No | `false` | Enables cluster-aware failover when the initial connection fails because of a network error. The initial connection may be redirected to another instance. |
| `connect_timeout` | Integer | No | none (topology monitor: `5000`) | Time limit for every connection the wrapper opens, including your application's connections and the reconnects during a failover. An attempt that runs out fails as a network error (SQLSTATE `08001`). Unset or `0` disables the limit. The topology monitor uses `5000` and the Blue/Green status monitor `10000` unless you set it. To set it for the topology monitor alone, write it as `topology_monitoring_connect_timeout`. *(ms)* |
| `socket_timeout` | Integer | No | none (topology monitor: `5000`) | Time limit for each call that waits on the database, measured over the whole call, including reading every row of the result. A call that runs out fails as a network error (SQLSTATE `08006`) and its connection is closed, so the failover plugin replaces it. Unset or `0` disables the limit. The topology monitor uses `5000` and the Blue/Green status monitor `10000` unless you set it. See [Detecting an unresponsive instance](#detecting-an-unresponsive-instance). *(ms)* |
| `skip_failover_on_interrupted_thread` | Boolean | No | `false` | When `true`, the plugin never starts a failover. Rust has no thread interruption, so this disables failover unconditionally. |
| `global_cluster_instance_host_patterns` | String | Yes for Aurora Global Databases; otherwise No | none | Comma-separated instance host patterns for an Aurora Global Database, one per region, each using `?` as the instance identifier placeholder. When the region cannot be read from a pattern's hostname, prefix it with the region, as `[us-east-1]?.my-domain.example.com` or `us-east-1:?.my-domain.example.com`. Read only with the `global_aurora_pg` and `global_aurora_mysql` dialects. |
| `gdb_accessible_regions` | String | No | all regions | Comma-separated list of AWS regions the application can reach, for an Aurora Global Database. When set, topology monitoring, host selection, and failover only use instances in these regions. It cannot be combined with custom-domain entries in `global_cluster_instance_host_patterns`. |
| `skip_inactive_writer_cluster_endpoint_check` | Boolean | No | `false` | For Aurora Global Databases. When `true`, an initial connection to a cluster writer endpoint in a secondary region, which is inactive and does not point at the current writer, skips the check that the endpoint resolved to the writer. |

### Host pattern

When connecting through an IP address, CNAME, custom domain, or another endpoint that does not contain a recognizable RDS instance pattern, set `cluster_instance_host_pattern`. Use `?` as the placeholder for the DB instance identifier. For example, if instance endpoints follow `instanceIdentifier.customHost`, use `?.customHost` as the pattern. The wrapper uses this pattern to build per-instance endpoints while it discovers topology.

:::warning
When using a CNAME or custom domain, set both the instance host pattern and the cluster identifier. Without the pattern, topology discovery cannot construct resolvable per-instance hostnames.
:::

### Configuring topology-monitoring connections

The topology monitor opens its own connections to query topology and verify the writer. To apply connection-specific settings, prefix the setting with `topology_monitoring_`. This lets you use shorter timeouts for monitor connections than for application connections, preventing an unavailable node from blocking topology discovery indefinitely.

```rust
// The prefix is stripped and the setting applies only to the topology monitor's
// own connections. connect_timeout (milliseconds) bounds how long the monitor waits
// to connect to an instance; it defaults to 5000 for monitoring connections.
let conn_str = "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb \
                wrapper_plugins=initial_connection,failover \
                topology_monitoring_connect_timeout=3000";

```

The monitor is shared once per `cluster_id`, and the first connection that creates it supplies the monitor's connection context. Connections that share a cluster identifier therefore share the monitor and its database context. For details on monitor sharing and multi-connection scenarios, see [Cluster ID](./cluster-id).

The topology monitor uses the prefixed driver and wrapper properties to build its monitoring connection. The monitor uses the same cluster topology cache for all connections that share the cluster identifier.

## Failover errors

When failover occurs, the AWS Advanced Rust Driver Wrapper signals the outcome by returning
a specific **error variant**.

| Error variant | Connection valid? | Reusable? | What to do |
|---|:---:|:---:|---|
| `FailoverError::Failed` | No | No | Failover could not find a new instance. Wait until the server is available, then reconnect. |
| `FailoverError::Success` | Yes | Yes | Failover succeeded outside a transaction. Re-apply untracked session settings, then replay the last statement. |
| `FailoverError::TransactionStateUnknown` | Yes | Yes | Failover happened inside a transaction. Re-apply untracked session settings, restart the transaction, replay all its statements. |

### FailoverError::Failed

The original connection failed, and the wrapper could not reconnect to a new instance before `failover_timeout_ms` elapsed. The connection is dead (`is_connection_dead()` returns `true`). Drop it, wait until the server is available, and open a new connection.

### FailoverError::Success

Failover succeeded outside a transaction, and the connection now points at another instance. The statement that was interrupted did not complete. Keep the same connection, re-apply any session settings the wrapper does not track (see [Session state](./session-state)), and run the statement again (`is_operation_retriable()` returns `true`).

### FailoverError::TransactionStateUnknown

Failover happened inside a transaction. The wrapper cannot tell whether the transaction committed, so treat the outcome as unknown. The connection is valid: re-apply any session settings the wrapper does not track, start the transaction again, and replay every statement in it. With `aws-advanced-rust-wrapper-tokio-postgres`, calling `commit()` on a transaction whose state became unknown also returns this error.

:::caution Do not dispose the connection on failover errors
The wrapper establishes a new internal connection before returning the error, and reuses the
same connection object rather than replacing it. If you close or discard the connection
object when handling the error, you lose that ready-to-use connection. Check the error type
first and reuse the connection when failover succeeded.
:::

## Handling failover errors in code

With `aws-advanced-rust-wrapper-tokio-postgres`, every call returns `Result<_, Error>`, and a failover
outcome arrives as `Error::Failover(FailoverError)`. Both types are exported by
the crate:

```rust
use aws_advanced_rust_wrapper_tokio_postgres::{AwsGenericClient, Error, FailoverError, connect};

match client.query("SELECT * FROM orders WHERE id = $1", &[&order_id]).await {
    Ok(rows) => handle(rows),
    Err(Error::Failover(FailoverError::Success { .. })) => {
        // Same client, now connected to the new writer. Tracked session
        // settings are already re-applied; re-apply any others, then run
        // the statement again.
    }
    Err(Error::Failover(FailoverError::TransactionStateUnknown { .. })) => {
        // Start the transaction again and replay every statement in it.
    }
    Err(Error::Failover(FailoverError::Failed { .. })) => {
        // The connection is dead. Open a new one.
        client = connect(&app, &conn_str, tls.clone()).await?;
    }
    Err(other) => return Err(other),
}
```

With `aws-advanced-rust-wrapper-sqlx-postgres` and `aws-advanced-rust-wrapper-sqlx-mysql`, calls return `sqlx::Error`. Pass the
error to `as_failover_error`, which both crates export along with `FailoverError`, to
get the failover outcome back:

```rust
use aws_advanced_rust_wrapper_sqlx_postgres::{AwsPgConnection, FailoverError, as_failover_error};

match sqlx::query("SELECT * FROM orders").fetch_all(&mut conn).await {
    Ok(rows) => handle(rows),
    Err(e) => match as_failover_error(&e) {
        Some(FailoverError::Success { .. }) => { /* run the statement again */ }
        Some(FailoverError::TransactionStateUnknown { .. }) => { /* restart the transaction */ }
        Some(FailoverError::Failed { .. }) => {
            conn = AwsPgConnection::connect(&app, &url).await?;
        }
        None => return Err(e),
    },
}
```

`FailoverError` also has three helpers: `is_connection_valid()` is `true` for `Success`
and `TransactionStateUnknown`, `is_operation_retriable()` is `true` only for `Success`,
and `is_connection_dead()` is `true` only for `Failed`. Each variant carries the
original error as `cause`.

## What starts a failover

The plugin starts a failover when a call fails with a network error. It classifies
errors by SQLSTATE: on PostgreSQL that means class `08` and codes such as `57P01`; on
MySQL, class `08`. With `failover_mode=strict_writer` it also fails over when the server
reports that the connection is read-only (`25006` on PostgreSQL, error `1290` or `1836`
on MySQL), which happens when the instance you are connected to is no longer the writer.
Closing a connection never starts a failover.

If the call that failed was inside a transaction and the error was not a network
error, such as a read-only error in `strict_writer` mode, the plugin rolls the
transaction back on the old connection before it reconnects, waiting at most 5
seconds. After a network error it skips the rollback, because the server ends the
transaction when the session closes. Either way the call returns
`FailoverError::TransactionStateUnknown` instead of `Success`.

After a failover inside a transaction, the transaction guard has no transaction left
to commit. Start a new transaction and replay its statements. Dropping a transaction
guard without calling `commit()` or `rollback()` rolls the transaction back.

## Detecting an unresponsive instance

An instance that stops answering without closing the socket does not produce a
network error, so a call can wait until the operating system gives up. Set
`socket_timeout` to turn that wait into a failover:

```rust
// main.rs
let conn_str = "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb \
                wrapper_plugins=initial_connection,failover socket_timeout=10000";
```

:::warning
The limit covers the whole call, not each network read. A query that legitimately
runs longer than `socket_timeout`, or that returns a large result, fails, and its
connection is closed. Set the value above your slowest expected query.
:::

`ping()` and `check_connection()` are not bounded by `socket_timeout`.

The plugin turns itself off when the connection host is an RDS Proxy endpoint, because
the proxy handles failover itself.

Right after a failover, a cluster writer endpoint can still resolve to an instance that
is no longer the writer. When a new connection through the writer endpoint lands on a
reader and the topology does not yet name an instance writer to redirect to, the
connection fails with an `Error::HostSelection` whose message ends "indicates stale
DNS after a failover. Retry the connection." Retry the connection after a short wait.

## Session state on failover

The wrapper re-applies the session settings it tracks to the new connection before
your call returns: the PostgreSQL `search_path`, the MySQL current database (`USE`),
the default transaction isolation level, and the default read-only mode. See
[Session state](./session-state) for the statements it recognizes.

Other session state does not move to the new connection, such as the time zone,
`statement_timeout`, `sql_mode`, temporary tables, advisory locks, and prepared
statements. After `FailoverError::Success` or `FailoverError::TransactionStateUnknown`,
re-apply those before you replay work.

## Aurora Global Databases and RDS Multi-AZ DB clusters

Failover also works with an RDS Multi-AZ DB cluster, with the same properties as an
Aurora cluster. See [RDS Multi-AZ DB Clusters](./multi-az-db-clusters) for the
database permissions the wrapper needs.

Failover also works across the regions of an Aurora Global Database. Give
`global_cluster_instance_host_patterns` one instance host pattern per region. The topology
monitor then tracks the instances of every region, and failover follows `failover_mode`
across all of them. To keep connections in the regions the application can reach, list
those regions in `gdb_accessible_regions`. See [Aurora Global Databases](./global-databases)
for the recommended writer and reader configurations.

For region-aware failover, with a home region and separate modes for when the writer is
in or out of it, use the [Global Database Failover Plugin](./using-plugins/gdb-failover)
(`gdb_failover`) instead of `failover`. It ignores `failover_mode`.

```rust
let conn_str = "host=my-global-db.global-xyz.global.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb \
                wrapper_plugins=initial_connection,failover \
                global_cluster_instance_host_patterns=?.xyz1.us-east-1.rds.amazonaws.com,?.xyz2.us-west-1.rds.amazonaws.com \
                gdb_accessible_regions=us-east-1,us-west-1";
```

A failover in `strict_writer` mode reconnects to the writer in whichever region is
currently the primary.
