# TC — Pickup Beat Visit (Web)

**Module:** Beat Visit → Beat Plan → **Pickup**  
**UI refs:** City, Hub, Route Name (may be disabled until cascade), Cluster Name, Client, Executive, Shuttle Type (e.g. Airport Pickup), Visit Frequency, Beat, Week Days, Same As, Visit Slot (V1–V40), Visit1–Visit40 times, Show Beat / Clear / Save, Export to Excel

---

## TC-PK-001 | Verify Pickup tab selection
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | UI / Smoke |
| Preconditions | User logged into Beat Visit |
| Steps | 1. Open Beat Visit<br>2. Click **Pickup** under Beat Plan |
| Expected | Pickup tab is active; Shuttle inactive. Pickup fields available — notably **Shuttle Type** enabled (e.g. Airport Pickup). |
| Actual | |
| Status | |

---

## TC-PK-002 | Verify City and Hub selection for Pickup
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Steps | 1. Select City = Mumbai<br>2. Select Hub = VIDYAVIHAR |
| Expected | Values accepted. Dependent fields (Route/Cluster/Client) remain `--Select--` / disabled until eligible. |
| Actual | |
| Status | |

---

## TC-PK-003 | Verify Executive selection with contact
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Steps | 1. Open Executive dropdown<br>2. Select e.g. Priyanka Kamaraj [9962753714] |
| Expected | Executive name and phone (or ID) display in selection. List filtered by City/Hub if applicable. |
| Actual | |
| Status | |

---

## TC-PK-004 | Verify Shuttle Type = Airport Pickup
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Steps | 1. Open Shuttle Type<br>2. Select **Airport Pickup** (and other types if configured) |
| Expected | Airport Pickup selectable and saved with the beat. Distinct from Shuttle-tab disabled Shuttle Type behavior. |
| Actual | |
| Status | |

---

## TC-PK-005 | Verify Visit Frequency on Pickup
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Set Visit Frequency = 1<br>2. Change to other valid values if available |
| Expected | Frequency persists with plan; invalid values blocked. |
| Actual | |
| Status | |

---

## TC-PK-006 | Verify Beat = Regular on Pickup
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Select Beat = Regular |
| Expected | Value accepted and saved with pickup beat plan. |
| Actual | |
| Status | |

---

## TC-PK-007 | Verify Week Days for Pickup plan
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Steps | 1. Select Week Day = Tue<br>2. Observe Visit Slot status |
| Expected | Single day selected (radio). Slot Available/Alloted states load for Tue pickup plan. |
| Actual | |
| Status | |

---

## TC-PK-008 | Verify Same As for Pickup
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Configure Tue pickup visits<br>2. Check Same As Mon, Wed<br>3. Save |
| Expected | Pickup times/slots copied to checked days. |
| Actual | |
| Status | |

---

## TC-PK-009 | Verify allotted slots shown red for Pickup
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Preconditions | Existing pickup allotments on V1–V10 (example) |
| Steps | 1. Select City, Hub, Executive, Shuttle Type, Week Day<br>2. Observe Visit Slot |
| Expected | Alloted slots red (e.g. V1–V10); Available green (e.g. V11–V40). Matches legend. |
| Actual | |
| Status | |

---

## TC-PK-010 | Verify Show Beat loads existing pickup times
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Preconditions | Saved pickup with times e.g. Visit6=12:55, Visit7=13:00, Visit8=13:05, Visit9=19:35, Visit10=19:40 |
| Steps | 1. Select matching filters<br>2. Click **Show Beat** (or auto-load on filter complete) |
| Expected | Visit fields show saved times for allotted slots; empty for unused visits. |
| Actual | |
| Status | |

---

## TC-PK-011 | Verify chronological visit times for Airport Pickup
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Validation |
| Steps | 1. Enter Visit6=12:55, Visit7=13:00, Visit8=13:05<br>2. Attempt Visit9=12:00 (earlier than prior slot) if sequence rules exist<br>3. Save |
| Expected | Per business rule: either sequential order enforced with error, or any valid HH:mm allowed. Document actual rule. No silent data corruption. |
| Actual | |
| Status | |

---

## TC-PK-012 | Verify Save Pickup beat plan
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Steps | 1. City=Mumbai, Hub=VIDYAVIHAR<br>2. Executive = valid executive<br>3. Shuttle Type = Airport Pickup<br>4. Visit Frequency=1, Beat=Regular, Week Day=Tue<br>5. Allot available slot(s) with times<br>6. Click **Save** |
| Expected | Success confirmation. Data persists after refresh. Slots turn Alloted. Mobile Today Visits eventually reflects plan for that executive/day. |
| Actual | |
| Status | |

---

## TC-PK-013 | Verify Save Pickup without Executive
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Negative |
| Steps | 1. Leave Executive = --SELECT--<br>2. Fill other fields<br>3. Save |
| Expected | Validation error; plan not saved. |
| Actual | |
| Status | |

---

## TC-PK-014 | Verify Save Pickup without Shuttle Type
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Negative |
| Steps | 1. Leave Shuttle Type empty<br>2. Save |
| Expected | Validation error requiring Shuttle Type. |
| Actual | |
| Status | |

---

## TC-PK-015 | Verify Clear on Pickup form
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Fill pickup form and times<br>2. Click **Clear** |
| Expected | All pickup fields and visit times reset. Saved DB records unchanged until a new Save. |
| Actual | |
| Status | |

---

## TC-PK-016 | Verify Route / Cluster / Client behavior on Pickup
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. On Pickup with only City+Hub selected, inspect Route Name, Cluster Name, Client |
| Expected | Per product design: either optional/disabled with `--Select Route--` / `--SELECT--`, or required cascade. Document; Save rules must match UI enablement. |
| Actual | |
| Status | |

---

## TC-PK-017 | Verify Export to Excel for Pickup
| Field | Value |
|-------|-------|
| Priority | P2 |
| Type | Functional |
| Steps | 1. Load pickup beat with times<br>2. Click Export to Excel |
| Expected | Export includes Pickup indicator, Shuttle Type (Airport Pickup), Executive, visit slots/times, week day. |
| Actual | |
| Status | |

---

## TC-PK-018 | Verify editing existing pickup visit time
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Show Beat with Visit7=13:00<br>2. Change to 13:10<br>3. Save<br>4. Reload |
| Expected | Updated time persisted. Mobile/executive view reflects new time after sync. |
| Actual | |
| Status | |

---

## TC-PK-019 | Verify releasing / clearing an allotted pickup slot
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Clear time for an allotted VisitN and Save (or use product “release” action) |
| Expected | Slot returns to Available (green) if product allows release; otherwise controlled delete/update flow with confirmation. |
| Actual | |
| Status | |

---

## TC-PK-020 | Verify multiple Airport Pickup visits same day
| Field | Value |
|-------|-------|
| Priority | P1 |
| Type | Functional |
| Steps | 1. Allot V1–V2 (or V6–V10) with distinct times on same Week Day<br>2. Save |
| Expected | All visits saved; no overwrite of other slots. Executive sees multiple Airport Pickup entries for the day. |
| Actual | |
| Status | |

---

## TC-PK-021 | Verify Visit Frequency > 1 behavior
| Field | Value |
|-------|-------|
| Priority | P2 |
| Type | Functional |
| Steps | 1. Set Visit Frequency to value > 1 if available<br>2. Save and Show Beat |
| Expected | Frequency stored correctly; visit generation / slot rules follow product definition (document actual). |
| Actual | |
| Status | |

---

## TC-PK-022 | Verify Pickup vs Shuttle data isolation
| Field | Value |
|-------|-------|
| Priority | P0 |
| Type | Functional |
| Steps | 1. Save a Shuttle plan for Hub X / Day Y<br>2. Open Pickup for same Hub / Day<br>3. Compare slots |
| Expected | Pickup and Shuttle plans do not overwrite each other unless product explicitly shares slot pool — if shared, allotment conflicts must surface. |
| Actual | |
| Status | |
