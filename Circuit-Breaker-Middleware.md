The Circuit Breaker is a middleware designed to enhance the resilience and stability of your services. It acts as a safety mechanism that monitors requests to a downstream service and can "trip" (or open the circuit) if the service is experiencing a high rate of failures. This prevents an application from repeatedly trying to execute an operation that's likely to fail, which avoids overwhelming a struggling service and reduces cascading failures.

The Spire Circuit Breaker operates in one of three states: **Closed, Open, or Half-Open**.

# States of the Circuit Breaker
## Closed
This is the default and normal state of operation. In the Closed state, all requests are allowed to pass through to the downstream service. The middleware continuously monitors the outcomes of these requests.
The circuit will trip and move to the Open state if either of these conditions is met:
- The number of consecutive failures exceeds the **consecutive_failures** threshold.
- After a minimum number of requests (defined by request_volume_threshold) have been processed, the **failure rate** exceeds the failure_threshold.

## Open
When the circuit is Open, the middleware immediately rejects all incoming requests for a specific route without attempting to contact the downstream service. This gives the struggling service time to recover.
- Rejected requests are sent a **503 Service Unavailable** HTTP status code.
- A **Retry-After** header is included in the response to inform the client when it might be safe to try again.
After the cooldown period has elapsed, the circuit transitions to the Half-Open state.

##  Half-Open
In the Half-Open state, the circuit breaker allows a limited number of "probe" requests (defined by half_open_requests) to pass through to the downstream service. This is to test if the service has recovered.
- **If a probe request succeeds:** The circuit breaker assumes the service has recovered. It resets its state and transitions back to Closed.
- **If a probe request fails:** The circuit breaker assumes the service is still unavailable. It immediately re-opens the circuit and enters the Open state again, starting a new cooldown period.

# Configuration
To enable the Circuit Breaker middleware, add it to the middlewares section of a route in your configuration file.
| Parameter | Type| Description |
| -------- | ------- | ------- |
| kind| string    |Must be set to circuit_breaker.|
| failure_threshold| float    |The failure rate (from 0.0 to 1.0) at which to open the circuit. For example, 0.5 means the circuit will trip if 50% of requests are failing. This is only calculated after request_volume_threshold has been reached.|
| consecutive_failures| integer |The number of consecutive failures required to open the circuit, regardless of the overall failure rate.|
| cooldown| duration|The duration the circuit will remain open before transitioning to Half-Open. Formatted as a string, e.g., "10s", "1m", "500ms".|
| half_open_requests| integer|The maximum number of probe requests to allow in the Half-Open state.|
| request_volume_threshold| integer|The minimum number of requests that must be processed in a Closed state before the failure_threshold is evaluated. This prevents the circuit from opening on a small number of initial failures.|

# Example Configuration
Here is an example of how to configure the Circuit Breaker middleware for a route in your spire gateway configuration.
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
          # Enable the circuit breaker for this route
          - kind: circuit_breaker
            # Trip if 50% of requests fail...
            failure_threshold: 0.5
            # ...or if 5 consecutive requests fail
            consecutive_failures: 5
            # Stay open for 30 seconds before trying again
            cooldown: "30s"
            # Allow 3 probe requests in the Half-Open state
            half_open_requests: 3
            # Start calculating failure rate only after 20 requests
            request_volume_threshold: 20
```

