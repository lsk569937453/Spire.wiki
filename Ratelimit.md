# Rate Limit
## Token Bucket Rate Limit
### Configuration File
```
- listen_port: 9885
  service_config:
    server_type: Http
    routes:
    - matcher:
        prefix: /api/
        prefix_rewrite: ssss
      allow_deny_list: []
      ratelimit:
        type: TokenBucketRateLimit
        rate_per_unit: 40
        unit:
          type: Second
        capacity: 1000
        limit_location:
          type: Header
          key: user
          value: lsk123
      route_cluster:
        type: PollRoute
        routes:
        - base_route:
            endpoint: http://192.168.0.1:4450
```
### Dashboard
![](https://raw.githubusercontent.com/lsk569937453/image_repo/main/silverwind-wiki/Screenshot%20from%202023-04-16%2016-45-33.png)
## Fixed Window RateLimit
### Configuration File
```
- listen_port: 9885
  service_config:
    server_type: Http
    routes:
    - matcher:
        prefix: /api/
        prefix_rewrite: /
      allow_deny_list: []
      ratelimit:
        type: FixedWindowRateLimit
        rate_per_unit: 40
        unit:
          type: Second
        limit_location:
          type: Header
          key: user
          value: lsk123
      route_cluster:
        type: PollRoute
        routes:
        - base_route:
            endpoint: http://192.168.0.1:4450
```
### Dashboard
![](https://raw.githubusercontent.com/lsk569937453/image_repo/main/silverwind-wiki/Screenshot%20from%202023-04-16%2016-53-46.png)
