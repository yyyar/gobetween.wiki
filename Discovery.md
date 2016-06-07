![](https://github.com/yyyar/gobetween/blob/master/logo.png?raw=true)

##Discovery

Currently gobetween support six service  discovery types used for building backend server pool for all servers.
Simple backed node defined as: ```host:port weight priority```. Weight and priority are not required fields with `1` as default value.

Discovery type defined in `[servers.<name>.discovery]` section by `kind` property.

### static
It's a simplest way to build load balancer backends it manually defined in `static_list` property. In this case actually no discovery is done and node list are static and managed only by health checks.

Example of static discovery:
```toml
[servers.example.discovery]
kind = "static"
static_list = [
    "localhost:8000 weight=5",
    "localhost:8001"
]
```

### srv
In case of using this discovery type gobetween query DNS server defined in `srv_lookup_server` property. For proper functioning it needs to define service lookup pattern in `srv_lookup_pattern` property. If there are no health checks defined - node list refresh each period of defined in `srv_cache_ttl` property and stay static all time between refresh period.

Example of srv discovery:
```toml
[servers.example.discovery]
kind = "srv"
srv_lookup_server = "some.server:53"
srv_lookup_pattern = "some.service."
```

### docker
In case of using this discovery type gobetween will call Docker (or Docker Swarm) API to get node list tagged by defined in `docker_container_label` property label, and take container internal port defined in `docker_container_private_port` property. This call return node list with docker host ip and external port.

Example of Docker discovery:
```toml
[servers.name.discovery]
kind = "docker"
docker_endpoint = "http://localhost:2375" # (required) Endpoint to docker API
docker_container_label = "proxied=true"   # (optional) Label to filter containers
docker_container_private_port = 80        # (required) Private port of container to use
```
     
### json         
In case of using this discovery type Gobetween get json from selected http/https url and parse it. Ths mechanism suitable for seamless integration with existent internal service discovery mechanisms, or integration in existent APIs. JSON discovery will be in format [{...}, ...] and path to host, port and other options you can describe in keys like `json_port_pattern`. By default this options set on first level of object, so you can discover from json like this `[{"host": "0.0.0.0", "port": "1231", "weight": 1, "priority": 1},... ]` without any additional settings.

Example of json discovery:
```toml
[servers.name.discovery]
kind = "json"
json_endpoint = "http://localhost:8080"     # (required) JSON discovery Url
json_host_pattern = "some.level.host"       # (optional) path to host value in JSON object, by default "host"
json_port_pattern = "some.level.port"       # (optional) path to port value in JSON object, by default "port"
json_weight_pattern = "some.level.weight"   # (optional) path to weight value in JSON object, by default "weight"
json_priority_pattern = "some.level.priority"  # (optional) path to priority value in JSON object, by default "priority"
```

### plain
Is a text parse discovery method. In case of using this discovery type gobetween get plaintext from selected http/https url and parse it. Plain text discovery works on regexp. It parsing strings separated by `\n` (new line symbol). All necessary values like host, port etc will get from named captured groups. There are next captured groups must be used in regexp:
* `(?P<host>...)`
* `(?P<port>...)`
* `(?P<weight>...)`
* `(?P<priority>...)`

All another captured groups will be ignored. By default regexp plain discovery use ```(?P<host>\S+):(?P<port>\d+)(\sweight=(?P<weight>\d+))?(\spriority=(?P<priority>\d+))```, so you can use respnse like ```0.0.0.0:1234, weight=0, priority=1
0.0.0.0:4321 weight=1 priority=0```

Example of plain discovery:
```toml
[servers.name.discovery]
kind = "plain"
plaintext_endpoint = "http://some.url.com"   # (required) Url to plain text discovery
plaintext_regex_pattern = ""                 # (optional) Regex with named capturing groups
```

### exec
In case of using this discovery method backend nodes will be obtained from external script output. Exec commant can contain unlimited arguments. Script will be executed every `exec_cache_ttl` interval, reading it's stdout and parsing it. Expected stdout output of the script (\n is needed after each line) is ```host1:port1 weight=N```, weight is optional.

Example of exec discovery:
```toml
[servers.name.discovery]
kind = "exec"
exec_command = ["/path/to/script", "arg1", "arg2"] # (required) command to exec and variable-length arguments
