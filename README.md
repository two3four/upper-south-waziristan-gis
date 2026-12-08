# Upper South Waziristan GIS

GIS layers and an interactive web map of **Upper South Waziristan District**, Khyber Pakhtunkhwa, Pakistan.
The data was extracted from OpenStreetMap in December 2026.

## Interactive map

`map/index.html` is a Leaflet web map that opens on Pakistan and lets you click down level by level:

1. **Pakistan**: click **Khyber Pakhtunkhwa**
2. **Khyber Pakhtunkhwa**: click **Upper South Waziristan**
3. **Upper South Waziristan**: tehsils, villages, POIs, roads, rivers, buildings and land use, each with a layer toggle, a legend and feature popups

Use the breadcrumb at the top right to go back a level. You can switch the base map between satellite, topographic and OpenStreetMap.

### Run it locally

The page loads GeoJSON files, so it has to be served over HTTP. Opening the file directly won't work:

```powershell
cd map
python -m http.server 8000
```

Then open <http://localhost:8000>. The base map tiles need an internet connection.

## Shapefiles

The `shapefiles/` folder holds the layers, and `upper_south_waziristan_shapefiles.zip` has the same files in one download. All layers use WGS84 (EPSG:4326) and UTF-8 attributes. Every feature has a `tehsil` field.

| Layer | Type | Features | Notes |
|---|---|---|---|
| `districts` | Polygon | 1 | District boundary, ~2,580 km² |
| `tehsils` | Polygon | 4 | Ladha, Makin, Tiarza, Serwekai |
| `roads` | Line | 675 | ~1,460 km, `highway` = road class |
| `rivers` | Line | 60 | ~460 km, `waterway` = river/stream |
| `places` | Point | 109 | Towns, villages, hamlets |
| `pois` | Point | 165 | Amenities, power towers, peaks, springs, airstrips, mosques, shops… |
| `buildings` | Polygon | 485 | |
| `landuse` | Polygon | 76 | Residential, farmland, forest, cemetery, military |
| `natural` | Polygon | 5 | Wood, scrub, water |
| `other_areas` | Polygon | 6 | Schools, hospital, university, mosque grounds |
| `power_lines` | Line | 2 | |

## Limitations

- OpenStreetMap only has 4 tehsils for this district. Official lists may include others, such as Sararogha and Shaktoi, that OSM doesn't have yet.
- This area is lightly mapped in OSM. Minor roads, buildings and facilities are incomplete.
- Boundaries come from OSM and are not official survey boundaries.

## License and attribution

Data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the
[Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/). If you use or share this data, you must credit OpenStreetMap.
The map uses [Leaflet](https://leafletjs.com) (BSD-2-Clause). Satellite imagery is © Esri.
