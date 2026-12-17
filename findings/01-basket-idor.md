# Finding 01: Unauthorized Access to Other Users' Baskets (IDOR/BOLA)

## Summary

An authenticated user can access other users' basket information by modifying the basket ID in the API request URL.

The application does not adequately enforce object-level authorization to ensure that the requested basket belongs to the authenticated user.

## Vulnerability Classification

- **OWASP:** A01:2021 – Broken Access Control
- **CWE:** CWE-639 – Authorization Bypass Through User-Controlled Key
- **Vulnerability Type:** Insecure Direct Object Reference (IDOR) / Broken Object Level Authorization (BOLA)

## Severity

High (Provisional)

## Environment

- Application: OWASP Juice Shop
- Target: `http://127.0.0.1:3000`
- Operating System: Kali Linux
- Testing Tool: Burp Suite Community Edition

## Affected Endpoint

`GET /rest/basket/{id}`

## Steps to Reproduce

1. Access the local OWASP Juice Shop application.
2. Authenticate using a test account.
3. Open Burp Suite and locate the authenticated basket request.
4. Send the request to Burp Repeater.
5. Observe the basket ID associated with the authenticated user.
6. Modify the basket ID in the request URL to another observed test basket ID.
7. Send the modified request.
8. Observe the server response.

## Evidence and Observed Behavior

1. The authenticated user's basket ID was `6`.
2. Changing the requested basket ID to `1` returned HTTP `200 OK`.
3. Changing the requested basket ID to `2` also returned HTTP `200 OK`.
4. The responses contained basket records associated with different `UserId` values.
5. An unauthenticated request returned HTTP `401 Unauthorized`.

### Expected Behavior

The server should verify that the requested basket belongs to the authenticated user.

Requests for baskets owned by other users should be rejected.

### Actual Behavior

The application returned HTTP `200 OK` and exposed basket information associated with other users.

## Root Cause Analysis

The affected API endpoint appears to rely on the client-supplied basket ID without adequately enforcing ownership authorization.

Authentication alone is insufficient: the server must also verify that the authenticated user is authorized to access the requested basket.

The precise implementation-level root cause has not yet been confirmed through source-code analysis.

## Security Impact

An authenticated attacker may access other users' basket information by changing the basket identifier.

Depending on the information stored in baskets, this could expose:

- Shopping basket contents.
- Product selections and quantities.
- Other user-associated basket information.

This represents a breach of confidentiality and may expose customer activity.

## Recommended Remediation

- Enforce server-side ownership checks on every basket request.
- Retrieve the authenticated user's identity from the validated server-side authentication context.
- Verify basket ownership before returning basket information.
- Reject unauthorized object access with HTTP `403 Forbidden` or an appropriate non-disclosing response.
- Apply object-level authorization consistently across API endpoints.
- Add automated authorization tests for cross-user access attempts.

## Evidence Files

1. `idor-basket-1.png` — Authenticated access to Basket ID 1.
2. `idor-basket-2.png` — Authenticated access to Basket ID 2.
3. `idor-unauthenticated-401.png` — Unauthenticated request rejected with HTTP 401.

## Testing Limitations

- Testing was conducted against a local OWASP Juice Shop instance.
- Access to two other basket IDs was demonstrated.
- Unauthenticated access was rejected.
- Write access to other users' baskets was not established.
- The implementation-level root cause has not yet been independently confirmed.
- Severity remains provisional pending broader impact assessment.

## Status

Demonstrated in the local OWASP Juice Shop lab.
