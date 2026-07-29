# TC — Shuttle Beat Visit (Web)

**Module:** Beat Visit → Beat Plan → **Shuttle**  
**UI refs:** City, Hub, Route Name, Cluster Name, Client, Executive, Shuttle Type (disabled), Visit Frequency, Beat, Week Days, Same As, Visit Slot (V1–V40), Visit1–Visit40 times, Show Beat / Clear / Save, Export to Excel

---

## TC-SH-001 | Verify Shuttle tab selection
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | UI / Smoke |
| Preconditions | User logged into Beat Visit |
| Steps | 1. Open Beat Visit<br>2. Click **Shuttle** under Beat Plan |
| Expected | Shuttle tab is highlighted/active; Pickup is inactive. Shuttle-specific fields load (Route Name, Cluster Name, Client enabled when cascade allows). |
| Actual | |
| Status | |

---

## TC-SH-002 | Verify City → Hub cascade
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Preconditions | Cities and hubs configured |
| Steps | 1. Select City = Mumbai<br>2. Open Hub dropdown |
| Expected | Hub list shows hubs for Mumbai only (e.g. VIDYAVIHAR). Other cities’ hubs are not listed. |
| Actual | |
| Status | |

---

## TC-SH-003 | Verify Hub → Route Name cascade
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Preconditions | Routes mapped to hub |
| Steps | 1. Select City = Mumbai, Hub = VIDYAVIHAR<br>2. Open Route Name |
| Expected | Routes for selected hub appear (e.g. R1-0001-VIDYAVIHAR). Route Name is enabled. |
| Actual | |
| Status | |

---

## TC-SH-004 | Verify Route → Cluster → Client cascade
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Preconditions | Clusters and clients mapped to route |
| Steps | 1. Select Route Name<br>2. Select Cluster Name (e.g. ANDERHI [E] (W-16D(36))-36)<br>3. Open Client dropdown |
| Expected | Cluster list filtered by route; Client list filtered by cluster (e.g. AASHIRWAD PATHOLOGY LAB [L5032]). Dependent dropdowns enable only after parent selection. |
| Actual | |
| Status | |

---

## TC-SH-005 | Verify Shuttle Type is disabled on Shuttle tab
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | UI |
| Preconditions | Shuttle tab active |
| Steps | 1. Complete City/Hub (and other filters as needed)<br>2. Inspect Shuttle Type field |
| Expected | Shuttle Type remains disabled/read-only on Shuttle plan (not editable like Pickup → Airport Pickup). |
| Actual | |
| Status | |

---

## TC-SH-006 | Verify Visit Frequency default and options
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Open Visit Frequency dropdown |
| Expected | Default is `1` (or configured default). Only valid frequency values are listed; invalid values cannot be typed if control is dropdown-only. |
| Actual | |
| Status | |

---

## TC-SH-007 | Verify Beat type selection
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Open Beat dropdown<br>2. Select Regular (and other types if present) |
| Expected | Beat options load correctly; selected value persists until Clear/Save. |
| Actual | |
| Status | |

---

## TC-SH-008 | Verify Week Days single selection
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Steps | 1. Select Week Day = Mon<br>2. Select Tue |
| Expected | Week Days behave as radio group — only one day selected at a time. Visit slot allotment refreshes for the selected day. |
| Actual | |
| Status | |

---

## TC-SH-009 | Verify Same As multi-select copy days
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Configure visits for Mon<br>2. Check Same As = Tue, Wed<br>3. Save |
| Expected | Plan for Mon is applied to checked Same As days. Unchecked days remain unchanged. |
| Actual | |
| Status | |

---

## TC-SH-010 | Verify Visit Slot legend (Available / Alloted)
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | UI |
| Steps | 1. Load a hub/route with mixed slot status<br>2. Observe V1–V40 colors and legend |
| Expected | Green = Available, Red = Alloted. Legend matches slot colors (e.g. V1–V3 red, V4+ green as per data). |
| Actual | |
| Status | |

---

## TC-SH-011 | Verify selecting an Available visit slot
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Steps | 1. Click an Available (green) slot e.g. V4<br>2. Enter time in corresponding Visit field if required<br>3. Save |
| Expected | Slot becomes selectable/assignable; after save, slot shows as Alloted (red) for that day/route context. |
| Actual | |
| Status | |

---

## TC-SH-012 | Verify selecting an Alloted visit slot is blocked or warns
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Negative |
| Steps | 1. Click an Alloted (red) slot e.g. V1 |
| Expected | System prevents re-allotment or shows clear warning/error. Existing allotment is not overwritten without confirmation (per product rule). |
| Actual | |
| Status | |

---

## TC-SH-013 | Verify Visit1–Visit40 time entry
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Steps | 1. Focus Visit12 (or any VisitN)<br>2. Enter valid time (e.g. 15:30)<br>3. Tab to next field |
| Expected | Time accepts valid HH:mm format; invalid input rejected or corrected. Value retained until Clear/Save. |
| Actual | |
| Status | |

---

## TC-SH-014 | Verify invalid visit time rejected
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Negative |
| Steps | 1. Enter invalid times: `25:00`, `ab:cd`, `99:99`, empty where required |
| Expected | Validation message; Save blocked until corrected. |
| Actual | |
| Status | |

---

## TC-SH-015 | Verify Save Beat Plan — Shuttle success
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Steps | 1. Fill mandatory filters (City, Hub, Route, Cluster, Client, Executive if required)<br>2. Select Week Day<br>3. Allot available slot(s) and enter times<br>4. Click **Save** |
| Expected | Success message. Data persists on reload. Alloted slots turn red. |
| Actual | |
| Status | |

---

## TC-SH-016 | Verify Save without mandatory fields
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Negative |
| Steps | 1. Leave Route/Client/Executive empty as applicable<br>2. Click Save |
| Expected | Clear validation errors for missing mandatory fields; no partial corrupt save. |
| Actual | |
| Status | |

---

## TC-SH-017 | Verify Clear resets form
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Fill filters and visit times<br>2. Click **Clear** |
| Expected | Form resets to defaults (dropdowns to SELECT / empty, week day default, visit times cleared). No unintended DB delete unless confirmed. |
| Actual | |
| Status | |

---

## TC-SH-018 | Verify Show Beat
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Select filters for an existing beat<br>2. Click **Show Beat** |
| Expected | Existing beat plan / visit slots and times load for the selected criteria. |
| Actual | |
| Status | |

---

## TC-SH-019 | Verify Export to Excel
| Field | Value |
|-------|-------|
| Priority | P2 |
| Type | Functional |
| Steps | 1. Load a beat with visit data<br>2. Click **Export to Excel** |
| Expected | Excel/CSV downloads with correct City, Hub, Route, Cluster, Client, slots, times, week day. No blank corrupt file. |
| Actual | |
| Status | |

---

## TC-SH-020 | Verify Executive dropdown on Shuttle
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Open Executive with City/Hub selected |
| Expected | Executives for hub/city listed; `--SELECT--` is default until chosen. Save requires selection if mandatory. |
| Actual | |
| Status | |

---

## TC-SH-021 | Verify slot count V1–V40 grid
| Field | Value |
|-------|-------|
| Priority | P2 |
| Type | UI |
| Steps | 1. Load Visit Slot section |
| Expected | Exactly 40 slots labeled V1–V40 in two rows (V1–V20, V21–V40). Matching Visit1–Visit40 input grid present. |
| Actual | |
| Status | |

---

## TC-SH-022 | Verify changing Week Day reloads slot status
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Select Mon — note allotted slots<br>2. Select Fri |
| Expected | Slot Available/Alloted states refresh for the new day. Visit time fields update to that day’s plan (or empty). |
| Actual | |
| Status | |

---

## TC-SH-023 | Verify concurrent allotment of same available slot
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Negative / Concurrency |
| Steps | 1. User A and User B open same available slot<br>2. Both attempt Save |
| Expected | Only one allotment succeeds; second user gets conflict error. No double booking. |
| Actual | |
| Status | |

---

## TC-SH-024 | Verify switching Shuttle → Pickup preserves or clears correctly
| Field | Value |
|-------|-------|
| Priority | P2 |
| Type | UI |
| Steps | 1. Partially fill Shuttle form<br>2. Click Pickup tab<br>3. Return to Shuttle |
| Expected | Behavior matches product rule (clear pending edits or retain). No mixed Shuttle/Pickup data saved accidentally. |
| Actual | |
| Status | |
