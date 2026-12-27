# 08 - Server-Side Request Forgery (SSRF)

## Summary

The profile image URL functionality accepts a user-controlled URL and retrieves its contents from the application server.

An authenticated user can cause the Juice Shop server to initiate HTTP requests to destinations specified in the `imageUrl` parameter.

Testing confirmed that the application made an outbound request to a controlled HTTP server running on the Kali host and successfully retrieved and stored the returned image.

## Severity

Medium (provisional)

The demonstrated behavior confirms SSRF. The final severity depends on reachable destinations and the sensitivity of resources accessible to the application server. Access to sensitive internal services or data has not been demonstrated.

## Affected Endpoint

- Method: POST
- Endpoint: /profile/image/url
- Parameter: imageUrl
- Authentication: Required

## CWE and OWASP Classification

- CWE-918: Server-Side Request Forgery (SSRF)
- OWASP Top 10 2021: A10 - Server-Side Request Forgery (SSRF)

## Technical Details

Source file: `routes/profileImageUrlUpload.js`

- Lines 53-54: Reads the user-controlled imageUrl parameter.
- Lines 57-58: Retrieves the authenticated user.
- Line 60: Executes `fetch(url)` using the supplied URL.
- Lines 65-66: Writes the fetched response body to a file.
- Lines 67-68: Updates the user's profile image reference.

The handler does not show URL allowlisting or private-network destination validation before making the outbound request.

## Proof of Concept

A controlled HTTP server was started on the Kali host at:

`172.17.0.1:8000`

A harmless 1x1 PNG file named `probe.png` was served from that server.

The authenticated profile image URL request was modified to use:

`http://172.17.0.1:8000/probe.png`

The application returned:

`HTTP/1.1 302 Found`

The Kali HTTP server logged:

`172.17.0.2 - - "GET /probe.png HTTP/1.1" 200 -`

This confirms that the Juice Shop container initiated an HTTP request to the controlled Kali HTTP server.

The application subsequently served the stored image at:

`/assets/public/images/uploads/26.png`

A direct request to that resource returned:

- HTTP status: 200 OK
- Content-Type: image/png
- Content-Length: 68

The downloaded evidence file was verified as a valid 1x1 PNG.

## Evidence

- `26-ssrf-proof.png` - Retrieved image stored by the application.
- Burp Repeater response: HTTP 302 Found.
- Kali HTTP server log: GET /probe.png from 172.17.0.2.
- Image retrieval response: HTTP 200 OK, image/png.

## Impact

An authenticated user can influence the destination contacted by the application server.

Depending on the server's network access and protections enforced elsewhere, SSRF may expose internal services, enable unauthorized requests to trusted network resources, or disclose information through application behavior.

This assessment confirms server-side request execution against a controlled destination. It does not claim that sensitive internal data was accessed.

## Remediation

1. Allow only explicitly approved image-hosting domains.
2. Parse and validate URLs before making outbound requests.
3. Block loopback, private, link-local, and other non-public IP ranges, including IPv4 and IPv6 representations.
4. Resolve hostnames and validate resulting IP addresses before connecting; account for DNS rebinding and redirects.
5. Disable redirects or revalidate every redirect destination.
6. Restrict outbound network access from the application server.
7. Apply response size, content-type, and timeout limits.
8. Validate downloaded file contents rather than trusting the URL extension or response headers.

## Assessment Limitations

Testing was performed in an authorized local OWASP Juice Shop lab. Only a controlled HTTP server on the Kali host was used as the destination. No production systems, third-party services, or sensitive internal resources were targeted.
