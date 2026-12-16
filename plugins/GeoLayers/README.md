# GeoLayers

**Bring a real place into Unreal Engine: buildings, roads, water, terrain and imagery, at true size and in the right place.**

GeoLayers downloads OpenStreetMap data for an area you draw on a map, or imports your own GeoJSON, KML and KMZ files, and builds it in your level as georeferenced geometry. Around that it builds terrain from open elevation data, drapes satellite imagery and maps over it, plants vegetation from land cover, rebuilds the streets as one connected road network, styles features from a spreadsheet, analyses the terrain, prepares roads and buildings for PCG, and bakes everything to static meshes.

It is for architects, urban designers and visualisation artists who need the site around a building quickly, without modelling it by hand.

Version 1.0.0. Unreal Engine 5.5, 5.6, 5.7 and 5.8.

## Key Features

* **Choose an area on a map**: draw a region, search for a place, paste coordinates or use the level camera. Large areas download in pieces, never silently cut short.
* **OpenStreetMap in one press**: buildings, roads, paths, railways, water, green space, land use, barriers and points of interest, each classed and coloured, with real heights where the data has them.
* **Your own files**: GeoJSON, plus the KML and KMZ that Google Earth exports. A Google Earth boundary also becomes the area to download.
* **Terrain**: an Unreal Landscape from open elevation data, with a tile budget and resolution you control and ellipsoidal heights for combining with survey data.
* **Imagery**: drape satellite photographs or maps from the provider you choose, up to four basemaps per terrain, with an overlay such as street names over the photograph.
* **Vegetation from land cover**: plants your mesh where ESA WorldCover says things grow, and never on slopes too steep to hold it.
* **Terrain and models that agree**: fit the models onto the ground, cut level pads and corridors into the ground, or adapt the ground to the models. All undoable.
* **Terrain analysis**: slope, aspect, hillshade, ridges and valleys, elevation with contours, water flow, buildable ground and viewshed, drawn over the ground with a legend that names each method.
* **Streets that connect**: one road network with junctions, curb returns, curbs and texture coordinates in true metres, draped over the terrain.
* **Style from a spreadsheet**: join a CSV and drive height, colour or width from a column, to colour a masterplan by phase or size blocks from a schedule.
* **PCG and baking**: prepare roads and buildings for PCG, then bake to Nanite static meshes, by class, by layer or per feature.

**Not supported:**

* Shapefile, GeoPackage and offline OpenStreetMap extracts (`.osm`, `.pbf`). Export to GeoJSON from QGIS.
* Coordinate systems other than WGS84 for imported files. Reproject them first.
* Roof shapes and facades: buildings are extruded footprints.
* City- or region-scale areas. GeoLayers is built for sites and districts, about 5 km a side per download.

## Data

GeoLayers ships no map data. It fetches it from public services when you use them: OpenStreetMap (ODbL), AWS Terrain Tiles, ESA WorldCover (CC BY 4.0) and the basemap provider you choose. Their credit goes with anything you publish. See [Data sources and licences](Docs/UserGuide.md#data-sources-and-licences).

The map view starts blank on purpose: free map servers forbid plugins from hard-coding them. Pick a provider once in **Setup**.

## Screenshots

![GeoLayers](https://raw.githubusercontent.com/lAvArt/FAB-Plugins-Hub/main/plugins/GeoLayers/Resources/Cover.jpg)

### A real place, built in the editor

![A real place, built in the editor](https://raw.githubusercontent.com/lAvArt/FAB-Plugins-Hub/main/plugins/GeoLayers/Resources/Gallery/geolayers_gallery_01_site.png)

### Choose an area

![Choose an area](https://raw.githubusercontent.com/lAvArt/FAB-Plugins-Hub/main/plugins/GeoLayers/Resources/Gallery/geolayers_gallery_02_region.png)

### Terrain and imagery

![Terrain and imagery](https://raw.githubusercontent.com/lAvArt/FAB-Plugins-Hub/main/plugins/GeoLayers/Resources/Gallery/geolayers_gallery_03_terrain.png)

### Buildings and streets

![Buildings and streets](https://raw.githubusercontent.com/lAvArt/FAB-Plugins-Hub/main/plugins/GeoLayers/Resources/Gallery/geolayers_gallery_04_city.png)

### Terrain analysis: slope

![Terrain analysis: slope](https://raw.githubusercontent.com/lAvArt/FAB-Plugins-Hub/main/plugins/GeoLayers/Resources/Gallery/geolayers_gallery_05_slope.png)

### Elevation and contours

![Elevation and contours](https://raw.githubusercontent.com/lAvArt/FAB-Plugins-Hub/main/plugins/GeoLayers/Resources/Gallery/geolayers_gallery_06_elevation.png)

### Your data, any basemap

![Your data, any basemap](https://raw.githubusercontent.com/lAvArt/FAB-Plugins-Hub/main/plugins/GeoLayers/Resources/Gallery/geolayers_gallery_07_basemaps.png)

### PCG and baking

![PCG and baking](https://raw.githubusercontent.com/lAvArt/FAB-Plugins-Hub/main/plugins/GeoLayers/Resources/Gallery/geolayers_gallery_08_bake.png)

Map data © OpenStreetMap contributors. Imagery: Esri, Maxar, Earthstar Geographics. Elevation: AWS Terrain Tiles.

## Documentation

* [GeoLayers, explained](Docs/HowItWorks.md): what it is and how the pieces fit, in plain language.
* [User Guide](Docs/UserGuide.md): every button and setting.
* [Changelog](CHANGELOG.md)

## Support

Open an issue in this repository: <https://github.com/lAvArt/FAB-Plugins-Hub/issues>.

---
*GeoLayers is made by [lAvArt Studio](https://www.lavartstudio.com).*
