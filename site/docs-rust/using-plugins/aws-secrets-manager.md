---
title: AWS Secrets Manager Plugin
---

The AWS Secrets Manager Plugin allows connections to use database credentials
stored as secrets in [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/).
When a new connection is created with this plugin enabled, the plugin
retrieves the secret and creates the connection with the credentials inside
it.


:::info Available since
Version 1.0.0
:::

:::warning Only one authentication plugin at a time
Use one authentication plugin per connection: `aws_secrets_manager`, `iam`, `federated_auth`, or `okta`. Each of them sets the credentials the connection logs in with, and the wrapper does not check that only one is configured.
:::

## Prerequisites

:::warning
The plugin is behind the `aws-secrets-manager` Cargo feature. Enable it on your
driver crate:

```toml
aws-advanced-rust-wrapper-tokio-postgres = { version = "1.0.0", features = ["aws-secrets-manager"] }
```

Without the feature, `aws_secrets_manager` is an unknown plugin code and the
connection fails to open.
:::

:::warning
The plugin calls Secrets Manager with credentials from the AWS SDK for Rust
default credential chain. It does not use the `App` credentials handler or the
`aws_profile` property, so the credentials must be available to the default chain
itself. Temporary credentials (AWS STS, IAM roles, SSO) expire, so make sure the
source you use refreshes them.
:::

See [AWS Credentials](../aws-credentials) for the sources the default chain checks.


## How to enable

Add the plugin code `aws_secrets_manager` to the `wrapper_plugins` parameter.

```rust
let conn_str = "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
                dbname=mydb sslmode=require \
                wrapper_plugins=aws_secrets_manager \
                secrets_manager_secret_id=my-db-secret secrets_manager_region=us-east-1";
let mut client = connect(&app, conn_str, tls).await?;

```

Verify plugin compatibility within your Rust configuration using the [compatibility guide](../compatibility).

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `secrets_manager_secret_id` | String | Yes | none | The name or ARN of the secret to retrieve.<br/><br/>Example: `my-db-secret` |
| `secrets_manager_region` | String | No | `us-east-1` | The AWS region the secret is in. When unset, the region is taken from the secret id if it is an ARN, and is `us-east-1` otherwise. The region is never read from the database hostname.<br/><br/>Example: `us-west-2` |
| `secrets_manager_endpoint` | String | No | none | Endpoint URL override used to retrieve the secret, including the protocol.<br/><br/>Example: `http://localhost:4566` |
| `secrets_manager_expiration_time_sec` | Integer | No | `870` | Time in seconds that fetched credentials stay fresh in the cache before the plugin refreshes them. Values below `300` are raised to `300`, with a warning logged. *(sec)*<br/><br/>Example: `600` |
| `secrets_manager_secret_username_property` | String | No | `username` | The key in the JSON secret that contains the username for the database connection.<br/><br/>Example: `writerUsername` |
| `secrets_manager_secret_password_property` | String | No | `password` | The key in the JSON secret that contains the password for the database connection.<br/><br/>Example: `readerPassword` |

## Secret data

The secret stored in AWS Secrets Manager should be a JSON object containing
the `username` and `password` keys. If the secret uses different key names,
specify them with the username and password key parameters.

A Secret ARN has the format
`arn:aws:secretsmanager:<Region>:<AccountId>:secret:SecretName-6RandomCharacters`.


## Secret caching

Fetched credentials are cached in the `App`, keyed by region and secret id, so
every connection opened through the same `App` that reads the same secret shares
one cached copy.

Once a cached secret is older than `secrets_manager_expiration_time_sec`, the next
connection still uses it, and the plugin fetches a fresh copy in the background,
one fetch per secret at a time. Only a connection that finds no cached secret
waits for the fetch. A cached secret is discarded 30 minutes after it was fetched.

## Secret rotation

AWS Secrets Manager does not require credential rotation, and the wrapper does
not enforce it. We recommend enabling
[automatic rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
anyway, so that credentials change on a schedule and a leaked secret has a
bounded lifetime.

If a connection fails to log in with cached credentials, the plugin fetches the
secret again right away and retries the connection once. That covers a rotation
that happened since the secret was cached. A login that fails with freshly
fetched credentials is not retried.

## Related

- [Configuring TLS/SSL](../configuring-tls): the retrieved password travels over
  the connection like any other password, so verify the server and encrypt the
  traffic.
- [AWS Credentials](../aws-credentials): what this plugin needs in order to call
  Secrets Manager.

