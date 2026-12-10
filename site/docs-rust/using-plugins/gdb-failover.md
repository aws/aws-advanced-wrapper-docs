---
title: Global Database Failover Plugin
---

In an [Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html),
the primary DB cluster in one AWS region is replicated to secondary clusters in
other regions. The Global Database (GDB) Failover Plugin extends failover with
awareness of these regions so it can reconnect with minimal downtime when the
primary region changes.

The plugin introduces the notion of a **home region** and lets you configure
different failover logic for the **active home** case (the newly elected writer
is in the home region) and the **inactive home** case (the writer is in another
region, for example after a cross-region failover). For example, an application
can follow the writer while the primary is local but connect to a nearby reader
once the primary moves to another region.


:::info Available since
Version 1.0.0
:::

![Flowchart of how the Global Database Failover Plugin picks active_home_failover_mode when the new writer is in the home region or its region cannot be read, inactive_home_failover_mode otherwise, and how the mode value picks the writer or a reader.](/img/rust/gdb-failover-modes.svg#gh-light-mode-only)
![Flowchart of how the Global Database Failover Plugin picks active_home_failover_mode when the new writer is in the home region or its region cannot be read, inactive_home_failover_mode otherwise, and how the mode value picks the writer or a reader.](/img/rust/gdb-failover-modes-dark.svg#gh-dark-mode-only)

*A Global Database has exactly one writer, in its current primary region. On failover the plugin checks whether the new writer is in your `failover_home_region`. If it is, or if its region cannot be read, `active_home_failover_mode` decides the target; otherwise `inactive_home_failover_mode` does.*

## How to enable

The plugin is not enabled by default. Add the plugin code `gdb_failover` to the `wrapper_plugins` parameter. After the plugin is loaded, the failover feature is enabled.

```rust
let conn_str = "host=my-global-db.global-xyz.global.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb sslmode=require \
                wrapper_plugins=initial_connection,gdb_failover \
                failover_home_region=us-west-1 \
                global_cluster_instance_host_patterns=?.xyz1.us-east-1.rds.amazonaws.com,?.xyz2.us-west-1.rds.amazonaws.com";
let mut client = connect(&app, conn_str, tls).await?;

```

:::warning Only one failover plugin at a time
Only one failover plugin may be enabled per connection. Do not use `gdb_failover` together with the other `failover` plugin at the same time for the same connection.
:::

Verify plugin compatibility within your Rust configuration using the [compatibility guide](../compatibility).

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `failover_home_region` | String | Yes for endpoints with no region; otherwise No | parsed from URL | The AWS region the application treats as home. Determines which of the active-home and inactive-home modes applies. Defaults to the region parsed from the connection endpoint, and is required when the endpoint carries no region (a Global Database endpoint, an IP address, or a custom domain). The value must be an AWS region the wrapper recognizes; a misspelled or unknown region fails the connection.<br/><br/>Example: `us-west-1` |
| `active_home_failover_mode` | String | No | depends on URL | Failover mode used when the newly elected writer **is** in the home region: `strict_writer`, `strict_home_reader`, `strict_out_of_home_reader`, `strict_any_reader`, `home_reader_or_writer`, `out_of_home_reader_or_writer`, or `any_reader_or_writer`. When unset, a writer or global writer cluster endpoint defaults to `strict_writer`, and any other endpoint defaults to `home_reader_or_writer`. This plugin does not read `failover_mode`, and rejects the single-region value `strict_reader`; use this parameter and `inactive_home_failover_mode` instead.<br/><br/>Example: `strict_writer` |
| `inactive_home_failover_mode` | String | No | depends on URL | Failover mode used when the newly elected writer **is not** in the home region, which is the case after a cross-region failover. Accepts the same values as `active_home_failover_mode`, with the same defaults. Set it differently from `active_home_failover_mode` to keep reads local rather than paying cross-region latency on every statement.<br/><br/>Example: `strict_any_reader` |
| `global_cluster_instance_host_patterns` | String | Yes for Global Databases; otherwise No | none | Comma-separated instance host patterns, one for every Global Database region. Prefix a custom-domain pattern with its region, as `[us-east-1]?.my-domain.example.com` or `us-east-1:?.my-domain.example.com`; the region must be one the wrapper recognizes. Required by the `global_aurora_pg` and `global_aurora_mysql` dialects. See [Aurora Global Databases](../global-databases#instance-host-patterns).<br/><br/>Example: `?.xyz1.us-east-1.rds.amazonaws.com,?.xyz2.us-west-1.rds.amazonaws.com` |
| `gdb_accessible_regions` | String | No | all regions | Comma-separated list of AWS regions the application can reach. When set, topology monitoring, host selection, and failover only use instances in these regions. Every value must be an AWS region the wrapper recognizes, and the home region must be included. In a writer-only mode, a failover to a writer outside these regions fails at once.<br/><br/>Example: `us-east-1,us-west-1` |
| `failover_timeout_ms` | Integer | No | `300000` | Maximum time for the whole failover: waiting for the new writer to be elected and reconnecting. When it runs out, the call returns `FailoverError::Failed`. *(ms)*<br/><br/>Example: `300000` |
| `cluster_topology_refresh_rate_ms` | Integer | No | `30000` | Cluster topology refresh rate while the cluster is not in failover (the regular slow monitoring rate). *(ms)*<br/><br/>Example: `30000` |
| `failover_reader_host_selector_strategy` | String | No | `random` | Strategy used to select a reader node during failover. See [host selection strategies](../host-selection-strategies) for the available values.<br/><br/>Example: `random` |
| `cluster_topology_high_refresh_rate_ms` | Integer | No | `100` | Interval between topology updates during the high-rate period after a new writer is detected. *(ms)*<br/><br/>Example: `100` |
| `cluster_id` | String | Required when one application uses multiple clusters; otherwise No | derived from the endpoint | Unique identifier for a cluster. Connections with the same identifier share one topology monitor and cache; different clusters must use different identifiers. See [Cluster ID](../cluster-id).<br/><br/>Example: `my-global-db` |
| `enable_connect_failover` | Boolean | No | `false` | Enables cluster-aware failover when the initial connection fails because of a network exception. The initial connection may be redirected to another instance.<br/><br/>Example: `true` |

## Configuration examples

### Writer connection with in-region failover

**Goal:** An application deployed in `us-west-1` needs a writer connection to a global database spanning `us-east-1`, `us-west-1`, and `us-east-2`.

**Solution:** configure the following:

- `failover_home_region=us-west-1`: required here, because a global endpoint carries no region for the wrapper to parse
- `active_home_failover_mode=strict_writer` and `inactive_home_failover_mode=strict_writer`: always reconnect to the writer, wherever the primary region currently is
- `global_cluster_instance_host_patterns`: one pattern per region, so the wrapper can reach individual instances
- `wrapper_plugins=initial_connection,gdb_failover`
- point `host` at the global database endpoint

```rust
let conn_str = "host=my-global-db.global-xyz.global.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb sslmode=require \
                cluster_id=my-global-db \
                wrapper_plugins=initial_connection,gdb_failover \
                failover_home_region=us-west-1 \
                active_home_failover_mode=strict_writer inactive_home_failover_mode=strict_writer \
                global_cluster_instance_host_patterns=?.xyz1.us-east-1.rds.amazonaws.com,?.xyz2.us-west-1.rds.amazonaws.com,?.xyz3.us-east-2.rds.amazonaws.com";
let mut client = connect(&app, conn_str, tls).await?;
```

Both modes are `strict_writer`, so a switchover to another region still leaves this connection on a writer. Writes then cross regions, which costs latency; that is the trade this configuration makes to keep writes working.

### Prefer a home-region reader on cross-region failover

**Goal:** A reporting connection in `us-west-1` should read locally, and should keep preferring `us-west-1` readers even after the primary region switches over.

**Solution:** configure the following:

- `failover_home_region=us-west-1`: optional here, since a regional reader endpoint already carries the region, but stating it keeps the intent explicit
- `active_home_failover_mode=strict_home_reader` and `inactive_home_failover_mode=strict_home_reader`: stay on a reader in the home region either way
- `global_cluster_instance_host_patterns`: same as above
- `wrapper_plugins=initial_connection,gdb_failover`
- point `host` at the cluster reader endpoint in `us-west-1`

```rust
let conn_str = "host=my-cluster.cluster-ro-xyz2.us-west-1.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb sslmode=require \
                cluster_id=my-global-db \
                wrapper_plugins=initial_connection,gdb_failover \
                failover_home_region=us-west-1 \
                active_home_failover_mode=strict_home_reader inactive_home_failover_mode=strict_home_reader \
                global_cluster_instance_host_patterns=?.xyz1.us-east-1.rds.amazonaws.com,?.xyz2.us-west-1.rds.amazonaws.com,?.xyz3.us-east-2.rds.amazonaws.com";
let mut reports = connect(&app, conn_str, tls).await?;
```

Reads never leave `us-west-1`, so this connection cannot write. Open a separate writer connection, configured as above, for anything that does.


## How the failover mode is chosen

When a failover starts, the plugin refreshes the topology, waiting for the new
writer to be elected, within `failover_timeout_ms`. It then compares the new
writer's region with the home region: `active_home_failover_mode` applies when
they match, and `inactive_home_failover_mode` when they differ. If the writer's
region cannot be read from its hostname, `active_home_failover_mode` applies and a
warning is logged.

| Mode | Reconnects to |
|---|---|
| `strict_writer` | the writer, in whichever region it was elected |
| `strict_home_reader` | a reader in the home region |
| `strict_out_of_home_reader` | a reader outside the home region |
| `strict_any_reader` | a reader in any region |
| `home_reader_or_writer` | a reader in the home region, or the writer in any region |
| `out_of_home_reader_or_writer` | a reader outside the home region, or the writer in any region |
| `any_reader_or_writer` | any instance |

Mode values ignore case and separators, so `strict_any_reader` also works. A
read-only error from the database starts a failover only when the mode in
force is `strict_writer`; a network error always does. Under an RDS Proxy
endpoint the connection opens, but failover is turned off, because the proxy
handles it.

The plugin uses the same failover errors as the
[Enhanced Failover Plugin](../enhanced-failover#failover-errors):
`FailoverError::Success`, `FailoverError::TransactionStateUnknown`, and
`FailoverError::Failed`.


## Using the plugin with failover

`gdb_failover` replaces `failover`: list one or the other. A connection that
lists both fails to open with:

```text
The 'failover' and 'gdb_failover' plugins cannot be used together: both react to a connection failure, so they would compete to replace the connection. Use 'gdb_failover' for an Aurora Global Database and 'failover' for a single-region cluster.
```

The plugin does not require a global database dialect. On a single-region
Aurora cluster it behaves like `failover`, with the home region taken from the
endpoint, but with different defaults for custom and instance endpoints
(`home_reader_or_writer` rather than `strict_writer`).

