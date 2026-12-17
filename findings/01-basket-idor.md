# Finding 01: Basket IDOR / Broken Object Level Authorization (BOLA)

## Summary

An authenticated user can access other users' shopping baskets by modifying the basket ID in the request URL.

The application returns basket information belonging to another user without verifying whether the authenticated user owns the requested basket.

This is an instance of Insecure Direct Object Reference (IDOR), also known as Broken Object Level Authorization (BOLA).

## Classification

- **OWASP Top 10:** A01:2021 – Broken Access Control
- **CWE:** CWE-639 – Authorization Bypass Through User-Controlled Key
- **Vulnerability Type:** IDOR / BOLA

## Severity

**High (Provisional)**

The severity is provisional and should be reassessed against the application's deployment context and potential business impact.

## Environment

- **Application:** OWASP Juice Shop
- **Target:** http://127.0.0.1:3000
- **Operating System:** Kali Linux
- **Testing Tool:** Burp Suite Community Edition
- **Testing Environment:** Local laboratory

## Affected Endpoint

`GET /rest/basket/{id}`

## Steps to Reproduce

1. Open the local OWASP Juice Shop application.
2. Log in using a valid test account.
3. Open Burp Suite and locate the authenticated basket request in HTTP history.
4. Send the request to Burp Repeater.
5. Identify the basket ID in the request URL.
6. Replace the original basket ID with another valid basket ID.
7. Send the modified request.
8. Inspect the HTTP response and compare the returned basket ownership information.

## Evidence and Observed Behavior

The following behavior was observed during testing:

1. The authenticated user's own basket could be accessed successfully.
2. Changing the basket ID to another valid ID returned HTTP 200 OK.
3. The response contained basket information belonging to a different user.
4. The `UserId` value in the returned basket data did not match the authenticated user's ID.
5. An unauthenticated request returned HTTP 401 Unauthorized.

### Expected Behavior

The server should verify that the authenticated user owns the requested basket before returning its contents.

Requests for baskets belonging to other users should be rejected with an appropriate authorization response.

### Actual Behavior

The server returned HTTP 200 OK and exposed basket information belonging to another user when a different valid basket ID was supplied.

Authentication was enforced, but object-level authorization was missing.

## Root Cause Analysis

Source-code inspection confirmed that the basket retrieval endpoint does not enforce object-level authorization.

### 1. Basket Retrieval Logic

**File:** `routes/basket.js`

The endpoint extracts the basket ID from the request URL:

`const id = req.params.id;`

It then retrieves the basket using:

`BasketModel.findOne({ where: { id }, ... })`

The database query filters records using only the supplied basket ID. It does not include an ownership condition tied to the authenticated user.

### 2. Basket Ownership Model

**File:** `models/basket.js`

The Basket model defines a `UserId` field that identifies the basket owner.

### 3. Database Relationship

**File:** `models/relations.js`

The application defines a relationship between BasketModel and UserModel using `UserId` as the foreign key.

### 4. Authorization Failure

Although the route retrieves the authenticated user for challenge evaluation, the ownership comparison is performed inside `challengeUtils.solveIf()`.

This condition evaluates whether the Juice Shop basket-access challenge should be marked as solved. It does not reject the request or enforce authorization.

Consequently, the endpoint can return a basket belonging to another user when a valid basket ID is supplied.

**Confirmed Root Cause:** Missing server-side object-level authorization in the basket retrieval endpoint.

## Security Impact

An attacker with a valid authenticated account may be able to access shopping basket information belonging to other users by manipulating the basket ID.

Depending on the information stored in the baskets, this could expose:

- Other users' basket contents.
- Product selections and quantities.
- Shopping activity and related information.

This represents a breach of data confidentiality and may expose information belonging to multiple users.

## Recommended Remediation

1. Enforce server-side ownership checks on every basket retrieval request.
2. Include the authenticated user's ID in the database query.
3. Reject requests when the requested basket does not belong to the authenticated user.
4. Never rely on client-supplied object IDs as proof of authorization.
5. Apply object-level authorization consistently across all API endpoints that access user-owned resources.
6. Add automated authorization tests to verify that users cannot access other users' baskets.

## Testing Limitations

- Testing was performed against a local OWASP Juice Shop instance.
- Unauthorized basket read access was demonstrated using valid basket IDs.
- An unauthenticated request was confirmed to return HTTP 401 Unauthorized.
- Read access to another user's basket was confirmed.
- Write access to another user's basket was not established.
- The root cause was confirmed through source-code inspection.
- Severity remains provisional pending broader impact assessment.

## Evidence Files

1. `idor-basket-1.png` — Evidence of accessing a basket using a modified basket ID.
2. `idor-basket-2.png` — Evidence showing basket information belonging to another user.
3. `idor-unauthenticated-401.png` — Evidence showing that an unauthenticated request is rejected.

## Status

**Confirmed in the local OWASP Juice Shop laboratory.**

The vulnerability was demonstrated through HTTP request manipulation and the underlying authorization flaw was confirmed through source-code inspection.
