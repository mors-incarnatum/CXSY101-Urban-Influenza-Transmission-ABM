# InfluenzaUrban Facility Staffing — Change Log

December 3, 2026 · NetLogo 7.0.4

## Summary

`InfluenzaUrban.nlogox` now requires a hospital or clinic to have an active assigned doctor before it can open. The facility must also be below capacity. Targeted checks examined admission and stock handling alongside the staffing correction.

| File | Change |
| --- | --- |
| `InfluenzaUrban.nlogox` | Corrected the staffing condition in `update-is-open`. |
| `InfluenzaUrban Facility Staffing - Change Log.md` | Recorded the change, test results, and findings from the admission and stock review. |

## Before and after

| Condition | Before | After |
| --- | --- | --- |
| Zero doctors in the model | The staffing fallback let facilities below capacity open. In the audit, all 39 hospitals and clinics opened. | All 39 hospitals and clinics close. |
| Active assigned doctor and available capacity | The hospital opens. | The hospital opens. |
| Only assigned doctor off duty, or facility at capacity | The hospital closes. | The hospital closes. |

## Code changes by area

**Hospital staffing.** `update-is-open` counts doctors assigned to the hospital whose status is other than `off-duty`. The one-line change removes the global zero-doctor exception and uses `active-docs > 0` (line 1014).

**Admission and capacity.** `update-count` counts humans at both the building patch and its road entrance. The hourly schedule refreshes occupancy before agents move. In a controlled same-tick test, two visitors completed shopping at a capacity-one store using the same cached occupancy. With occupancy refreshed to exactly capacity, the next admission attempt was refused. See `go`, `arrive-at`, and `update-count` (lines 494–509, 664–675, and 1003–1019).

**Guard screening.** Source inspection found that guards screen nearby citizens. `arrive-at` checks opening status and occupancy, with no guard-clearance decision in that procedure. This finding is based on source review (lines 664–675 and 951–984).

**Stock handling.** Shopping and the clinic PPE and vaccination procedures delivered available items and deducted one unit in the tested cases. With antivirals off, `give-meds` deducted one hospital medicine unit while the patient's timer and medicine possession stayed the same. The **Purchases** monitor also counts completed shopping visits with zero items acquired (lines 686–703, 897–931, and 1229).

## Interface and experiments

Use the existing `doctor-population` slider and **Open hospitals** monitor to check the change. All five saved BehaviorSpace experiments set `doctor-population` to 39. Verification for this change used controlled facility checks and the bundled zero-infection experiment.

## Verification

Headless checks in NetLogo 7.0.4 used the repository model and bundled GIS data. The facility cases exercised specific procedures without running transmission steps.

| Check | Observed result |
| --- | --- |
| Zero doctors at Setup | **Pass.** 0 of 39 hospitals and clinics open. All 95 pharmacies and 7 stores open. |
| One active assigned doctor, then off duty | **Pass.** The assigned hospital opened while the doctor was active and closed when that doctor went off duty. Returning to active duty reopened it when below capacity. |
| Default staff count | **Pass.** With 39 doctors, all 39 hospitals and clinics opened. |
| Staffed hospital at capacity | **Pass.** The hospital closed with its doctor on duty. |
| Arrival with occupancy refreshed to exactly capacity | **Pass.** Admission was refused. |
| Two same-tick arrivals at a capacity-one store | **Issue confirmed.** Both visits completed, with zero refusals before occupancy was refreshed. |
| Store medicine and PPE | **Pass.** One unit of each was issued to the first shopper. The second shopper received neither item after stock reached zero. Both visits appeared in the shopping counter. |
| Clinic vaccination and PPE | **Pass.** Each service consumed one unit and updated the recipient's state. |
| Hospital medicine with antivirals disabled | **Issue confirmed.** Stock went from one unit to zero. The patient received no stored dose and the recovery timer did not change. |
| `V0-zero-infected` | **Pass.** Stopped at tick 0 with zero total infections, peak prevalence, attack rate, and affected areas. |

## How to run

1. Open `InfluenzaUrban.nlogox` in NetLogo 7.0.4 with the repository GIS data available.
2. Set `doctor-population` to 0 and press **Setup**. The **Open hospitals** monitor should show 0.
3. Set `doctor-population` to 39 and press **Setup** again. With the bundled map, the monitor should show 39.
4. Run **Tools → BehaviorSpace → V0-zero-infected** to verify startup and the zero-infection stop condition.
