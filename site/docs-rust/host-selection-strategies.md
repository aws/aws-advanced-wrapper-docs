---
title: Host Selection Strategies
---

Several plugins have to pick one host out of several — the initial connection plugin when it
resolves a reader or custom cluster endpoint, and the failover plugins when they choose a
reader to reconnect to. Which host they pick is decided by a **host selection strategy**,
named by a connection property.

## Available strategies

The AWS Advanced Rust Driver Wrapper has four built-in strategies. Each one picks only from hosts
that match the requested role and are currently marked available. Strategy names are
case-sensitive.

| Strategy | Behaviour | Configuration |
|---|---|---|
| `random` | The default. Selects at random from the available hosts. | none |
| `round_robin` | Takes turns across the available hosts in a cycle. Weight the cycle to send more connections to some hosts. | `round_robin_host_weight_pairs`, `round_robin_default_weight` |
| `weighted_random` | Weighted random selection; hosts with higher weights are chosen proportionally more often. | `weighted_random_host_weight_pairs` |
| `highest_weight` | Selects the host with the largest weight. | none |

## Configuration parameters

| Parameter | Applies to | Description | Default |
|---|---|---|---|
| `round_robin_host_weight_pairs` | `round_robin` | Comma-separated `<instance-id>:<weight>` pairs, keyed by the instance identifier (`instance-1`, not its full hostname). The weight is how many connections go to that host per cycle, so `instance-1:1,instance-2:4` sends four connections to `instance-2` for every one to `instance-1`. Each weight must be an integer of 1 or more. | none |
| `round_robin_default_weight` | `round_robin` | Weight for any host not named in `round_robin_host_weight_pairs`, for instance an instance added to the cluster after weights were set. Must be an integer of 1 or more. | `1` |
| `weighted_random_host_weight_pairs` | `weighted_random` | Comma-separated `<host>:<weight>` pairs, keyed by the host's full hostname. Weights are integers of 1 or more, and override the weight the wrapper otherwise assigns to the host. | none |

`round_robin` keeps its position in the cycle per cluster, and forgets it after 10 minutes
without use.

## Where it applies

| Property | Used by | Default |
|---|---|---|
| `initial_connection_host_selector_strategy` | [Initial Connection Strategy Plugin](using-plugins/initial-connection-strategy), when the endpoint resolves to more than one host | `random` |
| `failover_reader_host_selector_strategy` | [Enhanced Failover](enhanced-failover), when reconnecting to a reader | `random` |
| `reader_host_selector_strategy` | [Automatic Read/Write Splitting Plugin](using-plugins/read-write-splitting), when routing a read to a reader | `random` |

An unknown name in `initial_connection_host_selector_strategy` or `failover_reader_host_selector_strategy` fails with an error. An unknown name in `reader_host_selector_strategy` sends the read to the writer instead, without an error. There is no hook for adding a
strategy of your own.
