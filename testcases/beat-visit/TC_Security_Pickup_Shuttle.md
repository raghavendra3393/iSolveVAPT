# TC — Security / VAPT (Pickup & Shuttle Beat Visit)

**Target:** Beat Visit web module (Pickup / Shuttle) and related mobile Locations APIs  
**Repo context:** iSolveVAPT — Web Application Security Testing

---

## TC-SEC-001 | Unauthorized access to Beat Visit page
| Field | Value |
|-------|-------|
| Priority | P0 |
| Category | Broken Access Control |
| Steps | 1. Without login, open Beat Visit URL directly<br>2. With low-privilege user lacking Beat Plan permission, open same URL |
| Expected | Redirect to login or 403. No beat data, dropdown master data, or visit times exposed. |
| Actual | |
| Status | |

---

## TC-SEC-002 | IDOR on Show Beat / Save APIs
| Field | Value |
|-------|-------|
| Priority | P0 |
| Category | Broken Access Control / IDOR |
| Steps | 1. Capture Show Beat / Save request (hubId, routeId, clientId, executiveId)<br>2. Replay with another org’s / hub’s IDs while authenticated as User A |
| Expected | Access denied. Cannot read or overwrite another tenant’s / hub’s beat plan. |
| Actual | |
| Status | |

---

## TC-SEC-003 | Privilege escalation — Save as another executive
| Field | Value |
|-------|-------|
| Priority | P0 |
| Category | Broken Access Control |
| Steps | 1. As User A, tamper Save payload executiveId to Executive B<br>2. Submit |
| Expected | Rejected unless User A is authorized to assign that executive. No silent assignment. |
| Actual | |
| Status | |

---

## TC-SEC-004 | Input validation — XSS in visit time / filter params
| Field | Value |
|-------|-------|
| Priority | P0 |
| Category | Injection / XSS |
| Steps | 1. Submit `<script>alert(1)</script>` or `"><img src=x onerror=alert(1)>` in Visit time, Client search, or query params<br>2. Export to Excel and re-open Show Beat |
| Expected | Input sanitized/encoded. No script execution in UI or exported file viewers. |
| Actual | |
| Status | |

---

## TC-SEC-005 | SQL / NoSQL injection on filter dropdowns
| Field | Value |
|-------|-------|
| Priority | P0 |
| Category | Injection |
| Steps | 1. Intercept City/Hub/Route/Cluster/Client API calls<br>2. Inject `' OR '1'='1`, `; DROP TABLE`, Mongo operators as applicable |
| Expected | Parameterized queries; no error-based data leak; no unauthorized rows. |
| Actual | |
| Status | |

---

## TC-SEC-006 | Mass assignment on Save Beat
| Field | Value |
|-------|-------|
| Priority | P1 |
| Category | Mass Assignment |
| Steps | 1. Add unexpected fields to Save JSON (isAdmin, status=approved, slotStatus override for red slots) |
| Expected | Extra fields ignored. Cannot force-allot locked slots or escalate status. |
| Actual | |
| Status | |

---

## TC-SEC-007 | Export to Excel — sensitive data & auth
| Field | Value |
|-------|-------|
| Priority | P1 |
| Category | Information Disclosure |
| Steps | 1. Export without auth token / expired session<br>2. Inspect export for PII (executive phone, client identifiers) and access controls |
| Expected | Unauthenticated export blocked. Authorized export limited to user’s scope; minimize PII per policy. |
| Actual | |
| Status | |

---

## TC-SEC-008 | CSRF on Save / Clear
| Field | Value |
|-------|-------|
| Priority | P1 |
| Category | CSRF |
| Steps | 1. From attacker origin, forge Save/Clear POST without valid CSRF token / SameSite cookie protections |
| Expected | Request rejected. State-changing APIs require CSRF defense or equivalent. |
| Actual | |
| Status | |

---

## TC-SEC-009 | Rate limiting on Save / Show Beat
| Field | Value |
|-------|-------|
| Priority | P2 |
| Category | Availability |
| Steps | 1. Burst Save/Show Beat requests |
| Expected | Rate limit / backoff; service remains available; no unrestricted write amplification. |
| Actual | |
| Status | |

---

## TC-SEC-010 | Mobile API — Today Visits authorization
| Field | Value |
|-------|-------|
| Priority | P0 |
| Category | Broken Access Control |
| Steps | 1. Capture Today Visits API for Executive A<br>2. Change executive/user id in path/body/token claims to B |
| Expected | Only visits for authenticated executive returned. |
| Actual | |
| Status | |

---

## TC-SEC-011 | Mobile REACHED replay / tampering
| Field | Value |
|-------|-------|
| Priority | P1 |
| Category | Integrity |
| Steps | 1. Replay REACHED for another visitId<br>2. Submit REACHED with future/past spoofed timestamp |
| Expected | Server validates visit ownership and business rules; rejects unauthorized or inconsistent updates. |
| Actual | |
| Status | |

---

## TC-SEC-012 | Session fixation / logout after Clear-Save
| Field | Value |
|-------|-------|
| Priority | P2 |
| Category | Session Management |
| Steps | 1. Complete Pickup/Shuttle Save<br>2. Logout<br>3. Use Back button / cached pages |
| Expected | No authenticated Beat Visit content after logout; cache-control appropriate for sensitive pages. |
| Actual | |
| Status | |

---

## TC-SEC-013 | Insecure direct object — Visit Slot allotment race
| Field | Value |
|-------|-------|
| Priority | P1 |
| Category | Business Logic |
| Steps | 1. Two sessions allot same Available slot simultaneously |
| Expected | Atomic allotment; one success, one failure. No double-booked slot in DB. |
| Actual | |
| Status | |

---

## TC-SEC-014 | HTTPS / transport security
| Field | Value |
|-------|-------|
| Priority | P0 |
| Category | Transport |
| Steps | 1. Access Beat Visit and mobile APIs over HTTP<br>2. Check HSTS, cookie Secure/HttpOnly/SameSite |
| Expected | HTTPS enforced; cookies flagged Secure & HttpOnly; no credentials in query strings. |
| Actual | |
| Status | |

---

## TC-SEC-015 | Error message information disclosure
| Field | Value |
|-------|-------|
| Priority | P2 |
| Category | Information Disclosure |
| Steps | 1. Trigger 500 via malformed Save payload<br>2. Inspect response |
| Expected | Generic error to client; no stack traces, SQL, or internal paths. |
| Actual | |
| Status | |
