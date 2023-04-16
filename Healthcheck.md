# Health Check
## Http Health Check
### Configuration File
```
- listen_port: 9885
  service_config:
    server_type: Http
    routes:
    - route_id: 28dae4e0-e3f1-4f73-98bb-77eec880b5b0
      matcher:
        prefix: /api/
        prefix_rewrite: ssss
      liveness_config:
        min_liveness_count: 4
      health_check:
        type: HttpGet
        base_health_check_param:
          timeout: 3
          interval: 5
        path: /healthCheck
      route_cluster:
        type: PollRoute
        routes:
        - base_route:
            endpoint: http://192.168.0.1:4450
```
### Dashboard
![](https://raw.githubusercontent.com/lsk569937453/image_repo/main/silverwind-wiki/Screenshot%20from%202023-04-16%2016-57-38.png)