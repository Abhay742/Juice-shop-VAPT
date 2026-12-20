# Finding 06: DOM-Based Cross-Site Scripting (XSS)

## 1. Vulnerability Summary

| Field | Details |
|---|---|
| Vulnerability | DOM-Based Cross-Site Scripting (XSS) |
| Affected Component | Product Search |
| Affected Route | `/#/search` |
| Input Parameter | `q` |
| OWASP Category | A03:2021 – Injection |
| CWE | CWE-79 – Improper Neutralization of Input During Web Page Generation |
| Severity | High (Provisional) |
| Status | Confirmed in local lab |

## 2. Description

The product search functionality reads the search query from the URL and assigns it to the `searchValue` property.

The application passes this user-controlled value to Angular's `bypassSecurityTrustHtml()` method and subsequently inserts it into the DOM through an `innerHTML` assignment.

This bypasses Angular's normal HTML sanitization and allows attacker-controlled HTML to be interpreted by the browser.

During testing, a crafted search URL successfully executed JavaScript in the browser, confirming DOM-based XSS.

## 3. Affected Code

### Source – filterTable()

```javascript
let t = this.route.snapshot.queryParams.q;

this.searchValue = this.sanitizer.bypassSecurityTrustHtml(t);
```

### Sink – DOM insertion

```javascript
ry(`innerHTML`, t.searchValue, Kw)
```

## 4. Proof of Concept

The following URL was tested against the local OWASP Juice Shop instance:

```text
http://127.0.0.1:3000/#/search?q=%3Cimg%20src%3Dx%20onerror%3Dalert%281%29%3E
```

### Observed Result

The browser displayed a JavaScript alert containing `1`.

This confirms that the injected event handler executed successfully.

## 5. Steps to Reproduce

1. Start the local OWASP Juice Shop application.
2. Open the product search route.
3. Supply a crafted HTML payload through the `q` URL parameter.
4. Load the URL in Firefox.
5. Observe the JavaScript alert.

## 6. Security Impact

An attacker who can persuade a victim to open a crafted URL may be able to execute JavaScript within the application's origin.

Potential consequences include:

- Unauthorized actions performed in the victim's authenticated session.
- Manipulation of application content.
- Phishing through modified application interfaces.
- Access to information exposed to scripts in the application context.

Actual impact depends on the application's session architecture, browser protections, and accessible data.

## 7. Root Cause

The application explicitly bypasses Angular's HTML sanitization using:

```javascript
this.sanitizer.bypassSecurityTrustHtml(t)
```

The resulting trusted HTML is inserted into the DOM through `innerHTML`.

The application therefore treats untrusted URL input as trusted HTML.

## 8. Remediation

1. Remove the unnecessary `bypassSecurityTrustHtml()` call.
2. Render search terms as plain text using Angular interpolation.
3. Avoid assigning untrusted values to `innerHTML`.
4. If HTML rendering is genuinely required, sanitize content using an appropriate, maintained HTML sanitizer.
5. Add regression tests using HTML and event-handler payloads.

## 9. Evidence

| Evidence | File |
|---|---|
| JavaScript execution alert | `06-dom-xss-alert.png` |
| Unsafe trust bypass | `06-dom-xss-source.png` |
| `innerHTML` assignment | `06-dom-xss-sink.png` |

## 10. Conclusion

Testing confirmed DOM-based Cross-Site Scripting in the local OWASP Juice Shop product search functionality.

The vulnerability results from trusting user-controlled URL input as HTML and inserting it into the DOM without effective sanitization.
