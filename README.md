# WorldDrive

A free, responsive world exploration and road-trip map built with Leaflet and OpenStreetMap data.

## Features
- Interactive world map with street, satellite and terrain layers
- Search for countries, cities and places
- Click the map to inspect nearby place details
- Browser geolocation, only after user permission
- Driving route estimates through OSRM where connected road networks exist
- Street-level Google Maps panorama handoff where coverage is available
- Responsive layout, no account or API key required

## Run locally
Open `index.html` in a browser, or serve this directory with any static web server.

## Deploy on Render
Create a Static Site connected to this repository. Build command can be empty (or `echo static`). Publish directory: `.`.

## Data and limitations
Map data © OpenStreetMap contributors. Search uses the public Nominatim service; routing uses the public OSRM demo server; satellite tiles use Esri World Imagery; terrain uses OpenTopoMap; street-level panoramas hand off to Google Maps. These public services have independent coverage, rate limits, availability and terms. This project does not bundle every road, image or street panorama offline. Driving routes cannot cross oceans and may not be available for all borders or regions. Always verify current road conditions, permits, tolls and local laws.
