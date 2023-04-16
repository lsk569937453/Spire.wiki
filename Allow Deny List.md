# IP Allow Deny List
## Configuration File
```
- listen_port: 4567
  service_config:
    server_type: Http
    routes:
    - matcher:
        prefix: /
        prefix_rewrite: ssss
      allow_deny_list:
      - limit_type: Allow
        value: 192.168.8.4
      - limit_type: Allow
        value: 192.172.0.1/8
      - limit_type: Deny
        value: 196.247.0.5
      route_cluster:
        type: PollRoute
        routes:
        - base_route:
            endpoint: http://192.168.0.1:4450
        - base_route:
            endpoint: http://192.168.0.1:4450
        - base_route:
            endpoint: http://192.168.0.1:4450
```
## Dashboard
![sss](https://raw.githubusercontent.com/lsk569937453/image_repo/main/silverwind-wiki/Screenshot%20from%202023-04-16%2009-25-05.png)

