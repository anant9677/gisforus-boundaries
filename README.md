# GIS4US boundaries

On-demand administrative boundaries (district / tehsil / village) for GIS4US Field,
served per-file via jsDelivr. State (ADM1) and country (ADM0) layers ship inside the app;
this repo holds the deeper levels fetched on demand and cached on device.

## Coverage
28 Indian states / UTs, down to village level where available.
ADM2 = district · ADM3 = sub-district/tehsil · ADM4 = village.

## Layout
```
IN/<STATE>/adm2.geojson            # districts
IN/<STATE>/adm3.geojson            # tehsils (whole state)
IN/<STATE>/adm4/<district>.geojson # villages, one file per district
```
Feature id scheme: `A2:IN:<ST>:<district>`, `A3:IN:<ST>:<district>:<tehsil>`,
`A4:IN:<ST>:<district>:<tehsil>:<village-code>`; each carries `name`, `name_hi`, `parent`.
Villages (ADM4) are scoped to their tehsil.

## Sources & licences
- **All states except Sikkim** — Local Government Directory (LGD) village boundaries,
  2024 snapshot, via the `ramSeraph/indian_admin_boundaries` project (bharatlas.com).
  Licence: **CC0-1.0** (public domain). Boundaries originate from NIC Bharatmaps.
- **Sikkim** — DataMeet `indian_village_boundaries` (Census 2011). Licence: **ODbL**.

Geometry simplified (~33 m tolerance) for mobile delivery.
Not an authoritative source for official political boundaries of India.
