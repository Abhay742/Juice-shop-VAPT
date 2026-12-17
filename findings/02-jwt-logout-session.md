# Finding 02: JWT Remains Valid After Logout

## Summary

A previously issued JSON Web Token (JWT) remained accepted by the application after the user logged out through the browser. Replaying the original Bearer token successfully authenticated requests and retrieved basket information.

The investigation identified no server-side logout or token-revocation mechanism in the inspected backend source code.

## Affected Endpoint

`GET /rest/basket/6`

## Severity

Medium (Provisional)

## Classification

- OWASP A07:2021 – Identification and Authentication Failures
- CWE-613 – Insufficient Session Expiration

## Environment

- Application: OWASP Juice Shop
- Target: http://127.0.0.1:3000
- Operating System: Kali Linux
- Tool: Burp Suite Community Edition

## Evidence

1. Logged into the application and captured an authenticated basket request.
2. Saved the original JWT in Burp Repeater.
3. Logged out through the browser.
4. Confirmed that the browser's authentication cookie was removed.
5. Replayed the saved request using the original Authorization Bearer token.
6. Received HTTP 200 OK and successfully retrieved basket information.
7. Removed the Authorization header while retaining the original token cookie.
8. Received HTTP 401 Unauthorized with the message "No Authorization header was found".

## Authentication Isolation

- Authorization Bearer token only: HTTP 200 OK.
- Token cookie only: HTTP 401 Unauthorized.
- Result: The Authorization Bearer token remained accepted after browser logout.

## Root Cause Analysis

Source-code inspection identified the following authentication behavior:

### 1. Token generation and registration

In `routes/login.js`, the application generates a JWT and registers it in the in-memory authentication map:

`security.authorize(authenticatedUser)`

`security.authenticatedUsers.put(token, authenticatedUser)`

The token is then returned to the client.

### 2. Token storage

In `lib/insecurity.js`, the `authenticatedUsers` object provides the following methods:

- `put()` – stores a token and associated user.
- `get()` – retrieves a user using a token.
- `tokenOf()` – retrieves a user's token.
- `from()` – extracts a token from a request and retrieves its user.
- `updateFrom()` – updates the stored user associated with a token.

No token-removal or revocation method was identified in this implementation.

### 3. JWT verification

The `isAuthorized()` middleware delegates token verification to `express-jwt`.

The installed `express-jwt` version is `0.1.3`, and its implementation delegates verification to:

`jwt.verify(token, options.secret, options, callback)`

Successful verification allows the request to continue.

### 4. Token restoration

The global `updateAuthenticatedUsers()` middleware checks whether a token exists in the in-memory authentication map.

If the token is missing, it verifies the JWT and can register the decoded token again using `authenticatedUsers.put()`.

### 5. Logout behavior

The browser logout operation removes client-side authentication data. However, the inspected backend source did not reveal a corresponding logout endpoint or explicit token-revocation operation.

Consequently, removing the browser's authentication cookie does not invalidate a previously issued Bearer token.

The missing JWT expiration claim is documented separately in Finding 03.

## Security Impact

If an attacker obtains a user's JWT, they may continue accessing protected resources after that user logs out.

This creates a session-management risk, particularly if authentication tokens are exposed through browser storage, logs, browser extensions, or other channels.

The risk is increased when tokens lack an effective expiration mechanism.

## Recommended Remediation

- Implement server-side token revocation or session invalidation on logout.
- Maintain a revocation mechanism for previously issued tokens.
- Enforce token expiration on protected endpoints.
- Use short-lived access tokens with appropriate expiration claims.
- Implement secure refresh-token rotation and revocation where applicable.
- Ensure that logout invalidates the relevant authentication session.

## Status

Demonstrated in the local OWASP Juice Shop lab. Backend source-code analysis supports the finding.

## Evidence Files

1. `jwt-logout-cookie-removed.png` – Authentication cookie removed after logout.
2. `jwt-after-logout-200.png` – Previously captured request returned HTTP 200 after logout.
3. `jwt-authorization-only-200.png` – Authorization Bearer token alone returned HTTP 200.
4. `jwt-cookie-only-401.png` – Cookie alone returned HTTP 401 because the Authorization header was missing.

## Testing Limitations

- Testing was performed against a local OWASP Juice Shop instance.
- The Authorization header and cookie were tested independently.
- Backend source inspection covered the login route, token-storage implementation, authentication middleware, and relevant server middleware registration.
- No server-side logout or token-revocation mechanism was identified in the inspected backend source.
- The frontend source was not available in the inspected local build.
- The missing expiration claim and its implications are documented separately in Finding 03.
- Severity remains provisional pending broader assessment.
