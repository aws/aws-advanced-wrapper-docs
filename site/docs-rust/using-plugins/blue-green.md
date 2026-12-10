---
title: Blue/Green Deployment Plugin
---

The [Blue/Green Deployment](https://docs.aws.amazon.com/whitepapers/latest/blue-green-deployments/introduction.html)
technique releases changes by shifting traffic between two identical
environments running different versions, reducing downtime and rollback risk.
During an
[RDS/Aurora Blue/Green switchover](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-switching.html),
connections to blue nodes terminate, endpoints are redirected, internal node
names change, and certificates are regenerated — all of which can disrupt an
application.

The Blue/Green Deployment Plugin minimizes that disruption by actively monitoring
switchover status and adjusting connection handling at each phase:

- **Before the switchover**, it inventories the blue and green endpoints and their IP addresses. It always connects by host name, never by IP address, so TLS server-identity checks keep working.
- **During the active switchover**, it holds new connections and queries to both blue and green nodes until the phase ends, and marks connections already open to blue nodes as stale.
- **After the switchover**, it routes connections for blue host names to the matching green host names until blue DNS is updated. A connection opened to the blue environment before the switchover raises an error on its next use instead of reaching retired blue nodes. See `bg_drop_blue_connections` below.
- **Once the green topology changes**, it rejects new connections to the old green host names until their DNS entries are removed.
- **If the switchover rolls back**, it returns to the Created phase and stops treating blue connections as stale.


:::info Available since
Version 1.0.0
:::

:::warning
**Currently supported deployments:**
- Aurora MySQL and PostgreSQL clusters
- RDS MySQL and PostgreSQL instances

**Unsupported deployments and configurations:**
- RDS MySQL and PostgreSQL Multi-AZ clusters
- Aurora Global Database for MySQL and PostgreSQL
- Connecting to database nodes using CNAME aliases

The plugin reads the deployment's status from a metadata table that only recent
database engine versions include (on RDS PostgreSQL, through the `rds_tools`
extension). When the table is missing, the plugin finds no deployment and takes no
action. See [Known limitation](#known-limitation) below for the minimum versions and
setup.

:::

![State diagram of the Blue/Green Deployment Plugin moving through Created, Preparation, In progress, Post and Completed, with a rollback path back to Created.](/img/rust/blue-green-phases.svg#gh-light-mode-only)
![State diagram of the Blue/Green Deployment Plugin moving through Created, Preparation, In progress, Post and Completed, with a rollback path back to Created.](/img/rust/blue-green-phases-dark.svg#gh-dark-mode-only)

*The plugin follows the switchover phases that RDS reports. During In progress it holds connections and queries to blue and green. During Post it routes blue host names to the matching green host names, and it returns to Created if the deployment rolls back. It always connects by host name, never by IP address.*

## How to enable

Add the plugin code `bg` to the `wrapper_plugins` parameter.

```rust
let conn_str = "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb \
                wrapper_plugins=bg,initial_connection,failover";
let mut client = connect(&app, conn_str, tls).await?;

```

Verify plugin compatibility within your Rust configuration using the [compatibility guide](../compatibility).

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `bgd_id` | String | Yes for multiple deployments; otherwise No | `1` | Identifier that distinguishes different Blue/Green Deployments. Required when supporting multiple deployments: all connection strings for the same deployment must share the same value, and different deployments must use distinct values.<br/><br/>Example: `abc-1` |
| `bg_connect_timeout_ms` | Integer | No | `30000` | Maximum waiting time for establishing new connections during a switchover while blue and green traffic is temporarily suspended. *(ms)*<br/><br/>Example: `30000` |
| `bg_baseline_ms` | Integer | No | `60000` | Baseline interval for checking Blue/Green Deployment status. Keep this below 900000 ms (15 minutes). *(ms)*<br/><br/>Example: `60000` |
| `bg_increased_ms` | Integer | No | `1000` | Increased interval for checking Blue/Green Deployment status. Configure within 500–2000 ms. *(ms)*<br/><br/>Example: `1000` |
| `bg_high_ms` | Integer | No | `100` | High-frequency interval for checking Blue/Green Deployment status. Configure within 50–500 ms. *(ms)*<br/><br/>Example: `100` |
| `bg_switchover_timeout_ms` | Integer | No | `180000` | Maximum duration allowed for switchover completion. If the process stalls or exceeds this, the wrapper assumes completion and resumes normal operations. *(ms)*<br/><br/>Example: `180000` |
| `bg_drop_blue_connections` | Boolean | No | `true` | When `true`, connections to the blue deployment that are open when the switchover starts are dropped, so the application stops using them.<br/><br/>Example: `false` |
| `bg_deployment_removed_grace_ms` | Integer | No | `30000` | Time a Blue/Green Deployment must stay absent from the status information the blue database reports before the wrapper resets its monitoring context. *(ms)*<br/><br/>Example: `30000` |

## Configuring monitoring connections

The plugin establishes dedicated monitoring connections to track Blue/Green Deployment status. To apply specific settings to these monitoring connections, prefix any configuration parameter with `blue_green_monitoring_`:

```rust
// The prefix is stripped and the setting applies only to the status monitor's own
// connections. connect_timeout (milliseconds) defaults to 10000 for these connections.
let conn_str = "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb \
                wrapper_plugins=bg,initial_connection,failover \
                blue_green_monitoring_connect_timeout=5000";

```

## Authentication for monitoring connections

The monitoring connections open through the same plugin chain as your
connections, so an authentication plugin (`iam`, `aws_secrets_manager`, `okta`,
or `federated_auth`) supplies their credentials. You do not need a static
`password` for the monitors.

:::note
The monitoring connections in one `App` use the plugin configuration of the
first connection that enabled `bg`. Use the same `wrapper_plugins` and
authentication settings for every connection to a deployment.
:::


## Known limitation

Full Blue/Green support requires a minimum database engine version that includes
a specific metadata table. When the green deployment meets the minimum version,
the plugin reads the switchover status from that table. On an older version the
table is missing, so the plugin sees no deployment and leaves connections alone,
and a switchover is handled like any other outage. This version constraint does
**not** apply to RDS MySQL.

For RDS PostgreSQL you must also install the `rds_tools` extension so the
metadata is exposed:

```sql
CREATE EXTENSION rds_tools;
```

Minimum engine versions that include the metadata table:

| Engine              | Minimum version                                                            |
|---------------------|----------------------------------------------------------------------------|
| Aurora PostgreSQL   | Engine release `17.5`, `16.9`, `15.13`, `14.18`, `13.21`, or above         |
| Aurora MySQL        | Engine release `3.07` or above                                             |
| RDS PostgreSQL      | `rds_tools v1.7` (`17.1`, `16.5`, `15.9`, `14.14`, `13.17`, `12.21`) or above |
| RDS MySQL           | No metadata-table version requirement                                      |

Aurora PostgreSQL clusters running engine release `17.7, 16.11, 15.15, 14.20,
13.23` or above experience shorter switchover downtime than earlier versions
(following the source/blue cluster's engine version).

