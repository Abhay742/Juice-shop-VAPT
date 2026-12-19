# Finding 05: SQL Injection in Product Search with Database Error Disclosure

## 1. Summary

The product search functionality is vulnerable to SQL Injection because user-controlled search input is directly concatenated into a SQL query without parameterization.

A controlled malformed input caused the application to return an HTTP 500 response containing an SQLite syntax error. This confirms that user input can interfere with the SQL statement and that database error details are exposed to the client.

## 2. Vulnerability Details

| Field | Details |
|---|---|
| Vulnerability | SQL Injection |
| Affected Endpoint | `GET /rest/products/search` |
| Vulnerable Parameter | `q` |
| HTTP Method | GET |
| Database | SQLite |
| OWASP Category | A03:2021 – Injection |
| CWE | CWE-89 – Improper Neutralization of Special Elements used in an SQL Command |
| Additional Weakness | CWE-209 – Generation of Error Message Containing Sensitive Information |
| Severity | High (Provisional) |
| Environment | Local OWASP Juice Shop lab |

## 3. Proof of Concept

### Baseline Request

A normal search request was submitted:

```http
GET /rest/products/search?q=apple HTTP/1.1
Host: 127.0.0.1:3000
```

**Observed Result:** HTTP 200 OK with matching product records.

### Single-Quote Test

The following input was tested:

```http
GET /rest/products/search?q=%27 HTTP/1.1
```

**Observed Result:** HTTP 200 OK with an empty result set. No SQL error was returned.

### Malformed SQL Input

The following controlled input was tested:

```http
GET /rest/products/search?q=%27%29 HTTP/1.1
Host: 127.0.0.1:3000
```

The URL-encoded value `%27%29` represents `')`.

**Observed Result:** HTTP 500 Internal Server Error.

The response disclosed:

```text
SQLITE_ERROR: near ")": syntax error
```

This demonstrates that the supplied input interfered with SQL syntax and that database error information was returned to the client.

## 4. Evidence

Screenshot:

- `sqli-search-error-response.png`

The screenshot captures the malformed search request and the resulting SQLite error response in Burp Suite Repeater.

## 5. Technical Analysis

Source code was reviewed in:

`~/juice-shop-build/routes/search.js`

The vulnerable implementation:

```javascript
function searchProducts() {
    return (req, res, next) => {
        let criteria = req.query.q === 'undefined' ? '' : req.query.q ?? '';
        criteria = (criteria.length <= 200) ? criteria : criteria.substring(0, 200);

        models.sequelize.query(
            `SELECT * FROM Products WHERE ((name LIKE '%${criteria}%' OR description LIKE '%${criteria}%') AND deletedAt IS NULL) ORDER BY name`
        )
```

The application inserts the user-controlled `criteria` value directly into the SQL query using JavaScript template interpolation.

The 200-character restriction does not prevent SQL injection because it limits input length without neutralizing SQL syntax.

The error-handling code is:

```javascript
}).catch((error) => {
    next(error.parent);
});
```

This forwards the database error to Express error-handling middleware. The observed HTTP response demonstrates that the SQLite error details are exposed to the client.

## 6. Root Cause

The primary root cause is unsafe SQL query construction.

User-controlled input is concatenated directly into a SQL statement rather than passed through parameterized query bindings.

The application also exposes database error details in its HTTP response, providing information about the underlying database implementation.

## 7. Security Impact

An attacker able to access the product search endpoint may be able to manipulate the SQL query through crafted search input.

Potential consequences, depending on database behavior and application permissions, include:

- Unauthorized access to database records.
- Exposure of sensitive application data.
- Manipulation of database query logic.
- Disclosure of database implementation details through error messages.

Data extraction or modification through this particular endpoint was not independently demonstrated during this assessment.

## 8. Remediation

### Use Parameterized Queries

Replace direct string interpolation with parameterized SQL.

For example:

```javascript
models.sequelize.query(
    `SELECT * FROM Products
     WHERE ((name LIKE :search OR description LIKE :search)
     AND deletedAt IS NULL)
     ORDER BY name`,
    {
        replacements: {
            search: `%${criteria}%`
        }
    }
);
```

This ensures that the search value is treated as data rather than executable SQL syntax.

### Additional Recommendations

- Avoid exposing raw database errors to clients.
- Return generic error messages to users.
- Log detailed database errors securely on the server.
- Validate and constrain search input appropriately.
- Review other SQL queries for unsafe string interpolation.
- Apply least-privilege permissions to database access.

## 9. Testing Limitations

- Testing was performed exclusively against a local OWASP Juice Shop instance.
- SQL syntax interference and database error disclosure were demonstrated.
- No database extraction or modification was demonstrated through this endpoint.
- No production or third-party systems were tested.
- Severity is provisional and should be reassessed based on the application's deployment and demonstrated impact.

## 10. Conclusion

The product search endpoint contains an SQL Injection vulnerability caused by direct interpolation of user-controlled input into a SQL query.

A controlled malformed input produced an HTTP 500 response containing an SQLite syntax error. Source-code analysis independently confirmed the unsafe query construction.

Parameterized queries and safe error handling are required to remediate the issue.

**Status:** Confirmed in local lab; remediation not performed.
