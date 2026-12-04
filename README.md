# BOLA — Broken Object Level Authorization

**Application:** OWASP crAPI
**Endpoint:** `/identity/api/v2/vehicle/{vehicleId}/location`
**HTTP Method:** GET
**Vulnerability Class:** Broken Object Level Authorization (BOLA)
**OWASP API Security Top 10:** API1:2023 — Broken Object Level Authorization

## 1. Objective

Determine whether an authenticated user can access another user's vehicle-location
data by substituting a different vehicle UUID in an otherwise valid, authenticated
request.

## 2. Environment

- **Target:** OWASP crAPI, deployed locally via Docker Compose
- **Tooling:** Burp Suite (Proxy, HTTP history, Repeater)
- **Test accounts:**
  - Account A: `testuser`
  - Account B: `accountB`

Both accounts were registered independently, each with their own vehicle added
through the application's normal "Add Vehicle" flow.

## 3. Test Procedure

1. Register and authenticate as Account A.
2. From Account A's dashboard, trigger a vehicle location refresh and capture the
   resulting `GET` request in Burp's HTTP history. Note Account A's vehicle UUID
   in the request path.
3. Register and authenticate as Account B in a separate session. Add a vehicle to
   Account B, then identify Account B's vehicle UUID (e.g. via a Community post
   that discloses it, or directly from Account B's own location request).
4. Return to the captured Account A request and send it to Burp Repeater.
5. In Repeater, replace Account A's vehicle UUID in the request path with
   Account B's UUID, leaving Account A's `Authorization` bearer token unchanged.
6. Send the modified request.
7. Inspect the HTTP status code and response body.

## 4. Observed Result

The modified request, authenticated as Account A but targeting Account B's
vehicle UUID, returned **HTTP 200 OK**.

The JSON response body contained Account B's data, including:

- Vehicle UUID
- Vehicle location (latitude/longitude)
- Account B's name
- Account B's email address

Account A's token was never checked against ownership of the requested vehicle
object — the server returned the data for whichever UUID was supplied.

## 5. Security Impact

An authenticated but otherwise unprivileged user can retrieve another user's
vehicle location and personal account details simply by enumerating or guessing
vehicle UUIDs. This is a direct violation of object-level access control and
could allow:

- Unauthorized disclosure of a user's real-time or historical location
- Exposure of personal data (name, email) tied to another account
- At scale, systematic harvesting of location and identity data for every
  vehicle UUID in the system, since UUIDs alone are not treated as secrets

## 6. Root Cause

The `/identity/api/v2/vehicle/{vehicleId}/location` endpoint authenticates the
requester (verifies the bearer token is valid) but does not authorize the
specific request — it never checks whether the `vehicleId` in the path actually
belongs to the authenticated user before returning data. This is a textbook
BOLA flaw: identity verification and object-level permission checks are being
treated as the same step when they are not.

## 7. Recommended Remediation

- Enforce server-side ownership checks on every object-level request: before
  returning data, verify that `vehicleId` belongs to the user identified by the
  authenticated token.
- Use indirect object references where practical (e.g. map UUIDs to owners in a
  lookup the client cannot manipulate) rather than trusting client-supplied IDs
  outright.
- Return a generic `403 Forbidden` or `404 Not Found` for unauthorized or
  nonexistent object IDs, rather than leaking data.
- Add automated authorization tests (e.g. in CI) that specifically try accessing
  one test user's resources with another test user's token.
- Rate-limit and monitor access patterns to vehicle/location endpoints to catch
  enumeration attempts in production.

## 8. Evidence

| # | Description |
|---|---|
| 1 | Account A's original, successful location request (baseline) |
| 2 | Account B's vehicle UUID, captured independently |
| 3 | Account A's token reused with Account B's UUID in Repeater |
| 4 | HTTP 200 response exposing Account B's location, name, and email |

*(Screenshots redacted of tokens and any production data before publishing.)*

## Conclusion

BOLA was successfully demonstrated against a locally deployed OWASP crAPI
instance, confirming that the vehicle-location endpoint fails to enforce
object-level authorization. This aligns with OWASP's designation of BOLA as
API1:2023, the top risk in the API Security Top 10.

---
*This testing was performed exclusively against a local, intentionally
vulnerable training environment (OWASP crAPI) for educational purposes.*
