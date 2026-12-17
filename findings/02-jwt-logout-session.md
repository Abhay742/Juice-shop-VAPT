# Finding 02: JWT Remains Valid After Logout

## Summary
A previously issued JSON Web Token (JWT) remained accepted by the application after the user logged out. The original Bearer token could still authenticate requests and retrieve basket information.

## Affected Endpoint
`GET /rest/basket/6`

## Severity
Medium (provisional)

## Environment
- Application: OWASP Juice Shop
- Target: http://127.0.0.1:3000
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
- Result: The Authorization Bearer token remained accepted after logout.

## Impact
If a previously issued JWT remains valid after logout, someone who has obtained that token may continue accessing protected resources until the token becomes invalid through another mechanism.

This may expose authenticated user information and functionality even after the legitimate user believes they have logged out.

## Recommended Remediation
- Implement server-side token revocation or session invalidation on logout.
- Use short-lived access tokens with appropriate expiration.
- Implement refresh-token rotation and revocation where applicable.
- Ensure protected endpoints reject revoked or expired tokens.
- Avoid storing sensitive information, such as password hashes, inside JWT payloads.

## Status
Demonstrated in the local OWASP Juice Shop lab.

## Evidence Files
1. `jwt-logout-cookie-removed.png` — Authentication cookie removed after logout.
2. `jwt-after-logout-200.png` — Previously captured request returned HTTP 200 after logout.
3. `jwt-authorization-only-200.png` — Authorization Bearer token alone returned HTTP 200.
4. `jwt-cookie-only-401.png` — Cookie alone returned HTTP 401 because the Authorization header was missing.

## Testing Limitations
- Testing was performed against a local OWASP Juice Shop instance.
- The Authorization header and cookie were tested independently.
- The test demonstrates continued acceptance of the original Bearer token after logout; broader token revocation behavior has not yet been assessed.
- Severity remains provisional pending further assessment.
