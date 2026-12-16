---
title: Database URL Type Compatibility
---

This page is part of the [Compatibility Guide](../compatibility) and explains plugin compatibility with database endpoints. Many endpoint types can be used with the AWS Advanced Ruby Driver Wrapper, but some endpoints are not compatible with some plugins.

## Endpoint types

- [Aurora Global Database Endpoint](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-connecting.html) — `<global-db-name>.global-<XYZ>.global.rds.amazonaws.com`
- [Aurora Cluster Writer Endpoint](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Cluster.html) — `<cluster-name>.cluster-<XYZ>.<region>.rds.amazonaws.com`
- [Aurora Cluster Reader Endpoint](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Reader.html) — `<cluster-name>.cluster-ro-<XYZ>.<region>.rds.amazonaws.com`
- [Aurora Cluster Custom Endpoint](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Custom.html) — `<custom-endpoint-name>.cluster-custom-<XYZ>.<region>.rds.amazonaws.com`
- [Aurora Instance Endpoint](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Instance.html) — `<instance-name>.<XYZ>.<region>.rds.amazonaws.com`
- [RDS Multi-AZ DB Cluster Writer Endpoint](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-connection-management.html) — `<cluster-name>.cluster-<XYZ>.<region>.rds.amazonaws.com`
- [RDS Multi-AZ DB Cluster Reader Endpoint](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-connection-management.html) — `<cluster-name>.cluster-ro-<XYZ>.<region>.rds.amazonaws.com`
- [RDS Instance Endpoint](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-connection-management.html) — `<instance-name>.<XYZ>.<region>.rds.amazonaws.com`
- [RDS Proxy Endpoint](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy-endpoints.html) — `<proxy-name>.proxy-<XYZ>.<region>.rds.amazonaws.com`
- [DB Shard Group Endpoint (Aurora Limitless)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/limitless-shard.html) — `<shard-group-name>.shardgrp-<XYZ>.<region>.rds.amazonaws.com`
- [Aurora Data Group Endpoint (preview)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-data-groups-endpoints.html) — `<data-group-endpoint-name>.<XYZ>.data-group.<region>.rds.amazonaws.com`
- [Aurora DB Cluster Group Routing Endpoint (preview)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/databaseclustergroups-connection-management.html) — `<cluster-group-name>.rw-<XYZ>.db-cluster-group.<region>.rds.amazonaws.com`
- [IP address](https://en.wikipedia.org/wiki/IP_address) — `IPv4 or IPv6, for example 8.8.0.0`
- User custom domain (CNAME alias) — `any other domain name, for example my-database.my-domain.com`
## Compatibility matrix

Legend: ✅ compatible · ❌ not compatible · a numbered footnote `[^n]` links to the reason in [Notes](#notes) · blank = no constraint recorded.

| Plugin | Aurora Global Database Endpoint | Aurora Cluster Writer Endpoint | Aurora Cluster Reader Endpoint | Aurora Cluster Custom Endpoint | Aurora Instance Endpoint, RDS Instance Endpoint | RDS Multi-AZ DB Cluster Writer Endpoint | RDS Multi-AZ DB Cluster Reader Endpoint | RDS Proxy Endpoint | DB Shard Group Endpoint (Aurora Limitless) | Aurora Data Group Endpoint | Aurora DB Cluster Group Routing Endpoint | IP address | User custom domain (CNAME alias) | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| [`custom_endpoint`](../using-plugins/custom-endpoint) | ❌ [^1] | ❌ [^1] | ❌ [^1] | ✅ | ❌ [^1] | ❌ [^1] | ❌ [^1] | ❌ [^1] | ❌ [^1] | ❌ [^1] | ❌ [^1] | ❌ [^1] | ❌ [^1] | 
| [`failover`](../enhanced-failover) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ [^2] | ❌ [^3] | ❌ [^4] | ❌ [^5] | ✅ [^6] | ✅ [^6] | 
| [`gdb_failover`](../using-plugins/gdb-failover) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ [^2] | ❌ [^7] | ❌ [^4] | ❌ [^5] | ✅ [^8] | ✅ [^8] | 
| [`iam`](../using-plugins/iam-authentication) | ✅ [^9] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ [^10] | ✅ [^11] | ✅ [^11] | 
| [`secrets_manager`](../using-plugins/aws-secrets-manager) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ [^12] | ✅ [^12] | 
| [`federated_auth`](../using-plugins/federated-auth) | ✅ [^9] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ [^10] | ✅ [^11] | ✅ [^11] | 
| [`okta`](../using-plugins/okta-auth) | ✅ [^9] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ [^10] | ✅ [^11] | ✅ [^11] | 
| [`initial_connection`](../using-plugins/initial-connection-strategy) | ✅ | ✅ | ✅ | ✅ [^13] | ❌ [^14] | ✅ | ✅ | ❌ [^14] | ❌ [^14] | ❌ [^4] | ❌ [^5] | ❌ [^14] | ❌ [^14] | 
| [`bg`](../using-plugins/blue-green) | ❌ [^15] | ✅ | ✅ | ✅ | ✅ | ❌ [^16] | ❌ [^16] | ✅ | ❌ [^17] | ❌ [^4] | ❌ [^5] | ✅ [^18] | ❌ [^19] | 

## Aurora data groups and DB cluster groups

[Aurora data groups](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-data-groups.html) and [database cluster groups for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/databaseclustergroups.html) are in preview.
Their endpoints do not lead to a fixed set of database instances, so the `failover`, `gdb_failover`, `initial_connection`, `custom_endpoint` and `bg` plugins are not compatible with either endpoint.
The default plugins are `failover,initial_connection`, so when you connect to either endpoint, set `wrapper_plugins` explicitly, for example to `''` or to an authentication plugin.

IAM database authentication is not available yet at the routing endpoint, so the `iam`, `federated_auth` and `okta` plugins work only at a data group endpoint, where the wrapper parses the region from the host.
To use IAM database authentication with a DB cluster group, connect directly to a member cluster.
See [IAM Authentication Plugin](../using-plugins/iam-authentication).

The routing layer closes every connection 12 hours after it opens, and closes a connection after 30 minutes without traffic.
To retire connections before those limits, see the [Connection Lifetime Plugin](../using-plugins/connection-lifetime#aurora-db-cluster-group-routing-endpoints).

### Active Record at a DB cluster group routing endpoint

Active Record sends setup statements on every new connection, and a DB cluster group routing endpoint rejects some of them.
Both failures below also happen with the stock Active Record adapters and no wrapper.
Data group endpoints are not affected, because they connect to a DB cluster directly.

| Adapter | Error | Workaround |
| --- | --- | --- |
| `aws_postgresql` | `PG::FeatureNotSupported: APG catalog query rewrite is not yet supported` | None through Active Record. Connect Active Record to a DB cluster endpoint instead, or use the wrapper's `pg` connection without Active Record |
| `aws_mysql2`, `aws_trilogy` | `Variable 'sql_mode' can't be set to the value of 'CONCAT(...)'` | Set a literal `sql_mode` under `variables` |

**PostgreSQL:** the `aws_postgresql` adapter queries the `pg_type` system catalog to build its type map, and the routing layer does not support system catalog queries.
No Active Record setting skips the query, so there is no workaround through Active Record.
The wrapper's `pg` connection, `WrapperPgConnection`, does not run that query, so you can use it without Active Record:

```ruby
# main.rb
require 'aws_advanced_ruby_driver_wrapper/postgresql'

conn = AwsAdvancedRubyDriverWrapper::WrapperPgConnection.new(
  host: '<cluster-group-name>.rw-<XYZ>.db-cluster-group.<region>.rds.amazonaws.com',
  dbname: '<database>',
  user: '<username>',
  password: '<password>',
  sslmode: 'require',
  wrapper_plugins: ''
)
puts conn.exec('SELECT 1').getvalue(0, 0)
conn.close
```

**MySQL:** the `aws_mysql2` and `aws_trilogy` adapters set `sql_mode` to an expression built from `@@sql_mode`, and the routing layer accepts only a literal value.
Set a literal `sql_mode` under `variables`:

```yaml
# config/database.yml
production:
  adapter: aws_mysql2
  host: <cluster-group-name>.rw-<XYZ>.db-cluster-group.<region>.rds.amazonaws.com
  username: '<username>'
  password: '<password>'
  ssl_mode: required
  wrapper_plugins: ''
  variables:
    sql_mode: STRICT_ALL_TABLES,NO_AUTO_VALUE_ON_ZERO
```


## Notes

[^1]: The custom endpoint plugin only applies to an Aurora custom endpoint; on any other endpoint there is no custom endpoint membership to track.

[^2]: An RDS Proxy performs its own failover. Connecting through that endpoint with a simple retry is the recommended configuration for handling a failover event.

[^3]: Aurora Limitless shard groups manage their own routing; the failover plugin does not operate on the Limitless shard-group endpoint.

[^4]: A data group endpoint follows its data group when the data group moves to another DB cluster. Plugins that discover the cluster topology record the instances of the DB cluster that holds the data group when the connection opens. After a move those instances no longer reach the data group, and the move also ends every open session in the data group's databases. Connect without topology-based plugins and reconnect through the data group endpoint after a move.

[^5]: The routing endpoint connects to an AWS-managed routing layer that sends each statement to the writer instance of the member cluster that holds the data. It exposes no instance topology and rejects most catalog queries, so there is nothing for this plugin to act on. To use the plugin, connect to a member cluster's own endpoints instead.

[^6]: Supported, but the wrapper cannot recognize an IP address or custom domain as an RDS endpoint, so set `cluster_instance_host_pattern` (using `?` as the instance-identifier placeholder) so topology can build per-instance endpoints; set the cluster identifier as well when using a custom domain. Without the pattern, the wrapper logs a warning when the connection opens, and failover raises `FailoverFailedError` immediately.

[^7]: Aurora Limitless shard groups manage their own routing; the global database failover plugin does not operate on the Limitless shard-group endpoint.

[^8]: Supported, but the wrapper cannot recognize an IP address or custom domain as an RDS endpoint, so set `global_cluster_instance_host_patterns` (one region-prefixed pattern per region) and `failover_home_region` so the plugin can build per-region topology.

[^9]: Requires the `initial_connection` plugin. A global endpoint carries no region and points at the current primary cluster, so it must be resolved to the writer instance before the IAM token is generated.

[^10]: IAM database authentication is not available yet at the routing endpoint, so this plugin cannot sign in through it. To use IAM database authentication, connect directly to a member cluster. See [IAM and API permissions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/databaseclustergroups-iam.html).

[^11]: Supported, but the wrapper cannot derive the token host or region from an IP address or custom domain, so set `iam_host` to a valid RDS endpoint (and `iam_region` if it cannot be parsed) so the IAM token is generated for the right host.

[^12]: Supported, but the region cannot be parsed from an IP address or custom domain, so set `secret_region` (unless the secret id is an ARN, which already contains the region).

[^13]: Supported, but by default the plugin passes an Aurora custom endpoint through unchanged. Set `initial_connection_substitute_host` to `any` or `reader` to resolve the custom endpoint to one of its member instances.

[^14]: The initial connection plugin needs a cluster endpoint to resolve; this endpoint points at a single host or has no discoverable topology.

[^15]: AWS does not support Blue/Green deployments on Aurora global databases.

[^16]: AWS Blue/Green deployments are not available for RDS Multi-AZ DB clusters (only for Multi-AZ DB instance deployments).

[^17]: Aurora Limitless shard groups manage their own routing; the Blue/Green plugin does not operate on the Limitless shard-group endpoint.

[^18]: Supported, but the Blue/Green plugin resolves the deployment from a recognizable RDS endpoint; connecting via an IP address requires providing the RDS endpoint information the plugin needs to identify the deployment.

[^19]: The Blue/Green plugin resolves the deployment from a recognizable RDS endpoint; it cannot follow a switchover behind a custom domain name.

