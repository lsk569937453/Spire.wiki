# Anomaly Detection
## Configuration File
```
log_level: debug
servers:
  - listen: 8084
    protocol: http
    routes:
      - matcher:
          prefix: /
          prefix_rewrite: /
        forward_to: http://httpbins.org/
        middlewares:
          - kind: circuit_breaker
            failure_threshold: 0.5
            consecutive_failures: 5
            cooldown: "30s"
            half_open_requests: 3
            request_volume_threshold: 20
```
## Dashboard
![](https://raw.githubusercontent.com/lsk569937453/image_repo/main/silverwind-wiki/Screenshot%20from%202023-04-16%2017-00-22.png)