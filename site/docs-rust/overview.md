---
title: Overview
---

# Rust — Overview

The **AWS Advanced Rust Driver Wrapper** adds fast failover, automatic read/write splitting, IAM, AWS Secrets Manager and SAML federated authentication, KMS column encryption, Blue/Green Deployment support, and more to your database
connections, while staying a thin drop-in over the underlying driver.

You are currently viewing the **Rust** documentation. Use the
wrapper switcher in the top navigation bar to change wrappers — the page you're on
will follow your choice where an equivalent page exists.

## What's here

- **[API Reference](api-reference)**
- **[Using Plugins](enhanced-failover)** — the feature plugins, what each one does, and how to configure it
- **[Shared Configuration](configuring-tls)** — settings that several plugins rely on rather than belonging to any one of them
- **[Compatibility](compatibility)** — which plugins work with which database types, endpoint types, and each other
- **[Development Guide](development-guide)** — internals, for contributing to the wrapper rather than using it

## Getting started

Requires Rust 1.100 or later and the Tokio runtime. The wrapper builds on `tokio-postgres` 0.7.19 or later within 0.7 and `sqlx` 0.8.6 or later within 0.8, with optional connection pooling through `deadpool` 0.13. Version 1.0.0 supports only `sqlx` 0.8, not `sqlx` 0.9 or later. The crates are published on [crates.io](https://crates.io/crates/aws-advanced-rust-wrapper-tokio-postgres).

### 1. Add the crate

Add the crate that matches your driver:

- `aws-advanced-rust-wrapper-tokio-postgres` for `tokio-postgres` (PostgreSQL)
- `aws-advanced-rust-wrapper-sqlx-postgres` for `sqlx` with PostgreSQL
- `aws-advanced-rust-wrapper-sqlx-mysql` for `sqlx` with MySQL

To pool connections, add the pool crate for your driver as well:
`aws-advanced-rust-wrapper-deadpool-tokio-postgres`,
`aws-advanced-rust-wrapper-deadpool-sqlx-postgres`, or
`aws-advanced-rust-wrapper-deadpool-sqlx-mysql`. See
[Pool connections](#pool-connections).

:::warning sqlx support is limited in 1.0.0
The `sqlx` crates provide a connection type, not a full `sqlx` driver.
`sqlx::Pool`, the `sqlx::Connection` and `sqlx::Acquire` traits,
`sqlx::migrate!`, `#[sqlx::test]`, `COPY`, and `PgListener` (`LISTEN`)
do not work with them. See [Or connect through sqlx](#or-connect-through-sqlx)
for what is supported and the workarounds.
:::

```toml
# Cargo.toml
[dependencies]
aws-advanced-rust-wrapper-tokio-postgres = "1.0.0"
rustls = { version = "0.23", default-features = false, features = ["ring", "std"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
tokio-postgres-rustls = "0.14"
```

Plugins that call AWS services, and connection pooling, are behind Cargo
features. None of them is enabled by default:

- `iam` for the `iam` plugin
- `aws-secrets-manager` for the `aws_secrets_manager` plugin
- `federated-auth` for the `federated_auth` plugin (ADFS)
- `okta` for the `okta` plugin
- `kms` for the `kms_encryption` plugin
- `gdb-auth` for Aurora Global Database writer endpoints with the `iam`,
  `federated_auth`, and `okta` plugins
- `deadpool-internal-pooling` for the pool the wrapper keeps for the
  connections its plugins open internally

Enable features on the driver crate, not on
`aws-advanced-rust-wrapper-core`. A connection that names a plugin
whose feature is not enabled fails with an error when it opens.

```toml
aws-advanced-rust-wrapper-tokio-postgres = { version = "1.0.0", features = ["iam"] }
```

### 2. Connect through an App

Create one `App` and pass it to every connect call. The `App` holds the caches and background monitors that its connections share, such as the cluster topology and cached IAM tokens. Connections opened through different `App` values share none of this, so one `App` per process is usually right. Keep it alive while its connections are in use: dropping it stops its monitors.

```rust
// main.rs
use aws_advanced_rust_wrapper_tokio_postgres::{App, AwsGenericClient, connect};
use rustls::pki_types::{CertificateDer, pem::PemObject};
use rustls::{ClientConfig, RootCertStore};
use tokio_postgres_rustls::MakeRustlsConnect;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error + Send + Sync>> {
    // Install a rustls crypto provider once, at startup.
    rustls::crypto::ring::default_provider()
        .install_default()
        .expect("install the rustls crypto provider");

    // Trust the RDS certificate bundle.
    let mut roots = RootCertStore::empty();
    for cert in CertificateDer::pem_file_iter("/path/to/global-bundle.pem")? {
        roots.add(cert?)?;
    }
    let tls = MakeRustlsConnect::new(
        ClientConfig::builder()
            .with_root_certificates(roots)
            .with_no_client_auth(),
    );

    let app = App::new();
    let mut client = connect(
        &app,
        "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
         user=<username> password=<password> dbname=mydb sslmode=require",
        tls,
    )
    .await?;

    let row = client.query_one("SELECT 1", &[]).await?;
    let one: i32 = row.get(0);
    println!("{one}");
    Ok(())
}
```

Download the [RDS certificate bundle](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html) and point the example at it. `tokio-postgres` accepts only `disable`, `prefer`, and `require` for `sslmode`, so the example sets `require`, and the `rustls` connector still verifies the certificate chain and the hostname. Install the crypto provider explicitly, because the AWS SDK crates that some features pull in bring a second provider and `rustls` panics when it cannot choose one. [Configuring TLS/SSL](configuring-tls) covers the TLS settings for each crate.

The connection string is the libpq `key=value` string or `postgres://` URL that `tokio-postgres` already accepts. Wrapper properties go in the same string, and the wrapper removes them before the string reaches the driver. When `wrapper_plugins` is not set, the wrapper loads `initial_connection` and `failover`, so the connection already recovers when the cluster promotes a new writer. There is no host monitoring plugin in 1.0.0, so a failover starts when an operation on the connection fails with a network error, not from a background health check. Setting `wrapper_plugins` replaces the default list rather than adding to it, so list the defaults you want to keep. An empty value (`wrapper_plugins=`) loads no plugins at all.

```rust
let conn_str = "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
                user=iam_user dbname=mydb sslmode=require \
                wrapper_plugins=initial_connection,failover,iam iam_region=us-east-1";
```

Check the unit of each property in its table. Most durations are in milliseconds, such as `failover_timeout_ms`, but token and secret lifetimes are in seconds, such as `iam_expiration` and `secrets_manager_expiration_time_sec`.

### Or connect through sqlx

With `sqlx`, `AwsPgConnection` and `AwsMySqlConnection` stand in for `PgConnection` and `MySqlConnection`. Put the wrapper properties in the URL as query parameters and run queries through `sqlx` as usual:

```rust
// PostgreSQL (aws-advanced-rust-wrapper-sqlx-postgres)
use aws_advanced_rust_wrapper_sqlx_postgres::{App, AwsPgConnection};

let app = App::new();
let mut conn = AwsPgConnection::connect(
    &app,
    "postgres://<username>:<password>@my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com:5432/mydb\
     ?sslmode=verify-full&sslrootcert=/path/to/global-bundle.pem",
)
.await?;
let rows = sqlx::query("SELECT 1").fetch_all(&mut conn).await?;
```

```rust
// MySQL (aws-advanced-rust-wrapper-sqlx-mysql)
use aws_advanced_rust_wrapper_sqlx_mysql::{App, AwsMySqlConnection};

let app = App::new();
let mut conn = AwsMySqlConnection::connect(
    &app,
    "mysql://<username>:<password>@my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com:3306/mydb\
     ?ssl-mode=VERIFY_IDENTITY&ssl-ca=/path/to/global-bundle.pem",
)
.await?;
```

Both types implement `sqlx::Executor`. Errors come back as `sqlx::Error`; [Enhanced Failover](enhanced-failover) shows how to recognize a failover among them. Call `begin()` for a default transaction, or `begin_with` with your own `BEGIN` statement to choose the isolation level or read-only mode, and pass the guard as `&mut tx`:

```rust
let mut tx = conn.begin().await?;
sqlx::query("INSERT INTO orders (id) VALUES (1)").execute(&mut tx).await?;
tx.commit().await?;
```

`is_in_transaction()` tells you whether a transaction is open. Savepoints work
through SQL (`SAVEPOINT s1`, `ROLLBACK TO SAVEPOINT s1`).

:::warning
`AwsPgConnection` and `AwsMySqlConnection` do not implement `sqlx::Connection`
or `sqlx::Acquire`, so `sqlx::migrate!().run(&mut conn)`, `#[sqlx::test]`, and
`sqlx::Pool` do not work with them. Run migrations over a plain `sqlx`
connection opened outside the wrapper, and use the pool crates for pooling.
:::

:::warning `.fetch()` does not stream
`.fetch()` reads the whole result into memory before it yields the first row,
so one large query can exhaust the process's memory. Page large scans with
`LIMIT` or a keyset condition.
:::

### Transactions with tokio-postgres

`client.transaction()` starts a default transaction. To choose the isolation level, read-only mode, or deferrable mode, use `build_transaction()`. `start()` fails if a transaction is already open on the connection, for example after a SQL `BEGIN`:

```rust
use aws_advanced_rust_wrapper_tokio_postgres::IsolationLevel;

let mut tx = client
    .build_transaction()
    .isolation_level(IsolationLevel::RepeatableRead)
    .start()
    .await?;
tx.execute("UPDATE orders SET status = $1 WHERE id = $2", &[&"shipped", &42]).await?;
tx.commit().await?;
```

For driver calls the wrapper has no method for, such as `query_raw` or
`copy_in`, use `execute_with`. The closure gets the underlying
`tokio-postgres` client and returns a boxed future. Read every stream to the
end, and finish every sink, before the closure returns.

:::warning
Statements you run inside `execute_with` are invisible to the wrapper. A
`BEGIN`, `COMMIT`, `ROLLBACK`, or `SET` there is not tracked, its session
settings are not re-applied after a failover, and column encryption does not
apply to it.
:::

### Pool connections

Each pool crate builds a `deadpool` pool whose connections run the full wrapper plugin chain. Every pooled connection shares one `App`, passed in an `Arc`:

```toml
# Cargo.toml
[dependencies]
aws-advanced-rust-wrapper-tokio-postgres = "1.0.0"
aws-advanced-rust-wrapper-deadpool-tokio-postgres = "1.0.0"
```

```rust
use std::sync::Arc;

use aws_advanced_rust_wrapper_deadpool_tokio_postgres::AwsPostgresPoolConfig;
use aws_advanced_rust_wrapper_tokio_postgres::{App, AwsGenericClient};

let app = Arc::new(App::new());
let pool = AwsPostgresPoolConfig::new(conn_str, tls, app)
    .max_size(16)
    .build()?;

let mut client = pool.get().await?;
let row = client.query_one("SELECT 1", &[]).await?;
```

For `sqlx`, use `AwsSqlxPgPoolConfig` from `aws-advanced-rust-wrapper-deadpool-sqlx-postgres` or `AwsSqlxMySqlPoolConfig` from `aws-advanced-rust-wrapper-deadpool-sqlx-mysql`. Both take the connection URL and the `App`.

### Next

To check a combination of plugins before shipping, see [Plugin Compatibility](compatibility). [Enhanced Failover](enhanced-failover) describes the errors your code receives during a failover and what to do with each one.

