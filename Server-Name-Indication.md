**_(since 0.4.0)_**

**Server Name Indication** is an extension to the TLS protocol, described in [rfc6066](https://tools.ietf.org/html/rfc6066#page-6), allowing clients to provide server name in extended "client hello" during TLS handshake. 

Gobetween can route traffic to different sets of backends, depending on provided server name. Server name is never encrypted in TLS handshake, so that gobetween can extract it from encrypted TLS traffic without any knowledge of certificates and keys used in communication between client and backend. 

# Configuration

```
# [servers.default.sni]                    # (optional)
# read_timeout = "2s"                      # (optional) timeout for reading sni from client
# hostname_matching_strategy = "exact"     # (optional) "exact" | "regexp" if regexp, then match using regular expression associated with backend.
# unexpected_hostname_strategy = "default" # (optional) "default" | "reject" | "any" strategy for dealing with unknown hostname requests
#                                          #    "default" -- forward connections to backends with no sni tag
#                                          #    "reject" -- drop connection
#                                          #    "any" -- forward to any available backend
```

`read_timeout` is used for dealing with clients that fail to provide sni information during handshake.

## Discovery

For more details please refer to [Discovery](./wiki/Discovery). The common pattern is that each discovery method provides `sni` field of the backend, if it is available. 

- [static](../Discovery#static)
- [plaintext](../Discovery#plaintext)
- [exec](../Discovery#exec)
- [srv](../Discovery#src)
- [docker](../Discovery#docker)
- [json](../Discovery#json)
- [consul](../Discovery#consul)





