# TC — Mobile Locations / Today Visits (Pickup & Shuttle context)

**Module:** Mobile app → **Locations** → Today Visits / Others / New Task  
**UI refs:** SCAN QR CODE, visit cards (Airport Pickup, lab clients), REACHED, Location Verified, Invoice, B2B, slot+time (V1-12:55)

---

## TC-MOB-001 | Verify Today Visits lists Airport Pickup from Pickup beat
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | End-to-end |
| Preconditions | Pickup beat saved: Airport Pickup for executive, times e.g. V1=12:55, V2=13:00 |
| Steps | 1. Login as assigned executive<br>2. Open Locations → Today Visits |
| Expected | Cards show **Airport Pickup** with correct slot-time (V1-12:55, V2-13:00). Order matches planned sequence. |
| Actual | |
| Status | |

---

## TC-MOB-002 | Verify lab / shuttle client visits appear
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | End-to-end |
| Preconditions | Shuttle (or related) beat with client e.g. AL KHIDMAT DIAGNOSTIC CENTER, slots V4-15:55, V5-16:00 |
| Steps | 1. Open Today Visits |
| Expected | Client name, lab code (LAB017429), B2B tag, slot-time, Invoice indicator shown as designed. |
| Actual | |
| Status | |

---

## TC-MOB-003 | Verify REACHED action on Airport Pickup
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Steps | 1. On Airport Pickup card, tap **REACHED** |
| Expected | Status updates to reached; button state changes (disabled/green). Syncs to backend. |
| Actual | |
| Status | |

---

## TC-MOB-004 | Verify Location Verified indicator
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Complete location verification for a visit (QR / geo per product)<br>2. Observe card |
| Expected | **Location Verified** (green check) appears only after successful verification. |
| Actual | |
| Status | |

---

## TC-MOB-005 | Verify SCAN QR CODE entry
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Tap SCAN QR CODE<br>2. Scan valid visit/location QR |
| Expected | Correct visit/location opens or verifies. Invalid QR shows error. |
| Actual | |
| Status | |

---

## TC-MOB-006 | Verify tab switch Today Visits / Others / New Task
| Field | Value |
|-------|-------|
| Priority | P2 |
| Type | UI |
| Steps | 1. Switch between Today Visits, Others, New Task |
| Expected | Active tab highlighted; content switches without crash. Today Visits shows only today’s planned visits. |
| Actual | |
| Status | |

---

## TC-MOB-007 | Verify visit not shown for unassigned executive
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Negative / Security |
| Steps | 1. Login as Executive B<br>2. Open Today Visits when plan assigned only to Executive A |
| Expected | Executive A’s Airport Pickup / client visits are **not** visible to B. |
| Actual | |
| Status | |

---

## TC-MOB-008 | Verify time update from web reflects on mobile
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Integration |
| Steps | 1. On web Pickup, change V2 from 13:00 to 13:15 and Save<br>2. Refresh/sync mobile Today Visits |
| Expected | Card shows V2-13:15 after sync (document sync delay if any). |
| Actual | |
| Status | |

---

## TC-MOB-009 | Verify D-TRF and Invoice metadata on client visit
| Field | Value |
|-------|-------|
| Priority | P2 |
| Type | UI |
| Steps | 1. Open a diagnostic center visit card |
| Expected | Invoice icon/label and D-TRF count display correctly (e.g. D-TRF : 0). No wrong client data. |
| Actual | |
| Status | |

---

## TC-MOB-010 | Verify offline / poor network behavior
| Field | Value |
|-------|-------|
| Priority | P2 |
| Type | Edge |
| Steps | 1. Enable airplane mode<br>2. Tap REACHED<br>3. Restore network |
| Expected | Graceful offline queue or clear error; no duplicate reach events after sync. |
| Actual | |
| Status | |
