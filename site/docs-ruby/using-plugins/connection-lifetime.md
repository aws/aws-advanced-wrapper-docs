---
title: Connection Lifetime Plugin
---

The Connection Lifetime Plugin limits how long the wrapper uses one database connection.
Once a connection has been open for the configured maximum lifetime, the next call that reaches the database either replaces it with a new connection to the host you configured, or closes it.

:::warning The plugin drops connections that still work
The plugin acts on the age of a connection alone and never checks whether the connection is healthy, so it closes or replaces connections that are fully usable.
The call that finds the connection expired is **not run**: it raises one of the [connection lifetime errors](#errors) instead, so your application sees an error on a connection that was working.
Enable the plugin only when a connection must not outlive a fixed age, such as behind an [Aurora DB cluster group routing endpoint](#aurora-db-cluster-group-routing-endpoints), and handle the errors it raises.
If your connection pool can retire connections by age, prefer that setting first.
:::


:::info Available since
Version 1.2.0
:::

## Use cases

### Aurora DB cluster group routing endpoints

The routing layer behind a [database cluster group for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/databaseclustergroups.html) routing endpoint closes every client connection 12 hours after it opened, even a connection in steady use.
A connection also stays on the router it opened on, so only new connections reach routers that the routing layer adds as it scales.
AWS recommends retiring connections well before the 12-hour limit, for example after 30 minutes, so that they pick up changes in the routing layer and in the member clusters.
The routing layer also closes a connection after 30 minutes without traffic.
See [Managing connections](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/databaseclustergroups-connection-management.html).

The plugin enforces that limit for connections your application holds outside a pool, or holds for longer than a pool setting can reach:

```ruby
# main.rb
conn = AwsAdvancedRubyDriverWrapper::WrapperMysql2Client.new(
  host: '<cluster-group-name>.rw-<XYZ>.db-cluster-group.<region>.rds.amazonaws.com',
  username: '<username>',
  password: '<password>',
  wrapper_plugins: 'connection_lifetime',
  connection_lifetime_sec: 1800 # seconds
)
```

Set `wrapper_plugins` explicitly when you connect to a routing endpoint, because the default plugins, `failover` and `initial_connection`, depend on the cluster topology and are not compatible with it.
See [Plugin compatibility with endpoints](../compatibility/endpoints).

The plugin applies the same lifetime to every connection and adds no jitter, so connections that open together also expire together.
When many connections open at the same time, such as at application start, stagger them or use a pool maximum age with jitter, because the routing layer can reject bursts of new connections.

#### With Active Record

If your application connects through Active Record, prefer the pool's own settings in `config/database.yml`:

- `idle_timeout` disconnects a connection that has been unused in the pool for that many seconds. The default is 300.
- `max_age`, in Active Record 8.1 and later, retires a connection that is older than that many seconds once it is back in the pool. Each connection's limit is reduced by up to 20% (`pool_jitter`), so connections that opened together do not all expire at once.

:::note The pool settings do not affect connections in use
Active Record applies `idle_timeout` and `max_age` only to connections that are checked in to the pool.
A connection that stays checked out, for example by a long-running request, a background job or a thread that keeps its leased connection, is never retired by them, however old it gets.
The Connection Lifetime Plugin covers that case, because it checks the age before every call that reaches the database, whether or not the connection is checked out.
:::

To use both, set `connection_lifetime_sec` above `max_age`, so that the pool retires most connections without an error and the plugin only acts on connections held past the pool limit:

```yaml
# config/database.yml
production:
  adapter: aws_mysql2
  host: <cluster-group-name>.rw-<XYZ>.db-cluster-group.<region>.rds.amazonaws.com
  username: '<username>'
  password: '<password>'
  wrapper_plugins: connection_lifetime
  connection_lifetime_sec: 1800 # seconds
  max_age: 1500                 # seconds, Active Record 8.1 and later
  idle_timeout: 300             # seconds
  variables:
    sql_mode: STRICT_ALL_TABLES,NO_AUTO_VALUE_ON_ZERO
```

:::warning Active Record setup statements at the routing endpoint
The routing layer rejects some of the statements that Active Record sends on every new connection.
The `aws_mysql2` and `aws_trilogy` adapters need a literal `sql_mode` under `variables`, as in the example above, and the `aws_postgresql` adapter cannot connect through a routing endpoint at all.
See [Active Record at a DB cluster group routing endpoint](../compatibility/endpoints#active-record-at-a-db-cluster-group-routing-endpoint).
:::


## How to enable

Add the plugin code `connection_lifetime` to the `wrapper_plugins` parameter.

```ruby
conn = AwsAdvancedRubyDriverWrapper::WrapperMysql2Client.new(
  host: "<cluster-group-name>.rw-<XYZ>.db-cluster-group.<region>.rds.amazonaws.com",
  username: "<username>",
  password: "<password>",
  wrapper_plugins: "connection_lifetime",
  connection_lifetime_sec: 1800 # seconds
)

```

Verify plugin compatibility within your Ruby configuration using the [compatibility guide](../compatibility).

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `connection_lifetime_sec` | Float | Yes | none | Maximum age of a connection. The value is required and must be a positive number. A missing or invalid value raises an error when the connection is set up. *(sec)*<br/><br/>Example: `1800` |
| `connection_lifetime_action` | String | No | `reconnect` | What the plugin does with an expired connection: `reconnect` replaces it with a new connection to the host in the original configuration, and `close` closes it for good. Letter case is ignored, and any other value raises an error when the connection is set up.<br/><br/>Example: `close` |

## How expiration works

- The lifetime starts when a connection is opened, including a connection that failover opens. A connection that becomes current without being opened through the plugin chain is timed from the moment the plugin first sees it.
- A connection is expired when its age is equal to or greater than `connection_lifetime_sec`.
- The plugin checks the age only before a call that reaches the database, and runs no background timer. An idle connection stays open, however old it is, until it is used again.
- Inside a transaction the plugin takes no action: the call runs on the expired connection, and the action is taken on the first call after the transaction ends. The wait does not reset the lifetime.
- Calls that release the connection, or something held on it, never trigger the action, so you can always dispose of an expired connection. These are `close`, closing a statement, and, depending on the driver, freeing a result, `abandon_results!`, `discard_results`, `lo_close`, `close_prepared` and `close_portal`.
- The `pg` `reset`, `reset_start` and `reset_poll` calls reopen the connection in place, so they are never refused either. A connection that is open again afterwards starts a new lifetime.
- Calls that finish an operation the server has already received are never refused, because the statement has already run and must not be reported as not run. These are `get_result`, `get_last_result`, `consume_input`, `block` and the COPY data calls for `pg`, `async_result`, `next_result`, `more_results?`, `store_result` and iterating a result for `mysql2`, and `next_result` for `trilogy`. The action falls on the next call that starts a new operation.
- The plugin always runs first in the plugin chain. Monitoring connections that other plugins open are not affected.

## Errors

A missing or invalid `connection_lifetime_sec`, or a `connection_lifetime_action` other than `reconnect` or `close`, raises `AwsAdvancedRubyDriverWrapper::Errors::AwsError` when the connection is set up.

Each action raises an error, and the call that found the connection expired is not run.
All three errors are in `AwsAdvancedRubyDriverWrapper::Errors` and are subclasses of `ConnectionLifetimeError`, so `rescue ConnectionLifetimeError` catches every outcome.

| Error class | Connection valid? | Reusable? | What to do |
| --- | --- | --- | --- |
| `ConnectionLifetimeSuccessError` | Yes | Yes | `reconnect` opened a new connection to the host in the original configuration, made it current on the same object, and closed the old one. Session state set on the old connection is gone. Set it again and retry the call. |
| `ConnectionLifetimeFailedError` | Usually | Usually | `reconnect` could not open the replacement, and `cause` holds the connect error. The old connection is still current and still expired, so the next call tries again. If the replacement became current and its setup then failed, for example because `connection_init_func` raised, both connections are closed and the object behaves as after `close`. |
| `ConnectionLifetimeExpiredError` | No | No | `close` closed the connection. Every later call that reaches the database raises the same error. Discard the object and open a new connection. |

:::warning These are not failover errors
`ConnectionLifetimeSuccessError` is not a `FailoverSuccessError`, so a retry handler that rescues only the [failover errors](../enhanced-failover#failover-errors) does not retry it.
Rescue `ConnectionLifetimeSuccessError` as well wherever you retry after failover.
:::

### Active Record integration

Through the `aws_postgresql`, `aws_mysql2` and `aws_trilogy` adapters:

- `ConnectionLifetimeSuccessError` is handled like `FailoverSuccessError`: the adapter clears its prepared statement cache, applies its session settings again, and re-raises the error unchanged. Active Record does not retry it, so the request or job that hit it fails unless your code rescues it and retries.
- `ConnectionLifetimeExpiredError` and `ConnectionLifetimeFailedError` are translated to `ActiveRecord::ConnectionFailed`, and the connection is marked broken, so Active Record reconnects it on next use.
- Under `aws_postgresql`, the same applies when the plugin acts during Active Record's own connection check (`active?`) or reset (`reset!`). After a replacement, `active?` returns `true` and `reset!` completes on the new connection, while after `close` or a failed replacement, `active?` returns `false` and `reset!` raises `ActiveRecord::ConnectionFailed`.

