# NJ Air Emissions Atlas: data

Data files behind the AsIAm **NJ Air Emissions Atlas**. Paths are in the map's own projected SVG coordinates (560 × 760, conic conformal centred on 74.5° W).

| File | What it holds |
|---|---|
| `data/atlas.json` | Counties (outline, area, 2020 population), Climate TRACE v5.13 tonnes by county, year and source group for PM2.5, NOx and black carbon, ~869 facilities with yearly tonnes, CDC PLACES adult asthma and COPD (2023), EPA monitor 2025 annual means, and the NJ DEP overburdened-community outline. |
| `data/tracts.json` | 2,175 census tracts (2020): outline, county, population, % people of color, % under 18, land sq mi, major-highway km, occupied homes, residents in overburdened block groups. Field names are in `f`. |
| `data/nj_dep_obc_blockgroups_2020_geoids.json` | 3,733 2020 block-group GEOIDs on NJ DEP's overburdened-community list (read Dec 2026). |
| `site/index.html` | The published atlas page. Data from `data/atlas.json` and `data/tracts.json` is embedded in it (the claude.ai viewer blocks the page from fetching separate files). |
| `data/epa_aqs_2025_nj_monitors.json` | EPA AQS 2025 annual means: PM2.5 (µg/m³) and NO2 (ppb) as `[value, % of samples, meets completeness 1/0]`. |

## Sources
- Climate TRACE emissions inventory v5.13.0, New Jersey (CC BY 4.0).
- U.S. Census Bureau 2020 cartographic boundaries (via Census CitySDK) and us-atlas; 2020 P.L. 94-171 data compiled by AP / Big Local News.
- CDC PLACES County Data, 2025 release (data.cdc.gov `swc5-untb`).
- EPA Air Quality System API, annual summaries 2025.
- NJ DEP, Overburdened Communities under the NJ Environmental Justice Law (ArcGIS FeatureServer layer 19).
- Natural Earth 1:10m roads.
- NJ Department of Health, NJSHAD emergency department data (statewide all-cause visits, 2016–2024), quoted in the page text.
- Health-effects text: EPA PM and NO2 pages; EPA Report to Congress on Black Carbon (2012); WHO ambient air quality fact sheet; Chen et al. (2024), "The role of PM2.5 exposure in lung cancer", EMBO Molecular Medicine, doi:10.1038/s44321-024-00175-2.

## Modeled tract emissions
Not stored; the page computes them: county building emissions × tract share of occupied homes, plus county road emissions × (½ share of residents + ½ share of major-highway km), plus facilities in the tract. Fires and farm soils are not allocated.

- `data/nj_municipal_boundaries_projected.json`: NJ municipal boundaries (NJ Office of GIS, via @njam-data/new-jersey-municipalities), interior borders as one SVG path in the atlas projection, plus label points `[name, x, y, county, sq_miles]` for 565 municipalities.
- `data/nj_major_roads_projected.json`: Natural Earth 1:10m roads near NJ (public domain) as two SVG paths in the atlas projection: `maj` (major highways and beltways) and `sec` (secondary highways).
