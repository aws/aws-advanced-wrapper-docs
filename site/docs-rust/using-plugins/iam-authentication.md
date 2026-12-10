---
title: IAM Authentication Plugin
---

AWS Identity and Access Management (IAM) grants users access control across
AWS services with granular permissions. The IAM Authentication Plugin enables
[IAM database authentication](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html)
for connections: instead of a static password, the plugin generates a
short-lived IAM authentication token and injects it into the connection
properties before each connection attempt. For more information on IAM, see
the [IAM documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html).


:::info Available since
Version 1.0.0
:::

:::warning Only one authentication plugin at a time
Use one authentication plugin per connection: `iam`, `aws_secrets_manager`, `federated_auth`, or `okta`. Each of them sets the credentials the connection logs in with, and the wrapper does not check that only one is configured.
:::

## Prerequisites

:::warning
The plugin is behind the `iam` Cargo feature. Enable it on your driver crate:

```toml
aws-advanced-rust-wrapper-tokio-postgres = { version = "1.0.0", features = ["iam"] }
```

Without the feature, `iam` is an unknown plugin code and the connection fails to
open.
:::

:::warning
The plugin signs each token with AWS credentials. Unless the `App` has its own
credentials handler, it resolves them through the AWS SDK for Rust default
credential chain. Temporary credentials (AWS STS, IAM roles, SSO) expire, so make
sure the source you use refreshes them. See [AWS Credentials](../aws-credentials).
:::

Then enable IAM database authentication on your RDS or Aurora instance, create an
[IAM policy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.IAMPolicy.html)
granting `rds-db:connect`, and create a database account mapped to IAM:

- MySQL: `CREATE USER iam_user IDENTIFIED WITH AWSAuthenticationPlugin AS 'RDS';`
- PostgreSQL: `CREATE USER iam_user; GRANT rds_iam TO iam_user;`

Name that account with the `user` property. The plugin refuses to connect without
one.


## Host requirements

When using IAM database authentication, the connection host must be a valid
Amazon RDS endpoint — not a custom domain or an IP address — for example
`my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com`. When connecting
through a custom Aurora cluster endpoint, set the host override parameter to a
valid RDS endpoint instead. IAM database authentication is limited to certain database
engines; see the
[IAM database authentication documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html).

:::warning Aurora DB cluster groups
IAM database authentication is not available yet at the
[Aurora DB cluster group routing endpoint](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/databaseclustergroups-connection-management.html),
so connect directly to a member cluster to use this plugin.
See [IAM and API permissions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/databaseclustergroups-iam.html).
:::


## How to enable

Add the plugin code `iam` to the `wrapper_plugins` parameter.

```rust
let conn_str = "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
                user=iam_user dbname=mydb sslmode=require \
                wrapper_plugins=iam iam_region=us-east-1";
let mut client = connect(&app, conn_str, tls).await?;

```

Verify plugin compatibility within your Rust configuration using the [compatibility guide](../compatibility).

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `iam_host` | String | No | derived from host | Overrides the hostname used to generate the IAM token. Required when connecting through a custom endpoint. The default is derived from the connection host.<br/><br/>Example: `my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com` |
| `iam_default_port` | Integer | No | connection port | Overrides the port used to generate the IAM token. When set, it takes precedence over the port in the connection string. When unset, the connection's port is used, or the dialect's default port if the connection string has none.<br/><br/>Example: `5432` |
| `iam_region` | String | If the host carries no region; otherwise No | parsed from host | Overrides the AWS region used to generate the IAM token. The default is parsed from the RDS hostname. When the hostname carries no region, for example an IP address or a custom domain, the connection fails unless this is set. For an Aurora Global Database endpoint, set this or enable the `gdb-auth` feature; see [Using IAM authentication with Global Databases](#using-iam-authentication-with-global-databases).<br/><br/>Example: `us-east-1` |
| `iam_expiration` | Integer | No | `870` | Number of seconds a generated IAM token stays in the cache before a new one is generated. The token itself is valid for 15 minutes, and the cache does not check that lifetime, so keep this at `870` or below. Values outside `0` to `86400` are capped to that range, with a warning logged. *(sec)*<br/><br/>Example: `600` |
| `iam_access_token_property_name` | String | No | `password` | The connection property name the generated token is injected into. Some underlying drivers require a specific property name for the token.<br/><br/>Example: `password` |
| `aws_profile` | String | No | default profile | Name of the AWS profile, from the shared AWS config and credentials files, that the default credential chain should use. Ignored when the `App` has its own credentials handler that returns a provider. See [AWS Credentials](../aws-credentials).<br/><br/>Example: `my-profile` |

## Using IAM authentication with Global Databases

An Aurora Global Database endpoint carries no region, and it points at whichever
regional cluster is currently the primary. The plugin needs the writer's region to
sign the token, so when you connect through a global endpoint, give it the region
in one of these ways:

- Enable the `gdb-auth` Cargo feature. When `iam_region` is not set, the plugin
  calls `rds:DescribeGlobalClusters` on each connection to find the region of the
  current writer cluster, so tokens follow the writer after a cross-region
  failover.
- Set `iam_region` to the region of the current writer cluster. The value does not
  change when the writer moves to another region.
- Enable the [Initial Connection Strategy plugin](./initial-connection-strategy)
  (`initial_connection`). It resolves the global endpoint to the writer instance
  before the token is generated, and the region is read from that instance's
  hostname.

Without any of these, the connection fails with an error that names `iam_region`
and the `gdb-auth` feature. A regional cluster endpoint (writer, reader, or custom)
already carries its region, so none of this is needed for it.

```toml
# Cargo.toml
[dependencies]
aws-advanced-rust-wrapper-tokio-postgres = { version = "1.0.0", features = ["gdb-auth"] }
```

:::warning
With `gdb-auth`, the IAM principal also needs the `rds:DescribeGlobalClusters`
permission. The RDS client that makes the call takes its region from the AWS SDK
default chain (`AWS_REGION` or the shared config file); `aws_profile` selects the
credentials only. If no region is configured, the connection fails with an error
that asks you to set `iam_region` or `AWS_REGION`.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "rds-db:connect",
                "rds:DescribeGlobalClusters"
            ],
            "Resource": "*"
        }
    ]
}
```
:::

See [Aurora Global Databases](../global-databases) for the rest of the configuration.


## Use TLS/SSL with IAM authentication

:::warning
It is strongly recommended to use a **TLS/SSL 1.2+ connection** with IAM
database authentication. IAM tokens are sent as passwords, and SSL ensures
they are encrypted in transit.
:::

**PostgreSQL (`aws-advanced-rust-wrapper-tokio-postgres`):** set `sslmode=require` and pass a TLS
connector that trusts the RDS certificate bundle. The connector verifies the
certificate; see [Configuring TLS/SSL](../configuring-tls).

```rust
let conn_str = "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
                user=iam_user dbname=mydb sslmode=require \
                wrapper_plugins=iam iam_region=us-east-1";
let mut client = connect(&app, conn_str, tls).await?;
```

**PostgreSQL (`aws-advanced-rust-wrapper-sqlx-postgres`):**

```rust
let url = "postgres://iam_user@my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com:5432/mydb\
           ?sslmode=verify-full&sslrootcert=/path/to/global-bundle.pem\
           &wrapper_plugins=iam&iam_region=us-east-1";
let mut conn = AwsPgConnection::connect(&app, url).await?;
```

**MySQL (`aws-advanced-rust-wrapper-sqlx-mysql`):**

```rust
let url = "mysql://iam_user@my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com:3306/mydb\
           ?ssl-mode=VERIFY_IDENTITY&ssl-ca=/path/to/global-bundle.pem\
           &allows_cleartext_password=true&wrapper_plugins=iam&iam_region=us-east-1";
let mut conn = AwsMySqlConnection::connect(&app, url).await?;
```

When connecting directly to an RDS or Aurora endpoint, use the AWS global
certificate bundle from the
[RDS SSL/TLS documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html).

If you connect through something that is not an RDS endpoint, such as a proxy or
your own domain name, two things change together. Set `iam_host` to a valid Amazon
RDS endpoint so the token is generated for the right host, and supply the
certificate authority for the endpoint you are *connecting* to rather than the one
you are generating the token for.


## MySQL requires the cleartext plugin

:::caution
**MySQL requires `allows_cleartext_password=true`.** RDS and Aurora MySQL IAM
authentication rely on the `mysql_clear_password` client plugin, because the IAM
token must reach the server in cleartext. `sqlx` refuses that plugin unless the
property is set, and the wrapper does **not** set it for you. Because the token is
sent in cleartext, use a TLS/SSL connection so it is encrypted in transit. This
does not apply to PostgreSQL.
:::


## Token caching

Generated tokens are cached in the `App`, keyed by host, port, user, and region.
Every connection opened through the same `App` with the same four values shares a
token, even when its AWS credentials differ. A cached token is reused until
`iam_expiration` seconds have passed. If a login fails with a cached token, the
plugin generates a fresh token and retries the connection once.

## Related

- [AWS Credentials](../aws-credentials): the plugin signs each token, so it needs
  credentials that stay valid.
- [Configuring TLS/SSL](../configuring-tls): the token is sent as the password,
  and on MySQL it is sent in cleartext.

