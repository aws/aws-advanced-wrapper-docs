---
title: Development Guide
---

# Development Guide

This guide is for **open-source contributors to the AWS Advanced Rust Driver Wrapper** and for **developers who want to understand the project more deeply** — whether to build their own plugins or to adapt the code for their own purposes. If you are simply using the wrapper in your application, see the [Overview](../overview.md) instead.

## Setup

Make sure you have Rust 1.100 or later installed (the minimum supported Rust version), with `rustfmt` and `clippy`.

Clone the AWS Advanced Rust Driver Wrapper repository, then you can make changes in the repository. This project is built using Cargo.

### Setting Up the AWS Advanced Rust Driver Wrapper

Clone the repository and build the workspace with Cargo:

```bash
git clone https://github.com/aws/aws-advanced-rust-driver-wrapper.git
cd aws-advanced-rust-driver-wrapper
cargo build --workspace --all-features
```

The workspace has eight crates:

- `aws-advanced-rust-wrapper-core` holds the plugin chain, the plugins, the
  dialects, and the host list providers.
- `aws-advanced-rust-wrapper-tokio-postgres`, `aws-advanced-rust-wrapper-sqlx-postgres`,
  and `aws-advanced-rust-wrapper-sqlx-mysql` adapt it to each driver.
- `aws-advanced-rust-wrapper-deadpool-internal-pooling` pools the connections the
  wrapper's plugins open internally.
- `aws-advanced-rust-wrapper-deadpool-tokio-postgres`,
  `aws-advanced-rust-wrapper-deadpool-sqlx-postgres`, and
  `aws-advanced-rust-wrapper-deadpool-sqlx-mysql` provide `deadpool` pools of
  wrapper connections for applications.

### Running the Tests

Unit tests run with Cargo. Enable all features so the feature-gated plugins are
tested too:

```bash
cargo test --workspace --all-features
```

### Linting

CI runs Clippy with warnings as errors and checks formatting, so run both before
opening a pull request:

```bash
cargo clippy --workspace --all-features -- -D warnings
cargo fmt --all --check
```

CI also verifies the minimum supported Rust version with `cargo msrv`, enforces line
and region coverage with `cargo llvm-cov`, and checks that every `.rs` and
`Cargo.toml` file has the Apache 2.0 license header
(`.github/scripts/check-license-headers.sh`).

## Testing Overview

The AWS Advanced Rust Driver Wrapper uses the following tests to verify its correctness and performance:

| Tests                                | Description                                                                                                                          |
|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Unit tests                           | Tests for AWS Advanced Rust Driver Wrapper correctness.                                                                                           |
| Integration tests                    | End-to-end tests that exercise the plugins over real connections to actual RDS/Aurora databases and instances.                       |
| Failover performance tests           | Measures how long the Enhanced Failover Plugin takes to detect a network outage and reconnect.                                       |
| Driver overhead benchmarks           | Measures the latency the wrapper adds to each driver, and the cost of the plugin pipeline itself.                                    |

### Failover performance tests

The failover performance tests measure how long the AWS Advanced Rust Driver Wrapper takes to detect a network outage and finish failover with the Enhanced Failover Plugin.
Each sample follows the same steps:

1. The wrapper runs a long query (`sleep(600)`) on one instance of a 5-instance Aurora cluster.
2. After a network outage delay, the test stalls that instance's network with Toxiproxy and leaves the socket open.
3. The test measures the time from the outage to the error the failover plugin returns once it has reconnected.

The tests connect with these parameters:

| Parameter | Value |
|---|---|
| `wrapper_plugins` | `failover` |
| `failover_mode` | `strict_reader` |
| `failover_timeout_ms` | `120000` |
| `connect_timeout` | `3000` |
| `socket_timeout` | `30000` |

![Line chart of failover time against network outage delay with a 30-second socket timeout: all three drivers fall from about 26.5 seconds at a 5-second delay to about 1.5 seconds at a 30-second delay.](/img/rust/failover-performance-30s-socket-timeout.svg#gh-light-mode-only)
![Line chart of failover time against network outage delay with a 30-second socket timeout: all three drivers fall from about 26.5 seconds at a 5-second delay to about 1.5 seconds at a 30-second delay.](/img/rust/failover-performance-30s-socket-timeout-dark.svg#gh-dark-mode-only)

*Failover time with a 30-second socket timeout. The wrapper detects the outage when the socket timeout runs out, so failover time falls as the outage starts later in the query.*

Average of 5 samples per row, in milliseconds:

| Network outage delay (ms) | `sqlx-mysql` | `sqlx-postgres` | `tokio-postgres` |
|---|---|---|---|
| 5000 | 26448 | 26652 | 26749 |
| 10000 | 21441 | 21667 | 21791 |
| 15000 | 16458 | 16711 | 16698 |
| 20000 | 11445 | 11652 | 11668 |
| 25000 | 6438 | 6653 | 6664 |
| 30000 | 1452 | 1650 | 1684 |

Most of the failover time is the wait for `socket_timeout`.
Once the wrapper detects the outage, reconnecting to a new instance takes about 1.5 seconds on Aurora MySQL and about 1.7 seconds on Aurora PostgreSQL, as the 30000 ms row shows.
To fail over sooner, lower `socket_timeout`, keeping it above the longest query your application runs.

:::note
These results come from Aurora MySQL 8.0 (`8.0.mysql_aurora.3.10.3`) and Aurora PostgreSQL 17.9 in a single region.
The MySQL run stalled a reader instance and the PostgreSQL runs stalled the writer.
They were measured on [`e28619e`](https://github.com/aws/aws-advanced-rust-driver-wrapper/commit/e28619e) with the `mysql-performance` and `pg-performance` workflows.
:::

### Driver overhead benchmarks

The driver overhead benchmarks are [Criterion](https://github.com/bheisler/criterion.rs) benchmarks that run each driver directly and through the AWS Advanced Rust Driver Wrapper against local PostgreSQL 16 and MySQL 8.0 containers, so the difference is the time the wrapper adds.
Each operation runs with three plugin sets: no plugins (`wrapper_plugins` set to an empty string), the default plugins (`initial_connection,failover`), and the default plugins with `auto_read_write_splitting`.

![Bar chart of mean query latency for tokio-postgres, sqlx-postgres and sqlx-mysql, comparing the raw driver with the wrapper and its default plugins for SELECT 1, fetching 1,000 rows and a transaction.](/img/rust/benchmark-query-overhead.svg#gh-light-mode-only)
![Bar chart of mean query latency for tokio-postgres, sqlx-postgres and sqlx-mysql, comparing the raw driver with the wrapper and its default plugins for SELECT 1, fetching 1,000 rows and a transaction.](/img/rust/benchmark-query-overhead-dark.svg#gh-dark-mode-only)

*Mean latency of the raw driver and of the wrapper with its default plugins. Against a local database, the wrapper adds up to 37 microseconds per call.*

Mean latency in microseconds:

| Operation | Driver | Raw driver | No plugins | Default plugins | With `auto_read_write_splitting` |
|---|---|---|---|---|---|
| `SELECT 1` | `tokio-postgres` | 205.1 | 212.8 | 217.4 | 224.0 |
| `SELECT 1` | `sqlx-postgres` | 75.6 | 79.0 | 80.2 | 82.7 |
| `SELECT 1` | `sqlx-mysql` | 80.0 | 82.4 | 82.2 | 83.9 |
| Parameterized query | `tokio-postgres` | 216.3 | 218.9 | 214.6 | 220.4 |
| Parameterized query | `sqlx-postgres` | 76.2 | 81.5 | 81.2 | 81.4 |
| Parameterized query | `sqlx-mysql` | 79.4 | 82.1 | 83.9 | 84.7 |
| Fetch 1,000 rows | `tokio-postgres` | 445.3 | 481.2 | 465.0 | |
| Fetch 1,000 rows | `sqlx-postgres` | 377.6 | 399.6 | 407.2 | |
| Fetch 1,000 rows | `sqlx-mysql` | 515.0 | 555.2 | 550.7 | |
| Transaction | `tokio-postgres` | 390.5 | | 427.0 | 415.3 |
| Transaction | `sqlx-postgres` | 228.3 | | 245.0 | 246.5 |
| Transaction | `sqlx-mysql` | 250.4 | | 251.8 | 254.6 |

Opening a connection takes about as long through the wrapper as through the driver on PostgreSQL: 4.22 ms against 4.18 ms with `tokio-postgres`, and 3.85 ms against 3.70 ms with `sqlx-postgres`.
With `sqlx-mysql` it takes 3.84 ms against 2.60 ms.
When no dialect is cached for the endpoint, the wrapper also detects the database dialect, which brings a `tokio-postgres` connect to 9.55 ms; later connections to the same endpoint reuse the cached dialect.

![Bar chart of the plugin pipeline cost per execute call, from 3.2 microseconds with no plugins to 6.8 microseconds with automatic read/write splitting switching on every call.](/img/rust/benchmark-pipeline-cost.svg#gh-light-mode-only)
![Bar chart of the plugin pipeline cost per execute call, from 3.2 microseconds with no plugins to 6.8 microseconds with automatic read/write splitting switching on every call.](/img/rust/benchmark-pipeline-cost-dark.svg#gh-dark-mode-only)

*CPU cost of one execute call through the plugin pipeline, measured against a mock database so that no network time is included.*

:::note
These numbers come from one run on a GitHub-hosted runner, where results can shift by 15 to 25 percent between runs on different hardware.
Compare two versions of the wrapper within a single run.
:::

### Integration Tests

For more information on how to run the integration tests, please visit [Integration Tests](./integration-tests.md).

### Sample Code

Each driver crate has runnable examples in its `examples/` directory. They read the
connection details from environment variables such as `DB_HOST`, `DB_USER`, and
`DB_PASSWORD`, or from a `.env` file:

```bash
cargo run -p aws-advanced-rust-wrapper-tokio-postgres --example basic_usage
cargo run -p aws-advanced-rust-wrapper-tokio-postgres --example failover
cargo run -p aws-advanced-rust-wrapper-sqlx-postgres --example basic_usage
```

Examples for feature-gated plugins need the feature on the command line:

```bash
cargo run -p aws-advanced-rust-wrapper-tokio-postgres --example aws_iam_auth --features iam
cargo run -p aws-advanced-rust-wrapper-tokio-postgres --example aws_secrets_manager --features aws-secrets-manager
cargo run -p aws-advanced-rust-wrapper-tokio-postgres --example basic_usage_pooled --features deadpool-internal-pooling
cargo run -p aws-advanced-rust-wrapper-tokio-postgres --example kms_encryption --features kms
```

For the plugin guides, see **Using Plugins** in the left sidebar.

## Architecture

For more information on how the AWS Advanced Rust Driver Wrapper functions and how it is structured, please visit [Architecture](./architecture.md).
