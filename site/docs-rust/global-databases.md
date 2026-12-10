---
title: Aurora Global Databases
---

The AWS Advanced Rust Driver Wrapper supports
[Amazon Aurora Global Databases](https://aws.amazon.com/rds/aurora/global-database/), a
single Aurora database that spans several AWS regions: a primary cluster in one region
and read-only secondary clusters in others. It supports:

- in-region failover
- region-aware failover after a cross-region failover or switchover, through the
  [Global Database Failover Plugin](using-plugins/gdb-failover)
- the Aurora Global Database writer endpoint, which the
  [Initial Connection Strategy Plugin](using-plugins/initial-connection-strategy) resolves
  to the current writer instance
- stale DNS handling for a secondary region's writer cluster endpoint

## Configuration

The wrapper detects a global database and uses the `global_aurora_pg` or
`global_aurora_mysql` [dialect](development-guide/service-container#host-list-providers)
for it, so you do not set `wrapper_dialect`. Connections need
`global_cluster_instance_host_patterns` so the wrapper can reach the instances of every
region.

### Writer connections

Connect through the global writer endpoint:

```
<global-db-name>.global-<XYZ>.global.rds.amazonaws.com
```

| Parameter | Value | Notes |
|---|---|---|
| `cluster_id` | a name you choose, for example `my-global-db` | Use the same value for every connection to this global database. See [Cluster ID](cluster-id). |
| `wrapper_plugins` | `initial_connection,gdb_failover` | Add other plugins according to the [compatibility guide](compatibility/cross-plugins). |
| `failover_home_region` | the region the application runs in, for example `us-east-2` | Required, because the global endpoint carries no region. See [Global Database Failover Plugin](using-plugins/gdb-failover). |
| `global_cluster_instance_host_patterns` | `?.XYZ1.us-east-2.rds.amazonaws.com,?.XYZ2.us-west-2.rds.amazonaws.com` | One instance host pattern per region. See [Instance host patterns](#instance-host-patterns). |

```rust
let conn_str = "host=my-global-db.global-xyz.global.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb sslmode=require \
                cluster_id=my-global-db \
                wrapper_plugins=initial_connection,gdb_failover failover_home_region=us-east-2 \
                global_cluster_instance_host_patterns=?.xyz1.us-east-2.rds.amazonaws.com,?.xyz2.us-west-2.rds.amazonaws.com";
let mut client = connect(&app, conn_str, tls).await?;
```

### Reader connections

Connect through the reader endpoint of the cluster in the region you want to read from:

```
<cluster-name>.cluster-ro-<XYZ>.<region>.rds.amazonaws.com
```

| Parameter | Value | Notes |
|---|---|---|
| `cluster_id` | the same value as the writer connections | |
| `wrapper_plugins` | `initial_connection,gdb_failover` | |
| `global_cluster_instance_host_patterns` | the same value as the writer connections | |
| `active_home_failover_mode` and `inactive_home_failover_mode` | `strict_home_reader` or `home_reader_or_writer` | `home_reader_or_writer` is the default for a reader endpoint. Use `strict_home_reader` if a reader connection may not fail over to the writer. |

## Instance host patterns

`global_cluster_instance_host_patterns` is a comma-separated list with one instance host
pattern per region of the global database. Each pattern uses `?` as the placeholder for
the instance identifier. The wrapper reads each pattern's region from its hostname, so
for an RDS hostname nothing else is needed. When the hostname does not carry the region,
for example with your own domain name, prefix the pattern with its region, either as
`[us-east-1]?.my-domain.example.com` or as `us-east-1:?.my-domain.example.com`.

The connection fails to open when the property is missing or malformed, when the dialect
is not a global one, or when a region prefix is not an AWS region the wrapper recognizes.

In a `postgres://` or `mysql://` URL, percent-encode the value, since it contains `?`,
`:`, `[`, `]`, and `,`.

## Limiting the regions the application uses

When the application can reach only some regions, list them in `gdb_accessible_regions`,
for example `gdb_accessible_regions=us-east-2,us-west-2`. The topology monitor then only
opens connections to instances in those regions, and instances in other regions are left
out of the host list that failover, the initial connection plugin, and host selection
choose from. Leave it unset to treat every region as reachable.

With the [Global Database Failover Plugin](using-plugins/gdb-failover), every listed region
must be an AWS region the wrapper recognizes, and the home region must be in the list. A
failover in a writer-only mode to a writer outside the list fails at once.

A host's region is read from its hostname, so `gdb_accessible_regions` cannot be combined
with region-prefixed custom-domain patterns in `global_cluster_instance_host_patterns`: every
instance would be treated as unreachable, and the connection fails to open.

## Failover

The [Global Database Failover Plugin](using-plugins/gdb-failover) (`gdb_failover`) is the
recommended failover plugin for a global database. It compares the region of the newly
elected writer with the home region (`failover_home_region`), and applies
`active_home_failover_mode` when they match and `inactive_home_failover_mode` when they differ.
Both default to `strict_writer` for a global or regional writer endpoint, and to
`home_reader_or_writer` for every other endpoint. So a writer connection keeps writing
after a cross-region failover, across regions, while a reader connection can be kept on
readers in its own region.

The [Enhanced Failover Plugin](enhanced-failover) (`failover`) also works with a global
database: it tracks the instances of every region and fails over according to
`failover_mode`, with no notion of a home region. Use one of the two plugins, not both.

## Connecting through a secondary region's writer endpoint

Each secondary cluster of a global database keeps a regional writer cluster endpoint, but
the writer is in the primary region, so that endpoint does not front the writer. When a
connection opens through such an inactive writer endpoint, the
[Initial Connection Strategy Plugin](using-plugins/initial-connection-strategy) compares the
endpoint's region with the writer's, and two properties decide what happens:

- `inactive_cluster_writer_endpoint_substitution_role` (default `writer`) replaces the endpoint
  with the writer instance in the primary region. `none` keeps the endpoint, so the
  connection stays in its own region.
- `verify_inactive_cluster_writer_endpoint_connection_type` (default `writer`) checks that the
  connection is to a writer. `none` accepts the connection whatever its role.

:::caution
With the defaults, a connection through a secondary region's writer endpoint is moved to
the writer in the primary region, so it is writable but crosses regions. To keep it in
its own region as a read-only connection, set both properties to `none`. Until the
topology is known, the role check also applies, and keeps failing until
`open_connection_retry_timeout_ms` runs out on a read-only secondary endpoint, so set
`verify_inactive_cluster_writer_endpoint_connection_type=none` for that case too.
:::

A writer cluster endpoint in the primary region is substituted only once the topology
names the writer. On the first connection an `App` opens, the writer is not known yet,
so the connection keeps the cluster endpoint and is verified to be a writer.
`wait_for_initial_topology_ms` does not change this.

The failover plugins' stale DNS check is skipped for such an endpoint when
`skip_inactive_writer_cluster_endpoint_check=true`.

## Authentication

IAM authentication works with a global database, and so do the
[Federated Authentication](using-plugins/federated-auth) and
[Okta Authentication](using-plugins/okta-auth) plugins. A global writer endpoint carries
no region, so enable the `gdb-auth` Cargo feature to have the plugin look up the writer's
region, or set `iam_region`. See
[Using IAM authentication with Global Databases](using-plugins/iam-authentication#using-iam-authentication-with-global-databases).
