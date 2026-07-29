# Beat Visit — Pickup & Shuttle Test Cases

Test suite for the **Beat Plan / Beat Visit** module covering **Pickup** and **Shuttle** workflows (web admin) and related mobile **Locations / Today Visits** verification.

## Scope

| Area | Covered |
|------|---------|
| Beat Visit — Shuttle tab | Filters, visit slots, save/clear/show beat, export |
| Beat Visit — Pickup tab | Executive, shuttle type, visit times, cascade filters |
| Mobile Locations app | Today Visits display for Airport Pickup & lab visits |
| Security (VAPT) | Auth, input validation, privilege, data exposure |

## Documents

| File | Description |
|------|-------------|
| [TC_Shuttle_Beat_Visit.md](./TC_Shuttle_Beat_Visit.md) | Functional test cases — Shuttle |
| [TC_Pickup_Beat_Visit.md](./TC_Pickup_Beat_Visit.md) | Functional test cases — Pickup |
| [TC_Mobile_Today_Visits.md](./TC_Mobile_Today_Visits.md) | Mobile app — Today Visits / Locations |
| [TC_Security_Pickup_Shuttle.md](./TC_Security_Pickup_Shuttle.md) | Security / VAPT test cases |

## Prerequisites (common)

- Valid web admin credentials with Beat Visit access
- Master data seeded: City, Hub, Route, Cluster, Client, Executive
- At least one hub with both allotted and available visit slots (V1–V40)
- Mobile field-executive app installed and logged in as assigned executive
- Test environment URL and build version recorded in the execution sheet

## Legend

| Status | Meaning |
|--------|---------|
| Pass | Expected result observed |
| Fail | Deviation from expected |
| Blocked | Cannot execute (dependency / env) |
| N/A | Not applicable for this build |

## Priority

| Code | Meaning |
|------|---------|
| P0 | Critical — blocker for release |
| P1 | High — core happy path |
| P2 | Medium — alternate / edge |
| P3 | Low — cosmetic / nice-to-have |
