# Overview
Health checks are a vital feature in the Spire Gateway, designed to monitor the health of your upstream services. By periodically checking the status of each endpoint, Spire can intelligently route traffic only to healthy instances. This prevents downtime and improves the reliability of your services.

When a health check is configured for a route, Spire will periodically send a request to a specified path on each target endpoint. If an endpoint fails to respond with a success status code or times out, it is marked as unhealthy and temporarily removed from the routing pool. Spire will continue to check the unhealthy endpoint, and once it becomes healthy again, it will be automatically added back to the pool.

# How it Works
The health check mechanism in Spire is driven by an asynchronous task scheduler. For each route with a health check configuration, a recurring task is created. This task is responsible for sending health check requests to all target endpoints of the route at a configured interval.

For HTTP-based health checks, Spire sends an HTTP GET request to the specified health check path. An endpoint is considered healthy if it returns an HTTP status code of 200 OK. If the request times out or returns a different status code, the endpoint is marked as unhealthy.

The liveness of each endpoint is tracked internally. The routing logic will only consider healthy endpoints when forwarding requests, ensuring that traffic is not sent to services that are down.

# Configuration
To enable health checks for a route, you need to add the **health_check and liveness_config** sections to the route's configuration in your spire.yaml file.
## Health Check Parameters
The **health_check** object has the following parameters:
- type: The type of health check to perform. Currently, http_get is supported.
- base_health_check_param: A block that contains the base parameters for the health check.
  - timeout: The time in seconds that Spire will wait for a response from the endpoint before marking it as unhealthy.
  - interval: The time in seconds between each health check request.
- path: The path on the endpoint that Spire will request for the health check (e.g., /health).

## Liveness Configuration
The liveness_config object has the following parameters:
- **min_liveness_count:** This parameter defines the minimum number of healthy endpoints required for the route to be considered live.

## Configuration Example
Here is an example of how to configure a health check for a route:
```
log_level: info
servers:
  - listen: 4486
    protocol: http
    routes:
      - matcher:
          prefix: /
          prefix_rewrite: /
        forward_to:
          type: random
          targets:
            - endpoint: http://localhost:6666/
        health_check:
          type: http_get
          base_health_check_param:
            timeout: 10
            interval: 10
          path: /health
        liveness_config:
          min_liveness_count: 1
```
In this example:
- Spire will send an HTTP GET request to http://localhost:6666/health every 10 seconds.
- If the endpoint does not respond within 10 seconds, it will be marked as unhealthy.
- The route will be considered live as long as there is at least 1 healthy endpoint.