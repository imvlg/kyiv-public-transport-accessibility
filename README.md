# Kyiv public transport accessibility map

An interactive web map showing the walking accessibility of public transport
stops for residential buildings in Kyiv. Each building is classified by its
network distance to the nearest stop, and routes (isochrones) are drawn from
stops to the buildings within walking range.

🔗 **[Map](https://imvlg.github.io/kyiv-public-transport-accessibility/)**

![Map screenshot](screenshot.jpg)

## About

This project analyses how well Kyiv's residential areas are served by public
transport. For every building, the network distance (along actual streets,
not straight-line) to the nearest stop is calculated, and the building is
assigned to an accessibility zone.

## Accessibility zones

| Colour | Distance to nearest stop |
|--------|--------------------------|
| 🟢 Green | up to 500 m |
| 🟡 Yellow | 500–700 m |
| 🟠 Orange | 700–1000 m |
| 🔴 Red | over 1000 m |

## Methodology

- **Data source:** OpenStreetMap (buildings, transport stops, street network).
- **Accessibility computation:** network-based routing from stops to buildings
  in QGIS using [QNEAT3 and Service Area].
- **Classification:** buildings grouped into distance zones and styled in QGIS.
- **Publishing:** building zones exported as raster tiles; stops and routes
  exported as GeoJSON.
