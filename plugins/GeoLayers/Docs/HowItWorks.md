# GeoLayers, explained

**A plain-language guide for architects, designers, and anyone who wants real-world context in
Unreal without becoming a GIS specialist.**

If you want the full reference — every button and every setting — read the
[User Guide](UserGuide.md). This document explains what the tool *is* and how the pieces fit
together.

---

## What it does

GeoLayers brings a real place into Unreal Engine.

You pick an area on a map, and it downloads the buildings, roads, water, parks and railways that
are there, then builds them as 3D geometry in your level — correctly positioned relative to one
another, at true size. It can also download elevation data for the same area and build the ground
underneath, drape satellite imagery over that ground, and plant trees where the land-cover maps
say there are woods.

Beyond that, it can rebuild the streets as one connected network with proper junctions and
curbs, colour or extrude buildings from a spreadsheet, and hand roads and buildings to Unreal's
procedural tools (PCG).

The typical use is **site context**: you have a building to design or present, and you want the
surrounding streets and massing around it quickly, without modelling them by hand.

---

## Where the data comes from

Everything is public and free. None of it is a survey — see [How accurate is it?](#how-accurate-is-it)

| What | Source | Notes |
|---|---|---|
| Buildings, roads, water, parks, railways | **OpenStreetMap** | Crowd-sourced, worldwide, quality varies by place |
| Your own data | **GeoJSON files** | Exported from QGIS, ArcGIS and most mapping tools |
| A boundary you traced | **Google Earth files (KML, KMZ)** | The shape comes in, and becomes the area to download |
| Ground and terrain | **Open elevation data** | AWS Terrain Tiles; no account needed |
| Photography on the ground | **Satellite imagery** | From the map provider you choose — see below |
| Trees and planting | **ESA WorldCover** | A global land-cover map; free to use, with credit to ESA |
| The background map you pick your area on | **Map tiles** | You choose a provider — see below |

### The background map needs setting up once

GeoLayers deliberately ships without a map provider, so the map panel starts blank. This is not a
fault. Public map servers are donation-funded, and their terms forbid plugins from hard-coding
them.

The blank map says so, and its **Choose a provider** button takes you to **Setup**, the cog at
the foot of the panel's left-hand rail. Pick a provider there and press **Apply**. Several free
options are listed; some need a free account key. The map is only used to *choose* an area — the
building and terrain data does not depend on it. The one exception is satellite imagery on the
ground, which comes from the same provider, so pick a satellite one if you want photography.

---

## The one idea worth understanding: the origin

This concept explains most of the confusion people hit, and it will be familiar if you have used a
project base point in Revit or a site datum in CAD.

Real-world coordinates are enormous — latitude and longitude describe a whole planet, and Unreal
cannot work at that scale without geometry falling apart. So GeoLayers picks **one point on Earth
and calls it zero**. Everything else is placed as a distance from it.

- The **first thing you import or generate** sets that origin, from the centre of its own area.
- Everything imported afterwards is placed relative to that same point.
- The Region stage always shows you where the origin currently is.

**Why it matters:** if you import a site in Munich and then, in the same level, pick an area in
Hamburg, the Hamburg geometry is placed *correctly* — 600 km from your level's centre. It looks
like the import failed. It didn't. You are looking at the wrong part of a very large world.

The panel warns you when a chosen area is more than 20 km from the origin, and offers **Move
Origin To This Region**, which recentres everything and rebuilds what you have already imported.
Terrain is the exception: remove it and build it again.

> **Rule of thumb:** one origin per level. For a different city, start a new level.

---

## The workflow

![The GeoLayers panel](images/region.png)

Down the left of the panel is a rail of stages, in the order the work usually goes. Only the
first is needed; the rest are optional, and you can skip any of them.

**Region — choose an area and bring the data in.** Pan and zoom the map, then drag out a box
with **Draw Region**, or hold Shift and drag. Or search for a place, paste coordinates, or press
**Use Visible Area**. The readout tells you how large the area is and warns if it is too big to
download in one go — in which case you can trim it, or download it in pieces.

Then choose what you want — buildings, roads, parks, water, railways, or everything — and press
**Download from OpenStreetMap**. If you already have the data, switch to **From a file** and load
GeoJSON, or the KML or KMZ that Google Earth exports. A Google Earth boundary also becomes the
area to download, so you never retype its corners.

**What arrives is built into your level straight away**, and the viewport jumps to show it.

**Terrain — the ground underneath.** Downloads elevation for the same area and builds an Unreal
landscape. From there you can drape satellite imagery over it, plant trees from land cover, and
make the ground and the buildings agree. Read [Heights](#heights-the-one-real-trap) first if you
are combining this with survey data.

**Roads — streets that connect.** Rebuilds the streets as one network. See
[Streets that connect](#streets-that-connect).

**Data — style from a spreadsheet.** Join a CSV to the imported features and drive their height,
colour or width from one of its columns. Useful for colouring a masterplan by phase, use class or
ownership, or sizing blocks from a schedule.

**Populate — for procedural tools.** Prepares roads and buildings for Unreal's PCG framework, if
you use it to scatter street furniture, trees or facades.

**Bake — for shipping.** Converts the generated geometry into ordinary static mesh assets. See
[Making it fast](#making-it-fast).

**Setup**, at the foot of the rail, holds the one-off settings: the map provider, the default
materials, and links to GeoLayers' preferences.

On the right, the **Layers** list shows everything GeoLayers has put in your level, and the
**Inspector** under it lists what is in the selected layer. Along the bottom, a status bar says
what just happened, and shows a **Stop** button while anything is downloading.

---

## Making it look right

### Layers

Imported data is organised into **layers**, much like CAD layers. Each has an eye to hide or show
it, a colour, and a count of what is in it. Right-click a layer for what you can do to it; as in
Unreal's Outliner, **F** frames it in the viewport, **H** hides it and **Delete** removes it.
Select a layer and you can set:

- **Line width** — how wide roads and paths are drawn, in metres
- **Z offset** — nudge a layer up or down so overlapping surfaces do not flicker
- **Default height** — how tall to extrude shapes that have no height recorded (buildings have a
  standard height of their own — see below)

> Styling changes save immediately but do **not** rebuild the geometry as you drag a slider. Press
> **Build** under the layer list to see them applied.

### Feature classes

Rather than relying on which download something arrived in, GeoLayers reads each feature's tags
and works out *what it actually is* — building, road, path, railway, water, waterway, green space,
bare ground, barrier, land use, or point of interest.

That classification decides which material it gets, so a park looks like a park and a road looks
like a road without you sorting anything by hand.

### Building heights

Where OpenStreetMap records a height or a number of storeys, GeoLayers uses it. Where it does not
— common outside major cities — every building gets a standard height of 8 metres, two or three
storeys.

So: a massing model, not a survey. If precise heights matter, set them from your own data in the
**Data** stage.

---

## Streets that connect

OpenStreetMap does not store a street as one object. Volunteers draw it as a chain of separate
pieces, split wherever something changes — the speed limit, the surface, a bus lane. Built
directly, each piece becomes a flat strip of its own, and at every corner the strips simply lie
on top of one another.

The **Roads** stage fixes that in one press. It reads all the imported pieces, works out which
ones join, and builds the streets as one network: pieces merged back into whole streets, every
arm trimmed back to its junction, junctions paved with curved curbs at the corners, and textures
measured in real metres. If there is terrain, the network follows it.

It is also honest about what it could not do, and shows you where:

- **Skipped** ways are things that claimed to be roads but could not be built — a road still
  under construction, an area drawn as a road, a duplicate. You can select them in the viewport,
  and the Output Log says why each was left out.
- **Crossings** are roads that pass through each other without meeting. Real junctions share a
  point in OpenStreetMap, so these are almost always mapping mistakes, or a bridge nobody tagged
  as one. They are reported rather than welded together, because welding a bridge to the street
  beneath it would be worse. The fix belongs in the map data.

Once the network stands, **Cut Ground to Roads** reshapes the terrain to meet it: level corridors
at the road's own height and width, and a flat pad under each junction. It rebuilds the whole
landscape, so do it before any hand sculpting, not after.

---

## How accurate is it?

Two separate questions, often confused.

**Positioning is precise.** GeoLayers projects real coordinates onto a local flat plane using a
proper geodetic method. Over a site a few kilometres across, positional error is millimetres. Place
a surveyed point and an OpenStreetMap building in the same level and they will be in the correct
relationship to each other.

**The data itself is only as good as OpenStreetMap.** It is contributed by volunteers. In
well-mapped cities, footprints are excellent. Elsewhere they may be simplified, out of date, or
missing altogether. Heights are frequently absent.

> **In short:** trust the *positions*, verify the *content*. GeoLayers is a context and massing
> tool, not a replacement for a site survey or a title plan.

---

## Heights: the one real trap

Worth two minutes, because when this is wrong, nothing *looks* wrong.

There are two different ways to say how high something is:

- **Orthometric** — height above sea level. What ordnance survey data, site plans and public
  elevation data use.
- **Ellipsoidal** — height above a mathematical model of the Earth. What raw GPS and GNSS/RTK
  survey equipment reports.

The two disagree — by tens of metres in some parts of the world — and the difference changes
smoothly across a region, so nothing looks obviously broken. Terrain and buildings can each be
individually correct while sitting tens of metres apart vertically.

Public elevation data is **orthometric**. Survey deliveries are usually **ellipsoidal**. If you are
mixing the two, enter your local geoid separation in the Terrain stage and tick **Convert to
ellipsoidal heights**. If you are only using public data and no survey, you can ignore this
entirely.

---

## Making it fast

Imported geometry is **procedural** — rebuilt every time the level loads. That is convenient while
you iterate, but it means no Nanite, no baked lighting, and slower loads.

The **Bake** stage converts it into normal static mesh assets in your content browser. After that
it behaves like any other model you imported: Nanite works, lighting bakes, packaging works.

**Bake when the context is settled**, not while you are still adjusting it — baking replaces the
live geometry with fixed assets, and a baked layer no longer carries the data behind it. Build
the road network, join your spreadsheet and prepare for PCG first.

---

## When something looks wrong

| What you see | Almost always |
|---|---|
| Nothing appeared after downloading | It was built out of view — select the layer and press **F**. If *Build after import* is switched off in the preferences, press **Build** |
| The map panel is blank | No map provider chosen yet — press **Choose a provider** on the map |
| Everything is plain grey | The default materials are missing — **Generate** them in Setup |
| Geometry is miles from your level | The origin is somewhere else — use **Move Origin To This Region** |
| Every building is the same height | OpenStreetMap has no heights there, so each gets the standard 8 metres; supply your own in the Data stage |
| Buildings cut through the hillside | They have not been fitted yet — **Fit Models to Terrain** in the Terrain stage |
| Terrain floats above or below the buildings | Height datum mismatch — see [Heights](#heights-the-one-real-trap) |
| The download failed or timed out | The public OpenStreetMap servers are shared and busy; try a smaller area, download in pieces, or wait |
| Surfaces flicker where they overlap | Give one layer a small **Z offset** |

---

## What it is not

- **Not a survey instrument.** Positions are precise; the underlying data is crowd-sourced.
- **Not a full GIS.** It reads OpenStreetMap, GeoJSON and Google Earth's KML and KMZ — not
  Shapefile or GeoPackage.
- **Not a detailed modeller.** Buildings are extruded footprints: flat-topped massing, with no
  facades, roof shapes or interiors. The ground can wear satellite imagery and trees, but the
  buildings stay simple.
- **Not for a whole country at once.** It is built for sites and districts, a few kilometres
  across. Larger areas are downloaded in pieces, never silently cut short.

---

*GeoLayers is made by [lAvArt Studio](https://www.lavartstudio.com). For the complete reference,
see the [User Guide](UserGuide.md).*
