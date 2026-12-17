# Finding 01: Unauthorized Access to Other Users' Baskets (IDOR/BOLA)

## Summary
An authenticated user can retrieve other users' basket information by changing the basket ID in the request URL.

## Affected Endpoint
`GET /rest/basket/{id}`

## Severity
High (provisional)

## Environment
- Application: OWASP Juice Shop
- Target: http://127.0.0.1:3000
- Tool: Burp Suite Community Edition

## Evidence
1. Retrieved the authenticated user's basket using ID `6`.
2. Changed the basket ID to `1` and received HTTP 200 OK.
3. Changed the basket ID to `2` and received HTTP 200 OK.
4. Responses contained basket records with different UserId values.
5. Removing authentication resulted in HTTP 401 Unauthorized.

## Evidence Files

1. `idor-basket-1.png` — Authenticated access to Basket ID 1.
2. `idor-basket-2.png` — Authenticated access to Basket ID 2.
3. `idor-unauthenticated-401.png` — Unauthenticated request rejected with HTTP 401.

## Impact
An authenticated user may access other users' basket contents and shopping information without authorization.

## Recommended Remediation
- Enforce server-side ownership checks on every basket request.
- Verify that the requested basket belongs to the authenticated user.
- Deny access to baskets owned by other users.
- Apply object-level authorization consistently across API endpoints.

## Status
Demonstrated in the local OWASP Juice Shop lab.

