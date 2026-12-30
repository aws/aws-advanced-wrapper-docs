---
title: Service Container
---

# Service Container

The `FullServiceContainer` bundles the discrete services a plugin needs. A plugin reaches into the container to get the current connection, host/topology info, shared caches, background monitors, and events — instead of doing that work itself. Shared services are reused across connections; the rest are per-connection.

![The service container, showing a plugin reaching per-connection services and services shared per App through its PipelineContext.](/img/rust/service-container.svg#gh-light-mode-only)
![The service container, showing a plugin reaching per-connection services and services shared per App through its PipelineContext.](/img/rust/service-container-dark.svg#gh-dark-mode-only)

*A plugin reaches every service through the `PipelineContext` passed to each pipeline method: `ctx.plugin_service` for this connection's services and `ctx.core_services` for the services shared with the `App`. The monitor service runs background monitors that open their own database connection to query topology.*

The AWS Advanced Rust Driver Wrapper groups its internal capabilities into a **service container** — a bundle of discrete services that plugins reach into instead of doing the work themselves. It includes a plugin manager that drives the [pipelines](./pipelines), a service that tracks the current connection and host list, a storage service for shared caches, a monitor service for background monitors, and an event publisher.

The AWS Advanced Rust Driver Wrapper builds one `FullServiceContainer` per wrapper
connection. It holds the connection's plugin chain, its plugin service, its driver
dialect, and its connection string parser. It also holds an
`Arc<CoreServicesContainer>`, shared with the `App` the connection was opened through,
for the services that every connection on that `App` shares: the storage service,
the monitor service, and the event publisher.

Plugins do not hold a reference to the container. Every pipeline method receives a
`PipelineContext` built from it, and a plugin reaches each service through that
context, for example `ctx.plugin_service` or `ctx.core_services.storage_service`.

```rust
// Inside a plugin's pipeline method, given ctx: &PipelineContext<'_, D, P>:
let host     = ctx.plugin_service.current_host();
let hosts    = ctx.plugin_service.all_hosts();
let dialect  = ctx.plugin_service.dialect();
let topology = ctx.core_services.storage_service.get_cluster_topology(&cluster_id, false);
```

## Available Services

### Plugin Service

Tracks the current connection and its host, the host list and the host list
provider, the database dialect, and the connection's transaction state. It is the
primary service for connection state. See [Host List Providers](#host-list-providers).

**Access:** `ctx.plugin_service` (a `PluginServiceHolder` that implements the internal `PluginServiceTrait`)

**What it offers**

- `current_host()` / `set_current_host(host)`: the host the connection is on.
- `connect(...)`: open a connection to a host through the connect pipeline.
- `all_hosts()`, `hosts(core_services)`, `writer()`, `readers()`: the known hosts. `all_hosts()` is unfiltered, while `hosts(...)` leaves out hosts that are not allowed for this connection.
- `host_list_provider()`, `refresh_host_list(...)`: read or refresh the topology.
- `accepts_strategy(...)` / `get_host_spec_by_strategy_from_hosts(...)`: pick a host by role and host selection strategy.
- `dialect()` / `is_dialect_confirmed()`: the resolved database dialect.
- `transaction_state()` and `classify_error(sql_state, error_code)`: transaction state, and whether an error is a network, login, or read-only error.

**When to use it**

Use it whenever a plugin needs the current host, the topology, or the dialect, or
needs to open a connection to a host it selected.

### Driver Dialect

Adapts the wrapper to one driver crate. It opens physical connections, runs the
wrapper's own queries, and names the driver's methods.

**Access:** `ctx.driver_dialect` (implements `DriverDialect`)

**What it offers**

- `create_client_wrapper(props)`: open a physical connection from connection properties.
- `query_executor(wrapper)`: run queries on a connection for the wrapper's own use, such as topology and role queries.
- `database_family()`: PostgreSQL or MySQL.
- The driver's method names, grouped: methods that run SQL, open or close a transaction, close an object, or make a network round trip.

**When to use it**

Use it when behavior depends on the driver. For example, the Blue/Green plugin
subscribes to the driver's network-bound methods rather than listing method names
itself.

### Storage Service

A set of typed caches with per-entry expiry, shared by every connection opened
through the same `App`.

**Access:** `ctx.core_services.storage_service`

**What it offers**

- `get_<name>(key, register_data_access)` / `set_<name>(key, value, ttl)` / `remove_<name>(key)` / `clear_<name>()` for each cache, for example `get_cluster_topology` and `set_token_info`.
- `clear_all()`: empty every cache.

**When to use it**

Use it to cache data reused across connections. For example, the
`RdsHostListProvider` caches cluster topology here, and the IAM plugin caches
tokens. A read with `register_data_access` set publishes a `DataAccessEvent`,
which keeps the related monitor alive.

### Monitor Service

Manages the lifecycle of background monitors: registration, deduplication,
expiration, and cleanup.

**Access:** `ctx.core_services.monitor_service`

**What it offers**

- `register_monitor_type_if_absent(...)`: declare a monitor type and its expiration.
- `run_if_absent(...)`: start a monitor once per key, then reuse it.
- `get(monitor_type, key)` / `stop_and_remove(monitor_type, key)`: look up or stop a monitor.
- `release_resources()`: stop every monitor.

**When to use it**

Use it for shared background work. For example, the `RdsHostListProvider` starts
one `ClusterTopologyMonitor` per cluster ID through `run_if_absent`, and the
monitor caches topology in the Storage Service.

### Event Publisher

A publish/subscribe bus that delivers immediate events synchronously and sends
the rest to a background thread, which delivers them in batches.

**Access:** `ctx.core_services.event_publisher`

**What it offers**

- `subscribe(...)` / `unsubscribe(subscriber_id, event_types)`.
- `publish(event)`.
- `release_resources()`: deliver the remaining batched events and stop the background thread.

**When to use it**

Use it to decouple event producers and consumers. For example, the Storage
Service publishes a `DataAccessEvent` on cache reads, and the Monitor Service uses
it to extend the matching monitor's expiration.

### Plugin Manager

The plugin manager has the following main functionalities:

- Load and initialize plugins
- Initiate [pipelines](./pipelines)

#### Load and Initialize Plugins

The plugin manager initializes all plugins registered via the `wrapper_plugins` connection property.

#### Initiate Pipelines

During the initial connection phase, the host list provider is set up for the connection (from the resolved database dialect), and then the initial connection runs through the connect pipeline. The host list provider is then used by all the plugins. See [Pipelines](./pipelines) for how a call flows through the plugins.

All subsequent driver method calls will trigger the execute pipeline.

#### Plugin ordering

Plugins are ordered by a fixed weight (lower runs first / outermost). The built-in
weights are: Blue/Green `200`, Initial Connection Strategy `500`, Failover `900`,
Global Database Failover `1000`, SQL parser `1050`, Automatic Read/Write Splitting `1150` and KMS Encryption `1100`, IAM
`1800`, Secrets Manager `1900`, Federated Authentication and Okta `2000`. When `auto_sort_wrapper_plugin_order` is `true` (the default), the plugin
manager sorts the `wrapper_plugins` list by weight, keeping the listed order for equal
weights. When it is `false`, plugins run in the order listed. Either way the plugin
manager **always appends `DefaultConnectionPlugin` last**: it is the pipeline terminus
that opens the underlying driver connection and runs the driver call.

:::note

The plugin chain is internal to `aws-advanced-rust-wrapper-core`: the plugin manager,
the plugin service, the `ConnectionPlugin` trait and the plugins themselves are not
public, so you cannot add your own plugin. Of the plugin manager, only
`build_plugin_chain`, `run_execute` and `run_execute_closing` are public, for the
driver crates. The services on this page describe how the built-in plugins work.

:::

:::note

The plugin chain is built once per connection, and once for each monitor. A plugin
that wraps a call receives the next step of the pipeline as a function, so it can run
code before and after calling it.

:::

## Host List Providers

Plugins should not track host information themselves. Instead, the service container uses a **host list provider** to retrieve the most recent host or topology information about the database, and notifies it to refresh when needed.

The AWS Advanced Rust Driver Wrapper has two host list providers, the `ConnectionStringHostListProvider` and the `RdsHostListProvider`.

The `RdsHostListProvider` provides information about the Aurora cluster. It uses an internal monitoring connection to track the available hosts and their roles in the cluster.

The `ConnectionStringHostListProvider` is a static host list provider, whereas the `RdsHostListProvider` is a dynamic host list provider. A static host list provider will fetch the host list during initialization and does not update the host list afterwards, whereas a dynamic host list provider will update the host list information based on database status.

Which provider is used is decided by the resolved database dialect, not by the raw URL. The `ConnectionStringHostListProvider` is used for the non-cluster dialects (`pg`, `mysql`, `rds_pg`, `rds_mysql`, `aurora_db_cluster_group_pg`, `aurora_db_cluster_group_mysql`), whereas the dynamic `RdsHostListProvider` is used for the cluster dialects; it lazily starts a `ClusterTopologyMonitor` (via the shared `MonitorService`) that caches topology in the `StorageService`. Aurora Global Database dialects use `GlobalAuroraHostListProvider`, a topology-aware variant of `RdsHostListProvider`.
The dialect codes that select the dynamic, topology-aware provider are:

- `aurora_pg` / `aurora_mysql` — Aurora clusters
- `global_aurora_pg` / `global_aurora_mysql` — Aurora Global Databases
- `rds_multi_az_pg_cluster` / `rds_multi_az_mysql_cluster` — RDS Multi-AZ DB clusters

Because the dialect is refined after the first connection, connecting to an **instance** endpoint of one of these clusters starts out on the `ConnectionStringHostListProvider` and is then upgraded to the topology-aware provider once the wrapper queries the server and detects the cluster dialect on that first connect. To skip that detection step and use the topology-aware provider immediately, set the database dialect explicitly with the dialect connection parameter.
