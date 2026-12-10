---
title: Architecture
---

# Architecture

The diagram below shows what the AWS Advanced Rust Driver Wrapper contains, which pieces are created per connection versus shared globally, and how a call flows from the user application down to the database.

![Architecture of the AWS Advanced Rust Driver Wrapper, from the entry points through the plugin pipeline to the database, with per-connection services and services shared per App.](/img/rust/architecture.svg#gh-light-mode-only)
![Architecture of the AWS Advanced Rust Driver Wrapper, from the entry points through the plugin pipeline to the database, with per-connection services and services shared per App.](/img/rust/architecture-dark.svg#gh-dark-mode-only)

*Each call goes from an entry point through the plugin manager and your loaded plugins to `DefaultConnectionPlugin`, which opens the connection your application uses. Plugins use the per-connection services and the services shared by every connection on the same `App`, and the monitor service's background monitors open their own connections for topology and blue/green status.*

The AWS Advanced Rust Driver Wrapper contains 5 main components:

1. The connection entry points (`aws_advanced_rust_wrapper_tokio_postgres::connect` returning an `AwsClient`, `AwsPgConnection` in `aws-advanced-rust-wrapper-sqlx-postgres`, and `AwsMySqlConnection` in `aws-advanced-rust-wrapper-sqlx-mysql`), each opened through an `App`
2. The [plugin manager](./service-container#plugin-manager), which builds the plugin chain and runs the pipelines
3. The [built-in plugins](./loadable-plugins)
4. The [service container](./service-container) of discrete services
5. The host list providers

The connection entry points route every driver method call through the plugin manager.

The plugin manager handles all the loaded or registered plugins and sends the driver method call to be executed by all plugins [**subscribed**](./loadable-plugins#subscribed-methods) to that method.

During execution, plugins may utilize the [service container](./service-container) to help their execution by retrieving or updating:

- the current connection
- the hosts information
- topology of the database

:::note

- Each wrapper connection has its own instances of:
  - plugin manager
  - service container
  - plugin chain
- Multiple wrapper connections opened to the same database server will have separate sets of instances mentioned above.
- The storage, monitor, and event-publisher services belong to the `App` and are shared by every connection opened through it. Each connection has its own host list provider, but connections on the same `App` with the same `cluster_id` share one topology monitor and cached topology.

:::
