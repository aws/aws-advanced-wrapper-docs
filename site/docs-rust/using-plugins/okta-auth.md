---
title: Okta Authentication Plugin
---

The Okta Authentication Plugin lets an application connect to an RDS or Aurora database
with an identity from Okta instead of a database password. When a connection opens,
the plugin signs in to Okta with `idp_username` and `idp_password` and receives a SAML
assertion from the AWS application identified by `app_id`. It exchanges the assertion
with AWS STS (`AssumeRoleWithSAML`) for temporary credentials for `iam_role_arn`, uses
those credentials to generate an
[IAM database authentication](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html)
token for `db_user`, and connects with the token as the password.


:::info Available since
Version 1.0.0
:::

:::warning Only one authentication plugin at a time
Use one authentication plugin per connection: `okta`, `iam`, `aws_secrets_manager`, or `federated_auth`. Each of them sets the credentials the connection logs in with, and the wrapper does not check that only one is configured.
:::

## What is federated identity

Federated identity lets users authenticate once with an external identity provider (IdP) and use that single identity to reach services across organizations. The IdP authenticates the user and issues a signed security token — a SAML assertion — and any service provider that trusts the IdP accepts that assertion instead of managing its own credentials.

This plugin applies that flow to database access. It signs in to your IdP with the configured credentials, receives a SAML assertion, exchanges the assertion for temporary AWS credentials through AWS STS `AssumeRoleWithSAML`, and uses those credentials to generate an AWS IAM authentication token. That IAM token is what the plugin uses to connect, so **AWS IAM database authentication must be enabled** on the target database.

## Prerequisites

:::warning
The plugin is behind the `okta` Cargo feature, which also turns on `iam`.
Enable it on your driver crate:

```toml
aws-advanced-rust-wrapper-tokio-postgres = { version = "1.0.0", features = ["okta"] }
```

Without the feature, the connection fails to open with an error that names the
missing feature.
:::

Before you connect, set up Okta as a SAML 2.0 identity provider for AWS: add the
AWS application in Okta (its ID goes in `app_id`), register Okta in IAM as a SAML
provider (its ARN goes in `iam_idp_arn`), and create an IAM role that trusts that
provider (its ARN goes in `iam_role_arn`). See
[Creating IAM SAML identity providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_saml.html)
for the IAM side.

The database account must be mapped to IAM, as for the
[IAM Authentication Plugin](./iam-authentication):

- MySQL: `CREATE USER iam_user IDENTIFIED WITH AWSAuthenticationPlugin AS 'RDS';`
- PostgreSQL: `CREATE USER iam_user; GRANT rds_iam TO iam_user;`

The role in `iam_role_arn` needs `rds-db:connect` permission for that database user.


![Sequence diagram in which the Okta Authentication Plugin signs in to Okta and calls AWS STS only when no valid cached token exists, connects to the database with an IAM token as the password, and retries once with a new token if a cached token is rejected.](/img/rust/okta-auth-sequence.svg#gh-light-mode-only)
![Sequence diagram in which the Okta Authentication Plugin signs in to Okta and calls AWS STS only when no valid cached token exists, connects to the database with an IAM token as the password, and retries once with a new token if a cached token is rejected.](/img/rust/okta-auth-sequence-dark.svg#gh-dark-mode-only)

*When no valid token is cached, the plugin signs in to your identity provider, exchanges the SAML assertion for temporary AWS credentials, and signs an IAM authentication token, which it caches until it expires. If the database rejects a cached token, the plugin gets a new token and retries the connection once.*

## How to enable

The plugin depends on AWS IAM database authentication: after it obtains a SAML assertion from your IdP, the assertion is exchanged for an AWS IAM authentication token, which is then used to connect to the database. Before enabling the plugin:

1. [Enable IAM database authentication](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html) on your RDS or Aurora database.
2. Set up an [IAM SAML identity provider](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_saml.html) and an IAM role whose policy grants `rds-db:connect`, then federate your IdP into that AWS account.

Then add the plugin code `okta` to the `wrapper_plugins` parameter and set the parameters required for your environment.

```rust
let conn_str = "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
                dbname=mydb sslmode=require wrapper_plugins=okta \
                idp_endpoint=123456789.okta.com app_id=abc12345678 \
                iam_role_arn=arn:aws:iam::123456789012:role/okta_example_iam_role \
                iam_idp_arn=arn:aws:iam::123456789012:saml-provider/okta_example \
                iam_region=us-east-1 idp_username=jane@example.com \
                idp_password=<password> db_user=iam_user";
let mut client = connect(&app, conn_str, tls).await?;

```

Verify plugin compatibility within your Rust configuration using the [compatibility guide](../compatibility).

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `db_user` | String | Yes | none | The database user to generate the IAM authentication token for, and to connect as.<br/><br/>Example: `iam_user` |
| `idp_endpoint` | String | Yes | none | Host name, or `host:port`, of the Okta identity provider. You can prefix it with `https://` or `http://`; a path, query, fragment, or user name is rejected. An `http://` value also needs `idp_require_https=false`.<br/><br/>Example: `123456789.okta.com` |
| `idp_username` | String | Yes, unless `user` is set | value of `user` | The federated user name to sign in to Okta with. Falls back to `user` when unset.<br/><br/>Example: `jane@example.com` |
| `idp_password` | String | Yes, unless `password` is set | value of `password` | The federated user password. Falls back to `password` when unset. The wrapper masks it in logs.<br/><br/>Example: `<password>` |
| `app_id` | String | Yes | none | ID of the AWS application configured in Okta. The connection fails before the plugin contacts Okta when this is missing or empty.<br/><br/>Example: `abc12345678` |
| `iam_role_arn` | String | Yes | none | ARN of the IAM role to assume with the SAML assertion.<br/><br/>Example: `arn:aws:iam::123456789012:role/db-access` |
| `iam_idp_arn` | String | Yes | none | ARN of the SAML identity provider registered in IAM.<br/><br/>Example: `arn:aws:iam::123456789012:saml-provider/my-idp` |
| `iam_region` | String | If the host carries no region; otherwise No | parsed from host | AWS region used for AWS STS and for the IAM token. Parsed from the RDS hostname when unset. For an Aurora Global Database endpoint, set this or enable the `gdb-auth` feature; see [Using this plugin with Global Databases](#using-this-plugin-with-global-databases).<br/><br/>Example: `us-east-1` |
| `iam_host` | String | No | derived from host | Overrides the hostname used to generate the IAM token. Set it to a valid RDS endpoint when you connect through an IP address, a proxy, or your own domain name.<br/><br/>Example: `my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com` |
| `iam_default_port` | Integer | No | connection port | Overrides the port used to generate the IAM token. When set, it takes precedence over the port in the connection string.<br/><br/>Example: `5432` |
| `iam_token_expiration` | Integer | No | `870` | Number of seconds a generated token stays in the cache. The token itself is valid for 15 minutes, so keep this at `870` or below. Values above `86400` are capped, with a warning logged. *(sec)*<br/><br/>Example: `600` |
| `ssl_insecure` | Boolean | No | `false` | When `true`, the identity provider certificate is not verified. Do not enable this in production.<br/><br/>Example: `false` |
| `http_client_socket_timeout` | Integer | No | `60000` | Per-read timeout for requests to the identity provider. A whole request is also bounded, at five times this value. Capped at `600000`; a value that is not a positive number falls back to the default. Both cases log a warning. *(ms)*<br/><br/>Example: `30000` |
| `http_client_connect_timeout` | Integer | No | `60000` | Connect timeout for requests to the identity provider. Capped at `600000`; a value that is not a positive number falls back to the default. Both cases log a warning. *(ms)*<br/><br/>Example: `10000` |
| `idp_require_https` | Boolean | No | `true` | Whether requests to the identity provider must use HTTPS. Set it to `false` only to reach an identity provider that serves plain HTTP; this is not recommended in production.<br/><br/>Example: `true` |
| `idp_allowed_redirect_hosts` | String | No | none | Comma-separated list of additional hosts that a redirect from the identity provider may point to. Hosts are matched exactly, and wildcards are rejected.<br/><br/>Example: `login.example.com` |

## Using this plugin with Global Databases

An Aurora Global Database endpoint carries no region, so the plugin needs the writer's
region for AWS STS and for the IAM token. When you connect through a global endpoint,
give it the region in one of these ways:

- Enable the `gdb-auth` Cargo feature. When `iam_region` is not set, the plugin calls
  `rds:DescribeGlobalClusters` to find the region of the current writer cluster, and
  assumes the role through AWS STS using the AWS SDK default region chain
  (`AWS_REGION` or the shared config file).
- Set `iam_region` to the region of the current writer cluster.
- Enable the [Initial Connection Strategy plugin](./initial-connection-strategy)
  (`initial_connection`), which resolves the global endpoint to the writer instance
  first.

With `gdb-auth`, the role in `iam_role_arn` also needs the `rds:DescribeGlobalClusters`
permission:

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

See [Aurora Global Databases](../global-databases) for the rest of the configuration.

## Passing identity provider credentials in the connection string

`idp_password` usually contains characters that need escaping. In a libpq
`key=value` string (`aws-advanced-rust-wrapper-tokio-postgres`), wrap a value that contains spaces or
quotes in single quotes and escape `'` and `\` with a backslash. In a URL
(`aws-advanced-rust-wrapper-sqlx-postgres`, `aws-advanced-rust-wrapper-sqlx-mysql`), percent-encode the value, including
`&`, `#`, `=`, `+`, and the `@` in a user name.

On MySQL, also set `allows_cleartext_password=true`. The generated token is sent as
a cleartext password, which `sqlx` refuses otherwise, so use TLS as well.


## Sign-in errors

The plugin reports these Okta sign-in outcomes as connection errors:

| Okta status | What to do |
| --- | --- |
| `MFA_REQUIRED`, `MFA_ENROLL`, or another `MFA_*` status | Multi-factor authentication is not supported. Use an Okta user that has no MFA policy for this application. |
| `LOCKED_OUT` | Unlock the user in Okta and try again. |
| `PASSWORD_EXPIRED`, `PASSWORD_WARN`, `PASSWORD_RESET` | Change the user's password in Okta and try again. |

When Okta answers the session-token request with an error, the message is
`The session token request to Okta failed with error code '<code>'`.


## Token caching

Generated tokens are cached in the `App`. The cache key combines the plugin, the
region, host, port, and `db_user`, and the identity provider settings, but not
`idp_password`. A cached token is reused until `iam_token_expiration` seconds have
passed. If a login fails with a cached token, the plugin signs in to the identity
provider again, generates a fresh token, and retries the connection once.

## Related

- [IAM Authentication Plugin](./iam-authentication): the same token mechanism,
  with AWS credentials instead of an identity provider.
- [Configuring TLS/SSL](../configuring-tls): the token is sent as the password.

