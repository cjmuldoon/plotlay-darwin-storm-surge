# How many Darwin homes sit in a 1 in 100 year storm tide, with 2100 sea levels?

**895 of Greater Darwin's 58,605 homes** (1.5%) counted at the 2021 Census
sit inside the land the Northern Territory Government maps for a 1 in 100 year storm tide in a **2100 climate**: mean
sea level 0.80 m higher than the nominal 1990 level, and stronger cyclones. Out to the 1 in 1,000 year storm tide, the
count is 2,052 (3.5%).

Two suburbs hold 57% of the homes in the 1 in 100 year zone: Coconut Grove and Nightcliff, on
the low ground of Darwin's northern coast. In Coconut Grove it is about one home in five.

This is a 2100 scenario, not a map of today's risk. No present-day layer is published with the mapping.

Made with [Plotlay](https://www.getplotlay.com/showcase/darwin-storm-surge/): open the
[interactive map](https://app.plotlay.io/?example=darwin-storm-surge&as=client) (no account needed).

![Homes in the 1 in 100 year storm tide zone, 2100 climate, by suburb](visuals/msub_16x9.png)

## What the numbers are

- **The zones** are the NT Government's Darwin Region Storm Surge mapping: the High Resolution Storm Tide and Climate
  Change Impacts Study (Systems Engineering Australia, 2010) for a 2100 climate (mean sea level +0.80 m, cyclones 20%
  more intense and 10% less frequent), mapped by GHD in 2013 on a 5 m elevation model at 1:25,000. Cut here to land
  and to Greater Darwin: 357.1 km² in the 1 in 100 year zone, 407.9 km² out to 1 in 1,000.
- **Homes** are the dwellings in the ABS mesh block counts of the 2021 Census. The ABS adjusts small counts slightly to
  protect privacy.
- **Greater Darwin** is the ABS capital city area (GCCSA 7GDAR): 1,904 mesh blocks.
- **In a zone**: each mesh block's homes are split by the share of its G-NAF address points (August 2026) inside the
  zone. A mesh block with no address point uses the share of its area.
- **Not advice about any property.** Floor heights, buildings and defences are not in this data. A home near a zone's
  edge can fall either side of it at the mapping's scale.

## By suburb (the ten with the most in the 1 in 100 year zone)

| Suburb | Homes, 2021 | 1 in 100 years | Out to 1 in 1,000 years | Share in 1 in 100 |
|---|---:|---:|---:|---:|
| Coconut Grove | 1,466 | 306 | 470 | 20.9% |
| Nightcliff | 1,815 | 208 | 419 | 11.5% |
| Stuart Park | 1,996 | 95 | 354 | 4.8% |
| Rapid Creek | 1,529 | 44 | 179 | 2.9% |
| Darwin City | 4,238 | 95 | 129 | 2.2% |
| Ludmilla | 660 | 27 | 116 | 4.1% |
| Fannie Bay | 1,308 | 64 | 116 | 4.9% |
| Millner | 1,136 | 25 | 113 | 2.2% |

## By council

| Council | 1 in 100 years | Out to 1 in 1,000 years |
|---|---:|---:|
| Darwin | 789 | 1,885 |
| Darwin Waterfront Precinct | 92 | 122 |
| Litchfield | 12 | 31 |
| Palmerston | 2 | 12 |
| Unincorporated NT | 0 | 2 |

## What is here

| Path | What |
|---|---|
| `data/tables/mesh_blocks.csv` | Every Greater Darwin mesh block (2021): homes and residents, address points in each zone, the share used, homes and residents in each zone |
| `data/tables/suburbs.csv` | The same summed by ABS suburb (SAL 2021) |
| `data/tables/summary.json` | The totals quoted here and on the showcase page |
| `data/geometry/suburbs.*` | Suburbs as exported from Plotlay (GeoJSON, TopoJSON for Power BI's Shape Map, CSV with WKT for Azure Maps) |
| `data/geometry/storm_tide_zones_2100_simplified_5m.geojson` | The two zones cut to land and Greater Darwin, simplified by 5 m (the 1 in 1,000 year shape is the land beyond the 1 in 100 year zone) |
| `python/darwin_storm_surge.ipynb` | A notebook that reads `data/` and works out every number again |
| `visuals/` | The charts and map pictures, made in Plotlay |

## Method

1. ABS mesh blocks (ASGS Edition 3) in Greater Darwin with their 2021 dwelling and resident counts.
2. The NT Government's 1 in 100 year (`dwn_2100_100`) and 1 in 1,000 year (`dwn_2100_1000`) storm tide outlines, made
   valid, cut to land with the study's boundary and to Greater Darwin.
3. G-NAF principal address points in Greater Darwin (74,917; 1,139 inside the 1 in 100
   year zone, 2,619 out to 1 in 1,000) counted in each mesh block.
4. Homes in a zone in a mesh block = its dwellings x its share of address points inside. Summed by suburb and council.
5. In Plotlay: the ABS suburbs within Greater Darwin loaded as a data layer, the table linked by ABS code, the zones
   taken from the file and coloured by zone, then the charts, map pictures and a one-page brief.

## Sources and licences

- **Storm tide zones**: Darwin Region Storm Surge mapping, Northern Territory Government
  ([data.nt.gov.au](https://data.nt.gov.au/dataset/darwin-region-storm-surge-mapping)), CC BY 4.0. Supplied by the
  Department of Environment and Natural Resources. Copyright Northern Territory Government.
- **Homes and boundaries**: ABS Census of Population and Housing 2021 mesh block counts and ASGS Edition 3 (2021), CC BY
  4.0; based on ABS data.
- **Address points**: incorporates or developed using G-NAF © Geoscape Australia licensed by the Commonwealth of
  Australia under the [Open G-NAF End User Licence Agreement](https://data.gov.au/dataset/geocoded-national-address-file-g-naf).
  No list of addresses is published here: the mesh block table keeps only counts.
- **Changes**: zones cut to land and Greater Darwin and simplified; counts split in and out of each zone and summed by
  suburb and council by us.
- Map pictures: Plotlay's Quiet base map, © OpenStreetMap contributors (ODbL), tiles Protomaps. Nothing in `data/`
  comes from OpenStreetMap.

Our tables and shapes are CC BY 4.0 and the code is MIT (see `LICENSE`). Independent work using open data, not endorsed
by the NT Government, the ABS or Geoscape.
