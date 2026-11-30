# API Issues: Restful Booker

Found while testing https://restful-booker.herokuapp.com. Each issue is covered by a request in the Postman collection, and its test name starts with the issue id.

---

## API-001: Wrong credentials return 200 OK

| Field | Value |
|---|---|
| Endpoint | `POST /auth` |
| Severity | Medium |
| Type | Wrong status code / security |

**Request:** `{"username": "admin", "password": "wrong-password"}`
**Expected:** `401 Unauthorized`
**Actual:** `200 OK` with body `{"reason": "Bad credentials"}`
**Impact:** Clients and monitoring tools that check status codes treat a failed login as a success. Failed logins are harder to detect and rate-limit.

---

## API-002: Missing required fields return 500 instead of 400

| Field | Value |
|---|---|
| Endpoint | `POST /booking` |
| Severity | Medium |
| Type | Error handling |

**Request:** `{"firstname": "OnlyFirstName"}` (lastname, totalprice, depositpaid and bookingdates missing)
**Expected:** `400 Bad Request` with a message naming the missing fields
**Actual:** `500 Internal Server Error` with no details
**Impact:** API users cannot tell their own mistake from a server failure. Also inconsistent: `PUT /booking/{id}` with the same problem correctly returns `400`.

---

## API-003: Checkout date before checkin date is accepted

| Field | Value |
|---|---|
| Endpoint | `POST /booking` |
| Severity | High |
| Type | Business rule validation |

**Request:** `checkin: 2027-01-10`, `checkout: 2027-01-05`
**Expected:** `400 Bad Request`, booking not created
**Actual:** `200 OK`, booking is saved with an impossible date range
**Impact:** Invalid bookings get into the system and can break billing and room availability.

---

## API-004: Successful delete returns 201 Created

| Field | Value |
|---|---|
| Endpoint | `DELETE /booking/{id}` |
| Severity | Low |
| Type | Wrong status code |

**Expected:** `200 OK` or `204 No Content`
**Actual:** `201 Created`
**Impact:** `201` means a resource was created. Client code that follows HTTP conventions may handle this response wrongly.
