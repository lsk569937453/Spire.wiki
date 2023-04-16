# Anomaly Detection
## Configuration File
```
- listen_port: 9885
  service_config:
    server_type: Http
    routes:
    - matcher:
        prefix: /api/
        prefix_rewrite: /
      anomaly_detection:
        type: Http
        consecutive_5xx: 3
        base_anomaly_detection_param:
          ejection_second: 30
      liveness_config:
        min_liveness_count: 2
      route_cluster:
        type: PollRoute
        routes:
        - base_route:
            endpoint: http://192.168.0.1:4450
```
## Dashboard
![](https://raw.githubusercontent.com/lsk569937453/image_repo/main/silverwind-wiki/Screenshot%20from%202023-04-16%2017-00-22.png)