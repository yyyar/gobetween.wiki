**_(since 0.4.0)_**

You can configure gobetween to listen and balance UDP traffic.

You just need to set you server protocol to udp and configure optional udp section:
```toml
[servers.default]
protocol = "udp"
  [servers.default.udp] # (optional)
  max_responses = 0     # (required) if > 0 accepts no more responses that max_responses from backend and closes session
```

Note: UDP supports only `exec` healthcheck type. 