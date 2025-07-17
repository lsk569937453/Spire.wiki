# Overview
The rate-limiting middleware for Spire Gateway is a powerful tool for controlling the amount of incoming traffic to your services. It helps protect your upstream services from being overwhelmed by too many requests, ensuring stability and fair usage. This middleware allows you to define rate limits based on different algorithms and apply them to specific clients using various scoping mechanisms.
# Features
- Two Rate-Limiting Algorithms: Choose between two popular rate-limiting algorithms to best suit your needs:
  - Token Bucket: Allows for bursts of traffic.
  - Fixed Window: A simpler approach that counts requests within a specific time window.
- Flexible Scoping: Apply rate limits to clients based on:
  - IP Address: Limit requests from a specific IP address.
  - IP Range: Apply limits to a range of IP addresses.
  - Request Header: Limit requests based on the value of a specific header, such as an API key.
- Customizable Limits: Fine-tune your rate limits by specifying the number of requests allowed per unit of time (millisecond, second, minute, hour, or day).
- Informative Response Headers: When a request is rate-limited, the gateway sends back standard X-RateLimit headers to inform the client about their current rate-limiting status.

# Configuration
The rate-limiting middleware is configured within the middlewares section of a route in your spire.yaml configuration file.

Here is an example configuration:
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
          - kind: rate_limit
            limiter: fixed_window
            rate_per_unit: 3
            unit:
              kind: Hour
            scope:
              kind: IP
              value: 127.0.0.1
```
# Configuration Fields
| Field| Description|Required|
| -------- | ------- |------- |
| kind| The type of middleware. For rate-limiting, this must be rate_limit.  |Yes|
| limiter|The rate-limiting algorithm to use. Can be fixed_window or token_bucket.    |Yes|
| rate_per_unit| The number of requests allowed per unit of time.  |Yes|
| unit| The time unit for rate_per_unit.  |Yes|
| rate_per_unit| The number of requests allowed per unit of time.  |Yes|
| capacity|(Token Bucket only) The maximum number of tokens the bucket can hold.  |Yes|
| scope| Defines how to group requests for rate-limiting.  |Yes|

# Rate-Limiting Algorithms
## Fixed Window
The Fixed Window algorithm divides time into fixed windows and counts the number of requests within each window.[[1](https://www.google.com/url?sa=E&q=https%3A%2F%2Fvertexaisearch.cloud.google.com%2Fgrounding-api-redirect%2FAUZIYQEmcmfO2QZQEwo1MCVwNHvfJtW5-Cs4eTi7dCJdIBubY-btHq5cDXgtI4Q_NQklBU6VqDtsNcHzChRL1QuBD46M6EuXCjDYqICxp_e6EmONbm1SF4BECNEajizo-aphDip_SZnphmVtG2MM_l3LYhJzUZPB-fshOYcz0h35fgwzspuyffv9AZhIHl6Z3WyhCQFziDRQwG-PjQsG)][[2](https://www.google.com/url?sa=E&q=https%3A%2F%2Fvertexaisearch.cloud.google.com%2Fgrounding-api-redirect%2FAUZIYQE-yY5LKeyTOWUJJXDLIV23H-d3NNXsGtS0Fwn3QQCjNo3aBCh5gHLIJ3cu9ElrOA0S2lATkLBoJ3a1o53KE6meEPfwcuI6HKZTF5WllMr2ytqqB_RPTm2phKxOmJO90D8vbjI%3D)] If the count exceeds the defined limit, further requests in that window are denied. At the start of a new window, the counter is reset.

### Configuration:
```
- kind: rate_limit
  limiter: fixed_window
  rate_per_unit: 100
  unit:
    kind: Minute
  scope:
    kind: IP
    value: "127.0.0.1"
```
## Token Bucket
The Token Bucket algorithm uses a bucket that holds a certain number of tokens.[[1](https://www.google.com/url?sa=E&q=https%3A%2F%2Fvertexaisearch.cloud.google.com%2Fgrounding-api-redirect%2FAUZIYQEmcmfO2QZQEwo1MCVwNHvfJtW5-Cs4eTi7dCJdIBubY-btHq5cDXgtI4Q_NQklBU6VqDtsNcHzChRL1QuBD46M6EuXCjDYqICxp_e6EmONbm1SF4BECNEajizo-aphDip_SZnphmVtG2MM_l3LYhJzUZPB-fshOYcz0h35fgwzspuyffv9AZhIHl6Z3WyhCQFziDRQwG-PjQsG)] Tokens are added to the bucket at a fixed rate. When a request arrives, it must take a token from the bucket to be processed. If the bucket is empty, the request is denied.[[1](https://www.google.com/url?sa=E&q=https%3A%2F%2Fvertexaisearch.cloud.google.com%2Fgrounding-api-redirect%2FAUZIYQEmcmfO2QZQEwo1MCVwNHvfJtW5-Cs4eTi7dCJdIBubY-btHq5cDXgtI4Q_NQklBU6VqDtsNcHzChRL1QuBD46M6EuXCjDYqICxp_e6EmONbm1SF4BECNEajizo-aphDip_SZnphmVtG2MM_l3LYhJzUZPB-fshOYcz0h35fgwzspuyffv9AZhIHl6Z3WyhCQFziDRQwG-PjQsG)] This algorithm allows for short bursts of traffic, as it can use accumulated tokens.[[1](https://www.google.com/url?sa=E&q=https%3A%2F%2Fvertexaisearch.cloud.google.com%2Fgrounding-api-redirect%2FAUZIYQEmcmfO2QZQEwo1MCVwNHvfJtW5-Cs4eTi7dCJdIBubY-btHq5cDXgtI4Q_NQklBU6VqDtsNcHzChRL1QuBD46M6EuXCjDYqICxp_e6EmONbm1SF4BECNEajizo-aphDip_SZnphmVtG2MM_l3LYhJzUZPB-fshOYcz0h35fgwzspuyffv9AZhIHl6Z3WyhCQFziDRQwG-PjQsG)][[2](https://www.google.com/url?sa=E&q=https%3A%2F%2Fvertexaisearch.cloud.google.com%2Fgrounding-api-redirect%2FAUZIYQE-yY5LKeyTOWUJJXDLIV23H-d3NNXsGtS0Fwn3QQCjNo3aBCh5gHLIJ3cu9ElrOA0S2lATkLBoJ3a1o53KE6meEPfwcuI6HKZTF5WllMr2ytqqB_RPTm2phKxOmJO90D8vbjI%3D)]

### Configuration:
```
- kind: rate_limit
  limiter: token_bucket
  rate_per_unit: 10
  unit:
    kind: Second
  capacity: 20
  scope:
    kind: Header
    key: "X-API-Key"
    value: "my-secret-key"
```
### Scoping
The scope object determines which requests are grouped together for rate-limiting.
### IP
This scope applies the rate limit to a single IP address.
#### Configuration:
```
scope:
  kind: IP
  value: "192.168.1.100"
```
### Iprange
This scope applies the rate limit to a range of IP addresses defined in CIDR notation.
#### Configuration:
```
scope:
  kind: Iprange
  value: "192.168.1.0/24"
```
### Header
This scope applies the rate limit to requests that contain a specific header with a specific value. This is useful for rate-limiting based on API keys or other client identifiers.
#### Configuration:
```
scope:
  kind: Header
  key: "X-API-Key"
  value: "some-api-key"
```
### Rate-Limit Headers
When a client exceeds the rate limit, the Spire Gateway will deny the request with a 429 Too Many Requests status code and include the following headers in the response:
| Header| Description|
| -------- | ------- |
| January  | The maximum number of requests allowed in the time window.    |
| X-RateLimit-Remaining| The number of requests remaining in the current window.  |
| X-RateLimit-Reset|The time at which the rate limit will reset, in UTC epoch seconds.   |
| Retry-After|The number of seconds the client should wait before making another request.   |

