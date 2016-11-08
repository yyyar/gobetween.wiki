**_(since 0.4.0)_**

You can configure gobetween to listen TLS and perform TLS termination so traffic would be decrypted and passed through TCP to backends.

You just need to set you server protocol to tls and configure tls section:
```toml
[servers.default]
protocol = "tls"

  [servers.default.tls]             # (required) if protocol == "tls"
  cert_path = "/path/to/file.crt"   # (required) path to crt file
  key_path = "/path/to/file.key"    # (required) path to key file
  min_version = "tls1"              # (optional) "ssl3" | "tls1" | "tls1.1" | "tls1.2" - minimum allowed tls version
  max_version = "tls1.2"            # (optional) maximum allowed tls version
  ciphers = []                      # (optional) list of supported ciphers. Empty means all supported. For a list see https://golang.org/pkg/crypto/tls/#pkg-constants
  prefer_server_ciphers = false     # (optional) if true server selects server's most preferred cipher
  session_tickets = true            # (optional) if true enables session tickets
```