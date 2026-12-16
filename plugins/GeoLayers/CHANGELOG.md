# Changelog

## [1.0.0] - 2026-12-16

First release on Fab.

### Region and data

- Choose an area on a map: draw a region, search for a place, paste coordinates, use the visible area or the level camera. Saved regions.
- Download from OpenStreetMap through the Overpass API, by feature type, cropped to the region and split by class. Large areas download in paced pieces.
- Import GeoJSON, KML and KMZ. A KML or KMZ boundary becomes the area to download.
- Eleven feature classes with class colours and default heights, kept in an editable material library.
- Inspector and attribute table with filtering and copying.

### Terrain

- Unreal Landscape from AWS Terrain Tiles, with a tile budget and resolution, and optional conversion to ellipsoidal heights.
- Drape Imagery: up to four basemaps per terrain from the chosen provider, an overlay with opacity, and switching at runtime through material parameters.
- Terrain views: Natural, each draped basemap, Altitude, Slope and Heatmap.
- Plant From Land Cover from ESA WorldCover, with your own mesh, density and seed.
- Crop to Region, Fit Models to Terrain, Fit Terrain to Models and Adapt Terrain to Models, all undoable.
- Terrain analysis drawn over the ground: slope, aspect, hillshade, ridges and valleys, elevation with contours, water flow, buildable ground and viewshed, with smoothing, opacity and a legend per analysis.

### Roads, data, PCG and baking

- Road network: streets merged across their mapped pieces, junctions with curb returns, curbs, metric UVs, draped over terrain. Cut Ground to Roads.
- Data: join a CSV to features and drive height, colour or width from a column.
- Populate: prepare roads and buildings for PCG.
- Bake to Nanite static meshes: per class, per layer or per feature.

### Editor

- One panel with stages (Region, Terrain, Roads, Data, Populate, Bake, Setup), a Layers card and an Inspector.
- Map tile providers in Setup, with keys stored outside every project, and attribution drawn over the map.
- Console commands that drive the panel without clicks: import, set and save regions, build terrain, drape, switch terrain views, analyse, frame, export for PCG, and generate materials and road profiles.
