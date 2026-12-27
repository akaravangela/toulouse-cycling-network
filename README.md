# Toulouse Cycling Network

Map of existing and planned cycling infrastructure across Toulouse Métropole, France, with VélôToulouse bike-share stations. Made in QGIS.

![Toulouse Cycling Network](toulouse_cycling_network.png)

## Key figures

| | Segments | Length |
|---|---:|---:|
| In service (`EN SERVICE`) | 6,061 | 846.5 km |
| Planned (`EN PROJET`) | 1,726 | 235.2 km |
| No status (not shown on the map) | 4 | 0.6 km |
| **Total** | **7,791** | **1,082.3 km** |

The map also shows 466 VélôToulouse stations.

> **How to read the lengths:** these are the summed lengths of the mapped line segments. Where the two sides of a street are drawn as separate lines, both are counted, so the totals are not the official length of the network.

### Segments in service, by infrastructure type

| Type | Length (km) |
|---|---:|
| Cycle track (*piste cyclable*) | 326.2 |
| Greenway (*voie verte*) | 318.1 |
| Cycle lane (*bande cyclable*) | 100.7 |
| Shared bus and cycle lane (*couloir bus + vélo*) | 32.1 |
| Road with central lane and cycle margins (*chaussée à voie centrale banalisée*) | 28.4 |
| Contraflow cycle lane (*double sens cyclable, bande*) | 17.8 |
| Cycle street (*vélo rue*) | 4.4 |
| Ramp or stair channel (*rampe, goulotte*) | 0.7 |
| Different type on each side | 18.2 |

Figures are rounded, so they may not add up exactly.

## Data

| Layer | Source | Format |
|---|---|---|
| Cycling infrastructure | [Toulouse Métropole Open Data](https://data.toulouse-metropole.fr) | GeoJSON, EPSG:4326 |
| VélôToulouse stations | [Toulouse Métropole, station locations](https://www.data.gouv.fr/datasets/velotoulouse-localisation-et-caracteristique-des-stations) | GeoJSON, EPSG:4326 |
| Country outlines (locator map) | Natural Earth, 1:10m | Shapefile |
| Basemap | Esri Light Gray (Esri, HERE, Garmin, OpenStreetMap contributors) | XYZ tiles |

Data used in October 2026.

## Method

1. **Reprojection:** converted the cycling layer to Lambert-93 (EPSG:2154) to measure lengths in metres.
2. **Cleaning:** ran *Delete duplicate geometries*, leaving 7,791 segments.
3. **Statistics:** ran *Statistics by categories* on segment length, by status (`statut`) and by infrastructure type on each side of the street (`ame_d`, `ame_g`).
4. **Checking:** found that nearly all segments without an infrastructure type were planned routes, and separated them from the network in service.
5. **Styling:** solid teal for the existing network, dashed orange for planned routes and red points for stations, on a light grey basemap.
6. **Layout:** A4 landscape with a main map at 1:160,000, an inset of central Toulouse at 1:55,000, a locator map, legend, scale bar and key figures. Exported as PNG at 300 dpi.

## Tools

QGIS

## Author

Anna Karavangela, 2026
