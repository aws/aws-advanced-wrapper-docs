---
title: Database URL Type Compatibility
---

This page is part of the [Compatibility Guide](../compatibility) and explains plugin compatibility with database endpoints. Many endpoint types can be used with the AWS Advanced Rust Driver Wrapper, but some endpoints are not compatible with some plugins.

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
| [`failover`](../enhanced-failover) | ✅ | ✅ | ✅ | ✅ [^1] | ✅ | ✅ | ✅ | ❌ [^2] | ❌ [^3] | ❌ [^4] | ❌ [^5] | ✅ [^6] | ✅ [^6] | 
| [`gdb_failover`](../using-plugins/gdb-failover) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ [^2] | ❌ [^7] | ❌ [^4] | ❌ [^5] | ✅ [^8] | ✅ [^8] | 
| [`iam`](../using-plugins/iam-authentication) | ✅ [^9] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ [^10] | ✅ [^11] | ✅ [^11] | 
| [`aws_secrets_manager`](../using-plugins/aws-secrets-manager) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ [^12] | ✅ [^12] | 
| [`federated_auth`](../using-plugins/federated-auth) | ✅ [^9] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ [^10] | ✅ [^11] | ✅ [^11] | 
| [`okta`](../using-plugins/okta-auth) | ✅ [^9] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ [^10] | ✅ [^11] | ✅ [^11] | 
| [`initial_connection`](../using-plugins/initial-connection-strategy) | ✅ | ✅ | ✅ | ✅ [^13] | ❌ [^14] | ✅ | ✅ | ❌ [^14] | ❌ [^14] | ❌ [^4] | ❌ [^5] | ❌ [^14] | ❌ [^14] | 
| [`bg`](../using-plugins/blue-green) | ❌ [^15] | ✅ | ✅ | ✅ | ✅ | ❌ [^16] | ❌ [^16] | ✅ | ❌ [^17] | ❌ [^4] | ❌ [^5] | ✅ [^18] | ❌ [^19] | 
| [`auto_read_write_splitting`](../using-plugins/read-write-splitting) | ✅ | ✅ | ✅ | ✅ [^20] | ✅ | ✅ | ✅ | ❌ [^21] | ❌ [^21] | ❌ [^4] | ❌ [^5] | ✅ [^6] | ✅ [^6] | 

## Aurora data groups and DB cluster groups

[Aurora data groups](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-data-groups.html) and [database cluster groups for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/databaseclustergroups.html) are in preview.
Their endpoints do not lead to a fixed set of database instances, so the `failover`, `gdb_failover`, `initial_connection`, `auto_read_write_splitting` and `bg` plugins are not compatible with either endpoint.
The default plugins are `initial_connection,failover`, so set `wrapper_plugins` explicitly when you connect to either endpoint, either empty to load no plugins or to an authentication plugin:

```rust
// main.rs
let conn_str = "host=<cluster-group-name>.rw-<XYZ>.db-cluster-group.<region>.rds.amazonaws.com \
                port=5432 user=<username> password=<password> dbname=<database> sslmode=require \
                wrapper_plugins=";
let mut client = connect(&app, conn_str, tls).await?;
```

IAM database authentication is not available yet at the routing endpoint, so the `iam`, `federated_auth` and `okta` plugins work only at a data group endpoint.
At a data group endpoint the wrapper parses the region from the host.
To use IAM database authentication with a DB cluster group, connect directly to a member cluster.
See [IAM Authentication Plugin](../using-plugins/iam-authentication).

The routing layer closes every connection 12 hours after it opens, and closes a connection after 30 minutes without traffic.
To retire connections before those limits, see the [Connection Lifetime Plugin](../using-plugins/connection-lifetime#aurora-db-cluster-group-routing-endpoints).


## Notes

[^1]: Supported, but this wrapper has no custom endpoint plugin, so failover may reconnect to an instance that is not a member of the custom endpoint.

[^2]: An RDS Proxy performs its own failover. Connecting through that endpoint with a simple retry is the recommended configuration for handling a failover event.

[^3]: Aurora Limitless shard groups manage their own routing; the failover plugin does not operate on the Limitless shard-group endpoint.

[^4]: A data group endpoint follows its data group when the data group moves to another DB cluster. Plugins that discover the cluster topology record the instances of the DB cluster that holds the data group when the connection opens. After a move those instances no longer reach the data group, and the move also ends every open session in the data group's databases. Connect without topology-based plugins and reconnect through the data group endpoint after a move.

[^5]: The routing endpoint connects to an AWS-managed routing layer that sends each statement to the writer instance of the member cluster that holds the data. It exposes no instance topology and rejects most catalog queries, so there is nothing for this plugin to act on. To use the plugin, connect to a member cluster's own endpoints instead.

[^6]: Supported, but the wrapper cannot recognize an IP address or custom domain as an RDS endpoint, so set `cluster_instance_host_pattern` (using `?` as the instance-identifier placeholder) so topology can build per-instance endpoints; set `cluster_id` as well when using a custom domain.

[^7]: Aurora Limitless shard groups manage their own routing; the global database failover plugin does not operate on the Limitless shard-group endpoint.

[^8]: Supported, but the wrapper cannot recognize an IP address or custom domain as an RDS endpoint, so set `global_cluster_instance_host_patterns` (one region-prefixed pattern per region) and `failover_home_region` so the plugin can build per-region topology.

[^9]: Requires the `initial_connection` plugin. A global endpoint carries no region and points at the current primary cluster, so it must be resolved to the writer instance before the IAM token is generated.

[^10]: IAM database authentication is not available yet at the routing endpoint, so this plugin cannot sign in through it. To use IAM database authentication, connect directly to a member cluster. See [IAM and API permissions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/databaseclustergroups-iam.html).

[^11]: Supported, but the wrapper cannot derive the token host or region from an IP address or custom domain, so set `iam_host` to a valid RDS endpoint (and `iam_region` if it cannot be parsed) so the IAM token is generated for the right host.

[^12]: Supported. The plugin never reads the region from the hostname: it uses `secrets_manager_region`, or the region in the secret ARN, and `us-east-1` when neither is given.

[^13]: Supported, but by default the plugin passes an Aurora custom endpoint through unchanged. Setting `endpoint_substitution_role` to `any` or `reader` makes it pick an instance from the cluster topology, which may not be a member of the custom endpoint.

[^14]: The initial connection plugin needs a cluster endpoint to resolve; this endpoint points at a single host or has no discoverable topology.

[^15]: AWS does not support Blue/Green deployments on Aurora global databases.

[^16]: AWS Blue/Green deployments are not available for RDS Multi-AZ DB clusters (only for Multi-AZ DB instance deployments).

[^17]: Aurora Limitless shard groups manage their own routing; the Blue/Green plugin does not operate on the Limitless shard-group endpoint.

[^18]: Supported, but the Blue/Green plugin resolves the deployment from a recognizable RDS endpoint; connecting via an IP address requires providing the RDS endpoint information the plugin needs to identify the deployment.

[^19]: The Blue/Green plugin resolves the deployment from a recognizable RDS endpoint; it cannot follow a switchover behind a custom domain name.

[^20]: Supported, but this wrapper has no custom endpoint plugin, so a read may run on a reader that is not a member of the custom endpoint.

[^21]: The read/write splitting plugin needs the cluster topology to find the readers; this endpoint does not expose one.

