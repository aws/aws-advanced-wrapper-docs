---
title: Global Database Failover Plugin
---

In an [Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html),
the primary DB cluster in one AWS region is replicated to secondary clusters in
other regions. The Global Database (GDB) Failover Plugin extends failover with
awareness of these regions so it can reconnect with minimal downtime when the
primary region changes.

The plugin introduces the notion of a **home region** and lets you configure
different failover logic for the **in-home** case (the Global Database primary
region is the home region) and the **out-of-home** case (the primary region is
not the home region). For example, an application can follow the writer while
the primary is local but connect to a nearby reader once the primary moves to
another region.


:::info Available since
Version 1.0.0
:::

```mermaid
flowchart TB
  App[User Application] --> Plugin[Global Database Failover Plugin]

  %% Scene 1 — initial topology: the home region is the primary, so it holds the single writer.
  subgraph INIT["Initial state — primary is the home region"]
    direction LR
    subgraph IH[Home region]
      IHW[(Writer)]
      IHR[(Reader)]
    end
    subgraph IO[Other region]
      IOR1[(Reader)]
      IOR2[(Reader)]
    end
  end

  Plugin --> INIT

  %% Two conditions the plugin distinguishes at failover time. Only one region is
  %% ever the primary/writer, so exactly one of these applies.
  INIT -->|"primary is still the home region"| INHOME
  INIT -->|"primary has moved to another region"| OUTHOME

  subgraph INHOME["in-home mode result"]
    direction LR
    subgraph IH2[Home region · primary]
      IH2W[(Writer)]
      IH2R[(Reader)]
    end
    subgraph IO2[Other region · secondary]
      IO2R1[(Reader)]
      IO2R2[(Reader)]
    end
  end

  subgraph OUTHOME["out-of-home mode result"]
    direction LR
    subgraph IH3[Home region · secondary]
      IH3R1[(Reader)]
      IH3R2[(Reader)]
    end
    subgraph IO3[Other region · primary]
      IO3W[(Writer)]
      IO3R[(Reader)]
    end
  end
```

*There is only ever one writer — the cluster in the current primary region. The plugin compares the Global Database's current primary region with the configured home region. While the primary is still the home region, the **in-home** mode selects the failover target; once the primary moves to another region, the primary/writer relocates there and the **out-of-home** mode applies instead. Each mode chooses whether to reconnect to that writer or to a reader (in the home or another region), according to its configured value.*

## How to enable

The plugin is not enabled by default. Add the plugin code `gdb_failover` to the `wrapper_plugins` parameter. After the plugin is loaded, the failover feature is enabled.

```ruby
conn = AwsAdvancedRubyDriverWrapper::WrapperPgConnection.new(
  host: "my-global-db.global-xyz.global.rds.amazonaws.com",
  dbname: "mydb",
  wrapper_plugins: "gdb_failover",
  wrapper_dialect: "global-aurora-pg",
  failover_home_region: "us-west-1",
  global_cluster_instance_host_patterns: "?.xyz1.us-east-1.rds.amazonaws.com,?.xyz2.us-west-1.rds.amazonaws.com"
)

```

:::warning Only one failover plugin at a time
Only one failover plugin may be enabled per connection. Do not use `gdb_failover` together with the other `failover` plugin at the same time for the same connection. Configuring more than one raises a `PluginConflictError` at connection initialization.
:::

Verify plugin compatibility within your Ruby configuration using the [compatibility guide](../compatibility).

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `failover_home_region` | String | Yes for endpoints with no region; otherwise No | parsed from URL | The AWS region the application runs in. Determines which of the in-home and out-of-home modes applies. Defaults to the region parsed from the connection endpoint, and is required when the endpoint carries no region (a Global Database endpoint, an IP address, or a custom domain).<br/><br/>Example: `us-west-1` |
| `in_home_failover_mode` | String | No | depends on URL | Failover mode used while the Global Database primary region **is** the home region. Values include `strict_writer`, `home_reader_or_writer`, `strict_home_reader`, `strict_out_of_home_reader`, `strict_any_reader`, `out_of_home_reader_or_writer`, and `any_reader_or_writer`. When unset, the mode is derived from the initial connection endpoint: a writer or global writer cluster endpoint defaults to `strict_writer`, and any other endpoint defaults to `home_reader_or_writer`. This plugin does not read `failover_mode`; use this parameter and `out_of_home_failover_mode` instead. When this mode is `strict_writer` and the initial connection goes through the global writer endpoint (`.global-`), the plugin verifies the writer role at connect time and redirects to the writer if a reader is reached; see [Changed in 1.2.0](#changed-in-120).<br/><br/>Example: `strict_writer` |
| `out_of_home_failover_mode` | String | No | depends on URL | Failover mode used while the Global Database primary region **is not** the home region. Accepts the same values as the in-home mode. When unset, it is derived from the initial endpoint the same way as the in-home mode: a writer or global writer cluster endpoint defaults to `strict_writer`, and any other endpoint defaults to `home_reader_or_writer`.<br/><br/>Example: `strict_any_reader` |
| `global_cluster_instance_host_patterns` | String | Yes for Global Databases; otherwise No | none | Comma-separated instance host patterns for every Global Database region. Prefix custom-domain patterns with `[region]`. Required for Aurora Global Databases, and the only host pattern they need: `cluster_instance_host_pattern` is not required. It is only read when the database is identified as a Global Database (a `global-aurora-pg` / `global-aurora-mysql` dialect). Without `wrapper_dialect`, a Global Database is only identified when it spans more than one region. If the database is identified as a regional cluster instead (for example because `wrapper_dialect` is set to `aurora-pg`), this setting is ignored and `cluster_instance_host_pattern` applies, as with the `failover` plugin. In that case, if the connection host is an IP address or custom domain and `cluster_instance_host_pattern` is not set, the wrapper logs a warning explaining that this setting does not apply, and failover raises `FailoverFailedError` immediately. For a Global Database, set `wrapper_dialect` to a `global-aurora-*` dialect and keep this setting; for a standalone cluster, use the `failover` plugin with `cluster_instance_host_pattern`.<br/><br/>Example: `?.xyz1.us-east-1.rds.amazonaws.com,?.xyz2.us-west-1.rds.amazonaws.com` |
| `accessible_regions` | String | No | all regions | Comma-separated list of AWS regions the application can reach. When set, failover only considers nodes in these regions as candidates; topology monitoring still tracks every region. If the home region is also set, it must be included.<br/><br/>Example: `us-east-1,us-west-1` |
| `failover_timeout_sec` | Float | No | `300.0` | Maximum allowed time to attempt reconnecting to a new writer or reader instance after a cluster failover is initiated. *(sec)*<br/><br/>Example: `300.0` |
| `cluster_topology_refresh_rate_sec` | Float | No | `5.0` | Cluster topology refresh rate while the cluster is not in failover (the regular slow monitoring rate). *(sec)*<br/><br/>Example: `5.0` |
| `failover_reader_host_selector_strategy` | String | No | `random` | Strategy used to select a reader node during failover. See [host selection strategies](../host-selection-strategies) for the available values.<br/><br/>Example: `random` |
| `cluster_topology_high_refresh_rate_sec` | Float | No | `0.1` | Interval between topology updates during the high-rate period after a new writer is detected. *(sec)*<br/><br/>Example: `0.1` |
| `cluster_topology_max_instance_monitors` | Integer | No | `16` | Maximum number of per-instance topology monitors run in parallel during a topology update. When the cluster has more instances than this, only the first that many are monitored concurrently.<br/><br/>Example: `16` |
| `cluster_id` | String | Required when one application uses multiple clusters; otherwise No | `1` | Unique identifier for a cluster. Connections with the same identifier share one topology monitor and cache; different clusters must use different identifiers. See [Cluster ID](../cluster-id).<br/><br/>Example: `my-global-db` |
| `enable_connect_failover` | Boolean | No | `false` | Enables cluster-aware failover when the initial connection fails because of a network exception. The initial connection may be redirected to another instance.<br/><br/>Example: `true` |

## Configuration examples

### Writer connection with in-region failover

**Goal:** An application deployed in `us-west-1` needs a writer connection to a global database spanning `us-east-1`, `us-west-1`, and `us-east-2`.

**Solution:** configure the following:

- `failover_home_region: us-west-1` — required here, because a global endpoint carries no region for the wrapper to parse
- `in_home_failover_mode: strict_writer` and `out_of_home_failover_mode: strict_writer` — always reconnect to the writer, wherever the primary region currently is
- `global_cluster_instance_host_patterns` — one pattern per region, so the wrapper can reach individual instances
- `wrapper_dialect: global-aurora-pg` (or `global-aurora-mysql`)
- `wrapper_plugins: initial_connection,gdb_failover`
- point `host` at the global database endpoint

```yaml
# config/database.yml
production:
  adapter: aws_postgresql
  host: my-global-db.global-xyz.global.rds.amazonaws.com
  database: mydb
  username: <username>
  password: <password>
  wrapper_plugins: initial_connection,gdb_failover
  wrapper_dialect: global-aurora-pg
  failover_home_region: us-west-1
  in_home_failover_mode: strict_writer
  out_of_home_failover_mode: strict_writer
  global_cluster_instance_host_patterns: "?.xyz1.us-east-1.rds.amazonaws.com,?.xyz2.us-west-1.rds.amazonaws.com,?.xyz3.us-east-2.rds.amazonaws.com"
```

Both modes are `strict_writer`, so a switchover to another region still leaves this connection on a writer. Writes then cross regions, which costs latency — that is the trade this configuration makes to keep writes working.

### Prefer a home-region reader on cross-region failover

**Goal:** A reporting connection in `us-west-1` should read locally, and should keep preferring `us-west-1` readers even after the primary region switches over.

**Solution:** configure the following:

- `failover_home_region: us-west-1` — optional here, since a regional reader endpoint already carries the region, but stating it keeps the intent explicit
- `in_home_failover_mode: strict_home_reader` and `out_of_home_failover_mode: strict_home_reader` — stay on a reader in the home region either way
- `global_cluster_instance_host_patterns` and `wrapper_dialect` — same as above
- `wrapper_plugins: initial_connection,gdb_failover`
- point `host` at the cluster reader endpoint in `us-west-1`

```yaml
# config/database.yml
production:
  adapter: aws_postgresql
  host: my-cluster.cluster-ro-xyz2.us-west-1.rds.amazonaws.com
  database: mydb
  username: <username>
  password: <password>
  wrapper_plugins: initial_connection,gdb_failover
  wrapper_dialect: global-aurora-pg
  failover_home_region: us-west-1
  in_home_failover_mode: strict_home_reader
  out_of_home_failover_mode: strict_home_reader
  global_cluster_instance_host_patterns: "?.xyz1.us-east-1.rds.amazonaws.com,?.xyz2.us-west-1.rds.amazonaws.com,?.xyz3.us-east-2.rds.amazonaws.com"
```

This is the entry to use as the `reading` role when you pair it with a writer through `connects_to`. Reads never leave `us-west-1`, so this connection cannot write — pair it with a writer configuration for anything that does.


:::note Changed in 1.2.0
The plugin now verifies the writer role on new connections through the global writer
endpoint (`.global-`). If the connection lands on a reader — which can happen while
DNS is updating after a failover — the plugin redirects to the writer instance using
the topology from `global_cluster_instance_host_patterns`. If redirection fails (for
example because topology is not yet available), the plugin raises
`WriterRedirectFailedError`. The [Initial Connection Strategy Plugin](initial-connection-strategy)
(`initial_connection`), which is in the default plugin list, retries on
`WriterRedirectFailedError` automatically, up to `initial_connection_retry_timeout_sec`.
:::

