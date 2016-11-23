Default protocol for gobetween is tcp. Anyway, you can specify it explicitly in config:

```toml
[servers.default]
protocol = "tcp"
```

See examples [Simple static balancing](Static-balancing) for more details