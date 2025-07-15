# IP Allow Deny List
## Configuration File
```
servers:
  - listen: 4567
    protocol: http
    routes:
      - matcher:
          prefix: /api/v1
          prefix_rewrite: /
        forward_to:
          kind: poll
          targets:
            - endpoint: http://192.168.0.1:8888/
            - endpoint: http://192.168.0.2:9987/
            - endpoint: http://192.168.0.2:9986/
        middlewares:
          - kind: allow_deny_list
            rules:
              - policy: allow
                value: 192.168.0.2
              - policy: allow
                value: 192.168.0.2
              - policy: deny
                value: 192.168.0.2
```
