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

For more details please refer to [Discovery](Discovery)

- [static, plaintext, exec](#static)
- [srv](#src)
- [docker](#docker)
- [json](#json)
- [consul](#consul)

### static

```
  ...
  hostname_matching_strategy = "regexp"

  [servers.sample.discovery]
  kind = "static"
  static_list = [
      "127.0.0.1:8000 sni=foo.com",
      "127.0.0.2:8000 sni=ba[rz].*"
  ]
```
Gobetween expects `sni=value` in backend description in static, plaintext or exec discovery

### srv 
Gobetween uses SRV record target and sni hostname, when configured. For example:

```
dig @192.168.0.5 foo.service.consul SRV

;; ANSWER SECTION:
foo.service.consul.	0 IN	SRV	1 1 8443 foo.com.
foo.service.consul.	0 IN	SRV	1 1 8443 bar.com.
foo.service.consul.	0 IN	SRV	1 1 8443 baz.com.
```
so that there will be 3 sni hostnames: foo.com, bar.com and baz.com

### docker

Containers may have label `sni` with hostname as a value 

### json

Gobetween expects `sni` field in returned json objects (configurable by `json_sni_pattern` in `discovery` section

### consul

Gobetween parses tags associated with service and processes tag that starts with `sni=`, extracting hostname until end of tag or space character.





