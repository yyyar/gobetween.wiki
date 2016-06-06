![](https://github.com/yyyar/gobetween/blob/master/logo.png?raw=true)

##Discovery



For now gobetween support six service  discovery types used for building backend server pool for all servers.
simple backed node defined as:
 hostname(or ip) port weight priority
weight and priority are not required fields and if undefined defaulv value "1" used

Discovery defined in [servers.name.discovery] by "kind" directive.i

*  "static" - is a simplest way to build load balancer backend it manually defined in static_list section.
              in this case - no discovery done and node list are static and managed only by health checks.

sample of static discovery:

              [servers.name.discovery]
              kind = "static"
              static_list = [                  #  (required)  [
             "localhost:8000 weight=5",        #    "<host>:<port> weight=<int>" weight=1 by default
             "localhost:8001"                  #  ]
              ]





*  "srv"    - Is a SRV dns record discovery method. In case of using this discovery type Gobetween query dns server pre-defined in srv_lookup_server variable.
              for proper functioning it needs to define service lookup pattern in srv_lookup_pattern variable. If there are no health checks defined - node list
              refresh each period of defined in time srv_cache_ttl variable and stay static all time between refresh period.

sample of SRV discovery:

              [servers.name.discovery]
              kind = "srv"
              srv_lookup_server = "some.server:53"   # (required) "<host:port>"
              srv_lookup_pattern = "some.service."   # (required) lookup service

* "docker"  - Is a Docker api discovery method. In case of using this discovery type Gobetween call Docker(or Swarm) API to get node list tagged by defined
              in docker_container_label variable label and container internal port defined in docker_container_private_port variable. This call return node list
              with docker host ip and external port.

sample of Docker discovery:

              [servers.name.discovery]
              kind = "docker"
              docker_endpoint = "http://localhost:2375" # (required) Endpoint to docker API
              docker_container_label = "proxied=true"   # (optional) Label to filter containers
              docker_container_private_port = 80        # (required) Private port of container to use
              
* "json"    - Is a JSON parse discovery method. In case of using this discovery type Gobetween get json from selected http/https url and parse it .
              Ths mechanism suitable for seamless integration with existent internal service discovery mechanisms, or integration in existent API`s.
              JSON discovery will be in format [{...}, ...] and path to host, port and other options you can describe in
              keys like json_port_pattern. By default this options set on first level of object, so you can discover from json
              like this [{"host": "0.0.0.0", "port": "1231", "weight": 1, "priority": 1},... ] without any additional settings

sample of JSON discovery:

              [servers.name.discovery]
              kind = "json"
              json_endpoint = "http://localhost:8080"         # (required) JSON discovery Url
              json_host_pattern = "some.level.host"           # (optional) path to host value in JSON object, by default "host"
              json_port_pattern = "some.level.port"           # (optional) path to port value in JSON object, by default "port"
              json_weight_pattern = "some.level.weight"       # (optional) path to weight value in JSON object, by default "weight"
              json_priority_pattern = "some.level.priority"   # (optional) path to priority value in JSON object, by default "priority"


* "plain"   - Is a text parse discovery method. In case of using this discovery type Gobetween get plaintext from selected http/https url and parse it .
              Plain text discovery works on regexp. It parsing strings separated by \n(new line symbol)
              All necessary values like host, port etc will get from named captured groups There are next captured groups must be used in regexp:
              (?P<host>...),
              (?P<port>...),
              (?P<weight>...),
              (?P<priority>...)
              All another captured groups will be ignored
              As default regexp plain discovery use (?P<host>\S+):(?P<port>\d+)(\sweight=(?P<weight>\d+))?(\spriority=(?P<priority>\d+)),
              so you can use responce like "0.0.0.0:1234, weight=0, priority=1/n0.0.0.0:4321 weight=1 priority=0"

sample of plain discovery:

              [servers.name.discovery]
              kind = "plain"
              plaintext_endpoint = "http://some.url.com"   # (required) Url to plain text discovery
              plaintext_regex_pattern = ""                 # (optional) Regex with named capturing groups

* "exec"    - In case if using this discovery metholds backand nodes discovery obtaining from  script output. Exec commant can contain
              unlimited arguments. Script every exec_cache_ttl interval, reading it's stdout and parsing it.
              Expected stdout of the script (\n is needed after each line):
              host1:port1 weight=N    (weight is optional)


sample of exec discovery:

              [servers.name.discovery]
              kind = "exec"
              exec_command = ["/path/to/script", "arg1", "arg2"] # (required) command to exec and variable-length arguments
