---
title: Loadable Plugins
---
# Plugins

Plugins add logic around driver method calls. They are how the AWS Advanced Rust Driver Wrapper:

- opens connections with credentials from IAM, Secrets Manager, or a SAML identity provider
- resolves a cluster endpoint to the right instance
- detects a failover and reconnects
- sends reads to readers and writes to the writer
- encrypts and decrypts column values with AWS KMS
- follows a Blue/Green switchover

The AWS Advanced Rust Driver Wrapper has a fixed set of built-in plugins; you can see and navigate
through them under **Using Plugins** in the left sidebar.

:::note
Plugins are not loadable at run time. The plugin chain only holds built-in plugins, and an
application cannot register a plugin of its own. You decide which built-in plugins a
connection uses, and in what order, with the `wrapper_plugins` and
`auto_sort_wrapper_plugin_order` connection properties, or with a configuration profile. To
change how connections are made or which AWS credentials are used, give the `App` a custom
connection provider or credentials handler.
:::

## Choosing plugins

`wrapper_plugins` is a comma-separated list of plugin codes. When it is not set, the wrapper
loads `initial_connection,failover`. When it is set, it replaces that default, and an empty
value loads no plugins. An unknown code fails the connection with an error that lists the
valid codes.

| Code | Plugin | Weight | Cargo feature |
|---|---|---|---|
| `bg` | [Blue/Green Deployment](../using-plugins/blue-green) | 200 | none |
| `initial_connection` | [Initial Connection Strategy](../using-plugins/initial-connection-strategy) | 500 | none |
| `failover` | [Enhanced Failover](../enhanced-failover) | 900 | none |
| `gdb_failover` | [Global Database Failover](../using-plugins/gdb-failover) | 1000 | none |
| `sql_parser` | Parses SQL statements for `auto_read_write_splitting` and `kms_encryption` | 1050 | none |
| `auto_read_write_splitting` | [Automatic Read/Write Splitting](../using-plugins/read-write-splitting) | 1150 | none |
| `kms_encryption` | [KMS Encryption](../using-plugins/kms-encryption) | 1100 | `kms` |
| `iam` | [IAM Authentication](../using-plugins/iam-authentication) | 1800 | `iam` |
| `aws_secrets_manager` | [AWS Secrets Manager](../using-plugins/aws-secrets-manager) | 1900 | `aws-secrets-manager` |
| `federated_auth` | [Federated Authentication](../using-plugins/federated-auth) | 2000 | `federated-auth` |
| `okta` | [Okta Authentication](../using-plugins/okta-auth) | 2000 | `okta` |

## Plugin order

A plugin with a lower weight runs first, so it sits outermost and sees each call before
the plugins after it. When `auto_sort_wrapper_plugin_order` is `true` (the default), the plugin
manager sorts the list by weight and keeps the listed order for equal weights. When it is
`false`, plugins run in the order you list them. Either way `DefaultConnectionPlugin` runs
last: it opens the driver connection and makes the driver call.

## Configuration profiles

A configuration profile bundles settings under a name that connections can refer to. Build
one with `profile::Builder` from `aws-advanced-rust-wrapper-core`, register it with
`App::add_or_replace_profile`, and connect with `connect_with_profile`, or name it with the
`wrapper_profile_name` property in the connection string. A profile can carry:

- property presets, applied as defaults: a value the connection string sets wins
- a database dialect, which skips dialect detection
- a connection provider, such as the `deadpool` pool that `pooled_profile` sets up with the
  `deadpool-internal-pooling` feature

The names of the built-in presets (`A0`, `A1`, `A2`, `B`, and a set of reserved codes)
cannot be used for your own profiles.

## Available Services

Plugins are invoked by the plugin manager through the pipelines for the methods they subscribe to, and utilize the [service container](./service-container) to establish connections and retrieve host information.

### Subscribed Methods

Each plugin implements `subscribed_methods`, which returns a set of method names, or `"*"` for all methods.

When a driver method runs, the plugin manager only passes it through plugins whose `subscribed_methods` contains that method name or `"*"`. For example, the IAM plugin subscribes only to `open` and `force_open`, so it takes part in opening connections and in nothing else, while the failover plugin subscribes to `"*"`.

Plugins can subscribe to the following pipelines:

| Pipeline                                                                  | Method Name / Subscription Key |
|---------------------------------------------------------------------------|:------------------------------:|
| [Connect pipeline](./pipelines#connect-pipeline)                          | open                           |
| [Force open pipeline](./pipelines#force-open-pipeline)                    | force_open                     |
| [Execute pipeline](./pipelines#execute-pipeline)                          | the driver method name (e.g. `query`, `execute`, `prepare`)            |
| [Host selection pipelines](./pipelines#host-selection-pipelines)          | accepts_strategy, get_host_spec_by_strategy |
| [Notification pipelines](./pipelines#notification-pipelines)              | notify_connection_changed, notify_node_list_changed |
