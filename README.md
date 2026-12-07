# CXSY101-Urban-Influenza-Transmission-ABM

[![Contributors](https://img.shields.io/github/contributors/mors-incarnatum/CXSY101-VirusModel?style=for-the-badge&color=brightgreen)](https://github.com/mors-incarnatum/CXSY101-VirusModel/graphs/contributors)
[![Built with NetLogo 7.0.4](https://img.shields.io/badge/Built%20with-NetLogo%207.0.4-45B29D?style=for-the-badge)](https://www.netlogo.org/)

GIS agent-based model of urban influenza (NetLogo 7.0.4).

- `InfluenzaUrban.nlogox`: main model. The flu model (citizens, doctors, guards, masks, vaccination, antivirals) runs on the GIS road network and the OSM clinics, pharmacies and markets from the Testing model.
- `Testing.nlogox`: standalone GIS and location layer test.

## Running

1. Unzip `data.zip` in this folder so `data/roads.shp`, `data/points.shp` and `data/places.shp` exist (`data/` is git-ignored).
2. Open `InfluenzaUrban.nlogox`, press **Setup** (takes a few seconds), then **Go**.
3. BehaviorSpace experiments `S0-baseline`, `S1-low-mobility`, `S2-combined-interventions`, `S3-limited-eligibility` (30 runs each) and `V0-zero-infected` match the report's scenarios.

See the model's Info tab for details.

## Top Contributors

[![Top GitHub contributors](https://contrib.rocks/image?repo=mors-incarnatum/CXSY101-VirusModel&max=3&columns=3)](https://github.com/mors-incarnatum/CXSY101-VirusModel/graphs/contributors)
