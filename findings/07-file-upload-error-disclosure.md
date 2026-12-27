# Finding 07: Stack Trace Disclosure Through File Upload Error Handling

**Severity:** Low (Provisional)

**OWASP Category:** A05 – Security Misconfiguration

**CWE:** CWE-209 – Generation of Error Message Containing Sensitive Information

## Description

The profile image upload endpoint exposes internal application details when an invalid file type is uploaded.

When a harmless `.txt` file was submitted to the endpoint, the server returned HTTP 500 Internal Server Error and exposed a stack trace containing the internal source file path, source line number, and runtime execution details.

## Root Cause Analysis

Source-code analysis identified two contributing conditions:

1. The profile image upload handler returns HTTP 500 when the uploaded file type cannot be identified.
2. The application registers the `errorhandler()` middleware in its global error-handling section.

The installed `errorhandler` middleware contains the following environment fallback:

```javascript
var env = process.env.NODE_ENV || 'development'
```

The container does not explicitly define `NODE_ENV`, so the middleware defaults to `development`.

Its implementation generates HTML error responses containing stack-trace information.

This explains the disclosure of internal source paths and runtime details observed during testing.

## Affected Endpoint

`POST /profile/image/file`

## Testing Environment

OWASP Juice Shop running locally in a controlled Docker environment.

## Steps to Reproduce

1. Log in to the Juice Shop application.
2. Navigate to the Profile page.
3. Create a harmless text file named `test-upload.txt`.
4. Attempt to upload the text file as a profile image.
5. Intercept the request using Burp Suite.
6. Inspect the server response.

## Observed Response

HTTP status: `500 Internal Server Error`

Exposed information:

- Application: OWASP Juice Shop
- Framework: Express
- Internal path: `/juice-shop/build/routes/profileImageFileUpload.js`
- Source line: `61:18`
- Runtime execution details.

## Security Impact

Exposing detailed error messages can help an attacker identify internal application structure and technology details, making further reconnaissance easier.

## Recommended Remediation

- Return a generic error message to clients.
- Use HTTP 400 or 415 for invalid upload types, as appropriate.
- Keep detailed stack traces in server-side logs only.
- Configure centralized error-handling middleware.
- Avoid exposing internal paths and runtime details in production responses.

## Evidence

- Burp Suite request and response showing the invalid upload.
- Server response containing the exposed stack trace.

## Status

Reproduced in the local OWASP Juice Shop lab. Severity remains provisional.
