# Finding 03: JWT Missing Expiration Claim

## Summary
The application issues JWT access tokens without an expiration (`exp`) claim, despite configuring a six-hour token lifetime in its source code.

## Affected Component
JWT authentication mechanism.

## Severity
Medium (provisional)

## Environment
- Application: OWASP Juice Shop
- Target: http://127.0.0.1:3000
- Tool: Burp Suite Community Edition

## Evidence
1. Captured the JWT from the POST /rest/user/login response.
2. Decoded the JWT payload.
3. Confirmed that the `iat` claim was present and `exp` was absent.
4. Inspected the application's JWT signing function.
5. Confirmed that the application configures `expiresIn: '6h'`.
6. Identified the installed jsonwebtoken version as 0.4.0.
7. Inspected the actual signing implementation.
8. Confirmed that version 0.4.0 supports `expiresInMinutes`, not `expiresIn`.

## Root Cause

The application uses an unsupported expiration option when signing JWTs.

The signing function specifies:
`expiresIn: '6h'`

However, the installed jsonwebtoken version 0.4.0 supports
`expiresInMinutes`, not `expiresIn`.

Consequently, the generated JWT does not contain an `exp` claim.

The installed express-jwt version 0.1.3 delegates token
verification to jsonwebtoken.verify(). The verifier checks
expiration only when an `exp` claim exists.

As a result, tokens without an `exp` claim are not subject
to expiration enforcement through this verification path.

## Security Impact

JWTs issued without an expiration claim may remain valid
indefinitely through the application's current verification
path, provided their signatures remain valid and no other
security control invalidates them.

If an attacker obtains such a token, they may be able to
reuse it to access protected resources beyond the intended
six-hour session lifetime.

This increases the risk associated with stolen or exposed
authentication tokens.

## Recommended Remediation
- Upgrade to a maintained version of the JWT library.
- Configure a supported token expiration option.
- Enforce expiration and revocation on protected endpoints.
- Implement appropriate logout and token revocation behavior.
- Avoid including password hashes or unnecessary sensitive user information in JWT payloads.

## Status
Root cause identified through source-code inspection and token analysis.

## Testing Limitations

- The absence of the `exp` claim was confirmed using actual login tokens.
- The unsupported signing option was confirmed through source-code inspection.
- The installed jsonwebtoken 0.4.0 signing and verification implementations were inspected.
- The express-jwt 0.1.3 middleware was confirmed to delegate verification to jsonwebtoken.
- Expiration enforcement was found to be absent from this verification path when `exp` is missing.
- Acceptance of a specific token after six hours of real elapsed time has not been independently tested.
- Severity remains provisional pending broader assessment.
