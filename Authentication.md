# Authentication
## Api Key Auth
### Configuration File
```
servers:
  - listen: 8082
    protocol: http
    routes:
      - matcher:
          prefix: /api
          prefix_rewrite: /
        forward_to:
          kind: poll
          targets:
            - endpoint: http://127.0.0.1:9394
            - endpoint: http://127.0.0.1:9395
            - endpoint: http://127.0.0.1:9396
        middlewares:
          - kind: authentication
            scheme: api_key
            key: test
            value: test
```

## Basic Auth
### Configuration File
```
servers:
  - listen: 8082
    protocol: http
    routes:
      - matcher:
          prefix: /api
          prefix_rewrite: /
        forward_to:
          kind: poll
          targets:
            - endpoint: http://127.0.0.1:9394
            - endpoint: http://127.0.0.1:9395
            - endpoint: http://127.0.0.1:9396
        middlewares:
          - kind: authentication
            scheme: basic
            credentials: user:pass
```


## JWT Auth
### Configuration File
```
log_level: debug
servers:
  - listen: 8084
    protocol: http
    routes:
      - matcher:
          prefix: /
          prefix_rewrite: /
        forward_to: http://httpbin.org/
        middlewares:
          - kind: authentication
            scheme: jwt
            secret: test
            algorithm: HS256
```