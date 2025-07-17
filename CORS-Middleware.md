This document explains how to configure the Cross-Origin Resource Sharing (CORS) middleware for your Spire Gateway routes.

# What is CORS?
Cross-Origin Resource Sharing (CORS) is a security mechanism that allows or restricts requests for resources on a web server depending on the domain from which the web browser is making the request.[[1](https://www.google.com/url?sa=E&q=https%3A%2F%2Fvertexaisearch.cloud.google.com%2Fgrounding-api-redirect%2FAUZIYQHfh0xXNaebi_WOD6gy1OT57q3g8VTz328A0HLS2c7aWk3LfbqgJhr4DJCdxZqKvsBXX5sLpCIUozknWWnctEE4kDXHZeARWzNjWgFA5JYy93fGT07Q5XstiJq1iOCAGADHMoL0FADeOWTXt_09Dpj6fuXE_1s4rA%3D%3D)] It is a crucial feature in a gateway that serves requests from various front-end applications running on different domains.

By default, web browsers enforce the same-origin policy, which prevents a web page from making requests to a different domain than the one that served the page. CORS provides a way for the server to tell the browser that it is safe to allow cross-origin requests.

# Enabling the CORS Middleware
To enable the CORS middleware in Spire Gateway, you need to add it to the **middlewares** section of a specific route in your configuration file.

```
servers:
  - listen: 8084
    protocol: http
    routes:
      - matcher:
          prefix: /
          prefix_rewrite: /
        forward_to:
          kind: weight
          targets:
            - endpoint: https://httpbin.org/get
              weight: 1
        middlewares:
          - kind: cors
            # ... your configuration goes here
```

# Configuration
The CORS middleware offers several options to control its behavior.

## allowed_origins
This parameter specifies which origins are allowed to access the resources.
- Type: string or list of strings
- Description:
  - To allow any origin, use the wildcard character *.
  - To allow a specific list of origins, provide a list of strings. These strings can be exact domain names or regular expressions to match a pattern of domains.

**Examples:**

Allow a single, specific origin:
```
allowed_origins:
  - "http://127.0.0.1"
```

Allow multiple origins, including one with a regular expression for any port on localhost:
```
allowed_origins:
  - "http://app.example.com"
  - "https://app.example.com"
  - "http://localhost:\\d+" # Regex for http://localhost:<any_port>
```

Allow any origin (use with caution):
```
allowed_origins: "*"
```

## `allowed_methods`
This parameter specifies which HTTP methods are allowed for cross-origin requests.

*   **Type**: `list of strings`
*   **Description**: A list of HTTP methods that the server will allow. Requests with methods not listed here will be blocked.
*   **Allowed Values**: `GET`, `POST`, `PUT`, `DELETE`, `HEAD`, `OPTIONS`

**Example:**
```
allowed_methods:
  - PUT
  - GET
  - OPTIONS
```

## allowed_headers
This parameter controls which HTTP headers can be used in the actual request.
- Type: string or list of strings
- Description:
  - To allow any header, use the wildcard character *.
  - To allow a specific set of headers, provide a list of header names.
- Allowed Values: Content-Type, Authorization, Accepts, Set-Cookie, Cookie, Range

### Examples:
Allow all headers:
```
allowed_headers: "*"
```

Allow a specific list of headers:
```
allowed_headers:
  - "Content-Type"
  - "Authorization"
```

## allow_credentials
This flag indicates whether the browser should include credentials (like cookies, HTTP authentication, and client-side SSL certificates) with the request.
- **Type:** boolean
- **Description:** When set to true, the Access-Control-Allow-Credentials header will be sent.
- **Note:** If you enable this, you cannot use the wildcard * for allowed_origins. You must specify one or more exact origins.
### Example:
```
allow_credentials: true
```
## max_age
This parameter specifies how long the results of a preflight request (an OPTIONS request) can be cached by the browser.
- **Type:** integer
- **Description:** The value is in seconds. Caching the preflight response can reduce the number of OPTIONS requests and improve performance.
### Example:
```
max_age: 3600 # Cache for 1 hour

## options_passthrough
This flag controls the behavior for OPTIONS requests.
- Type: boolean
- Description:
 - If true, Spire Gateway will pass the OPTIONS request to the upstream service after adding the CORS headers.
 - If false or not set, the gateway will immediately respond with the CORS headers and a 200 OK status without forwarding the request.
```
### Example:
options_passthrough: true

# Complete Configuration Example
Here is a complete example demonstrating a comprehensive CORS policy.
```
servers:
  - listen: 8084
    protocol: http
    routes:
      - matcher:
          prefix: /api/v1
          prefix_rewrite: /
        forward_to:
          kind: weight
          targets:
            - endpoint: https://your-backend-service.com/
              weight: 1
        middlewares:
          - kind: cors
            # Allow requests from the local development server and the production domain
            allowed_origins:
              - http://localhost:3000
              - https://app.yourdomain.com
            # Specify the allowed HTTP methods
            allowed_methods:
              - PUT
              - GET
              - POST
              - DELETE
              - OPTIONS
            # Allow any headers in the request
            allowed_headers: "*"
            # Allow credentials to be sent
            allow_credentials: true
            # Cache the preflight response for one hour
            max_age: 3600
            # Do not forward OPTIONS requests to the backend service
            options_passthrough: false
```
