Balancing strategy is a way _gobetween_ select backends (from discovery backends pool)  for new client connection. It's defined in `balance` property within `[servers.<name>]`, and is `weight` by default.

##### `weight`
Select backend from discovery pool with probability based on backends weights and optionally specified priority.

_priority_ The priority of the target host. Gobetween will attempt to contact the target host with the lowest-numbered priority it can
reach. Target hosts with the same priority will be tried in an order defined by the weight field.

_weight_ The weight field specifies a relative weight for entries with the same priority. Larger weights will be given a proportionately higher probability of being selected. Use Weight 0 when there isn't any server selection to do. Backends with weight 0 are not elected if there backends with higher weight. 

Backends with negative weight or priority are ignored.

For example, for backends pool:
```json
[
    "host1 weight=1 priority=1"
    "host2 weight=2 priority=1"
]
```
host1 will be selected with probability 75%, and host2 will be selected in 25% cases.

If weight for all backends are the same, backend will be selected randomly.

##### `iphash`
Target backend will be calculated using hash function of client ip address mod backends count. Note if backends pool changes (for example, due discovery), client may be proxied to a different backend.

##### `iphash1`
_(since 0.6.0)_
Target backend will be calculated using hash function of client ip address in a way that if some backend goes down, only clients of the affected backend will be proxied to another backends. When affected backend gets restored, only its clients will be rebalanced back to it. If some new backends are added (by dynamic discovery), behavior is the same as `iphash` has. If some backends are removed from list (by dynamic discovery), only clients of removed backends get rebalanced to other backends.

##### `leastconn`
_gobetween_ will select backends with least connections to it.

##### `roundrobin`
It's most simple balancing strategy, and each new connection will be proxies to next backend in the backends pool successively.

##### `leastbandwidth` 
_(since 0.3.0)_
Backends with least sum of rx/tx per second traffic will be selected for next request. Note that rx/tx per second values are calculated with 2 seconds interval so changes in bandwidth won't be instantly applied.

### Limiting number of active connections to a backend _(since 0.8.2)_
It's possible to limit connections to a backend using "max_connections" property of a backend.
After reaching this number of active connections, the backend won't be used in the balancing until active connections drop below "max_connections" value. Default is 0 and means no max connections limit

For example:
```json
[
    "host1 weight=1 priority=1 max_connections=10"
    "host2 weight=2 priority=1"
]
```