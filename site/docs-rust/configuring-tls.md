---
title: Configuring TLS/SSL
---

Traffic between the AWS Advanced Rust Driver Wrapper and your database cluster can be secured
with TLS/SSL. You configure TLS the way the underlying driver expects it: with a TLS
connector for `tokio-postgres`, and with connection string properties for `sqlx`. The
wrapper passes those properties through to the driver.

This applies to **every** connection the wrapper opens, including the ones it makes on
your behalf for topology monitoring, Blue/Green status monitoring, and failover, because
those use the same driver and the same properties. With `aws-advanced-rust-wrapper-tokio-postgres` they also use
the TLS connector you passed to `connect`. Configure TLS once and it applies everywhere.

## Recommended settings

We strongly recommend a TLS 1.2+ connection **with certificate verification**:

| Crate | Verification | Certificate authority |
|---|---|---|
| `aws-advanced-rust-wrapper-tokio-postgres` | `sslmode=require` and a TLS connector that verifies certificates | the connector's root certificates |
| `aws-advanced-rust-wrapper-sqlx-postgres` | `sslmode=verify-full` | `sslrootcert` |
| `aws-advanced-rust-wrapper-sqlx-mysql` | `ssl-mode=VERIFY_IDENTITY` | `ssl-ca` |

`tokio-postgres` accepts only `disable`, `prefer`, and `require` for `sslmode`. Whether
the certificate chain and the hostname are checked is up to the connector you pass to
`connect`: a `rustls` connector checks both, so `sslmode=require` with a `rustls`
connector is a verified connection. With `sqlx`, `verify-full` and
`VERIFY_IDENTITY` check both the certificate chain **and** that the hostname matches the
certificate, which is what protects the connection against a man-in-the-middle. Anything
weaker leaves the connection open to impersonation. With `sqlx`, `require` encrypts the
traffic but never confirms which server is on the other end.

## What the wrapper sets for you

:::warning
With `aws-advanced-rust-wrapper-tokio-postgres`, when the host is an RDS endpoint (it contains
`rds.amazonaws.com`) and the connection string has no `sslmode`, the wrapper adds
`sslmode=require`. A connection made with `NoTls` to such a host then fails, so either
pass a real TLS connector or set `sslmode` yourself. The wrapper never adds certificate
verification: that comes from the connector.

The `sqlx` crates do not change TLS settings. Omit them and the connection is made exactly
as `sqlx` would make it. Enabling TLS, and choosing a verification mode, is your
responsibility.
:::

Whether the *server* insists on TLS is a separate setting that you control on the
database, not in the wrapper, and it varies by engine and version:

- **PostgreSQL**: the `rds.force_ssl` parameter. It defaults to `1` (TLS required) on RDS
  for PostgreSQL 15 and later, and to `0` (optional) on 14 and older. While it is on,
  non-TLS connection attempts are rejected.
- **MySQL**: the `require_secure_transport` parameter, off by default, which rejects
  non-TLS connections once enabled.

## Examples

With `aws-advanced-rust-wrapper-tokio-postgres`, build a `rustls` connector that trusts the RDS certificate
bundle, and pass it to `connect`. This uses the `tokio-postgres-rustls` and `rustls`
crates:

```rust
use rustls::pki_types::{CertificateDer, pem::PemObject};
use rustls::{ClientConfig, RootCertStore};
use tokio_postgres_rustls::MakeRustlsConnect;

fn make_tls_connector(
    ca_bundle: &str,
) -> Result<MakeRustlsConnect, Box<dyn std::error::Error + Send + Sync>> {
    let mut roots = RootCertStore::empty();
    for cert in CertificateDer::pem_file_iter(ca_bundle)? {
        roots.add(cert?)?;
    }
    let config = ClientConfig::builder()
        .with_root_certificates(roots)
        .with_no_client_auth();
    Ok(MakeRustlsConnect::new(config))
}

// Install a rustls crypto provider once, at startup.
rustls::crypto::ring::default_provider()
    .install_default()
    .expect("install the rustls crypto provider");

let tls = make_tls_connector("/path/to/global-bundle.pem")?;
let mut client = connect(
    &app,
    "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
     user=<username> password=<password> dbname=mydb sslmode=require",
    tls,
)
.await?;
```

With the `sqlx` crates, the TLS properties are URL query parameters:

```rust
// PostgreSQL
let url = "postgres://<username>:<password>@my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com:5432/mydb\
           ?sslmode=verify-full&sslrootcert=/path/to/global-bundle.pem";
let mut conn = AwsPgConnection::connect(&app, url).await?;
```

```rust
// MySQL
let url = "mysql://<username>:<password>@my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com:3306/mydb\
           ?ssl-mode=VERIFY_IDENTITY&ssl-ca=/path/to/global-bundle.pem";
let mut conn = AwsMySqlConnection::connect(&app, url).await?;
```

## Certificate bundle

When connecting to an RDS or Aurora endpoint, use the AWS global certificate bundle as the
certificate authority. Download it from the
[RDS SSL/TLS documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html).

If you connect through something that is not an RDS endpoint, such as a proxy or your own
domain name, the certificate authority you supply must be the one for *that* endpoint, not
for the RDS endpoint behind it.

For TLS options beyond those shown here, see the driver documentation:
[`tokio-postgres`](https://docs.rs/tokio-postgres/latest/tokio_postgres/config/struct.Config.html),
[`sqlx` PostgreSQL](https://docs.rs/sqlx/latest/sqlx/postgres/struct.PgConnectOptions.html), and
[`sqlx` MySQL](https://docs.rs/sqlx/latest/sqlx/mysql/struct.MySqlConnectOptions.html).

## Why this matters for authentication plugins

TLS is not optional in practice when a credential travels over the connection:

- [IAM Authentication](using-plugins/iam-authentication),
  [Federated Authentication](using-plugins/federated-auth), and
  [Okta Authentication](using-plugins/okta-auth) send the generated token as the
  password. With MySQL it is sent in cleartext, because IAM authentication relies on the
  `mysql_clear_password` client plugin.
- [AWS Secrets Manager](using-plugins/aws-secrets-manager) sends the retrieved password on
  the connection like any other password.

In both cases TLS with verification is what keeps that credential from being readable, or
the server from being impersonated, in transit.
