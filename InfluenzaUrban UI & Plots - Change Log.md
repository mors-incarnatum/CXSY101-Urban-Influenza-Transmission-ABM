# InfluenzaUrban UI & Plots — Change Log

December 6, 2026 · NetLogo 7.0.4

## Summary

Updated the Interface plots, time-of-day display, and population/staffing slider bounds in `InfluenzaUrbanV5_2.nlogox`. The plot and monitor updates improve live readability and allow switching between epidemiological and intervention views without adding extra charts. The slider updates enable interactive scaling to 2%–10% of Makati City's 2024 PSA resident population (309,770) and full-facility staffing ceilings. All code additions are read-only display routines; agent rules, transmission logic, and RNG behavior remain unchanged.

| File | Change |
| --- | --- |
| `InfluenzaUrbanV5_2.nlogox` | Updated `Disease states` plot, replaced `Prevalence (%)` with multi-view `Comparison view` + `plot-view` chooser, added `Time of day` monitor, and expanded `citizen-population`, `doctor-population`, and `guard-population` slider bounds. |
| `InfluenzaUrban UI & Plots - Change Log.md` | Documented plot, display-only code, monitor, and slider-range updates. |

## Before and after

| Component | Before | After |
| --- | --- | --- |
| Left plot (`Disease states`) | Plotted `Healthy`, `Incubating`, `Symptomatic`, and `Recovered` together; `Healthy` compressed outbreak curves near the bottom. | Removed `Healthy` pen so the Y-axis auto-scales to `Incubating`, `Symptomatic`, and `Recovered`. |
| Right plot | Fixed single-pen `Prevalence (%)` chart. | Renamed to `Comparison view` with a `plot-view` chooser supporting 4 views: `Prevalence & Attack Rate %`, `Daily New Cases`, `Weekly New Cases`, and `Masks & Immunity %`. |
| Time-of-day indicator | Numeric `Hour` monitor only; required checking whether hour fell within 07:00–20:59. | Added `Time of day` monitor displaying `"☀ Day"` or `"☾ Night"` via the existing `daytime?` reporter. |
| `citizen-population` slider | Range `0–2000`, step `10`, default `1500` (~0.48% of Makati). | Range `0–30977` (up to 10% of Makati's 309,770 residents), step `[1 / 5]`, default `6195` (2%, 1:50 scale). |
| `doctor-population` slider | Range `0–100`, step `1`, default `39`. | Range `0–[200 / 160]`, step `1`, default `39` (supports up to 4–5 doctors per mapped clinic and 2% proportional parity). |
| `guard-population` slider | Range `0–100`, step `1`, default `10`. | Range `0–[150 / 141]`, step `1`, default `10` (supports up to 1 guard per mapped facility across 141 locations). |

## Code changes by area

* **Plot history globals (`globals`).** Added read-only history lists and counters (`last-plot-view`, `prev-total-infections`, `day-new-cases`, `week-new-cases`, and `hist-*` lists) so switching `plot-view` mid-run redraws the full run history without data loss.
* **Setup & main loop hooks (`setup`, `go`).** Added `init-plot-history`, `record-plot-history`, and `update-comparison-plot` calls at the end of `setup` and `go` without altering agent execution order or random number draws.
* **Dynamic plotting (`init-plot-history`, `record-plot-history`, `update-comparison-plot`, `redraw-comparison-plot`, `append-comparison-plot`).** Dynamically creates plot pens for the selected `plot-view`, including daily (24-tick) and weekly (168-tick) new-case bar charts for comparison against weekly surveillance curves.

## Interface

| Control / Widget | Type | Details |
| --- | --- | --- |
| `citizen-population` | Slider | Min `0`, Max `30977` (10% of Makati), Step `[1 / 5]`, Default `6195` (2% of Makati). |
| `doctor-population` | Slider | Min `0`, Max `[200 / 160]`, Step `1`, Default `39` (1 per clinic). |
| `guard-population` | Slider | Min `0`, Max `[150 / 141]`, Step `1`, Default `10`. |
| `plot-view` | Chooser | Switches `Comparison view` between `"Prevalence & Attack Rate %"`, `"Daily New Cases"`, `"Weekly New Cases"`, and `"Masks & Immunity %"` live during a run. |
| `Comparison view` | Plot | Replaces `Prevalence (%)`; dynamically renders lines or bars based on `plot-view` with legend enabled (Y-axis updated to `Value (% or Cases)` if applicable). |
| `Disease states` | Plot | Retained `Incubating`, `Symptomatic`, and `Recovered` pens; removed `Healthy`. |
| `Time of day` | Monitor | Displays `"☀ Day"` or `"☾ Night"` via `ifelse-value daytime? [ "☀ Day" ] [ "☾ Night" ]`. |

## Verification & Impact on Experiments

* **Interactive check:** Ran `Setup` and `Go / Stop` in NetLogo 7.0.4, verified all 4 `plot-view` modes redraw cleanly mid-run, confirmed `Time of day` flips at `07:00` and `21:00`, and confirmed the updated population/staff sliders accept exact target values.
* **BehaviorSpace compatibility:** No simulation rules or transmission mechanics were modified. Saved BehaviorSpace experiments (`S0`–`S3`, `V0`) currently retain their explicit constants (`citizen-population = 1500`, `doctor-population = 39`, `guard-population = 10`); update those constants inside BehaviorSpace and log the re-run results if executing new 2% (`6,195`-agent) sweeps.
