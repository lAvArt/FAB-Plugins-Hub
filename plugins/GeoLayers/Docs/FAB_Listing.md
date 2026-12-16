# FAB Listing Details

Version 1.0.0. Unreal Engine 5.5, 5.6, 5.7 and 5.8.

## Short Description

Bring a real place into Unreal Engine: OpenStreetMap buildings, roads and water, terrain from open elevation data, draped imagery, vegetation, terrain analysis and a connected road network, georeferenced and at true size.

## Long Description

**GeoLayers** builds the real world around your project. Draw an area on a map, press one button, and the buildings, roads, paths, railways, water, parks and land use that are there arrive in your level as 3D geometry: correctly placed relative to one another, at true size, classed and coloured. Build the ground underneath from open elevation data, drape a satellite photograph or a map over it, and plant trees where the land-cover maps say there are woods.

It is made for architects, urban designers and visualisation artists who need site context fast, without modelling it by hand.

### Key Features

* **Choose an area**: draw a region on the map, search for a place, paste coordinates, or use the level camera. Saved regions can be exported to and imported from GeoJSON and KML.
* **OpenStreetMap download**: buildings, roads, paths, railways, water, waterways, green space, bare ground, barriers, land use and points of interest. Real heights where the data has them, sensible defaults where it does not. Large areas download in paced pieces and are never silently cut short.
* **Your own files**: GeoJSON, and the KML and KMZ that Google Earth exports. A Google Earth boundary becomes the area to download.
* **Terrain**: an Unreal Landscape from open elevation data, with a tile budget and a resolution you set, and ellipsoidal heights for combining with GNSS or RTK survey data.
* **Drape imagery**: satellite photographs or maps from the provider you choose, up to four per terrain, switchable instantly and at runtime, with an overlay such as street names over the photograph.
* **Vegetation from land cover**: plants your mesh from ESA WorldCover, dense over woods, sparse over grassland, never on steep slopes, reproducible by seed.
* **Terrain and models that agree**: fit the models onto the ground, cut level pads and road corridors into the ground, or adapt the ground to meet the models. Every step is undoable.
* **Terrain analysis**: slope, aspect, hillshade, ridges and valleys, elevation with contours, water flow, buildable ground and viewshed, drawn over the terrain with a legend that names each method and its source.
* **Streets that connect**: one road network with merged streets, trimmed junctions, curb returns, curbs and texture coordinates in true metres, draped over the terrain.
* **Style from a spreadsheet**: join a CSV to the features and drive height, colour or width from a column.
* **Built for production**: prepare roads and buildings for PCG, then bake to Nanite static meshes per class, per layer or per feature.

### Not supported

* Shapefile, GeoPackage and offline OpenStreetMap extracts (`.osm`, `.pbf`). Export to GeoJSON from QGIS.
* Imported files in coordinate systems other than WGS84.
* Roof shapes and facades: buildings are extruded footprints with flat tops.
* City- or region-scale areas. GeoLayers is built for sites and districts, about 5 km a side per download.

### Workflow

1. **Open**: Window > GeoLayers.
2. **Setup** (once): pick a map tile provider, and press **Generate** for the default materials.
3. **Region**: draw an area and press **Download from OpenStreetMap**, or import a file.
4. **Terrain**: build the ground, drape imagery, plant vegetation, fit terrain and models to each other, analyse.
5. **Roads, Data, Populate**: connect the streets, style from a spreadsheet, prepare for PCG.
6. **Bake**: convert to static meshes for shipping.

### Data and privacy

GeoLayers ships no map data and needs no account. It fetches data from public services only when you ask: OpenStreetMap through the Overpass API and Nominatim (ODbL), AWS Terrain Tiles, ESA WorldCover (CC BY 4.0) and the map tile provider you choose in Setup. Each service's terms and credit apply to what you publish with its data; the User Guide lists them. The map view ships without a default provider, because free tile servers forbid plugins from hard-coding them. Provider keys are stored in your user folder, never in the project. GeoLayers sends nothing else anywhere.

## Technical Information

* **Features**: OpenStreetMap download; GeoJSON, KML and KMZ import; terrain from open elevation data; imagery draping; vegetation from land cover; terrain analysis; terrain and model fitting; connected road network; CSV styling; PCG preparation; baking to static meshes.
* **Code Modules**:
  * GeoLayersCore (Runtime)
  * GeoLayersRuntime (Runtime)
  * GeoLayersProviders (Runtime)
  * GeoLayersUI (Editor)
  * GeoLayersEditor (Editor)
  * GeoLayersTests (Editor, automation tests)
* **Required Plugins**: Procedural Mesh Component (engine plugin, enabled automatically). PCG is optional and used by Populate when enabled.
* **Number of Blueprints**: 0
* **Input**: Editor UI (mouse and keyboard). No runtime input.
* **Network Replicated**: No
* **Network access**: HTTPS requests to the data services above, made from the editor when you download, build terrain, drape imagery or plant vegetation.
* **Supported Development Platforms**:
  * Windows: Yes
  * Mac: Yes (allowed by the descriptor; built and tested on Windows only)
  * Linux: Yes (allowed by the descriptor; built and tested on Windows only)
* **Supported Engine Versions**: 5.5, 5.6, 5.7, 5.8
* **Documentation Link**: <https://github.com/lAvArt/FAB-Plugins-Hub/blob/main/plugins/GeoLayers/Docs/UserGuide.md>
* **Important/Additional Notes**:
  * Generated geometry is procedural until baked; bake it for Nanite, instancing and baked lighting.
  * What GeoLayers makes for a site (terrain materials, imagery, baked meshes, PCG tables) is written under `/Game/GeoLayers` in your project, never into the plugin.
  * Positions are exact; the data is only as good as OpenStreetMap and the public elevation sources. Treat it as context and massing, not a survey.
  * GeoLayers was developed with AI assistance (Claude, by Anthropic) and reviewed by lAvArt Studio.

## Documentation

* [GeoLayers, explained](HowItWorks.md)
* [User Guide](UserGuide.md)
