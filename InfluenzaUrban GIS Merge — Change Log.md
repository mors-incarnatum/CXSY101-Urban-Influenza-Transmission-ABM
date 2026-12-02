# InfluenzaUrban GIS Merge — Change Log

Dec 3, 2026 · @Michael

## Summary

`InfluenzaUrban.nlogox` now runs the influenza person model on the real Makati road network and the OpenStreetMap clinics, pharmacies and markets from `Testing.nlogox`, replacing the 4-box placeholder grid. The work is on branch `influenza-urban-gis` and is not committed yet.

| File | Change |
| --- | --- |
| `InfluenzaUrban.nlogox` | Rewritten: GIS map, buildings, road routing, daily routine, interventions, outputs, legend, BehaviorSpace experiments |
| `README.md` | How to run (unzip `data.zip` first) |
| `.gitignore` | New: ignores the unzipped `data/` folder |
| `results/` | New: scenario CSVs and `summary.txt` |
| `Testing.nlogox` | Unchanged |

## Before and after

The model went from a single shopping mall on a placeholder grid to a city day on Makati's real streets.

| Aspect | Before (`main`) | Now (`influenza-urban-gis`) |
| --- | --- | --- |
| Setting | Single mall: 33×33 grid, 4 boxes, entry, exit, bathroom | Makati City road network from `roads.shp`; 151×151 world, 1 patch ≈ 40 m |
| Buildings | 4 placeholder stores | 39 clinics, 95 pharmacies, 7 markets from `points.shp` |
| Areas | None | 32 barangay/neighbourhood areas from `places.shp` |
| Time | 1 tick = 1 second | 1 tick = 1 hour, with day and night |
| Movement | Grid path search per trip | Shortest road path to each building; retrace route home |
| Citizen routine | Enter, shop, leave by exit; new arrivals replace them | Live at a home; daytime errands, walks or vaccination; home at night |
| When sick | Seek meds, isolate inside the mall | Go to a pharmacy, then isolate at home |
| Doctors | Patrol inside their box | Stand at a clinic entrance; see up to 3 patients per hour |
| Guards | Send people to a random corridor spot | Fever → nearest open clinic; no mask → go buy one |
| Stock | Not tracked (TODOs) | Meds, masks and vaccines deducted per use; daily restock; clinic closes with no doctor on duty |
| Masks | Every shopper upgraded to surgical | Only mask wearers (`citizen-mask-percent`) buy masks |
| Vaccination | Fixed 10% at start | `vaccine-coverage` slider (% of eligible) |
| Antivirals | Always shorten illness | `antivirals?` switch |
| Ineligible agents | Fixed 10% allergy | `ineligible-percent` slider |
| Mobility | `movement-speed` only | `trip-percent` plus `movement-speed` |
| Infection rule | Within radius; mask, PPE, vaccine, senior and high-risk multipliers | Same multipliers; people at home cannot infect or be infected |
| Default population | 30 citizens, 3 infected | 1,500 citizens, 10 infected |
| Transmission | 65% per second within 4 "m" | 15% per contact-hour within 1.5 patches (≈60 m) |
| Outputs | New infections, purchases, departures | Peak prevalence, peak day, attack rate, infections per area, hardest-hit area, hotspot map |
| Experiments | None | S0–S3 (30 runs each) and V0 zero-infected check |

## Code changes by area

All code is in the Code tab of `InfluenzaUrban.nlogox`. The GIS and location procedures come from `Testing.nlogox`; the health rules come from the original `InfluenzaUrban.nlogox`.

1. **Map (`load-gis`, `keep-largest-road-component`).** Loads `roads.shp`, `points.shp` and `places.shp`, fits the world to the road extent, and marks road patches as walkable. Road fragments not connected to the main network are dropped so every agent can reach every building.
2. **Areas (`assign-areas`).** Each road patch belongs to the nearest `places.shp` point, skipping the city-level "Makati" point. Area populations are kept for placing homes; blank populations count as 5,000.
3. **Buildings (`spawn-locations`).** Testing's hospital, pharmacy and store rules are kept: capacity, meds and PPE offered, stock, restock caps, entrance on the nearest road. `marketplace` was added to the store types because this data has no supermarket or mall points.
4. **Routing (`build-route-fields`, `travel-to`, `go-home-step`).** Setup floods outward along the roads from every building entrance, giving each road patch its step distance to that building. Agents walk downhill on that distance, `movement-speed` patches per hour, and leave breadcrumbs to retrace the way home. This replaced the old per-trip path search, which was too slow on the real map.
5. **Daily routine (`citizen-step`, `plan-trip`).** Homes are road patches chosen by area population. From 07:00 to 21:00 a citizen at home starts a trip with chance `trip-percent` per hour:
   - 58%: an errand at one of the 5 nearest open pharmacies or markets.
   - 40%: a 1–3 hour walk on nearby roads.
   - 2%: a vaccination visit at the nearest open clinic (eligible, unvaccinated only). Everyone heads home at night. Mall entry, exit, bathroom and turnover were removed.
6. **Illness behaviour (`update-health`, `go-seek-meds`, `shop`).** Symptomatic citizens go to the nearest pharmacy or market for medicine, then isolate at home. Medicine is bought only when sick; pharmacy medicine counts as an antiviral only when `antivirals?` is on.
7. **Doctors (`doctor-step`, `consultation`).** Doctors are assigned round-robin to clinics and stand at the entrance. Each hour a doctor sees up to 3 waiting patients: temperature check, mask, treatment for fever, vaccine for those who came for one. Every item is deducted from the clinic's stock.
8. **Guards (`patrol`, `screen-and-redirect`).** Guards patrol within 2 patches of their building's entrance and screen up to 3 citizens per hour. A fever sends the citizen to the nearest open clinic; no mask sends them to buy one and makes them a mask wearer.
9. **Stock and opening (`update-count`, `update-is-open`, `lose-stock`, `restock`).** Testing's procedures, now wired in. Restock is every 24 hours; a clinic with no doctor on duty closes.
10. **Transmission (`spread-infection`, `become-infected`).** Loops over infected agents who are outside instead of every healthy agent, which is much faster. The probability multipliers are unchanged. Each new infection is counted on its patch and its area.
11. **Outputs.** `peak-prevalence`, `peak-day`, `attack-rate`, `infections-by-area`, `top-area`, `top-area-share`, `areas-affected`, `current-day`, `hour-of-day`.
12. **Display (`refresh-display`).** RGB palette with brighter agents and darker buildings; `color-by` modes for disease state, mask and role; people at home hidden; optional infection hotspot map; a watched agent gets a live label.
13. **Bug fixed during testing.** `patrol` read a guard variable inside a patch context. NetLogo's headless BehaviorSpace swallowed the error, so the first test runs never advanced past tick 0.

## Interface

Sliders are read when Setup is pressed; `color-by` and `show-infection-map?` work while the model runs.

| Control | Type | Default | Range | What it does |
| --- | --- | --- | --- | --- |
| `citizen-population` | Slider | 1,500 | 0–2,000 | Citizens created at setup |
| `initial-infected` | Slider | 10 | 0–50 | Seed cases (start incubating, at home) |
| `doctor-population` | Slider | 39 | 0–100 | Doctors, round-robin over clinics |
| `guard-population` | Slider | 10 | 0–100 | Guards, round-robin over all buildings |
| `citizen-mask-percent` | Slider | 20% | 0–100 | Share of citizens who wear and buy masks |
| `vaccine-coverage` | Slider | 10% | 0–100 | Share of eligible citizens vaccinated at start |
| `antivirals?` | Switch | Off | — | Pharmacies and clinics dispense antivirals |
| `ineligible-percent` | Slider | 10% | 0–100 | Share who cannot get vaccines or antivirals |
| `trip-percent` | Slider | 10%/h | 0–50 | Chance per daytime hour of leaving home |
| `movement-speed` | Slider | 6 | 1–20 | Patches walked per hour |
| `radius-setting` | Slider | 1.5 | 0–3 | Contact radius in patches |
| `base-transmission-percent` | Slider | 15%/h | 0–30 | Infection chance per contact-hour |
| `enforcement-radius-setting` | Slider | 2 | 0–5 | Guard screening radius in patches |
| `max-days` | Slider | 120 | 10–365 | Run length limit |
| `show-infection-map?` | Switch | Off | — | Colours roads by infections there |
| `color-by` | Chooser | disease state | disease state, mask, role | What agent colour shows |
| Watch buttons | Buttons | — | — | Watch a guard, a sick person or a citizen; Stop watching |

The other widgets:

- **Monitors:** Day, Hour, Infected now, Prevalence %, Peak prevalence %, Attack rate %, New infections, Purchases, Refusals / redirects, Area with most infections, Out of home, Open hospitals.
- **Plots:** Disease states (healthy, incubating, symptomatic, recovered, in the same colours as the agents) and Prevalence %.
- **Legend:** a colour-coded panel beside the controls, in the right-hand column, explaining people, mask and role colours, building shapes, roads and the infection map.

## Calibration and experiments

H1 and H2 are met and H3 is narrowly missed (+0.89 pp against a 1 pp target).

**Calibration.** At the original defaults (600 citizens, 5 seeds, contact radius 0.5 patches) nobody beyond the seeds got infected. A sweep over population, transmission and radius chose 1,500 citizens, 10 seeds, 15% per contact-hour and a 1.5-patch radius. These values are tuned for a plausible outbreak, not derived from surveillance data.

**Experiments.** Five BehaviorSpace experiments are saved in the model. Each records peak prevalence, peak day, attack rate, total infections, top area, top-area share, areas affected and infections by area.

| Scenario | Settings changed from defaults | Peak prevalence % (mean ± SD) | Attack rate % | Runs died out (<2% infected) |
| --- | --- | --- | --- | --- |
| S0 baseline | None (masks 20%, vaccine 10%, antivirals off, 10% ineligible) | 15.24 ± 5.79 | 17.35 | 2 of 30 |
| S1 low mobility | `trip-percent` 5 | 1.89 ± 1.33 | 2.51 | 18 of 30 |
| S2 combined | Masks 60%, vaccine 40%, antivirals on | 1.39 ± 0.59 | 1.60 | 23 of 30 |
| S3 limited eligibility | S2 plus 40% ineligible | 2.29 ± 1.80 | 2.94 | 17 of 30 |

- **H1 (mobility changes peak by ≥ 1 pp):** met. The difference is 13.4 pp, p < 0.001 (Welch t-test).
- **H2 (combined cuts peak by ≥ 10%):** met. The drop is 91%, p < 0.001.
- **H3 (limited eligibility raises peak by ≥ 1 pp):** narrowly missed. The rise is 0.89 pp, p = 0.014.
- **V0 zero-infected:** 0 infections and the run stops at tick 0. This fills the report's "Zero Input" verification row.

The effects are large because the baseline sits just above the outbreak threshold; most runs in S1–S3 die out on their own. In S0 the most-infected area was San Andres in 26 of 30 runs.

**Stress sweep.** A side test with 4 runs per setting found that more than half the population gets infected at about 50% transmission with normal movement, or about 30% transmission with `trip-percent` at 25. These rates are far above seasonal flu and suit only a worst-case stress row.

## Mismatches with the report and limitations

- **Coordinate system.** The shapefiles are WGS84 latitude/longitude, not projected to EPSG:32651 as section 2.3 suggests, and the map is stretched to fit the world, so distances are approximate.
- **Area outside Makati.** The map extent includes San Andres in Manila (population 133,727, the largest weight). Homes are placed by population, so it dominates infections. Clipping to Makati or not weighting homes by population would change this.
- **Store data.** The extract has no supermarket or mall points, so marketplaces stand in for stores.
- **No household spread.** People at home never infect each other, so outbreaks run only through streets and building entrances.
- **Perfect isolation.** Every symptomatic citizen isolates after one medicine trip, so each outbreak lasts about 2–3 weeks rather than a season.
- **No imported cases.** The model seeds infections once and stops when none remain. That is why a run can end around day 22.
- **Staff never go home.** Doctors and guards stay on duty around the clock unless sick.
- **Calibration.** Transmission, radius and population were tuned, not fitted. Section 4.2 validation still needs DOH or LGU case data.
- **Not yet checked visually:** the legend panel's layout in the NetLogo window.

## How to run

1. Install NetLogo 7.0.4 (`NetLogo-7.0.4-64.msi`).
2. Unzip `data.zip` in the repository folder so `data/roads.shp`, `data/points.shp` and `data/places.shp` exist.
3. Open `InfluenzaUrban.nlogox`, press **Setup** (about 5 seconds while road routes are built), then **Go / Stop**.
4. For the report's scenarios, open Tools → BehaviorSpace and run `S0-baseline`, `S1-low-mobility`, `S2-combined-interventions`, `S3-limited-eligibility` or `V0-zero-infected`.

The saved results for those experiments are in `results/` in the repository, with means, standard deviations and p-values in `results/summary.txt`.
