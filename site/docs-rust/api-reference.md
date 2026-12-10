---
title: API Reference
---

The API reference for each crate of the AWS Advanced Rust Driver Wrapper is generated from its source and hosted on [docs.rs](https://docs.rs), with a separate version for every release.
These pages cover how to use the wrapper, and the API reference lists every public type, function and Cargo feature.

| Crate | Use it for | API reference |
| --- | --- | --- |
| `aws-advanced-rust-wrapper-tokio-postgres` | Connecting to PostgreSQL through `tokio-postgres` | [docs.rs](https://docs.rs/aws-advanced-rust-wrapper-tokio-postgres) |
| `aws-advanced-rust-wrapper-sqlx-postgres` | Connecting to PostgreSQL through `sqlx` | [docs.rs](https://docs.rs/aws-advanced-rust-wrapper-sqlx-postgres) |
| `aws-advanced-rust-wrapper-sqlx-mysql` | Connecting to MySQL through `sqlx` | [docs.rs](https://docs.rs/aws-advanced-rust-wrapper-sqlx-mysql) |
| `aws-advanced-rust-wrapper-deadpool-tokio-postgres` | A `deadpool` pool of `aws-advanced-rust-wrapper-tokio-postgres` connections | [docs.rs](https://docs.rs/aws-advanced-rust-wrapper-deadpool-tokio-postgres) |
| `aws-advanced-rust-wrapper-deadpool-sqlx-postgres` | A `deadpool` pool of `aws-advanced-rust-wrapper-sqlx-postgres` connections | [docs.rs](https://docs.rs/aws-advanced-rust-wrapper-deadpool-sqlx-postgres) |
| `aws-advanced-rust-wrapper-deadpool-sqlx-mysql` | A `deadpool` pool of `aws-advanced-rust-wrapper-sqlx-mysql` connections | [docs.rs](https://docs.rs/aws-advanced-rust-wrapper-deadpool-sqlx-mysql) |
| `aws-advanced-rust-wrapper-deadpool-internal-pooling` | The pool the wrapper keeps for the connections its plugins open, enabled by the `deadpool-internal-pooling` feature | [docs.rs](https://docs.rs/aws-advanced-rust-wrapper-deadpool-internal-pooling) |
| `aws-advanced-rust-wrapper-core` | The plugin chain, plugins and dialects that the driver crates share | [docs.rs](https://docs.rs/aws-advanced-rust-wrapper-core) |

Start with the crate for your driver, which re-exports the core types that most applications need, such as `App` and `FailoverError`.
Add `aws-advanced-rust-wrapper-core` as a dependency of its own only when you use an API that the driver crate does not re-export, such as the KMS encryption admin functions in `aws_advanced_rust_wrapper_core::encryption`.
