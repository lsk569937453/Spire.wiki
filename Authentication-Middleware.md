This document outlines the functionality and configuration of the authentication middleware for the gateway. The middleware is designed to secure routes by verifying incoming requests based on a configured authentication scheme.
If a request fails authentication, the middleware will deny it and respond with an HTTP 401 Unauthorized status and the body "Authentication failed".

# Supported Authentication Schemes
The middleware supports the following authentication schemes:
- [Basic Authentication](https://www.google.com/url?sa=E&q=%23basic-authentication)
- [API Key Authentication](https://www.google.com/url?sa=E&q=%23api-key-authentication)
- [JWT Authentication](https://www.google.com/url?sa=E&q=%23jwt-authentication)

# Basic Authentication
## Overview
Basic authentication uses the standard Authorization HTTP header to send user credentials. The value of the header is composed of the word "Basic" followed by a space and a base64-encoded string of "username:password".

## Configuration
To enable Basic Authentication for a route, add it to the **middlewares** section in your gateway's configuration file.

```
middlewares:
  - kind: authentication
    scheme: basic
    credentials: "user:pass"
```
## Example Request
Here is an example of a curl command for a request using Basic Authentication:
```
# The string "user:pass" is base64-encoded to "dXNlcjpwYXNz"
curl -H "Authorization: Basic dXNlcjpwYXNz" http://<gateway-address>:<port>/<route>
```

# API Key Authentication
## Overview
API Key authentication validates requests based on a key-value pair sent in the HTTP headers. You can define both the header name (key) and the required secret (value).
## Configuration
To enable API Key Authentication for a route, specify the scheme, key, and value in your gateway's configuration file.
```
middlewares:
  - kind: authentication
    scheme: api_key
    key: "X-API-KEY"
    value: "secret-api-key"
```

## Example Request
Here is an example of a curl command for a request using API Key Authentication:
```
curl -H "X-API-KEY: secret-api-key" http://<gateway-address>:<port>/<route>
```

# JWT Authentication
## Overview
JSON Web Token (JWT) authentication verifies a token sent in the Authorization header as a "Bearer" token. The middleware can validate the token's signature using a shared secret and a specified algorithm. It can also optionally validate the token's issuer (iss) and audience (aud) claims.[[1](https://www.google.com/url?sa=E&q=https%3A%2F%2Fvertexaisearch.cloud.google.com%2Fgrounding-api-redirect%2FAUZIYQEV3EKbtYzIWAQ49JAgeI4h9Qdn1brsWxrw3QCh6AUTBwKhQKLwS62y3yQikacTbKG07PXimQv1vbsTyyNQxP6apgL4XNvfNqpqnAum_32qkMaiTKtBTW1YxONTUBKX7POTTd4Whdwn6c3Evo7KZYT2RYRy66upNNAy2a0YlgzP2dil)]

## Supported Algorithms
- HS256 (Default)
- HS384
- HS512

## Configuration
To enable JWT Authentication for a route, configure it in the middlewares section of your gateway's configuration file.
```
servers:
  - listen: 8084
    protocol: http
    routes:
      - matcher:
          prefix: /
        forward_to: http://httpbin.org/
        middlewares:
          - kind: authentication
            scheme: jwt
            secret: "your-256-bit-secret"
            algorithm: HS256
            issuer: "your-issuer"         # Optional
            audience: "your-audience"   # Optional
```

## Example Request
Here is an example of a curl command for a request using JWT Authentication. The token should be generated and signed by a trusted source.
```
# Replace <your_jwt_token> with the actual token
curl -H "Authorization: Bearer <your_jwt_token>" http://<gateway-address>:<port>/<route>
```