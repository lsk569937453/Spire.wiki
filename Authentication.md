# Authentication
## Api Key Auth
### Configuration File
```
- listen_port: 3385
  service_config:
    server_type: Http
    routes:
    - matcher:
        prefix: /api
        prefix_rewrite: /
      authentication:
        type: ApiKeyAuth
        key: user
        value: lsk
      route_cluster:
        type: PollRoute
        routes:
        - base_route:
            endpoint: http://192.168.0.1:4450
```

## Basic Auth
### Configuration File
```
- listen_port: 5847
  service_config:
    server_type: Http
    routes:
    - matcher:
        prefix: /api/
        prefix_rewrite: /
      allow_deny_list: []
      authentication:
        type: BasicAuth
        credentials: lsk123456
      route_cluster:
        type: PollRoute
        routes:
        - base_route:
            endpoint: http://192.168.0.1:4450
```
