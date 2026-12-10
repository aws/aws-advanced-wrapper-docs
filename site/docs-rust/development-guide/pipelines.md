---
title: Pipelines
---

# Pipelines

A pipeline corresponds to a method that plugins can [subscribe](./loadable-plugins#subscribed-methods) to. Only the plugins subscribed to that pipeline take part in it — a call is routed left-to-right through each subscribed plugin and finally to `DefaultConnectionPlugin`, which performs the underlying work. Each plugin can run logic before and after handing off to the next plugin.

The diagram shows one pipeline; the **connect** and **execute** pipelines both take this shape. `Plugin A` and `Plugin B` stand in for whichever plugins are subscribed to that pipeline; a given plugin only appears in the pipelines it actually subscribes to.

![A plugin pipeline, in which the plugin manager calls each subscribed plugin in turn down to DefaultConnectionPlugin and the result comes back the same way.](/img/rust/pipelines.svg#gh-light-mode-only)
![A plugin pipeline, in which the plugin manager calls each subscribed plugin in turn down to DefaultConnectionPlugin and the result comes back the same way.](/img/rust/pipelines-dark.svg#gh-dark-mode-only)

*The connect (`open`) and execute (`execute`) pipelines both take this shape: the plugin manager calls each subscribed plugin in order, and the result returns through each one, so a plugin can run logic both before and after the next plugin.*

The dashed **result** arrows show the return path: once `DefaultConnectionPlugin` does the underlying work, the result travels back out through each plugin, so a plugin can also run logic after the next plugin returns.

A plugin pipeline is an execution workflow achieving a specific goal.

The plugin pipelines available in the wrapper are:

- The connect pipeline (`open`).
- The force open pipeline (`force_open`).
- The execute pipeline (`execute`).
- The host selection pipelines (`accepts_strategy` and `get_host_spec_by_strategy`).
- The notification pipelines (`notify_connection_changed` and `notify_node_list_changed`).

A plugin does not need to implement all pipelines. A plugin can implement one or more pipelines depending on its functionality.

For information on how to subscribe to these pipelines, please see the documentation on [subscribed methods](./loadable-plugins#subscribed-methods).

## Connect Pipeline

The connect pipeline performs any additional setup or post connection steps required to establish a connection. The connect pipeline (`open`) is where a plugin runs setup around opening the connection your application uses. Its terminal plugin opens the connection through the connection provider, which is a custom provider when the `App` or a configuration profile supplies one, and the driver itself otherwise.

The most common usage of the connect pipeline is to fetch extra credentials from external locations.

An example would be the IAM connection plugin. The IAM connection plugin generates an IAM authentication token to be used when establishing a connection. Since authentication is only required when establishing a connection and not required for any subsequent execution, the IAM authentication plugin only needs to implement the connect pipelines (`open` and `force_open`).

## Force Open Pipeline

The force open pipeline (`force_open`) also opens a connection through the subscribed plugins, but its terminal plugin always uses the default driver connection provider, even when the `App` or a configuration profile supplies a custom provider such as a `deadpool` pool. The wrapper uses it for connections it opens for its own use, such as the topology monitor's connections. Authentication plugins subscribe to `force_open` as well as `open`, so these connections still get credentials, while plugins that reshape the application's initial connection, such as endpoint substitution and role verification, stay out of the path.

## Execute Pipeline

The execute pipeline performs additional work for driver method calls. This pipeline is not limited to query execution methods, it may be called for any subscribed method — for example connection utility methods such as `prepare` or `batch_execute`.

Usages for this pipeline include:

- handling execution exceptions
- logging and measuring execution information
- caching execution results
- updating the host lists before executing the method
- catching network exceptions and performing the failover procedure

## Host Selection Pipelines

Plugins that can pick a host subscribe to `accepts_strategy` and
`get_host_spec_by_strategy`. `accepts_strategy` returns whether the plugin supports a
named host selection strategy, and `get_host_spec_by_strategy_from_hosts` picks a host
of the requested role with it. The terminal `DefaultConnectionPlugin` subscribes to
both and handles the built-in strategies, `random`, `round_robin`, `weighted_random`,
and `highest_weight`, so a strategy that no earlier plugin takes still works; see
[Host Selection Strategies](../host-selection-strategies).

## Notification Pipelines

When the current connection changes, for example after a failover, the plugin service
calls `notify_connection_changed` on every plugin subscribed to it, and each of them
can return a suggested action for the old connection. When the host list changes, it
calls `notify_node_list_changed` on the subscribed plugins with the changes for each
host.

The internal `ConnectionPlugin` trait also defines `init_host_provider`, but the wrapper does not
run it: the host list provider comes from the resolved database dialect. See
[Host List Providers](./service-container#host-list-providers).

## Release Resources / Shutdown

The shared services belong to the `App`. When the `App` is dropped, it stops its
monitors and releases the resources they hold, so keep the `App` alive for as long as
any connection opened through it is in use.
