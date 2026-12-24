---
title: Host Selection Strategies
---

Several plugins have to pick one host out of several — the initial connection plugin when it
resolves a reader or custom cluster endpoint, and the failover plugins when they choose a
reader to reconnect to. Which host they pick is decided by a **host selection strategy**,
named by a connection property.

## Available strategies

The AWS Advanced Ruby Driver Wrapper has the following built-in strategies. Each one picks only from hosts
that match the requested role and are currently marked available.

| Strategy | Behaviour | Configuration |
|---|---|---|
| `random` | The default. Selects at random from the available hosts. | none |
| `round_robin` | Takes turns across the available hosts in order of host name. Weight the cycle to send more connections to some hosts. | `round_robin_host_weight_pairs`, `round_robin_default_weight` |
| `weighted_random` | Selects at random from the available hosts, each with a probability proportional to its weight. | `weighted_random_host_weight_pairs`, `weighted_random_default_weight` |

Leaving the strategy properties unset gives you random selection. Strategy names are
case-insensitive. Naming a strategy that is not registered raises
`Unsupported host selection strategy: '<name>'` when the connection is set up, so a typo
fails fast instead of silently changing how hosts are chosen.

## Configuration parameters

| Parameter | Applies to | Description | Default |
|---|---|---|---|
| `round_robin_host_weight_pairs` | `round_robin` | Comma-separated `<instance-id>:<weight>` pairs, keyed by the instance identifier (`instance-1`, not its full hostname). A host with a weight of N is selected N times in a row per cycle, so `instance-1:1,instance-2:4` sends four connections to `instance-2` for every one to `instance-1`. Instance identifiers are matched case-insensitively, and a name that matches no instance is ignored, so that host gets `round_robin_default_weight`. | none |
| `round_robin_default_weight` | `round_robin` | Weight of any host not named in `round_robin_host_weight_pairs`, for instance an instance added to the cluster after the weights were set. | `1` |
| `weighted_random_host_weight_pairs` | `weighted_random` | Comma-separated `<host>:<weight>` pairs, keyed by instance identifier (`instance-1`) or full hostname. A host is selected with a probability of its weight divided by the total weight of the available hosts, so `instance-1:1,instance-2:4` sends about four connections to `instance-2` for every one to `instance-1`. Names are matched case-insensitively, and a name that matches no host is ignored. If a host is named by both its instance identifier and its hostname, the instance identifier's weight is used. When no weights are set, every available host is equally likely. | none |
| `weighted_random_default_weight` | `weighted_random` | Weight of any host not named in `weighted_random_host_weight_pairs`, for instance an instance added to the cluster after the weights were set. | `1` |

Each weight must be an integer of 1 or more; any other value is rejected when the connection
is set up.

```yaml
# config/database.yml
production:
  adapter: aws_postgresql
  # ...
  wrapper_plugins: initial_connection,failover
  initial_connection_host_selector_strategy: round_robin
  failover_reader_host_selector_strategy: round_robin
  round_robin_host_weight_pairs: "instance-1:3,instance-2:2"
  # Instances not named above, such as ones added later, are selected twice per cycle.
  round_robin_default_weight: 2
```

`round_robin` keeps its position in the cycle per cluster, shared by every connection in the
process, and forgets it after 10 minutes without use. Because of this, give every connection
to a cluster the same weight settings:

- Selecting with a different `round_robin_host_weight_pairs` value than the previous
  selection restarts the cycle, even when it lists the same pairs in a different order.
- A connection that leaves a weight parameter unset keeps the value already in use, rather
  than resetting it to the default.

`weighted_random` keeps no state between selections, so each selection uses the weight settings
of the connection making it, and connections with different settings don't affect each other.

```yaml
# config/database.yml
production:
  adapter: aws_postgresql
  # ...
  wrapper_plugins: initial_connection,failover
  initial_connection_host_selector_strategy: weighted_random
  failover_reader_host_selector_strategy: weighted_random
  # instance-2 is three times as likely to be selected as instance-1.
  weighted_random_host_weight_pairs: "instance-1:1,instance-2:3"
```

## Where it applies

| Property | Used by | Default |
|---|---|---|
| `initial_connection_host_selector_strategy` | [Initial Connection Strategy Plugin](using-plugins/initial-connection-strategy), when the endpoint resolves to more than one host | `random` |
| `failover_reader_host_selector_strategy` | [Enhanced Failover](enhanced-failover) and [Global Database Failover](using-plugins/gdb-failover), when reconnecting to a reader | `random` |

## Supplying your own strategy

When the built-in strategies don't fit, the wrapper exposes a registration hook so an
application can add its own. Register a selector once at boot, then name it in either
property above:

```ruby
class LeastLagHostSelector
  # @param hosts [Array<HostInfo>] candidate hosts
  # @param role  [Symbol, nil]     the requested role, or nil for no preference
  # @param props [Hash, nil]       the connection's wrapper properties, keyed by Symbol; treat as read-only
  # @return [HostInfo, nil]        the chosen host, or nil when none is eligible
  def select_host(hosts, role, props = nil)
    hosts
      .select { |h| (role.nil? || h.role == role) && h.availability == AwsAdvancedRubyDriverWrapper::Host::HostAvailability::AVAILABLE }
      .min_by { |h| your_lag_metric_for(h) }
  end
end

AwsAdvancedRubyDriverWrapper::Services::HostService.register_host_selector(
  'least_lag', LeastLagHostSelector.new
)
```

```yaml
# config/database.yml
production:
  adapter: aws_postgresql
  # ...
  failover_reader_host_selector_strategy: least_lag
```

Three constraints are worth knowing. A selector is shared by every connection in the process,
so `select_host` must be safe to call from multiple threads. Register the selector before
opening any connection that names it, because the plugins check the strategy name when the
connection is set up. And a built-in name (`random`, `round_robin`, or `weighted_random`) cannot
be replaced, in any casing — registering `random` raises
`Cannot override default host selection strategy: 'random'`.

If a selector raises an error while choosing a host, the wrapper logs a warning and treats it
as "no eligible host" for that attempt.

:::note
Filtering to available hosts is the selector's own responsibility. The built-in selectors
do this, and a custom one should too, or it may hand back a host the wrapper has
already marked unavailable.
:::
