
# Finding 04 — SQL Injection (Authentication Bypass)

## Summary

A SQL Injection vulnerability was identified in the OWASP Juice Shop login endpoint. User-controlled email input is directly interpolated into a SQL query without safe parameterization.

By supplying a crafted SQL expression, authentication was bypassed and the application authenticated the test session as an administrator.

## Vulnerability Details

- **Vulnerability:** SQL Injection (SQLi)
- **Affected Endpoint:** `POST /rest/user/login`
- **Affected Parameter:** `email`
- **OWASP Category:** A03:2021 – Injection
- **CWE:** CWE-89 – Improper Neutralization of Special Elements used in an SQL Command
- **Severity:** Critical (Provisional)
- **Environment:** Local OWASP Juice Shop Docker lab

## Proof of Concept

A normal login request was first captured in Burp Suite.

The email parameter was modified with the following SQL injection payload:

```text
' OR 1=1 -- 
```

The password parameter was left unchanged.

The application returned a successful login response, and the browser displayed an authenticated administrator session.

## Evidence

1. `sqli-auth-bypass-repeater.png` — Burp Repeater request and successful response.
2. `sqli-admin-login.png` — Juice Shop administrator session.

## Technical Analysis

### Vulnerable Source Code

- **File:** `routes/login.js`
- **Line:** 64
- **Functionality:** User authentication

The application constructs the login SQL query using a JavaScript template literal:

```javascript
models.sequelize.query(
  `SELECT * FROM Users WHERE email = '${req.body.email || ''}' AND password = '${security.hash(req.body.password || '')}' AND deletedAt IS NULL`,
  { model: user_1.UserModel, plain: true }
)
```

The email parameter is interpolated directly into the SQL statement without parameter binding.

### Root Cause

The application uses dynamically constructed SQL containing untrusted user input. This allows specially crafted input to alter the intended SQL query structure.

### Exploitation Result

The injected expression altered the SQL query logic and resulted in successful authentication as an administrator in the local test environment.

## Security Impact

An attacker who can reach the vulnerable login endpoint may be able to bypass authentication.

Potential consequences include:

- Unauthorized account access.
- Administrative access.
- Exposure of sensitive application data.
- Unauthorized actions within the application.

## Recommended Remediation

1. Replace dynamically constructed SQL with parameterized queries.
2. Use Sequelize bind parameters or replacements.
3. Never concatenate user-controlled values into SQL statements.
4. Return generic authentication errors to users.
5. Disable detailed database errors and stack traces in production.
6. Add regression tests for SQL injection payloads.

## Testing Limitations

- Testing was performed only against a locally hosted OWASP Juice Shop instance.
- The administrator authentication bypass was demonstrated in the local lab.
- No external systems were tested.
- Severity is provisional and should be reviewed against the applicable deployment context.

## Status

Confirmed in the local test environment. Remediation and retesting are pending.
