---
title: Initial Connection Strategy Plugin
---

The Initial Connection Strategy Plugin controls how the initial connection to a
cluster is established and verified, and it obtains a connection more reliably
while DNS is updating. When the initial connection is to a reader cluster endpoint,
the connected host is chosen according to the configured
[host selection strategy](../host-selection-strategies).

When you connect to a cluster endpoint, the instance for a new connection is
resolved by DNS. During failover the cluster elects another instance to be the
writer, and while DNS is updating, which can take up to 40–60 seconds, a connection
to the cluster endpoint may land on an old node. The plugin avoids this by replacing
the cluster endpoint with an instance endpoint from the cluster topology, then
checking that the instance it reached has the expected role. It retries until
`open_connection_retry_timeout_ms` runs out.

The plugin also recognizes an Aurora Global Database writer endpoint and replaces
it with the current writer instance. On a global database, it also handles a
secondary region's writer cluster endpoint, which does not front the writer; see
[Aurora Global Databases](../global-databases#connecting-through-a-secondary-regions-writer-endpoint).

The plugin is part of the default plugin list. By default it acts on cluster
writer and reader endpoints and on the global writer endpoint. Any other
endpoint, including an Aurora custom endpoint, an instance endpoint, and an RDS
Proxy endpoint, is passed through unchanged unless you set
`endpoint_substitution_role` or `verify_opened_connection_type`.


:::info Available since
Version 1.0.0 (default plugin)
:::

![Flowchart of how the Initial Connection Strategy Plugin swaps the cluster endpoint for an instance of the requested role, falls back to DNS when there is no topology, and verifies the role, refreshing and retrying until its timeout.](/img/rust/initial-connection-strategy.svg#gh-light-mode-only)
![Flowchart of how the Initial Connection Strategy Plugin swaps the cluster endpoint for an instance of the requested role, falls back to DNS when there is no topology, and verifies the role, refreshing and retrying until its timeout.](/img/rust/initial-connection-strategy-dark.svg#gh-dark-mode-only)

*Instead of trusting the DNS-resolved cluster endpoint, the plugin connects to an instance of the requested role taken from the topology cache: the writer directly, or a reader chosen by the host selection strategy. When you enable role verification, it checks the role after connecting and refreshes and retries until `open_connection_retry_timeout_ms` runs out.*

## How to enable

Add the plugin code `initial_connection` to the `wrapper_plugins` parameter.

```rust
let conn_str = "host=my-cluster.cluster-ro-xyz.us-east-1.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb \
                wrapper_plugins=initial_connection";
let mut client = connect(&app, conn_str, tls).await?;

```

Verify plugin compatibility within your Rust configuration using the [compatibility guide](../compatibility).

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `endpoint_substitution_role` | String | No | depends on endpoint type | Whether the initial connection URL should be replaced with an instance URL from the topology when one is available, and the role of the instance to select: `writer`, `reader`, `any`, or `none`. `reader` is not valid for a writer or global writer endpoint, and `any` is valid only for a custom cluster endpoint. `none` disables substitution. When unset, a global writer endpoint substitutes the `writer`, and a cluster reader endpoint substitutes a `reader`. A cluster writer endpoint substitutes the `writer` once the topology names a writer instance in the same region; before that, for example on the first connection an `App` opens, it keeps the endpoint and verifies that it reached the writer. A secondary region's writer endpoint follows `inactive_cluster_writer_endpoint_substitution_role`. Any other endpoint performs no substitution. Values are not case-sensitive.<br/><br/>Example: `reader` |
| `verify_opened_connection_type` | String | No | depends on endpoint type | Whether an opened connection should be verified to be a `writer` or a `reader`, or not verified at all (`none`). `reader` is not valid for a writer or global writer endpoint. When unset, a cluster writer endpoint or global writer endpoint verifies `writer`, a cluster reader endpoint verifies `reader`, and any other endpoint performs no verification. Values are not case-sensitive.<br/><br/>Example: `reader` |
| `initial_connection_host_selector_strategy` | String | No | `random` | Strategy used to select a host when opening a new connection, applied after the substitution role narrows the candidates. See [host selection strategies](../host-selection-strategies) for the available values.<br/><br/>Example: `round_robin` |
| `open_connection_retry_timeout_ms` | Integer | No | `30000` | Maximum allowed time for retries when opening a connection. *(ms)*<br/><br/>Example: `40000` |
| `open_connection_retry_interval_ms` | Integer | No | `1000` | The time between retries when opening a connection. *(ms)*<br/><br/>Example: `2000` |
| `wait_for_initial_topology_ms` | Integer | No | `0` | Maximum allowed time to wait for the cluster topology to be fetched before opening a new connection, when the endpoint is being substituted. The wait counts against `open_connection_retry_timeout_ms`. A value of `0` means the plugin does not wait when topology is not yet available, and may occasionally connect through the cluster endpoint in that case. It does not make a cluster writer endpoint substitute on the first connection an `App` opens, because that decision is made before the wait. *(ms)*<br/><br/>Example: `30000` |
| `inactive_cluster_writer_endpoint_substitution_role` | String | No | `writer` | For Aurora Global Databases. Whether a writer cluster endpoint that does not front the writer, which is the case for a secondary region's cluster, should be replaced with the writer instance endpoint in the primary region: `writer` or `none`. `none` keeps the endpoint, so the connection stays in its own region and is read-only. An explicit `endpoint_substitution_role` takes precedence. See [Aurora Global Databases](../global-databases#connecting-through-a-secondary-regions-writer-endpoint).<br/><br/>Example: `none` |
| `verify_inactive_cluster_writer_endpoint_connection_type` | String | No | `writer` | For Aurora Global Databases. Whether a connection opened through a writer cluster endpoint that does not front the writer should be verified to be a writer: `writer` or `none`. It also applies before the topology is known, when the plugin cannot tell whether the endpoint fronts the writer. `none` accepts the connection whatever its role. An explicit `verify_opened_connection_type` takes precedence.<br/><br/>Example: `none` |
