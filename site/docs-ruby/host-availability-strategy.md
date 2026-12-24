---
title: Host Availability Strategy
---

The AWS Advanced Ruby Driver Wrapper keeps track of whether each database host is **available** or
**unavailable**, and the plugins that choose a host use that to skip hosts that recently
failed. A **host availability strategy** decides how long a host that failed stays skipped.

## How hosts are marked

The wrapper does not health check hosts in the background during normal operation. Instead,
connections that try a host mark it, and only these plugins mark a host unavailable:

- [Enhanced Failover](enhanced-failover) and [Global Database Failover](using-plugins/gdb-failover):
  when a query on the current connection fails with a network error, and, with
  `enable_connect_failover` enabled, when connecting fails with one.
- [Initial Connection Strategy Plugin](using-plugins/initial-connection-strategy): when
  connecting to a selected instance fails with a network error, before it retries.

A successful connection to an instance in the cluster topology marks that instance
available. A connection through a cluster endpoint does not mark any instance.

While the failover plugins' topology monitor looks for a new writer, it also marks each host
by whether it could reach it. These marks last until the next topology update.

The `failover` and `initial_connection` plugins are enabled by default. If you set
`wrapper_plugins` to a list without any of the plugins above, no host is marked unavailable,
and the host availability strategy has no effect.

## How marks are used

A mark is shared by every connection in the process: each connection picks up the marks
other connections have set on its next host list refresh. Hosts marked unavailable are then
skipped by the plugins that choose among several hosts:

- The [host selection strategies](host-selection-strategies) only select available hosts.
- With `enable_connect_failover` enabled, the failover plugin fails over instead of
  connecting to a host marked unavailable.
- During reader failover, if every reader is marked unavailable, the failover plugin tries
  them anyway rather than give up.

A mark that is not replaced expires: a connection treats the host as available again on its
first host list refresh at least 5 minutes after the host was last marked unavailable.

## Available strategies

| Strategy | Behaviour |
|---|---|
| Not set (default) | A host marked unavailable is skipped until its mark expires, or until a connection marks it available again. |
| `exponential_backoff` | A host marked unavailable is retried once a backoff period ends, and the period doubles each time a retry fails. |

### Exponential backoff

With `exponential_backoff`, a host marked unavailable is skipped only for a backoff period.
Once the period ends, the host is treated as available, so host selection strategies can
choose it again and the next connection to it acts as a retry:

- If the retry fails, the host is marked unavailable again, and the next backoff period is
  twice as long as the last one.
- If the retry succeeds, the host is marked available, and the next failure starts again
  from the first backoff period.

The first backoff period lasts `host_availability_strategy_initial_backoff_time_sec`
seconds. After `n` failures in a row, the period lasts
`host_availability_strategy_initial_backoff_time_sec * 2^(n - 1)` seconds. A period never
outlasts the host's mark, though: on the first host list refresh at least 5 minutes after the
last failure, the host is treated as available regardless.

Once a host has failed `host_availability_strategy_max_retries` times in a row, it is no
longer retried after a backoff period. It stays unavailable until its mark expires or a
connection marks it available, so it is still retried about every 5 minutes. Setting
`host_availability_strategy_max_retries` to `1` turns off the backoff retries, which is the
same as leaving the strategy unset.

With the default settings, a host that keeps failing is skipped for:

| Failures in a row | Skipped for |
|---|---|
| 1 | 60 seconds |
| 2 | 120 seconds |
| 3 | 240 seconds |
| 4 or more | until its mark expires, about 5 minutes |

The backoff of a host is shared by every connection in the process that uses the same
`host_availability_strategy_max_retries` and `host_availability_strategy_initial_backoff_time_sec`
values, including the defaults, so a failure found by one connection is backed off by all of
them. Connections that don't use the strategy still see the marks, but skip the host until
its mark expires.

When several connections find the host down during the same backoff period, for example
because they tried it at the same time, the failure is counted once and does not lengthen
the backoff period. Each report still restarts the host's 5-minute mark, though.

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `default_host_availability_strategy` | String | No | not set | The host availability strategy to use. The only supported value is `exponential_backoff`, matched case-insensitively and ignoring surrounding whitespace. Leave it unset, or empty, for the default behaviour. Any other value raises an error when the connection is set up. |
| `host_availability_strategy_max_retries` | Integer | No | `5` | For `exponential_backoff`, the number of failures in a row after which a host is no longer retried after a backoff period. Failures reported during one backoff period count as one. The host is then retried only once its mark expires. Must be an integer of 1 or more, or an error is raised when the connection is set up. |
| `host_availability_strategy_initial_backoff_time_sec` | Float | No | `60.0` | For `exponential_backoff`, the first backoff period. Each further failure in a row doubles it. Must be a positive number, or an error is raised when the connection is set up. *(sec)* |

## Example

```ruby
conn = AwsAdvancedRubyDriverWrapper::WrapperPgConnection.new(
  host: 'database.cluster-xyz.us-east-1.rds.amazonaws.com',
  user: 'postgres',
  password: 'password',
  dbname: 'mydb',
  default_host_availability_strategy: 'exponential_backoff',
  host_availability_strategy_initial_backoff_time_sec: 30,
  host_availability_strategy_max_retries: 3
)
```

With Active Record, set it in `config/database.yml`:

```yaml
# config/database.yml
production:
  adapter: aws_postgresql
  host: database.cluster-xyz.us-east-1.rds.amazonaws.com
  database: mydb
  username: postgres
  password: password
  default_host_availability_strategy: exponential_backoff
  host_availability_strategy_initial_backoff_time_sec: 30
  host_availability_strategy_max_retries: 3
```

With these settings, a host that keeps failing is skipped for 30 seconds, then 60, then until
its mark expires.
