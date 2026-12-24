---
title: Connect Time Plugin
---

The Connect Time Plugin measures how long each connection takes to open.
It logs every measurement at debug level, and adds it to a running total shared by every connection in the process.
A benchmark can reset the total, run an operation, and subtract the total from the operation's elapsed time to see how much of that time was spent outside of opening connections.

The plugin has no configuration parameters.


:::info Available since
Version 1.3.0
:::

## How to enable

Add the plugin code `connect_time` to the `wrapper_plugins` parameter.

```ruby
conn = AwsAdvancedRubyDriverWrapper::WrapperMysql2Client.new(
  host: "<cluster-name>.cluster-<XYZ>.<region>.rds.amazonaws.com",
  username: "<username>",
  password: "<password>",
  wrapper_plugins: "connect_time,failover,initial_connection"
)

```

Verify plugin compatibility within your Ruby configuration using the [compatibility guide](../compatibility).

## Reading the total

`AwsAdvancedRubyDriverWrapper::Plugins::ConnectTimePlugin` has two class methods:

| Method | Description |
| --- | --- |
| `total_connect_time_ns` | Returns the time, in nanoseconds, spent opening connections since the total was last reset, as an `Integer`. |
| `reset_connect_time` | Sets the total back to zero. |

The following example measures how long a query takes, without the time spent opening the connection it runs on:

```ruby
# main.rb
require 'aws_advanced_ruby_driver_wrapper/mysql'

connect_time = AwsAdvancedRubyDriverWrapper::Plugins::ConnectTimePlugin

def monotonic_ns
  Process.clock_gettime(Process::CLOCK_MONOTONIC, :nanosecond)
end

connect_time.reset_connect_time
start_ns = monotonic_ns

conn = AwsAdvancedRubyDriverWrapper::WrapperMysql2Client.new(
  host: '<cluster-name>.cluster-<XYZ>.<region>.rds.amazonaws.com',
  username: '<username>',
  password: '<password>',
  wrapper_plugins: 'connect_time'
)
conn.query('SELECT 1')

elapsed_ns = monotonic_ns - start_ns
connect_ns = connect_time.total_connect_time_ns
puts "Total: #{elapsed_ns / 1_000_000} ms"
puts "Opening connections: #{connect_ns / 1_000_000} ms"
puts "Everything else: #{(elapsed_ns - connect_ns) / 1_000_000} ms"
conn.close
```

The example enables only `connect_time`, because plugins such as `failover` open connections in the background that would add to the same total.
Read the total once, as above, so that the numbers you print come from the same value.

With Active Record, add the plugin code to `wrapper_plugins` in `config/database.yml`, for example `wrapper_plugins: connect_time,failover,initial_connection`, and read the total in the same way.
Active Record reuses pooled connections, so the total grows only when the pool opens a new connection or reconnects, and a request that runs on a pooled connection can add nothing to it.

:::note The total is shared by the whole process
Every connection that has the plugin enabled adds to the same total, from any thread.
That includes connections the wrapper opens on its own, for example to monitor the cluster topology in the background, so the total can grow while your code opens no connections.
Reset the total right before the operation you measure, and read it right after.
:::


## Logging

Each connection that opens is logged at debug level, for example `Connected in 41873000 nanos (41 ms).`
The wrapper's default logger writes to `$stderr` at the `INFO` level, so debug messages are hidden until you lower the level or set a logger of your own:

```ruby
AwsAdvancedRubyDriverWrapper.logger.level = Logger::DEBUG
# or
AwsAdvancedRubyDriverWrapper.logger = Logger.new('wrapper.log', level: Logger::DEBUG)
```

The `DEBUG` level also shows the debug messages of the rest of the wrapper.

## What the time includes

- The plugin times both the connections your application opens and the connections the wrapper's plugins open internally, for example during failover.
- Only connections that open are added to the total. An attempt that fails raises its error before its time is recorded, and is not logged.
- Some plugins open a connection from inside their own connection attempt, for example to try another host. That inner attempt is logged, but only the outermost attempt adds to the total, because the inner attempt's time is already part of it. This also means that when a plugin retries after a failed inner attempt, the time of the failed attempt is counted as part of the outer attempt.
- The plugin measures only the plugins that run after it in the plugin chain, and the driver itself.
  It runs right after the plugin listed before it in `wrapper_plugins`, while plugins with a fixed place in the order, such as `failover` and `iam`, keep that place wherever they are listed.
  List `connect_time` first to include the connection work of the other plugins, such as generating an IAM token.
  To time little more than the driver's own connect, list it right after the plugin that runs last, for example `failover,iam,connect_time`.
  Listing it last is not enough when the plugins before it are not in the order they run: with `iam,failover,connect_time`, the plugin runs right after `failover` and before `iam`, so the time still includes generating the IAM token.

