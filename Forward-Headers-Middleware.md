# Overview
The Forward Headers middleware is a crucial component for identifying the originating client's IP address when your gateway is proxying traffic. When a request passes through the Spire gateway, the direct connection address (peer address) belongs to the client connecting to the gateway. The backend service, however, usually needs to know the IP address of the original user.

This middleware automatically adds or amends two standard, non-RFC headers to the request before forwarding it to the upstream service: X-Real-IP and X-Forwarded-For.

# How It Works
The middleware's logic is straightforward and requires no configuration. For every incoming request, it performs the following actions:
- It retrieves the IP address of the immediate peer connecting to the gateway.
- It sets the X-Real-IP header to this IP address. If the header already exists, its value is overwritten.
- It checks for the X-Forwarded-For header:
  - If the header does not exist, it creates it and sets its value to the client's IP address.
  - If the header already exists, it appends the client's IP address to the current value, separated by a comma. This preserves the chain of IP addresses if the request has already passed through other proxies.

## X-Real-IP
This header is always set to the single IP address of the client that made the connection to the Spire gateway. It provides a simple way to get the most immediate downstream client's IP.
### Example:
If a client with IP 198.51.100.10 connects to the gateway, the middleware will add:
```
X-Real-IP: 198.51.100.10
```
## X-Forwarded-For
This header contains a list of IP addresses, tracing the path a request has taken through various proxies.
### Example 1: Direct Client Connection
A client at 198.51.100.10 connects directly to the gateway.
- **Incoming Request:** No X-Forwarded-For header.
- **Header Added:** X-Forwarded-For: 198.51.100.10

### Example 2: Connection Through another Proxy
A client at 198.51.100.10 connects to a proxy at 203.0.113.5, which then connects to the Spire gateway.
- Incoming Request from 203.0.113.5:
```
X-Forwarded-For: 198.51.100.10

```
- Header Amended by Gateway:
```
X-Forwarded-For: 198.51.100.10, 203.0.113.5
```
The leftmost IP is the original client, and each subsequent IP represents a proxy in the chain.

# Configuration
To enable the Forward Headers middleware, add it to the middlewares list of a specific route in your gateway configuration file. The kind for this middleware is forward_headers.

This middleware has **no configurable fields.**

## YAML Configuration Example
Here is how you would apply the middleware to a route:
```
log_level: info
servers:
  - listen: 8084
    protocol: http
    routes:
      - route_id: my_backend_service
        matcher:
          prefix: /api
          prefix_rewrite: /
        forward_to: http://127.0.0.1:8090
        middlewares:
          - kind: forward_headers
```
With this configuration, any request matching the /api prefix will have the X-Real-IP and X-Forwarded-For headers added or updated before being sent to the upstream service at http://127.0.0.1:8090.


