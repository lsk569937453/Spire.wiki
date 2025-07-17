The request_headers middleware allows you to manipulate the headers of an incoming HTTP request before it is forwarded to the upstream service. You can add new headers, overwrite existing ones, and remove headers.

# Configuration
To use the middleware, add it to the middlewares section of a route configuration.
## Fields:
- kind: request_headers
- add (optional): A map of header names and values to add to the request. If a header with the same name already exists on the request, it will be overwritten with the new value.
- remove (optional): A list of header names to remove from the request.

# How it Works
The middleware processes header modifications in a specific order:
- Remove Headers: It first iterates through the remove list and removes each specified header from the request.
- Add Headers: After the removal process, it iterates through the add map and adds each header to the request. If a header specified in the add map already exists (either from the original request or because it wasn't removed), its value will be updated.
Header names and values must conform to the HTTP specification. If you provide an invalid header name or value in the configuration, the middleware will return an error and the request will not be processed.

# Example
Here is a sample configuration that demonstrates how to use the request_headers middleware.
```
log_level: debug
servers:
  - listen: 8084
    protocol: http
    routes:
      - matcher:
          prefix: /
          prefix_rewrite: /
        forward_to: http://127.0.0.1:8090/
        middlewares:
          - kind: request_headers
            add:
              X-Api-Version: "v2"
              X-Request-Source: "my-gateway"
              host: "lsk.com"
            remove:
              - "X-Internal-Debug"
```
# Explanation of the Example:
With the configuration above, the middleware will perform the following actions on every request sent to http://localhost:8084/:
- Remove Header: It will look for a header named X-Internal-Debug and remove it if it exists.
- Add/Overwrite Headers:
  - It will add a header X-Api-Version: v2.
  - It will add a header X-Request-Source: my-gateway.
  - It will overwrite the original host header with the value lsk.com.

The modified request is then forwarded to the upstream service at http://127.0.0.1:8090/.
