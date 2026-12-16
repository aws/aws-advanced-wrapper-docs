---
title: Developer Plugin
---

The Developer Plugin raises an exception you choose when the wrapper opens a connection or runs a call, so you can test how your application handles errors that are hard to produce on demand.
Network outages are a good example: building an environment that drops a connection at exactly the right moment, every time, takes a lot of effort, and tests that cannot produce the error reliably are flaky.
With the plugin, a test queues the exception, and the next matching connection attempt or call raises it instead of reaching the database.

:::danger For testing only
The plugin is not intended for production use.
Load it only in the test environment, for example by setting `wrapper_plugins` from a test-only configuration.
:::


:::info Available since
Version 1.3.0
:::

## How to enable

Add the plugin code `dev` to the `wrapper_plugins` parameter.

```ruby
conn = AwsAdvancedRubyDriverWrapper::WrapperPgConnection.connect(
  host: "<db-host>",
  user: "<username>",
  password: "<password>",
  dbname: "<database>",
  wrapper_plugins: "dev"
)

```

Verify plugin compatibility within your Ruby configuration using the [compatibility guide](../compatibility).


The plugin has no configuration parameters.
You choose the exceptions it raises through `AwsAdvancedRubyDriverWrapper::Plugins::Dev::ExceptionSimulatorManager`, which is available as soon as you `require 'aws_advanced_ruby_driver_wrapper'`.

## Simulate an exception while opening a connection

`raise_exception_on_next_connect` raises the exception from the next connection attempt.
The attempt is not made, and the exception is then forgotten, so the attempt after it connects normally.

```ruby
simulator = AwsAdvancedRubyDriverWrapper::Plugins::Dev::ExceptionSimulatorManager
simulator.raise_exception_on_next_connect(PG::ConnectionBad.new('simulated connection failure'))

# Raises PG::ConnectionBad
AwsAdvancedRubyDriverWrapper::WrapperPgConnection.connect(**config, wrapper_plugins: 'dev')

# Connects normally
conn = AwsAdvancedRubyDriverWrapper::WrapperPgConnection.connect(**config, wrapper_plugins: 'dev')
```

The next connection attempt can be one the wrapper makes on its own, such as a reconnect during failover, so see [Things to know](#things-to-know) when only a particular attempt should fail.

## Simulate an exception on an open connection

`raise_exception_on_next_call` raises the exception from the next call on an open connection, before the call reaches the driver.
Pass `method_name:` to raise it only from that method. Without it, the exception is raised by whichever call comes next.
As with a connection attempt, the call is not made, and the exception is raised once.

```ruby
conn = AwsAdvancedRubyDriverWrapper::WrapperMysql2Client.new(**config, wrapper_plugins: 'dev')

simulator.raise_exception_on_next_call(
  Mysql2::Error.new('Lost connection to MySQL server during query', nil, 2013),
  method_name: 'connection.query'
)

conn.query('SELECT 1') # raises Mysql2::Error
conn.query('SELECT 1') # runs normally
```

You can pass an exception class instead of an instance. The class is instantiated with no arguments when you queue it, so a class that needs arguments, such as `Mysql2::Error`, raises `ArgumentError` there rather than in the call under test.

### Method names

Calls are named as the wrapper's plugin chain sees them: `connection.`, `statement.` or `result.` followed by the driver's method name.
You can also pass an `AwsAdvancedRubyDriverWrapper::RubyMethod` constant, such as `AwsAdvancedRubyDriverWrapper::RubyMethod::CONNECTION_QUERY`.

| Driver or adapter | Statements run through |
| --- | --- |
| `mysql2`, `trilogy` | `connection.query` |
| `mysql2` prepared statement | `connection.prepare`, then `statement.execute` |
| `pg` | `connection.exec` (also for `query`), `connection.exec_params`, `connection.async_exec`, and `connection.prepare`, then `connection.exec_prepared` for a prepared statement |
| `aws_mysql2`, `aws_trilogy` adapters | `connection.query`, and with `prepared_statements: true` under `aws_mysql2`, `connection.prepare`, then `statement.execute` |
| `aws_postgresql` adapter | `connection.async_exec`, `connection.exec_params`, and `connection.prepare`, then `connection.exec_prepared` for a prepared statement |

An exception queued for a method that is never called stays queued, so check the name if nothing is raised.
Active Record's `aws_postgresql` adapter also uses `connection.exec` itself, to check that a connection is alive, and treats an error there as a dead connection rather than passing it on, so an exception queued for `connection.exec` may be consumed by that check.

## Choose exceptions with callbacks

A callback decides on every connection attempt or call whether to raise, so you can fail only the attempts or statements you pick, or keep failing until the test clears it.
It returns the exception (or exception class) to raise, or `nil` or `false` to let the attempt or call go on.
A callback stays in place until you replace it, set it to `nil`, or call `reset`.

```ruby
# Fail the first connection of every new client, but let reconnects and the wrapper's monitoring connections through.
simulator.connect_callback = lambda do |host_info, driver_props, is_initial_connection|
  PG::ConnectionBad.new('simulated connection failure') if is_initial_connection
end

# Fail only the statements that read the orders table.
simulator.method_callback = lambda do |method_name, *args, **kwargs|
  PG::ConnectionBad.new('simulated network error') if args.first.to_s.include?('orders')
end
```

The connect callback receives the host, the driver connection properties and whether the attempt is the client's initial connection.
The connection is the client's initial connection only for the first connection a client opens, including the hosts the [Initial Connection Strategy Plugin](initial-connection-strategy) tries. Reconnects, such as during failover, and the wrapper's monitoring connections are not.
The method callback receives the method name and the arguments of the call, which for `connection.query`, `connection.exec`, `connection.exec_params` and `connection.async_exec` start with their SQL.
`connection.prepare` on `pg` receives the statement name and then the SQL. `connection.exec_prepared` and the `mysql2` `statement.execute` receive the statement name or the bind values instead, and `result.` calls receive no SQL.
A callback that returns anything else raises a `TypeError`.
A queued exception takes precedence: callbacks are only consulted while no exception of their kind is queued.

## Simulate a network outage to test failover

The plugin raises its exception at its own position in the plugin chain, so only the plugins that run before it see the exception.
The plugin runs right after the plugin listed before it in `wrapper_plugins`.
List it after the [Failover Plugin](../enhanced-failover) to have failover react to the simulated error:

```ruby
conn = AwsAdvancedRubyDriverWrapper::WrapperPgConnection.connect(**config, wrapper_plugins: 'failover,dev')

simulator.raise_exception_on_next_call(
  PG::ConnectionBad.new('server closed the connection unexpectedly'),
  method_name: 'connection.exec'
)

conn.exec('SELECT 1') # raises AwsAdvancedRubyDriverWrapper::Errors::FailoverSuccessError
```

Failover only starts once the wrapper has discovered the cluster topology, so give the connection time to discover it first.
Outside a transaction, a successful failover raises `FailoverSuccessError`; inside one, it raises `TransactionStateUnknownError`. See [Failover errors](../enhanced-failover#failover-errors).

Use an error the wrapper treats as a network error for the driver in use, such as a `PG::ConnectionBad` with a lost-connection message, a `Mysql2::Error` with error number `2013`, or a `Trilogy::SyscallError::ECONNRESET`.
With `dev,failover`, the exception reaches your application without failover seeing it.

## With Active Record

Add `dev` to `wrapper_plugins` in the test environment's database configuration:

```yaml
# config/database.yml
test:
  adapter: aws_postgresql
  host: <db-host>
  username: <username>
  password: <password>
  database: <database>
  wrapper_plugins: failover,dev
```

Active Record runs calls of its own on the connection, such as the statements that configure a new connection, so a queued exception without a `method_name` may be raised by one of those instead of by your query.
Use a `method_callback` that matches your statement's SQL to pick out the call.
With `aws_postgresql`, a query with bind parameters runs as a prepared statement by default. Active Record prepares each statement once per connection and then runs it with `connection.exec_prepared`, whose arguments hold no SQL, so set `prepared_statements: false` in the test configuration. Bound queries then run with `connection.exec_params`, which receives the SQL first.
Active Record translates a driver error into one of its own, with the original as its `cause`. For example, a lost-connection error becomes `ActiveRecord::ConnectionFailed` or `ActiveRecord::ConnectionNotEstablished`, and other driver errors become `ActiveRecord::StatementInvalid`. A `RuntimeError` and the wrapper's own errors, such as `FailoverSuccessError`, reach your code unchanged.

:::note Active Record retries
Active Record can hide a simulated exception that is raised only once:

- It retries a connection attempt that fails, so use a `connect_callback` rather than a queued exception when every attempt should fail.
- It reconnects and runs a read query it built itself, such as `find` or `where(...).to_a`, again after a connection error, and after a successful failover under `failover`, so a queued exception on such a query may never reach your code. Use a `method_callback` that keeps raising until the test clears it, or run the statement through a path Active Record does not retry, such as `connection.execute`.
:::

## Things to know

- The exceptions and callbacks are shared by the whole process. They apply to every connection that has `dev` in its `wrapper_plugins`, on any thread, including the connections the wrapper opens in the background, such as the topology and Blue/Green monitor connections. These are opened through the plugin, so a background connection can consume a queued connect exception, but their queries do not go through it. When only a particular attempt or call should fail, use a callback that picks it out.
- Callbacks can be called from several threads at once, so keep them thread-safe.
- Return a new exception from a callback each time. An exception that was raised before keeps the backtrace of its first raise.
- Call `reset` after each test, so that an exception no call matched does not leak into the next test:

  ```ruby
  # spec/spec_helper.rb
  RSpec.configure do |config|
    config.after { AwsAdvancedRubyDriverWrapper::Plugins::Dev::ExceptionSimulatorManager.reset }
  end
  ```

