**This article related to v0.3 and later**

## Configuration location
There are several options where gobetween could pull it's configuration on startup.

### file
`$ gobetween from-file /path/to/gobetween.toml`

### http
`$ gobetween from-url http://some.url/gobetween.toml`

### consul kv
`$ gobetween from-consul localhost:8500 --key=gobetween --scheme=http`

## Configuration format
gobetween could be configured with TOML or JSON (these formats map 1-to-1 to each other).
You can specify format with --format (-f) option, for exaple:

`$ gobetween from-url http://some.url/gobetween.toml -f toml`

`$ gobetween from-url http://some.url/gobetween.json -f json`


