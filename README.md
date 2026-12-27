# Natural Hazard Risk in Tennessee

An interactive web map of FEMA's National Risk Index for every census tract in Tennessee, with the 2016 Chimney Tops 2 fire and the 2024 Hurricane Helene flooding as context.

**Live site:** https://seafoodorange.github.io/tennessee-hazard-risk/

![Preview of the site](images/preview.png)

## What it does

- Colors each census tract by its FEMA rating for overall risk, expected annual loss, social vulnerability, community resilience, or a single hazard type.
- Focuses on the counties affected by Hurricane Helene (2024) or the Chimney Tops 2 fire (2016) and compares their ratings with the whole state.
- Highlights tracts rated high for risk and low for community resilience.
- Shows a popup with each tract's ratings, including one for every hazard type.
- Shares the current view as a link, and downloads it as an image with a title, legend, north arrow and the clicked tract's ratings.
- Lists only the hazards that have ratings in Tennessee, checked against the live data when the page loads.
- Opens on satellite imagery with labels, with search, measurement tools, a layer list and a basemap gallery.
- Switches between dark and light modes with a sun/moon button, following the device's setting by default. The map's own controls switch with it.
- Adapts to phones: a collapsible menu, a legend and tool help that start closed, and downloaded images whose caption fits the screen width.
- Describes the current map view in text for screen readers.

## Built with

- HTML, CSS and JavaScript, with no framework
- [ArcGIS Maps SDK for JavaScript 5.1](https://developers.arcgis.com/javascript/latest/) (map components)
- Hosted on GitHub Pages

## Files

| File | Purpose |
|---|---|
| `index.html` | Page content and the map |
| `css/styles.css` | Layout, colors and themes |
| `js/site.js` | Dark/light mode, the mobile menu, and opening the legend and tool help on wide screens |
| `js/main.js` | Map layer, rendering, queries, popups, sharing and image download |
| `images/` | Disaster photos, top-of-page photo, favicon and link-preview image |
| `README.md` | This file |

## Data

Federal Emergency Management Agency (FEMA), *National Risk Index Census Tracts*, data version December 2025 (1.20.0), ArcGIS Living Atlas of the World. The layer is loaded live from ArcGIS Online.

This product uses the Federal Emergency Management Agency's National Risk Index dataset API or downloadable datasets but is not endorsed by FEMA. The Federal Government or FEMA cannot vouch for the data or analyses derived from these data after the data have been retrieved from the Agency's website(s).

The full list of sources, and the limitations of the data, are on the site.

## About

Created by Logan Dixon as the final project for GISC-2338, Web Map Development, December 2026.
