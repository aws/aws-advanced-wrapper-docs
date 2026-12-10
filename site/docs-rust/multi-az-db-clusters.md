---
title: RDS Multi-AZ DB Clusters
---

An [Amazon RDS Multi-AZ DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html)
has a writer and two readable standby instances in three Availability Zones. The
AWS Advanced Rust Driver Wrapper reads the cluster's topology from the database, so it can
switch a connection to the new writer in about a second or less, given there is no
replica lag, during a minor version upgrade or OS maintenance.

## General usage

Using the wrapper with an RDS Multi-AZ DB cluster is the same as using it with an Aurora
cluster: the same plugins, properties, and failover errors apply. Connect through the
cluster writer endpoint, or the cluster reader endpoint for a read-only connection:

```
<cluster-name>.cluster-<XYZ>.<region>.rds.amazonaws.com
<cluster-name>.cluster-ro-<XYZ>.<region>.rds.amazonaws.com
```

The wrapper detects a Multi-AZ DB cluster on the first connection. To skip the
detection, set `wrapper_dialect` to `rds_multi_az_pg_cluster` or
`rds_multi_az_mysql_cluster`.

### MySQL

The topology is read from `mysql.rds_topology`. Grant every non-administrative user that
connects through the wrapper read access to it; without it, the wrapper cannot read the
topology, and failover is not available:

```sql
GRANT SELECT ON mysql.rds_topology TO 'non-admin-username'@'%';
```

```rust
let url = "mysql://<username>:<password>@my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com:3306/mydb\
           ?ssl-mode=VERIFY_IDENTITY&ssl-ca=/path/to/global-bundle.pem\
           &wrapper_plugins=initial_connection,failover";
let mut conn = AwsMySqlConnection::connect(&app, url).await?;
```

### PostgreSQL

The topology is available in Amazon RDS for PostgreSQL 13.12, 14.9, 15.4, and higher,
starting from revision R3. It is read through the `rds_tools` extension, which must be
installed on the cluster:

```sql
CREATE EXTENSION rds_tools;
```

Grant every non-administrative user that connects through the wrapper access to its
functions; without it, the wrapper cannot read the topology, and failover is not
available:

```sql
GRANT EXECUTE ON ALL FUNCTIONS IN SCHEMA rds_tools TO non-admin-username;
```

```rust
let conn_str = "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb sslmode=require \
                wrapper_plugins=initial_connection,failover";
let mut client = connect(&app, conn_str, tls).await?;
```

## Switchover time

During a minor version upgrade, the writer moves to one of the upgraded standbys, and the
[Enhanced Failover Plugin](enhanced-failover) reconnects to it. While a new writer is
being found, the topology monitor refreshes the topology every
`cluster_topology_high_refresh_rate_ms` (default `100` ms). A lower value can shorten the
switchover slightly, at the cost of more load on the database while it lasts.

## Plugin support

The [Enhanced Failover Plugin](enhanced-failover), the
[Initial Connection Strategy Plugin](using-plugins/initial-connection-strategy), the
[Automatic Read/Write Splitting Plugin](using-plugins/read-write-splitting), and the
authentication plugins work with Multi-AZ DB clusters. AWS does not offer Blue/Green
Deployments for Multi-AZ DB clusters, so the
[Blue/Green Deployment Plugin](using-plugins/blue-green) does not apply. See
[Database Type Compatibility](compatibility/database-types).
