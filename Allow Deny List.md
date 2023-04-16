# IP Allow Deny List
## Configuration
### Http
```
- listen_port: 4567
  api_service_id: 8371dde8-3b97-419b-9808-3fdca9b99a2d
  service_config:
    server_type: Http
    cert_str: null
    key_str: null
    routes:
    - route_id: 560b7c19-7f75-4304-9a8c-dbc059e95a9a
      host_name: null
      matcher:
        prefix: /
        prefix_rewrite: ssss
      allow_deny_list:
      - limit_type: Allow
        value: 192.168.8.4
      - limit_type: Allow
        value: 192.172.0.1/8
      - limit_type: Deny
        value: 196.247.0.5
      authentication: null
      anomaly_detection: null
      liveness_config: null
      health_check: null
      ratelimit: null
      route_cluster:
        type: PollRoute
        routes:
        - base_route:
            endpoint: http://192.168.0.1:4450
            try_file: null
            is_alive: null
        - base_route:
            endpoint: http://192.168.0.1:4450
            try_file: null
            is_alive: null
        - base_route:
            endpoint: http://192.168.0.1:4450
            try_file: null
            is_alive: null

```
## Dashboard
![sss](https://raw.githubusercontent.com/lsk569937453/image_repo/main/silverwind-wiki/Screenshot%20from%202023-04-16%2009-25-05.png)

