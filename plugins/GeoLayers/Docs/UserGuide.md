# GeoLayers User Guide

GeoLayers brings a real place into an Unreal Engine level (5.5, 5.6, 5.7 or 5.8). It downloads OpenStreetMap data
for an area you choose, or imports your own GeoJSON, KML and KMZ files, and builds the result as
georeferenced geometry. Around that it can build terrain from open elevation data, drape
satellite imagery and maps over it, plant vegetation from land cover, rebuild the streets as one connected
road network, style features from a spreadsheet, prepare roads and buildings for PCG, and bake
everything to static meshes.

This is the full reference. For a plain-language introduction, read
[GeoLayers, explained](HowItWorks.md).

## Contents

- [Opening the panel](#opening-the-panel)
- [The panel at a glance](#the-panel-at-a-glance)
- [Region](#region)
- [The Layers card](#the-layers-card)
- [The Inspector and the attribute table](#the-inspector-and-the-attribute-table)
- [Terrain](#terrain)
- [Roads: streets that connect](#roads-streets-that-connect)
- [Data](#data)
- [Populate](#populate)
- [Bake](#bake)
- [Setup](#setup)
- [Materials and feature classes](#materials-and-feature-classes)
- [What GeoLayers writes into your project](#what-geolayers-writes-into-your-project)
- [Data sources and licences](#data-sources-and-licences)
- [Coordinates, origin and heights](#coordinates-origin-and-heights)
- [Undo](#undo)
- [Console commands](#console-commands)
- [Troubleshooting](#troubleshooting)
- [Limits worth knowing](#limits-worth-knowing)

---

## Opening the panel

Open **Window > GeoLayers**. The panel opens as a dockable tab with its own GeoLayers icon; dock
it wherever suits you, and the editor remembers where.

On first use, go to **Setup** at the foot of the rail and choose a map tile provider. GeoLayers
ships without one on purpose (see [Setup](#setup)), so until you pick one the map has nothing to
draw. Everything else works without it.

---

## The panel at a glance

![The GeoLayers panel on the Region stage](images/region.png)

The panel has four parts.

**The stage rail**, down the left edge: **Region**, **Terrain**, **Roads**, **Data**,
**Populate** and **Bake**, in the order the work usually goes, with **Setup** pinned to the
bottom because it is configuration rather than a step. Clicking an entry shows that stage. A
small green dot on an entry means the stage has produced something in this level: Region once
there are layers, Terrain once there is terrain, Roads once a road network stands, Data once a
join matched, Populate once actors are staged. Bake and Setup never show one. Only Region is
needed to get geometry into the level; everything else is optional.

**The stage panel**, in the middle. Its heading names the stage and says in a line what it does.
The **?** button beside the heading opens the online copy of this guide. On every stage except
Region and Setup, a **region strip** under the heading states the working region's corners and
size, with an **Edit** button that goes back to the map. Every stage after Region acts on that
region, and with the map out of sight it is easy to forget which one it is.

**The Layers card and the Inspector**, on the right. They stay on screen whichever stage is
showing: the Layers card lists what is in the level, and the Inspector lists the features of the
selected layer. Drag the splitters between the columns to share out the room.

**The status bar**, along the bottom. It carries the last message and a dot giving its tone:
grey for information, green for success, amber for a warning, red for an error. While a download
or place search is running the dot takes the accent colour and a moving bar appears beside the
message. While something is downloading, a **Stop** button appears at the right-hand end. Stop
halts everything in flight (OpenStreetMap downloads, pieces still queued, terrain, imagery, land
cover) and keeps whatever had already arrived. It lives here rather than on any one stage, so a
download started on one stage can be stopped from any other.

**Notifications.** Long operations (downloads, terrain, imagery, planting, road builds, bakes)
also finish with an editor notification when they took more than a couple of seconds, so the
outcome reaches you if you went to the viewport meanwhile. Its **Show GeoLayers** link brings the
panel back. Pressing Stop sends no notification: you are already looking.

---

## Region

The Region stage chooses the area to work in and brings data in for it. Its heading reads
**Region & Source**: the map and the download controls share one stage, so the area you drew is
still on screen when you fetch it.

### Choosing the area

**Search.** The box above the map takes a place name, looked up online, or a coordinate pasted in
almost any common form: `40.758, -73.985`, `40.758N 73.985W`, `40 45 29 N, 73 59 8 W`. Latitude
comes first. A coordinate jumps straight there without touching the network. A place name jumps
to the best match at once; when there are several candidates they are listed under the box, with
the kind of place beside each, in case it picked the wrong Springfield. Either way the result
becomes the region.

#### The map

- **Pan** and **Draw Region** set what a left-drag does. Holding **Shift** draws a region
  whichever is selected, and a right-drag always pans. The wheel zooms about the pointer.
- **Clear** drops the drawn region; the region then falls back to whatever the map is showing.
- A strip along the map's bottom edge reads the latitude and longitude under the pointer (or the
  map's centre, labelled **Centre**, when the pointer is off the map), the zoom level, and a
  metric scale bar.
- Every layer's extent is outlined and labelled on the map: selected layers in the accent
  colour, terrain in blue. The pieces of a **Download In Pieces** that are still to come are
  dashed.
- With the map focused, **+** and **−** zoom, the arrow keys pan, and **Escape** cancels a drag.
- Until a tile provider is chosen, the map shows a **No map tile provider** callout. Its
  **Choose a provider** button opens Setup. If the chosen provider needs a key and none is saved,
  the map warns you to add the key and requests no tiles.
- The bar under the map drags to make the map taller or shorter. The height is remembered.

#### Under the map

**Use Visible Area** takes whatever the map is showing. **Use Level Camera** puts a square about a
kilometre across around wherever the level viewport's camera is. It needs a geographic origin,
because until one is set a position in the level has no latitude and longitude.

**The readout** under those buttons gives the region's size in kilometres, and turns amber with
advice when the region is too large to download in one go.

**Exact coordinates** expands to four boxes (south and north latitude, west and east longitude,
in WGS84 degrees) that stay in step with the rectangle on the map. **Zoom Map to Region** brings
the map to whatever is typed there.

#### Saved regions

Named regions to come back to, like QGIS's spatial bookmarks or Google Earth's places, and the
way regions travel to and from other tools. The list opens by itself once it holds anything, and
the regions selected in it are outlined, dashed, on the map.

- **Save Current** adds the working region. It is named after the place when a search chose it,
  and `Region 1`, `Region 2` and so on otherwise. Saving a region already in the list renames it
  rather than listing it twice.
- **Go To**, or a double-click, makes a saved region the working region and brings the map to it.
- Click the name of a selected region, or press **F2**, to rename it. **Remove** takes the
  selected regions off the list; nothing in the level changes.
- **Export...** writes the selected regions, or all of them when none is selected, to a
  **GeoJSON** or **KML** file, chosen by the file type in the dialog. GeoJSON is written as
  RFC 7946 describes it, one polygon per region with its name and bounding box, which QGIS and
  ArcGIS open directly; KML opens in Google Earth, each region an outline with its name.
- **Import...** reads GeoJSON, KML or KMZ. Every area the file draws becomes a region, under the
  name the file gives it; points and lines are left out. A file that draws no areas at all, such
  as a route or a set of pins, gives one region around everything in it. A single region
  imported also becomes the working region. At most 100 regions come from one file.

Saved regions are kept per user in the project, like the rest of the panel's preferences, so a
colleague sees them only once they are exported and imported.

### Where the world origin sits

Real-world coordinates are far too large for Unreal's world space, so GeoLayers places everything
relative to an origin. Until one exists, the origin line under the region readout says *Origin:
not set yet*; the first import, download or terrain build then centres the world on itself.

After that the line gives the origin and how far the current region is from it. A region far
from the origin is still placed correctly, which means it lands that far from everything else.
That looks like a broken import rather than a different place, so past 20 km the line turns
amber, and Build Terrain refuses rather than building ground kilometres from your site.

**Move Origin To This Region** puts the origin at the centre of the region and rebuilds every
layer around it. Terrain already in the level is not moved: remove and regenerate it.

**Use Cesium's Origin** appears only when Cesium for Unreal is installed. It takes the origin from
the Cesium georeference in the level and switches to Cesium's axis convention (east-south-up), so
the two plugins' geometry lines up rather than sitting kilometres apart. GeoLayers places
geometry once; it does not follow a georeference that rebases at runtime.

### Downloading from OpenStreetMap

Below the origin, a switch chooses the source: **OpenStreetMap** or **From a file**.

**Feature type** chooses what to download. **All Features** is the default.

| Feature type | What it asks OpenStreetMap for |
| --- | --- |
| Buildings | Buildings and building parts, including multipolygon relations |
| Roads | Every `highway` way: roads, paths, steps, tracks |
| Parks & Green Spaces | Parks, gardens, grass, forest, wood and scrub |
| Water Bodies | Lakes and ponds, reservoirs, waterways and riverbanks |
| Railways | Every `railway` way |
| All Features | Buildings, highways, leisure, land use, natural features, waterways and railways |

**Add to layer** names the layer the download lands in. It follows the feature type
(`OSM All Features`, `OSM Buildings` and so on) until it is edited. The line under it says
whether the download will create a new layer or add to an existing one, and how many features
that one already holds; with **One layer per class** on, it names the layers the download will
produce instead.

Two options sit above the Download button. Both are also in Editor Preferences > Plugins >
GeoLayers:

- **Crop to region**, on by default. OpenStreetMap answers with whole objects, so a street that
  crosses the region's edge arrives complete, every kilometre of it. With this on, what is
  downloaded is cut at the region's edge and anything entirely outside is left out; the status line
  says how many features that was. A download in pieces is cut to the whole region rather than to
  each piece, so roads stay continuous across the pieces.
- **One layer per class**, on by default. The download is sorted into one layer per feature class,
  named after the download with the class added: `OSM All Features - Buildings`, `- Roads`,
  `- Water`, `- Green space` and so on, in a fixed order with anything unrecognised last as
  `- Other`. Each can then be styled, hidden, built and baked on its own. A download of a single
  class keeps its name as it is.

**Download from OpenStreetMap** fetches the region. What arrives is built into the level straight
away, selected in the Layers card and framed in the viewport (see
[Build after import](#build-after-import)).

If the layer you are downloading into has already been baked, GeoLayers asks first. Baked meshes
no longer carry their features, so a new download adds geometry alongside them rather than
replacing them, and over the same ground you would have every building twice.

### Region size

One download covers at most about **0.045° per side, roughly 5 km**. The public Overpass service
that answers these queries is shared and donation-funded, allows only a couple of queries per
address at a time, and answers anything much larger with a timeout. GeoLayers says so as you draw
rather than after a failed request, and when the server reports it is busy it waits and tries
again by itself.

When the region is too large, the Download button is disabled and two ways forward appear:

- **Trim To Largest Allowed** shrinks the region to the largest size allowed, centred on the
  drawn region, and shows it on the map. Nothing is downloaded until Download is pressed.
- **Download In Pieces** divides the region into allowed-size pieces and downloads them one after
  another, each into its own layer: `OSM All Features R1C1`, `R1C2` and so on - or, with One
  layer per class, `OSM All Features R1C1 - Buildings` and so on. It pauses a few
  seconds between pieces to stay within the service's limits, retries a piece the server refuses,
  and builds all the pieces together once the last has arrived. Each piece remembers the area it
  was fetched for, so terrain built for the pieces later meets edge to edge.

### Importing a file

Switch the source to **From a file**.

**One layer per class** works as it does for downloads, and is off by default here: a file comes in
as one layer named after it, as it would in QGIS or ArcGIS. Turn it on to sort a mixed file into
`<file> - Buildings`, `<file> - Roads` and so on.

**Select GeoJSON File...** reads `.geojson` and `.json`: Point, MultiPoint, LineString,
MultiLineString, Polygon and MultiPolygon, holes included, and GeometryCollection. Properties
become tags. The features land in a layer named after the file. Coordinates must be WGS84
longitude and latitude, as GeoJSON requires. A coordinate outside ±180° or ±90° is refused, and
the status line counts the features skipped for want of usable coordinates. A GeoJSON file
carries its own positions, so the drawn region does not limit it, and importing one leaves the
region where it was.

#### Google Earth files (KML and KMZ)

**Select Google Earth File...** reads a `.kml`, or the `.kmz` archive Google Earth exports, which
is a zipped KML. It is the quickest way to bring in a site boundary you have already traced:

- Every placemark with Point, LineString, LinearRing or Polygon geometry comes in, holes included.
  The placemark's name becomes its `name` tag.
- A placemark whose shapes are grouped in a MultiGeometry comes in as one feature per shape,
  nested groups included, each named after the placemark.
- A placemark holding nothing this reader draws (a 3D model, a ground overlay) is left out, and
  the status line says how many were.
- Folders are walked but not kept. Everything lands in one layer named after the file.
- KML writes longitude before latitude. That is handled.
- **The region is taken from the shapes' extent**, framed on the map, so the boundary becomes the
  area to download without retyping its corners. If it is larger than one download allows, the
  status line says so and Trim and Download In Pieces are offered as usual.

### Respecting the free services

The Overpass API, the place search and the free tile servers are community and donation-funded,
and their usage policies are conditions of use rather than suggestions. GeoLayers helps: it sends
an identifying User-Agent, keeps downloads to about 5 km a side, paces the pieces of a large
download, caps concurrent tile requests and caches the tiles it has. Systematic bulk downloading
still gets an address blocked, so use the free servers to pick and fetch a site, not to mirror a
region.

---

## The Layers card

Everything GeoLayers puts in the level has a row here. The heading shows how many layers there
are, then two icons:

- **Refresh** looks at the level again and picks up anything the panel is not listing: geometry
  left by another session, layers brought back by an undo, meshes that were baked and no longer
  carry their features. Layers already listed are left alone. The panel also does this by itself
  whenever it opens or a different level is loaded.
- **⋮ More** holds **Remove All Layers and Data...**. It deletes every layer, its features and
  everything built from it in this level: geometry, terrain, planting, the road network, baked
  mesh actors and staged PCG actors. Assets already saved to the Content Browser are kept. It
  asks first, and **Edit > Undo** reverses it.

### Rows

Each row carries, left to right:

- **The eye**, which hides or shows the layer's geometry in the level. It hides rather than
  deletes, so showing it again is instant. On a selected row, the eye acts on every selected row.
- **A glyph for the kind of row**, listed below.
- **A colour swatch**, which opens a colour picker. Picking a colour gives the whole layer that
  colour: it turns **Colour by class** off in [Layer styling](#layer-styling), says so in the
  status line, and shows on the layer's next build. With Colour by class on, the default, each
  feature takes its class's colour instead (see [Materials](#materials-and-feature-classes)) and
  the swatch only marks the layer in the list. To colour features from your own data, use the
  Data stage.
- **The name**, and a count of the features it holds.
- **An *N baked* chip**, on a feature layer whose geometry has been baked to static meshes.

The four kinds of row accept different actions, which is why the glyph is there:

| Kind | What it is | Named |
| --- | --- | --- |
| Features | Imported map data, built into geometry | After the download or file |
| Terrain | A landscape built from elevation data | `Terrain`, or `Terrain - <layer>` |
| Road network | The connected streets built in the Roads stage | `Road Network` |
| Vegetation | Instances planted from land cover | `Vegetation - <terrain>` |

Click to select a row; Ctrl-click and Shift-click select several. The most recently clicked row
is the one the styling panel and the Inspector show.

### Acting on layers

The list follows the Outliner's conventions:

- **Right-click** for the verbs: **Frame**, **Zoom Map to Layer**, **Show** or **Hide**,
  **Open Attribute Table**, **Build** and **Clear Geometry**, with **Remove** fenced off at the
  bottom so it is never the item under the pointer. Build and Clear Geometry appear only when
  feature layers are selected.
- **Delete** removes the selected layers, following whatever you have bound Delete to in Editor
  Preferences. **F** frames them and **H** hides or shows them, as in the level viewport.
- **Double-click** a row to frame it.

**Frame** selects whatever the layers have in the level, baked meshes included, and points the
viewport at it. **Zoom Map to Layer** switches to the Region stage and moves the map to the
layer's area: a terrain's region, or the extent of a layer's features.

The buttons under the list do the same to the selected rows:

| Button | Does |
| --- | --- |
| **Build** | Rebuilds the selected feature layers' geometry with their current styling. |
| **Clear** | Takes their geometry out of the level. The features stay imported, so Build brings it back. |
| **Hide** / **Show** | Hides every selected layer's geometry; reads Show only when all of them are already hidden. |
| **Frame** | Selects and frames what they have in the level (**F**, or double-click). |
| **Remove** | Deletes the layers, their features and their geometry. Edit > Undo brings them back. |

Hover a button to see which layers it will act on.

Below a separator are the actions on every layer at once: **Build All Layers**, **Frame All**
(everything GeoLayers has placed, terrain included) and **Clear All Geometry** (every layer's
geometry out of the level; the features stay).

If the default materials are missing, a **No materials yet** callout appears at the foot of the
card with a **Generate Materials** button. See [Materials](#materials-and-feature-classes).

### Layer styling

Selecting a feature layer shows **Layer Styling** under the buttons:

| Property | Meaning |
| --- | --- |
| **Colour by class** | On, the default: each feature takes its class's colour from the material library, as QGIS's Categorized style does. Off: every feature takes the layer colour from the row's swatch, like a Single Symbol style. The class chooses the material and the default height either way. |
| **Opacity** | Alpha written into the mesh's vertex colours, 0 to 1. The default materials are opaque and ignore it; it shows only through a translucent material of your own that reads vertex alpha. |
| **Line width (m)** | Width of the ribbon built for line features. |
| **Z offset (m)** | Vertical offset, for stacking layers that would otherwise flicker where they overlap. |
| **Default height (m)** | Extrusion for polygons with no height of their own. Zero keeps them flat. Buildings and walls are the exception: their feature class sets their height (8 m and 2 m) whatever this says. Every other class takes this value, parks, water and land use included, so leave it at zero unless the layer holds unclassified shapes you want standing. |

Changes are saved at once, but **styling applies on the next build of the layer**: rebuilding a
large layer on every tick of a slider would lock the editor, so press **Build** when you are
ready. All lengths are in metres.

### Terrain views

Selecting a terrain row shows **Terrain Styling** instead, with a **View** that applies as soon
as you choose it, to every selected terrain:

| View | Shows |
| --- | --- |
| **Natural** | Ground coloured from valley to summit by altitude, with rock on steep slopes, lit like the rest of the scene. The view terrain is built with. |
| Each draped basemap | The imagery draped from that source, listed by name: **Satellite (Esri)**, **Street map (OpenStreetMap)** and so on. A basemap appears here once it has been draped with **Drape Imagery**, and switching between basemaps is instant: nothing is downloaded again. |
| **Altitude** | A topographic tint over the terrain's own height range: green lowland, tan foothills, brown upland, pale summits. |
| **Slope** | Steepness: green is buildable, amber is awkward, red is 45° and steeper. |
| **Heatmap** | Relative height on a blue-to-red ramp, deliberately unlike real ground. |

Altitude, Slope and Heatmap are unlit, so the colour on screen is the value rather than the value
plus the lighting. A terrain styled in an earlier session shows *Choose a view* until you pick
one again.

**Overlay** appears once a terrain has two basemaps. It draws a second basemap over the one
shown, at the strength set beside it, from 0 to 1. The usual pairing is **Street names (Esri)** over
**Satellite (Esri)**, the hybrid view of a web map; a street map faded over the photograph works
too. Where the overlay is itself transparent, as everywhere around a labels layer's lettering,
the basemap shows through. The overlay can be changed while the view is a basemap.

**Shaded by the scene**, shown while the view is a basemap, decides how it is lit. On, the basemap
is lit like the rest of the level, which suits a photograph. Off, it shows in its own colours
whatever the lighting and the camera's exposure, as a map should: under daylight, a drawn map's
pale paper is the brightest thing in the level and washes out. Drawn maps start off and the
satellite photograph starts on; the choice is kept per basemap, and draping the same source again
keeps it.

### Terrain analysis

Below Terrain Styling, **Terrain Analysis** analyses the selected terrain and draws the result over
its ground as a layer of its own. Choose an analysis, set **Smooth** if wanted, and press
**Analyse**:

| Analysis | Shows | Method |
| --- | --- | --- |
| **Slope** | How steep the ground is, percent, in five classes: under 5, 5-10, 10-20, 20-35, over 35. | Central differences (Fleming & Hoffer 1979) |
| **Aspect** | The compass direction the ground faces, downhill, in eight classes; ground flatter than 3% faces nowhere. | The same differences |
| **Hillshade** | The ground lit by a sun from the north-west at 45°, black in its own shadow to white facing it. | Lambert's cosine law, as GDAL's `gdaldem` (Burrough & McDonnell 1998) |
| **Ridges and valleys** | How far each point stands above or below the mean ground around it (a quarter of the site, at most 300 m), classed at 0.5 and 1 standard deviation of the site's own spread. | Topographic position index (Weiss 2001) |
| **Elevation** | Height on the elevation ramp between its 0.5 and 99.5 percentiles, so a mast or a pit does not flatten the colours, with contour lines about fourteen across the relief, every fifth bolder. | Percentile stretch, contour levels |
| **Water flow** | The area draining through each point, from 1 ha (from 0.01 ha on ground where nothing gathers 5 ha). | Priority-Flood (Barnes et al. 2014), then D8 (O'Callaghan & Mark 1984) |
| **Buildable ground** | Slope classes Ideal to Unbuildable; buildable up to 15%, and ground narrower than 6 m excluded. Planning assumptions, not engineering. | Morphological opening (Serra 1982) |
| **Viewshed** | What can be seen from where the actor selected in the level stands, eye 1.7 m up. The ground alone blocks the view. | Line of sight (Franklin & Ray 1994 past 512 × 512 samples) |

**Smooth (m)** smooths the heights first by a Gaussian of that many metres, to read the lie of the
land rather than the flat facets of a triangulated survey or the noise of a scan; features narrower
than about twice it go too. At 0 the heights are analysed as they are. The smoothing fits a plane
by Gaussian-weighted least squares around each point (normalised convolution, Knutsson & Westin
1993), so a slope stays the slope up to the terrain's edges and around holes, where a plain blur
would flatten it.

The analysis appears in the layer list as, for example, **Slope - Terrain**. Analysing the same
terrain the same way again redraws it in place, at the opacity it had. Selecting an analysis row
shows its legend: each class with its share of the ground, what it found, the method and how far to
trust it. Beneath are its **Opacity**, **Shaded by the scene** and **Run Again**:

- **Opacity** lets the terrain's own view, natural ground or a photograph, show through.
- **Shaded by the scene** is off by default, so each class shows in the legend's own colour whatever
  the lighting. On, the colours are lit like the rest of the level and the relief reads in them.
- **Run Again** analyses the terrain's heights as they are now, with the same settings.

The analysis paints the ground alone: anything standing more than a metre above the heights
analysed, a roof or a tree, is left as it is. The allowance grows by 2 mm per metre from the
camera, as a landscape's distant detail does (**Ground Tolerance** on the actor's details).
Measurements are sampled between samples and classed afterwards, so a class edge follows the ground
however fine the grid. Labels are never sampled: what they are made of is, and the label is worked
out at each pixel - aspect from the gradient (directions cannot be averaged across north), buildable
ground from the slope and the too-narrow mask, the viewshed from what is in sight and the distance
from the viewpoint. So they are as smooth as slope, and exactly the CPU's label at every sample.
Each analysis is only as good as the heights beneath it, which is why every legend names its
method.

Analyses are saved with the level and come back with it. Hiding, framing and removing them work as
for any layer, and removing a terrain removes its analyses. In Blueprint,
`UGeoAnalysisService::ShowAnalysis` does what **Analyse** does, and `AnalyseTerrain` returns the
values without drawing them.

### Build after import

Data builds into the level as soon as it arrives, whether from an OpenStreetMap download, a
GeoJSON file or a KML or KMZ file. This is the **Build After Import** preference, on by default,
under **Editor Preferences > Plugins > GeoLayers > Workflow**. Turn it off to bring several
downloads in first and build them together: imports then only store their features, and nothing
appears in the level until you press **Build** or **Build All Layers**.

Nothing is built while the world has no origin, since building then would place everything
thousands of kilometres away; the first import always sets one.

### Where the geometry lives

Built actors are filed in the World Outliner under `GeoLayers/<layer>`, with `GeoLayers/Terrain`,
`GeoLayers/Roads`, `GeoLayers/Vegetation`, `GeoLayers/Baked` and `GeoLayers/PCG` for the rest.
They are also added to Unreal's own Layers (**Window > Layers**), each to exactly one:
`GeoLayers: <layer>`, the layer that built it, and terrain to `GeoLayers: <terrain>`. The road
network joins the Unreal layers of the layers it was built from, so switching a roads layer off
there switches its streets off too.

One layer each because Unreal shows an actor while any of its layers is visible. Earlier versions
also filed every actor under `Geo Class: <class>`, which is why switching off `Geo Class: Road`
did nothing while the download's own layer was on. Those class layers are emptied as their actors
are built again, and removed once empty. With **One layer per class**, each class already has a
layer of its own.

---

## The Inspector and the attribute table

The **Inspector** lists the features of the selected layer, with a count in its heading.

- **Filter by name or tag value** narrows the list as you type. It matches the feature's name and
  its tags, so `amenity=cafe` or just `cafe` both work. **Ctrl+F** in the list jumps to it.
- Selecting a feature shows its name, geometry type, vertex count and number of extra rings,
  then its full tag table. A feature with no `name` tag is listed by its id; for OpenStreetMap
  data that is the id osm.org uses, such as `way/123456`, so it can be looked up there.
- **Frame** moves the viewport camera to look at that feature.
- A layer that has been baked lists its baked meshes as well, marked *Baked* or *Baked (merged)*.
  They have no tags to show; selecting one selects the mesh in the level instead.

The list is virtualised, so an import of tens of thousands of features stays responsive.

### The attribute table

For a whole layer at once, open the **attribute table**: **Open Attribute Table** on the layer's
right-click menu, the table icon in the Inspector's heading, or the console command
`GeoLayers.OpenAttributes <layer>`. It opens as its own tab, titled with the layer's name
(**Attributes: Roads**, say), which you can dock anywhere. It is not listed in the Window menu.

![The attribute table](images/attributes.png)

- One row per feature and one column per attribute, the most common attributes first, up to 32
  columns.
- Click a column header to sort by it. Numbers sort as numbers, and empty cells go last.
- The filter matches any value, or `key=value`. A chip reads *N of M* while it narrows the rows.
  **Ctrl+F** jumps to it.
- Double-click a row to frame that feature in the viewport.
- **Ctrl+C** copies the selected rows as tab-separated text, ready to paste into a spreadsheet,
  with every attribute of the layer rather than only the columns on screen.

---

## Terrain

![The Terrain stage](images/terrain.png)

Downloads open elevation data and builds an Unreal Landscape under the geometry.

### Detail

**Terrain tile budget** is how many elevation tiles one terrain may download, from 4 to 1024
(default 256). The budget buys area and detail interchangeably: the finest zoom that fits it is
used, so a bigger number covers more ground at the same detail, or the same ground more finely.
Each tile is 256 samples square and the whole field is held in memory; 256 tiles is roughly 67 MB
and a few hundred requests.

**Terrain resolution** is the number of vertices along the landscape's longest edge, from 17 to
4097 (default 505), negotiated to the nearest size Unreal allows. The budget decides how much
elevation is downloaded; the resolution decides how much of it reaches the landscape.

The line under them says what those two numbers buy for the current region, in metres per sample
and metres per vertex. The elevation source is roughly 30 m, so finer than that is smoothed
rather than measured.

### Heights

**Geoid separation (m)** and **Convert to ellipsoidal heights** exist for combining terrain with
survey data. Public elevation data is orthometric (height above the geoid, near enough sea level)
while GNSS and RTK surveys are usually ellipsoidal; the two differ by tens of metres in places.
Enter the local separation (ellipsoidal minus orthometric) and tick the box to shift the
downloaded terrain onto the ellipsoid. If nothing in the scene comes from a survey, leave both
alone. See [Height datums](#height-datums).

### Build Terrain

**Build Terrain** downloads elevation and builds the landscape.

- With **feature layers selected**, it builds one terrain per selected layer, named
  `Terrain - <layer>`, over that layer's area clipped to the drawn region. Pieces of a tiled
  download use exactly the area they were fetched for, so their terrains meet edge to edge.
- With **nothing selected**, it builds one terrain, `Terrain`, over the drawn region. This works
  before anything has been imported: pick a region and see the ground first.
- Building again next to an existing terrain of the same name extends it to cover both. A
  region far from it becomes a second terrain beside the first.
- If the world has no origin yet, the terrain sets it. A region more than 20 km from the origin
  is refused, because the ground would land that far from everything else.

Several terrains download one after another, counted in the status line. The status line also
says when the area built differs from the one drawn.

Elevation comes from **AWS Terrain Tiles**, an open dataset on the AWS Open Data Registry that
needs no key or account. It is not a setting you change.

The terrain arrives in the Layers card as a terrain row, filed under `GeoLayers/Terrain` in the
Outliner, wearing the Natural view.

### Drape Imagery

Choose a source in the list beside **Drape Imagery** and press it. The imagery for the terrain's
own area is downloaded, added to the terrain's basemaps and shown. The list remembers the choice,
and it is independent of the map's tile provider in Setup.

| Source | Shows | Most tiles per drape |
| --- | --- | --- |
| Esri World Imagery (satellite) | Aerial photography. The default. | 256 |
| OpenStreetMap (Standard) | The familiar street map. | 200 |
| OpenTopoMap (terrain) | Contours and relief. Nothing past zoom 17. | 200 |
| OpenStreetMap (Humanitarian) | The humanitarian style, hosted by OpenStreetMap France. | 200 |
| Street names (Esri) | Roads and street names on a transparent background, drawn over the basemap shown rather than instead of it. Fetched at zoom 17 at most, where the lettering lands about ten metres tall on the ground. | 256 |
| The map's own provider | Listed when the map in Setup uses a provider that needs a key (CARTO Positron among them), or a custom URL. The key saved there belongs to that provider, so it is offered for that one only. | 256 |

The finest zoom whose tiles fit the limit is used. The sources hosted by the OpenStreetMap
community stay under the 250 tiles their tile policy allows for downloads kept for later use,
which is what a drape is.

A terrain keeps up to four basemaps. Draping a source again refreshes its picture in place; a
new source takes a free slot, and once all four are taken it replaces the lowest-numbered one not
on screen, and the status line says which. Drape Imagery dresses the selected terrain row; with
none selected it takes the first terrain it finds, so select one when the level holds several.
Each source's attribution applies to anything you publish with its imagery, and the status line
repeats it after every drape.

**Switching in a game.** A terrain's basemaps live in one material instance,
`MI_GeoLayers_Imagery_<terrain>` under `/Game/GeoLayers/Imagery`, and which one shows is a
parameter: `ActiveBasemap` (1 to 4), `OverlayBasemap` (0 for none, or 1 to 4) and
`OverlayOpacity` (0 to 1). To switch at runtime, turn on **Use Dynamic Material Instance** on the
landscape and call **Set Landscape Material Scalar Parameter Value** with those names. A fraction
of `ActiveBasemap` crossfades between neighbouring slots.

### Plant From Land Cover

Reads **ESA WorldCover**, the 10 m global land-cover map, for the terrain's area and plants
instances where things grow: thickly over tree cover, thinly over grassland, not at all over
built-up ground or water. Nothing is planted on slopes too steep to hold it. Only the part of the
dataset covering the terrain is downloaded, not the whole tile. Like draping, it acts on the
selected terrain row, or the first terrain it finds.

- The mesh to plant is set in **Editor Preferences > Plugins > GeoLayers > Vegetation**. Without
  one, green placeholder cones are planted so the placement can be checked.
- Density, the most instances allowed, height, size variation and the random seed are in the
  same place. The same seed always plants the same wood.
- Planting a terrain again replaces its previous planting rather than adding a second.
- The planting gets its own row in the Layers card, `Vegetation - <terrain>`, so it can be hidden
  and removed like anything else.
- WorldCover is free to use commercially; the licence requires crediting ESA.

### Remove terrain

The red button removes generated terrain, and its label says how much. With terrain rows
selected it names or counts them (**Remove 'Terrain'**, **Remove 2 Selected Terrains**) and
removes just those; with none selected it reads **Remove All Terrain** and removes every terrain
GeoLayers generated. Terrain you brought in or sculpted yourself is never touched.

### Make the terrain and the models agree

Imported features carry no heights of their own, so until they are fitted they sit on one flat
plane at the origin's altitude, cutting through hills rather than standing on them. Either the
models move onto the ground or the ground is cut to the models; each is finished in one press.

- **Crop to Region** first, usually. OpenStreetMap answers with whole objects, so a river arrives
  complete, far beyond the area you drew. Cropping cuts features to the region and discards what
  falls outside, for the selected feature layers, or for every layer when none is selected. It
  changes the stored features without rebuilding them, so **Build** afterwards to see the result.
  Crop before fitting, or geometry off the edge of the terrain is dragged along its edge height.
- **Fit Models to Terrain** moves the models onto the ground and leaves the ground alone: roads
  bend with the hill, areas are split up so they drape over it, buildings sit on it. It acts on
  the selected feature layers, or every layer when none is selected. Baked single meshes move too;
  merged ones cannot move as a unit and are reported. Use it when the terrain is the truth:
  survey data, or ground you have sculpted.
- **Fit Terrain to Models** cuts the ground to what stands on it (pads under buildings, corridors
  along roads, levelled ground under flat areas), rebuilds the landscape, then settles the
  models onto the cut. Use it when the models are the truth and the ground under them should be
  level: a car park, a pitch, a building platform.
- **Adapt Terrain to Models** raises and lowers the ground to meet the models exactly where they
  already are, and levels nothing: a road keeps its climb. Models still on the flat plane are
  skipped, so fit them first.

**Fit Terrain to Models** and **Adapt Terrain to Models** always start from the ground as
downloaded, so pressing either twice gives the same result as pressing it once, and switching
between them does not compound. Each rebuilds the whole landscape of the selected terrain row (or
the first terrain found), so hand sculpting on it is lost. All four buttons are undoable.

**Which way each kind is fitted (advanced)** sets the rules the two Fit buttons follow:

| Rule | On | Off |
| --- | --- | --- |
| Drape roads, paths and railways | They follow the terrain, gaining vertices to bend with it | They are left as they are |
| Drape buildings (untick to cut pads) | Buildings sit on the ground beneath them | The ground is cut into a level pad under each, which needs terrain fine enough to express one |
| Flatten terrain under large surfaces | Parks, car parks, plazas and water are levelled into the ground, as on a real site | They drape over the slope |
| Tessellate draped areas | Areas are split so their surfaces follow the ground, every **Detail (m)** | A draped area lies flat at the lowest ground beneath it |

Pressing **Fit Models to Terrain** sets every rule to drape, because that is the instruction it
was given; **Fit Terrain to Models** sets large surfaces to flatten.

---

## Roads: streets that connect

![The Roads stage](images/roads.png)

OpenStreetMap draws a street as many separate ways, split wherever a mapper changed a tag. Built
directly, each way is a flat ribbon of its own, overlapping its neighbours at every corner. The
Roads stage reads those ways and rebuilds the streets as they are on the ground: one connected
network, with streets merged across the pieces they were mapped in, every arm trimmed back to
its junction, junction surfaces with curb returns, curbs along the edges and texture coordinates
in true metres.

**Build Road Network** reads every layer that carries streets at once, because a street crossing
from one layer into another only connects when both halves are there. The network stands in the
level as its own row, **Road Network**, under `GeoLayers/Roads` in the Outliner, and it stands
for the roads of the layers it was built from:

- It takes the place of their flat road ribbons, which step aside beneath it. Anything else in
  those layers, such as the buildings of an **All Features** download, is untouched.
- It shows and hides with them. Switching a roads layer off switches its streets off; built from
  several layers, the network shows while any of them is on.
- Removing one of them rebuilds the network from the layers that remain, or removes it with the
  last of them.
- Switching the **Road Network** row itself off brings the ribbons back, to compare the two.
  **Remove Road Network** restores them for good.

Building again replaces the network, so it is safe to run after new data arrives. It is undoable.

If terrain is standing under the roads, the network is draped over it. If not, it is built flat;
build terrain first and rebuild to drape it.

**Width scale** multiplies every road's width. The widths themselves come from each way's own
`width` tag where a mapper recorded one, otherwise from its lane count, otherwise from per-class
defaults in the road profile asset (`DA_GeoLayers_RoadProfiles`). Rebuild to apply a change.

### What the build reports

After a build, chips give counts, and each one's tooltip says what it means:

| Chip | Meaning |
| --- | --- |
| **N streets** | Street segments between junctions, after merging. |
| **N junctions** | Junctions built, trimmed and curbed. |
| **N simplified** | Junctions whose shape degenerated and were simplified to a convex outline. Worth a look, not a failure. Their positions are in the Output Log. |
| **N crossings** | Roads that cross at the same level without sharing a point. Real intersections share OpenStreetMap nodes, so these are mapping errors or non-OSM data, and the roads overlap there. |
| **N gores** | Forks at so shallow an angle that pulling the roads apart would build an enormous junction. They are built as gores instead: a small junction, with the two carriageways overlapping beyond it. |
| **N skipped** | Ways that claimed to be roads and were not built: construction and other lifecycle values, areas, duplicates, paths when paths are excluded, and ways too short to use. The tooltip lists which values were declined and how often. |

Features with no `highway` tag at all (buildings, land use, water) are never road candidates and
are not counted as skipped.

**Select N Skipped Way(s)** and **Select N Crossing Way(s)** select and frame the built geometry
carrying those ways, so they can be looked at rather than taken on trust. The Output Log lists
every skipped way's id with its reason, and every crossing's position with both way ids. A
crossing is reported rather than repaired, because a crossing without a shared point may be a
bridge whose layer tag is missing, and welding it to the street below would be worse. The fix is
in the source data.

### Cut Ground to Roads

After a build over terrain, **Cut Ground to Roads** rebuilds the terrain so the ground meets the
network: corridors levelled to the roads' own heights at their real widths, and pads at the
height of each junction. The network itself is untouched; the ground comes to it, and the other
layers are settled onto the new ground.

It always starts from the ground as downloaded, so pressing it twice means the same as once. It
replaces the whole landscape, so hand-sculpted edits to it are lost. The button needs the build
it cuts for: after reopening the level, build the network again first. It acts on the selected
terrain row, or the first terrain it finds.

**Remove Road Network** removes the network and its row, and the road ribbons it replaced come
back. The imported ways stay, so Build brings it back.

### Road preferences

In **Editor Preferences > Plugins > GeoLayers > Roads**:

| Preference | Default | Meaning |
| --- | --- | --- |
| Road Width Multiplier | 1.0 | The Width scale field. |
| Road Include Paths | On | Footways, cycleways, paths and steps join the network. Off builds a vehicle-only network, and the paths are counted as skipped. |
| Road Max Edges | 5,000 | A build larger than this refuses whole, with guidance, rather than holding the editor for minutes or presenting half a network. |
| Road Max Junction Extent Meters | 25 | How far a junction may reach from its centre before a shallow fork is built as a gore. |

The road materials, `M_GeoRoad_Surface` (asphalt with painted edge lines and a dashed centre
line) and `M_GeoRoad_Curb`, are created on the first build if they are missing.

---

## Data

![The Data stage](images/data.png)

Joins a spreadsheet to imported features and drives their appearance from its columns: buildings
coloured by energy rating, extruded by occupancy, a masterplan coloured by phase.

1. **Load CSV...** The first line that is neither empty nor a `#` comment is the header. Quoted
   cells may contain commas.
2. **Match features to rows.** Pick the **Feature tag** and the **Dataset column** that hold the
   same identifier. The tag list is read from the selected layer, so only keys that exist on its
   features are offered. **Match how** sets how strictly they must agree.
3. **Drive appearance from.** Pick a column for **Height**, **Colour**, **Line width** or
   **Opacity**. Anything left at *(none)* keeps the layer's own styling.
4. **Style 'Buildings' From Data**, named after the selected layer, rebuilds that layer with the
   mapping.

### Match modes

| Mode | Use when |
| --- | --- |
| Exact match | The two sources agree exactly, capital letters included. Spaces at either end are ignored. |
| Ignore case | They disagree about capitalisation. |
| Numeric, with tolerance | One side stores numbers as text, or writes `007` where the other has `7` or `7.0`. Values that are not numbers compare as text, ignoring case. |
| Dataset value starts the feature value | One value begins the other: the feature's identifier carries a suffix the dataset does not, or the other way round. Case is ignored. |
| Try other ID and name tags if it misses | Some features lack the chosen tag, or carry a value the dataset does not have, while another identifying tag would match. It ignores case, then tries the feature's other ids, refs, names and codes (`ref:bag`, `name:en`, `osm_id` and the like) and finally its OpenStreetMap id. Descriptive tags are never tried, so `building:levels=3` cannot match a row keyed `3`. |

When the same key appears on several rows, the first row wins.

### What each column does

**Height** extrudes polygons. Values are mapped from **Min** to **Max** onto **Metres**: Min
becomes no height, Max becomes the Metres value, and values in between are proportional. Values
outside the range are clamped to it. A column in any units (storeys, population, an arbitrary
index) therefore becomes a sensible building. **Fit Range To Data** sets Min and Max from the
column itself; without it, the usual first result is every feature flat at one end of the range.
**Metres** starts at 1, so set it to the height the largest value should reach: for storeys
from 0 to 40 at 3 m each, 120. A dataset height takes precedence over the feature's own
`height` or `building:levels` tag; a feature the dataset has no row for keeps its own.

**Colour** reads `#RRGGBB` or `#RRGGBBAA`, or three numbers from 0 to 255 or 0 to 1 separated by
commas, semicolons or spaces (`255,128,0`, `255 128 0`, `1 0.5 0`). In a CSV, quote a colour
written with commas: `"255,128,0"`. A column of plain numbers is ramped from cool blue to warm
red over its own range, fitted to the column each time the mapping is applied, so it needs no
setting. Any other text leaves the feature's colour alone.

**Line width** is in metres, for line features. **Opacity** accepts 0 to 1 or 0 to 100; like the
layer's own Opacity, it shows only through a material that reads vertex alpha.

Numbers may carry a unit or thousands separators: `1,234 kWh` reads as 1234.

### Reading the result

The line under the button reports how many features matched and how many rows went unused.
**A join that matches nothing still builds**, with the layer's own styling, exactly as though no
dataset were loaded, so the count is the only way to tell a working mapping from a wrong join key.
When nothing matches, the feature values that found no row are listed, which usually makes the
mismatch obvious. Unmatched features are never hidden or blacked out.

---

## Populate

![The Populate stage](images/populate.png)

Prepares roads and buildings for procedural population with PCG, in the two forms PCG reads
natively. None of it needs PCG to produce: the result is plain engine objects any tool can read,
and the stage works whether or not the PCG plugin is enabled (it says which). Enable PCG under
**Edit > Plugins** when you want graphs to consume the result.

The **Prepare ... for PCG** button acts on the selected feature layers, or on every feature layer
when none is selected, and its label says which: **Prepare 'Roads' for PCG**, **Prepare 3 layers
for PCG**, **Prepare all layers for PCG**. For each layer it writes:

- **Spline host actors**, one per road and one per building, in the Outliner under
  `GeoLayers/PCG`. Each carries its geometry as a spline and its attributes as `Name:Value` actor
  tags, which PCG's actor data reads as typed attributes. Filter on the tag `GeoLayers.Road` or
  `GeoLayers.Building` with a Get Actor Data node.
  - Roads: `RoadWidth`, `HighwayClass`, `Lanes`, `OneWay` (1, or −1 for a reversed one-way),
    `Surface`, `Bridge`, `Tunnel`, `LayerZ` (the grade-separation level) and `FeatureId`.
  - Buildings: `Height`, `Levels`, `RoofShape` and `FeatureId`.

  An attribute the source tags do not support is left out rather than guessed.
- **DataTables** under `/Game/GeoLayers/PCG`: `DT_GeoRoads_<layer>`, a point every 10 m along
  every road (position, width, highway class, distance along the road, and an edge id, currently
  the source feature's id), and `DT_GeoBuildings_<layer>`, one row per footprint (centroid,
  height, levels, roof shape, feature id). Load them with PCG's Load Data Table node.

Preparing a layer again replaces its hosts and updates its tables. Chips count the hosts staged,
the tables written, and the features skipped. *Skipped* is not an error: points of interest,
water and green space are simply not what PCG population consumes. A layer that would need more
than 2,000 host actors is refused whole, with a message, rather than staged in part; the other
layers still stage.

The red button under them removes the host actors of the selected feature layers, or every one of
them when none is selected; the button names its target (**Remove Staged Actors of 'Roads'**,
**...of 3 layers**, **...of all layers**). The DataTables stay; they are assets, deleted from the Content
Browser if unwanted.

Prepare for PCG before baking: a baked layer no longer carries the features this reads.

---

## Bake

![The Bake stage](images/bake.png)

GeoLayers geometry is procedural: it is rebuilt from the stored features every time the level
loads, and it gets no Nanite, no instancing and no baked lighting. Baking converts it to ordinary
static mesh assets.

**How much to merge**:

| Mode | Result |
| --- | --- |
| One mesh per feature class | The default. One mesh per class (buildings, roads, water...) per layer. |
| One mesh per layer | Fewest objects. |
| One mesh per feature | Every building stays separately selectable, editable in Modelling mode, and movable onto terrain afterwards, at the cost of an asset each: sensible for tens of features, not thousands. |

The **Bake ... to Static Meshes** button follows the same rule as Populate: the selected feature
layers, or all of them when none is selected, named on the button (**Bake 'Roads' to Static
Meshes**, **Bake all layers to Static Meshes**). It asks first, saying how many actors it will
bake. The meshes are written to `/Game/GeoLayers/StaticMeshes` with Nanite enabled, and
replace the procedural actors in the level under `GeoLayers/Baked`. A progress dialog lets you
cancel; whatever was baked by then is kept, and the rest stays procedural.

**Bake last.** A baked layer no longer carries its features, so Roads, Data and Populate have
nothing to read from it. Build the road network, join your data and prepare for PCG first. The
Layers card marks a baked layer with an *N baked* chip, Frame finds its meshes, and the Inspector
lists them. While the layer's features are still held, building it again replaces the meshes;
once the level has been reopened, the meshes are all that is left.

---

## Setup

![The Setup stage](images/setup.png)

Configuration done once rather than per import.

### Map Tile Provider

**GeoLayers ships no default tile provider.** The OpenStreetMap Foundation's tile policy forbids
redistributed software from hardcoding their servers, and the other free servers are
donation-funded, so the choice, and the conditions that come with it, are put in front of you.
The map is only for choosing an area; the data you download does not depend on it.

Pick a provider and press **Apply Tile Provider**. The note under the list states each provider's
terms (in amber for the community servers), and the line under that shows the URL that will be
used.

| Provider | Account | Notes |
| --- | --- | --- |
| OpenStreetMap (Standard) | None | The familiar OSM map. Light use only. |
| OpenStreetMap (Humanitarian) | None | Hosted by OpenStreetMap France; the same expectation of light use. |
| OpenTopoMap (terrain) | None | Contours and relief. Serves nothing past zoom 17. |
| Esri World Imagery (satellite) | None | Aerial photography: what you want for recognising a real site. Check Esri's terms before commercial use. |
| CARTO Positron (key) | Free key, by email | A pale basemap that imported geometry reads clearly over. Without a key CARTO serves every tile as an "API key required" watermark. |
| MapTiler Streets (key) | Free key | Free tier available. |
| Thunderforest Atlas (key) | Free key | Free tier available. |
| Stadia Alidade Smooth (key) | Free key | Free tier for non-commercial use. |
| Custom URL | Yours | Any template with `{z}`, `{x}` and `{y}`; `{s}` for a subdomain and `{key}` for your key. Placeholders are substituted by name, so a provider ordering its path `{z}/{y}/{x}` works. |

**Keys.** A provider that needs one shows a key field. The key is masked as you type, like every
credential field in the editor, and a **Get a free key** link under the Apply button opens the
provider's sign-up page. The key is saved outside every project, in your own user settings
folder (on Windows, `%LOCALAPPDATA%\GeoLayers\Keys.ini`), and the stored URL keeps a `{key}`
placeholder, so the key cannot be committed with a project or travel with a copy of one.

**Attribution** is drawn over the map, and Apply sets it to what the chosen provider requires.
For a custom URL, Apply fills in an OpenStreetMap credit; change it afterwards to what your
provider requires, under **GeoLayers Preferences > Map View > Tile Attribution**. Imagery draped
on terrain carries the same obligation when you publish.

### Default materials

**Generate** authors the material assets that read feature colours and points the level at them;
once they exist the button reads **Rebuild**, which is safe to run again: existing assets are
updated in place and colours you have customised are kept. Either way, every feature layer is
rebuilt and every terrain re-textured so they use the result, which puts terrain back in the
Natural view. See [Materials](#materials-and-feature-classes).

### Preferences and appearance

**GeoLayers Preferences...** opens **Editor Preferences > Plugins > GeoLayers**. These settings
are personal: they are saved per user and are not committed with the project.

| Category | Settings |
| --- | --- |
| Map View | Tile Url Template, Tile Subdomains, Tile Attribution, Tile User Agent, Max Cached Tiles (512, about 128 MB), Max Zoom |
| Terrain | Terrain Max Tiles and Terrain Resolution, the two fields on the Terrain stage |
| Vegetation | Vegetation Mesh (empty plants placeholder cones), Vegetation per Hectare (100), Vegetation Max Instances (50,000), Vegetation Height Meters (12; zero keeps the mesh's own size), Vegetation Scale Min and Max (0.7 to 1.3), Vegetation Width Ratio (for the placeholder only), Vegetation Seed |
| Roads | See [Road preferences](#road-preferences) |
| Workflow | Build After Import (on) |

Avoid the settings editor's **Set as Default** button on this page: it writes the whole section
into the project's Config folder, which is usually committed.

**Appearance...** opens **Project Settings > Plugins > GeoLayers Appearance**, which sets how the
panel looks. It is a project setting, saved to `Config/DefaultEditor.ini` and shared with the
team, and changes apply to an open panel at once.

| Setting | Meaning |
| --- | --- |
| Palette | **lAvArt Dark** (the shipped look), **Follow Editor Theme** (every colour from the editor's own theme, for a light editor or a studio theme), or **Custom**, which exposes every colour token. |
| Spacing Unit | The base of the spacing scale, 2 to 8. Larger reads better on a 4K display; smaller fits a laptop. |
| Card Radius, Control Radius | Corner rounding of the cards and of buttons and fields. |
| Rail Width | Width of the stage rail, 44 to 120. Too narrow clips its labels. |

---

## Materials and feature classes

Every feature is classified from its tags into one of eleven classes: building, road, path,
railway, water, waterway, green space, bare ground, barrier, land use and point of interest. The
most physically specific class wins, so a building on residential land is a building and a pond
in a park is water. The class decides the feature's material, and its colour unless the layer's
**Colour by class** is off, and it can decide
the height of a footprint with no `height` or `building:levels` tag: an untagged building stands
8 m tall and an untagged wall or fence 2 m, while every other class follows the layer's
**Default height**, flat unless you raise it. A real height tag beats a class default, and a
height from a joined dataset beats both. These class defaults
live in the material library asset, `DA_GeoLayers_Materials`, where they can be edited.

Class colours are written into the meshes as vertex colours, and vertex colours show through
nothing unless a material reads them. The default materials do: a master material reading vertex
colour, one instance per class for what colour cannot say (water glossier than asphalt, grass
matte), and a library asset wiring them together, all in the plugin's content folder under
`/GeoLayers/Materials`. The road and terrain master materials live there too. What GeoLayers
makes for one site, such as a terrain's banded material, goes into your project instead: see
[What GeoLayers writes into your project](#what-geolayers-writes-into-your-project).

The plugin's content folder is shared by every project that uses the plugin and is replaced when
the plugin updates. Edits to `DA_GeoLayers_Materials` or the class instances there therefore
apply to all your projects and do not survive an update. To keep custom class colours with one
project, install the plugin into that project's `Plugins` folder rather than the engine's.

If those materials are missing (deleted, or a copy of the plugin without its content), geometry
renders in plain grey and the Layers card shows the **No materials yet** callout. **Generate
Materials** on the callout, **Generate** in Setup, or the `GeoLayers.GenerateMaterials` console
command authors them again.

---

## What GeoLayers writes into your project

GeoLayers writes only what you ask it to make, and only under `/Game/GeoLayers` in your
project's Content folder, so it can be found, moved or deleted in one place:

| Folder | What lands there | Made by |
| --- | --- | --- |
| `/Game/GeoLayers/Terrain` | `MI_GeoLayers_<terrain>`, the terrain's banded material, and `MI_GeoLayers_<terrain>_<view>` for the Altitude, Slope and Heatmap views | Build Terrain, and choosing a terrain view |
| `/Game/GeoLayers/Imagery` | The basemap master material, `MI_GeoLayers_Imagery_<terrain>` and the downloaded basemap textures | Drape Imagery |
| `/Game/GeoLayers/StaticMeshes` | Baked meshes | Bake |
| `/Game/GeoLayers/PCG` | Data tables for PCG graphs | Populate |

The plugin's own content (`/GeoLayers/Materials`, `/GeoLayers/RoadProfiles`) is written only
when you ask: **Generate** in Setup and `GeoLayers.GenerateMaterials` save only the assets that
are missing or out of date, and `GeoLayers.GenerateRoadProfiles` resets the road profiles to the
shipped table, which is what it is for. Nothing is written when the editor starts.

Outside the project, GeoLayers keeps your editor preferences in the usual per-user editor
settings, and map-provider keys in `%LOCALAPPDATA%\GeoLayers\Keys.ini` on Windows, so neither is
committed with a project.

---

## Data sources and licences

GeoLayers ships no map data. Everything it shows is fetched from the service you choose, at the
moment you use it, and that service's terms apply to what you do with the result. The panel shows
each source's credit where the data appears. If you publish images, video or a packaged project
built from this data, the credit has to go with it.

| Data | Default source | Licence or terms | Credit to show |
| --- | --- | --- | --- |
| Features (buildings, roads, water, land use) | OpenStreetMap through the Overpass API | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/); the [Overpass usage policy](https://dev.overpass-api.de/overpass-doc/en/preface/commons.html) | © OpenStreetMap contributors |
| Place search | OpenStreetMap Nominatim | ODbL 1.0; the [Nominatim usage policy](https://operations.osmfoundation.org/policies/nominatim/) (at most one request a second) | © OpenStreetMap contributors |
| Map view and draped basemaps | The basemap you pick in Setup | Each provider's own terms. The OpenStreetMap standard tiles fall under the [tile usage policy](https://operations.osmfoundation.org/policies/tiles/), which rules out heavy or production use. Esri World Imagery falls under Esri's terms of use. Carto, MapTiler, Thunderforest and Stadia need a key and their own plan. | The provider's credit, which the map view draws and Drape Imagery repeats |
| Elevation | AWS Terrain Tiles (Terrarium encoding) | Open data from several public sources, mainly SRTM, GMTED2010, ETOPO1 and national elevation models; see the [Terrain Tiles attribution list](https://github.com/tilezen/joerd/blob/master/docs/attribution.md) | The sources listed there for your area |
| Land cover | ESA WorldCover 2021 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | © ESA WorldCover project 2021 / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium |
| Your own files (GeoJSON, KML, KMZ, CSV) | — | Whatever licence the file came with | As that licence requires |

The free services are run by volunteers or as public goods. See
[Respecting the free services](#respecting-the-free-services) for what GeoLayers does to stay
within their policies, and use a paid or self-hosted provider for anything that serves the
public at scale.

---

## Coordinates, origin and heights

GeoLayers projects WGS84 latitude and longitude onto a local **east-north-up tangent plane on the
WGS84 ellipsoid**. Positions are exact to the millimetre over tens of kilometres, with no PROJ
library or EPSG database involved.

- **Origin**: set by the first import, download or terrain build, from the centre of its own
  area. See [Where the world origin sits](#where-the-world-origin-sits).
- **Scale**: 1 metre is 100 Unreal units, Unreal's centimetre, so everything is at true size.
- **Axes**: north is Unreal X, east is Unreal Y, up is Unreal Z. Adopting Cesium's origin switches
  to Cesium's east-south-up.
- **Input**: WGS84 longitude and latitude in degrees. That is what makes a dependency-free
  projection possible, and it is what OpenStreetMap, GeoJSON and KML use. Data in a projected
  system (UTM, a national grid, Web Mercator metres) must be reprojected to WGS84, EPSG:4326,
  before import; QGIS does this on export.

The origin, scale and height settings belong to the level's reference system, which Blueprint
and Python can reach through the GeoLayers subsystem. Apart from moving the origin, the panel
does not expose them, and there is rarely a reason to change them.

### Height datums

There are two ways to state a height, and they disagree by tens of metres in parts of the world:

- **Orthometric**: above the geoid, near enough sea level. Public elevation data, site plans and
  national mapping use it.
- **Ellipsoidal**: above the WGS84 ellipsoid. Raw GNSS and RTK survey equipment reports it.

The difference is nearly constant across a site, so nothing looks broken: terrain and survey data
can each be correct and still sit tens of metres apart. The Terrain stage's **Geoid separation**
and **Convert to ellipsoidal heights** bring downloaded terrain onto the ellipsoid to match a
survey.

If you are combining GeoLayers with survey deliveries, ask for control in WGS84 geodetic
coordinates (latitude and longitude in decimal degrees, not a projected grid), for the height
datum to be stated with every delivery (and, if orthometric, the geoid model and separation), and
for a record of how the base station was set. An autonomously averaged base gives centimetre
precision relative to itself that can float metres in absolute terms, which is fine on its own
and wrong the moment the model has to line up with OpenStreetMap or a cadastral layer.

A legacy spherical projection mode is kept so older content does not move. Do not use it for new
work.

---

## Undo

Almost everything the panel does to the level can be reversed with **Edit > Undo**: removing
layers (including Remove All), building and clearing, cropping, fitting, terrain changes and
views, imagery, planting, the road network and its ground cut, PCG staging, data styling and
moving the origin. A GeoJSON, KML or KMZ import, or an OpenStreetMap download, is a single step
together with the geometry built from it; a download in pieces is one step per piece.

Undo does not delete assets already written to the Content Browser: baked meshes, DataTables,
imagery textures and generated materials stay on disk.

After an undo or redo, the panel brings its layer list back in step with the level and says so.
It reacts only to GeoLayers' own operations and to edits that touch what GeoLayers made, so
undoing an unrelated change elsewhere in the editor leaves the panel alone.

---

## Console commands

Type these in the editor's console (the **`** key, or **Window > Output Log**).

| Command | Does |
| --- | --- |
| `GeoLayers.Import <path>` | Imports a GeoJSON, KML or KMZ file exactly as the file buttons do, opening the panel if needed. Write `~` for a space in the path, and in the terrain names the commands below take. |
| `GeoLayers.ShowStage <stage>` | Switches the panel to a stage: `Region`, `Terrain`, `Roads`, `Data`, `Populate`, `Bake` or `Setup`. |
| `GeoLayers.OpenAttributes <layer>` | Opens the attribute table for a layer. |
| `GeoLayers.SetRegion <south> <west> <north> <east>` | Makes a region the working region, in decimal degrees, as drawing it on the map does. |
| `GeoLayers.BuildTerrain` | Builds terrain for the working region, as **Build Terrain** does. |
| `GeoLayers.Drape <source> [terrain]` | Drapes imagery over a terrain from a source in the Drape Imagery list, by key: `EsriImagery`, `OsmStandard`, `OpenTopoMap`, `OsmHumanitarian` or `EsriStreetNames`, and the map's own provider when it needs a key. Without a terrain name it drapes the selected terrain, or the first. |
| `GeoLayers.TerrainView <view> [terrain]` | Shows a view on a terrain: `Natural`, `Altitude`, `Slope`, `Heatmap`, or a draped basemap by its source key. |
| `GeoLayers.TerrainOverlay <source or None> [opacity] [terrain]` | Draws one of a terrain's basemaps over the one shown, at an opacity from 0 to 1. |
| `GeoLayers.Analyse <analysis> [smooth] [terrain]` | Analyses a terrain and draws it as a layer, as **Analyse** does: `slope`, `aspect`, `hillshade`, `relief`, `elevation`, `drainage`, `buildable` or `viewshed` (from the actor selected in the level), smoothed first by `smooth` metres. Without a terrain name it analyses the selected terrain, or the first. |
| `GeoLayers.FrameAll [Above]` | Moves the level camera to everything GeoLayers has put in the level; with `Above`, from straight overhead, as a plan. |
| `GeoLayers.SaveRegion` | Adds the working region to the saved regions, as **Save Current** does. |
| `GeoLayers.ImportRegions <path>` | Adds the regions in a GeoJSON, KML or KMZ file to the saved regions. |
| `GeoLayers.ExportRegions <path>` | Writes the selected saved regions, or all of them, to a `.geojson` or `.kml` file. |
| `GeoLayers.GenerateMaterials` | Authors the default materials, per-class instances, road materials and material library, without the panel open. |
| `GeoLayers.GenerateRoadMaterials` | Authors only the road surface and curb materials, if missing. |
| `GeoLayers.GenerateRoadProfiles` | Rewrites the road profile asset, `DA_GeoLayers_RoadProfiles`, resetting its widths to the shipped table. |
| `GeoLayers.ExportPCG` | Stages PCG host actors and writes DataTables for every layer, as Populate does. |
| `Lavart.CaptureTab <TabId> <File.png> [Width] [Height] [-delay=Seconds] [-pre=Command] [-float] [-quit]` | Saves a picture of an editor tab. `-pre` runs a console command first, with `~` for each space; `-float` captures the tab in a window of exactly Width x Height whether or not it is docked, which is how the panel is checked at small sizes; `-quit` closes the editor afterwards. Run the editor with `-RenderOffScreen` to capture without a window. |

`GeoLayers.Import`, `GeoLayers.ShowStage` and `Lavart.CaptureTab` are what produced the
pictures in this guide, from a command line like:

```text
UnrealEditor.exe MyProject.uproject -RenderOffScreen -unattended -nosplash
  -ExecCmds="GeoLayers.Import C:/Data/site.geojson,
             Lavart.CaptureTab GeoLayersTab C:/Shots/terrain.png 1440 900 -delay=15 -pre=GeoLayers.ShowStage~Terrain -quit"
```

---

## Troubleshooting

**Nothing appeared after importing or downloading.** It was probably built somewhere you are not
looking: select the layer and press **F**. Otherwise, check whether **Build After Import** is off
in Preferences, and press **Build**; or whether the layer's eye is closed.

**The map is blank.** No tile provider is chosen yet; see [Setup](#setup). If one is chosen and
it needs a key, check the key was saved.

**Features are in the wrong place.** Check the file is in WGS84 longitude and latitude; projected
coordinates are out of range and are skipped, which the status line reports. If the geometry is
correct but far from everything else, the origin belongs to an earlier import somewhere else:
**Frame All** finds it, and **Move Origin To This Region** brings it home.

**Sizes look wrong.** Everything is built at true size, 1 metre to 100 Unreal units, and the panel
has no scale setting. A site that looks too large or too small is usually a file in the wrong
coordinate system; see the point above.

**Everything is plain grey.** The default materials are missing. Use **Generate Materials** in the
Layers card, or **Generate** in Setup.

**Every building is the same height.** OpenStreetMap has no heights there, so every building gets
the building class's standard 8 m. Drive height from your own data in the Data stage, or change
the Building entry's default height in `DA_GeoLayers_Materials`.

**The download failed or timed out.** The public OpenStreetMap service is shared and sometimes
busy; GeoLayers retries by itself before reporting. Try a smaller region, **Download In Pieces**,
or wait a minute.

**Terrain floats above or sits below the buildings.** A height datum mismatch; see
[Height datums](#height-datums). If the buildings are on the flat plane rather than the terrain, press **Fit
Models to Terrain**.

**Surfaces flicker where they overlap.** Give one layer a small **Z offset**.

**A large import is slow to work with.** Download large sites in pieces so each can be hidden,
cleared or removed on its own; clear or hide layers you are not working on; and bake what is
settled.

**Bake says there is nothing to bake.** Baking converts geometry already in the level. Build the
layer first.

---

## Limits worth knowing

- **Formats**: OpenStreetMap by download; GeoJSON, KML and KMZ from files. Not Shapefile or
  GeoPackage, and not offline OpenStreetMap extracts (`.osm`, `.pbf`): export to GeoJSON from QGIS
  in the meantime.
- **Coordinates**: WGS84 only. Reproject anything else first.
- **Size**: built for sites and districts. One download covers about 5 km a side; larger areas
  come in pieces, never silently truncated.
- **Geometry**: buildings are extruded footprints with flat tops, without roof shapes or facades.
- **Data quality**: positions are exact, but the data is only as good as OpenStreetMap, which is
  contributed by volunteers. Heights are often missing. Treat it as context and massing, not a
  survey.

---
*GeoLayers is made by [lAvArt Studio](https://www.lavartstudio.com).*
