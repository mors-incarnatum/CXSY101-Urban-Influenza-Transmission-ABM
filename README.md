# CXSY101-VirusModel

GIS agent-based model of urban influenza (NetLogo 7.0.4).

- `InfluenzaUrban.nlogox`: main model. The flu model (citizens, doctors, guards, masks, vaccination, antivirals) runs on the GIS road network and the OSM clinics, pharmacies and markets from the Testing model.
- `Testing.nlogox`: standalone GIS and location layer test.

## Running

1. Unzip `data.zip` in this folder so `data/roads.shp`, `data/points.shp` and `data/places.shp` exist (`data/` is git-ignored).
2. Open `InfluenzaUrban.nlogox`, press **Setup** (takes a few seconds), then **Go**.
3. BehaviorSpace experiments `S0-baseline`, `S1-low-mobility`, `S2-combined-interventions`, `S3-limited-eligibility` (30 runs each) and `V0-zero-infected` match the report's scenarios.

See the model's Info tab for details.
