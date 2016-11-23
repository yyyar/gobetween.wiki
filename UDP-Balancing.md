**_(since 0.4.0)_**

You can configure gobetween to listen and balance UDP traffic.

You just need to set you server protocol to udp and configure optional udp section:
```toml
[servers.default]
protocol = "udp"
  [servers.default.udp] # (optional)
  max_responses = 0     # (required) if > 0 accepts no more responses that max_responses from backend and closes session
```

UDP is sessionless protocol, working on level of individual packets, but in order to support multiple packets exchange between client and backend, gobetween keeps track internally on backend to client correspondence. This association is dropped if `client_idle_timeout` or `backend_idle_timeout` is overdue, or if there were more than `max_responses` responses from backend.

Note: UDP supports only `exec` healthcheck type. 