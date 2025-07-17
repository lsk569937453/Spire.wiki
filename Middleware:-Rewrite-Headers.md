The rewrite_headers middleware is designed to add caching-related HTTP headers to responses for static assets. By setting Cache-Control and Expires headers, it instructs browsers and intermediate caches on how long they can store a copy of a resource. This is crucial for performance, as it reduces latency and decreases the load on your server.

The middleware identifies which responses to modify based on the file extension in the request path.

# Configuration
To enable the rewrite_headers middleware, you add it to the middlewares section of a route configuration.
| Parameter| Type| Description| Required
| -------- | ------- |------- |------- |
| kind| String|The identifier for this middleware. Must be rewrite_headers.|YES|
| expires| String    |Defines the cache lifetime for the resources. The value is a string that combines a number and a time unit. See the [Duration Format](https://www.google.com/url?sa=E&q=%23duration-format) below for valid options.|YES|
| extensions|Array of Strings   |A list of file extensions that this middleware should act upon. Do not include the leading dot (.).|YES|

## Duration Format
The expires field accepts a simple duration format consisting of a number followed by a unit.
Supported units are:
- s: seconds
- m: minutes
- h: hours
- d: days
- w: weeks
### Examples:
- 30s (30 seconds)
- 90m (90 minutes)
- 24h (24 hours)
- 7d (7 days)
- 1w (1 week)

# How It Works
For an incoming request, if the URI path ends with one of the strings listed in the extensions array, the middleware will add the following two headers to the HTTP response:
- Cache-Control: This header is set to public, max-age=<seconds>, where <seconds> is the equivalent duration of the expires value in seconds. The public directive indicates that the response can be cached by any cache.
- Expires: This header is set to a calculated date and time in the standard HTTP-date format, which is the server's current time plus the duration specified in the expires field.

If the request path does not match any of the configured extensions, the middleware will not modify the response headers.

# Example
Here is a complete example of how to configure the rewrite_headers middleware for a route that serves static files from a local directory.
```
# config.yaml

log_level: info
servers:
  - listen: 8084
    protocol: http
    routes:
      - route_id: static_assets_route
        matcher:
          # Match all requests to this route
          prefix: /
          # Optional: if you want to strip the prefix before looking up the file
          prefix_rewrite: /
        forward_to:
          # Serve files from the local filesystem
          kind: file
          doc_root: D:\your-website\assets # Path to your static files
        middlewares:
          # Enable and configure the rewrite_headers middleware
          - kind: rewrite_headers
            # Set the cache duration to 24 hours
            expires: 24h
            # Apply these headers only to the following file types
            extensions: [js, css, html, png, jpg, gif, webp, ico]
```
With this configuration, a request to http://localhost:8084/scripts/main.js will receive a response containing the following headers:
- Cache-Control: public, max-age=86400
- Expires: <current_time + 24_hours_in_gmt_format>

However, a request for a path like /api/users would not be modified by this middleware, as it doesn't end with one of the configured extensions.