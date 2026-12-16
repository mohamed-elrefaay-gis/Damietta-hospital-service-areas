# Hospital Service Areas in Damietta

GIS analysis of hospital service areas in Damietta, Egypt, using QGIS and OpenStreetMap data.

## Method
1. Downloaded hospital locations from OpenStreetMap using the QuickOSM plugin.
2. Reprojected the data to WGS 84 / UTM zone 36N (EPSG:32636) for accurate distance measurement.
3. Created 2 km and 5 km buffers around each hospital.
4. Designed the final map in QGIS Print Layout.

## Result
![Hospital Service Areas](damietta%20hospital%20service.png)

## Data
OpenStreetMap contributors. Hospital coverage in OSM may be incomplete.

## Tools
QGIS, QuickOSM
