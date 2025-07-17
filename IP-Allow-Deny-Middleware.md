# IP Allow/Deny Middleware
The **allow_deny_list** middleware provides a robust mechanism to control access to your gateway's routes based on the client's IP address. You can define a set of rules to create either an allowlist (whitelist) or a denylist (blacklist) for specific IP addresses or entire IP ranges.

# How it Works
he middleware inspects the source IP address of each incoming request and checks it against a list of defined rules. The rules are processed in the order they are specified in your configuration. The first rule that matches the client's IP address determines the outcome, and processing stops.
If a request's IP matches a deny rule, the gateway immediately rejects the request with a 403 Forbidden status. If it matches an allow rule, the request is permitted to proceed. If the client's IP does not match any of the defined rules, the request is allowed by default.

# Configuration
To use the IP allow/deny middleware, you add it to the **middlewares** section of a specific route in your gateway's configuration file.
The middleware is configured with the **kind: allow_deny_list** and takes a list of **rules**.
Each rule is an object with two properties:
- **policy:** The action to take.
- **value:** The IP address or CIDR block to match against.

## Policy Types
There are four available policy types:
- **allow:** Permits access for a matching IP address or range.
- **deny:** Blocks access for a matching IP address or range.
- **allow_all:** A standalone policy that allows all traffic. If present, it will immediately grant access.
- **deny_all:** A standalone policy that denies all traffic. If present, it will immediately block access.

## Value Format
The value field can be either a single IP address (e.g., 192.168.0.2) or an IP address range in CIDR notation (e.g., 192.168.0.0/24).

# Examples
Here are some common configuration scenarios:
## Example 1: Basic Denylist
This configuration blocks a specific IP address. All other IPs are allowed.
```
middlewares:
  - kind: allow_deny_list
    rules:
      - policy: deny
        value: 192.168.1.100
```
In this case, a request from 192.168.1.100 will be denied. A request from any other IP, such as 192.168.1.101, will be allowed.

## Example 2: Basic Allowlist
This configuration allows only a specific IP address and denies all others. This is achieved by first allowing the specific IP and then denying all subsequent IPs.
```
middlewares:
  - kind: allow_deny_list
    rules:
      - policy: allow
        value: 10.0.0.5
      - policy: deny_all
```
Here, only requests from 10.0.0.5 are permitted. All others will be blocked by the deny_all rule.

## Example 3: Allowing an IP Range
This example demonstrates how to allow access only to clients from a specific subnet using CIDR notation.
```
middlewares:
  - kind: allow_deny_list
    rules:
      - policy: allow
        value: 192.168.0.0/16
      - policy: deny_all
```
In this scenario, any IP address from 192.168.0.1 to 192.168.255.254 will be allowed. Any IP outside this range will be denied.

## Example 4: Complex Rule Set
The provided configuration in the user's prompt demonstrates how rules are evaluated sequentially.
```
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
Let's analyze what happens when a request from 192.168.0.2 is received:
1. The middleware checks the first rule: policy: allow, value: 192.168.0.2.
2. The client's IP 192.168.0.2 matches the value.
3. The policy is allow, so the request is immediately allowed.
4. Processing stops, and the subsequent rules (including the deny rule) are ignored.

If a request comes from 192.168.0.3:
1. The middleware checks the first rule. The IP does not match.
2. It checks the second rule. The IP does not match.
3. It checks the third rule. The IP does not match.
4. Since the IP did not match any rule, the default behavior is to allow the request.
