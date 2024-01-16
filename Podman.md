## Podman registries as in Docker

By default the registry list is not populated as the files in the package come from upstream.
A starting configuration could be the following.

In: 
`/etc/containers/registries.conf.d/00-unqualified-search-registries.conf`

put:

`unqualified-search-registries = ["docker.io"]`

And in:

`/etc/containers/registries.conf.d/01-registries.conf`

put: 

```
[[registry]]
location = "docker.io"
```