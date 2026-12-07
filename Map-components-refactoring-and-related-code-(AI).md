Context: Maplibre to openalayers migration [#5044](https://github.com/c2corg/c2c_ui/issues/5044)

Module map, what is done, what is left.

Current state: dd7e58b (the geometry editor on MapLibre) + 39513e9 `refactor(map): one way to read GPS files` +
f719986 `refactor(map): remove the OpenLayers leftovers of the document maps`, pushed to c2corg/c2c_ui#5491.

**About the numbers**: the measures were taken at dd7e58b.

How the numbers were measured:
- `npm run build` (BUILD_ENV=camptocamp, the production build).
- A second build, `BUILD_ENV=github GITHUB_PAGES_BRANCH=master npx vite build`, to get the visualizer's
  `dist/bundle-analyzis.html`. The visualizer runs only for that configuration (`vite.config.ts:96-125`, `:328-333`).
- "min" is minified bytes. "gz" is gzip -9 of the file. "rendered" is the visualizer's size before minification, used
  only for the proportions inside a chunk.

---

# Map of the map code

### 2.1 Dependency diagram (static imports; dashed = dynamic `import()`)

```mermaid
graph LR
  subgraph Pages
    MapBox[MapBox.vue<br/>route/outing/waypoint pages] -->|map-view async| C2cMap
    Nearby[NearbyStopsSection] -->|map-view| C2cMap
    PlanATrip[PlanATripSection] -->|map-view| C2cMap
    DocsView[DocumentsView / Itinevert / DiffView / OutingStatisticsView] -->|map-view| C2cMap
    WPMap[WaypointsMapView /map] -->|map-view| C2cMap
    WPMap --> TracksPanel[MapTracksPanel]
    MapInput[MapInputRow edition] -->|static import| C2cMap
    MapInput --> GpsFileUpload & GpsUploadModal
  end
  GenericComp[generic-components.ts<br/>map-view = defineAsyncComponent] -.-> C2cMap
  Offline[stores/offline.ts keepCode] -.-> C2cMap

  subgraph C2cMap.vue chunk
    C2cMap --> MapEditToolbar & LayerButton & MapDocumentSheet & Biodiv[BiodivInformation] & Swiss[SwissProtectionAreaInformation]
    MapDocumentSheet --> DocumentSheet
    C2cMap --> TrackEditor[track-editor.ts] --> undo[undo-stack] & ops[track-ops.ts]
    C2cMap --> trackTimes[track-times.ts]
    C2cMap --> flightLayers[map-3d-flight-layers] --> flight[map-3d-flight]
    C2cMap --> m3d[map-3d-layers / -markers / -vector / map-slopes]
    C2cMap --> scroll[scroll-passthrough]
  end
  C2cMap --> density[density-overlays.ts] --> mapdocs[map-documents.ts]
  C2cMap --> layers[map-layers.ts] & urlstate[map-url-state.ts] & terrain[map-3d-terrain.ts]
  C2cMap --> geometry[js/geo/geometry.ts<br/>lineCoordinates, distance]
  C2cMap -.-> Flyover[MapFlyover.vue] --> flyoverTs[map-3d-flyover / -prefetch / -quality] --> flight
  C2cMap -.-> Panorama[MapPanorama.vue] --> panoTs[panorama-client/-draw/-peaks, sun-position, PanoramaMiniMap, PeakSheet]
  C2cMap -.-> Camera[CameraView.vue] --> panoCam[panorama-camera, panorama-peaks, PeakSheet]
  flightLayers -.-> deck[deck.gl]
  panoTs --> worker[panorama.worker.ts] --> terrain

  subgraph GPS files
    gpsinput[js/geo/gps-file-input.ts<br/>accept, loadGpsFile, readGpsInput] --> gpsfile[js/geo/gps-file.ts<br/>types, GeoJSON, merge, figures]
    gpsinput -.-> gpsread[js/geo/gps-file-read.ts<br/>GPX/KML/TCX/FIT via OpenLayers]
    gpsread --> gpsfile
    gpsfile --> stats[track-statistics.ts] & ttime[track-time.ts] & geometry
    filedrop[js/composables/file-drop.ts]
  end
  TracksPanel --> gpsinput
  TracksPanel --> store[stores/gps-files] --> gpsfile
  WPMap --> filedrop
  WPMap --> docgeom
  MapInput --> gpsinput & filedrop
  GpsFileUpload --> gpsinput
  MapInput --> docgeom[track-edit/document-geometry.ts<br/>document + GPS track conversions] --> ops & ttime & geometry
  ops --> geometry
  stats --> geometry
  outingfill[js/outing-fill.ts] --> stats
  MapBox --> density
  Offline --> layers
  Yeti[YetiView + components/yeti/*] --> olLayers[map-layers-ol.ts] --> layers
  Yeti --> olLib[js/libs/ol.ts]
```

### 2.2 One line per module (line counts from dd7e58b; ~ where the commits changed them)

**`src/components/map/` (Vue)**
- `C2cMap.vue` (~4780): the MapLibre map of the whole site. It holds the documents, the layer catalogue and panel, the
  overlays, the edition, geolocation, protection areas, 3D, the flyover, panorama and camera entry points, and the URL
  and storage settings. See §3.
- `MapEditToolbar.vue` (299): the buttons of the geometry editor (presentational, emits `MapEditAction`).
- `LayerButton.vue` (~200): one tile of the layer panel. Plain props: `layer` `{title, image, color, country}`,
  `v-model:opacity` (its presence makes the layer configurable). The OpenLayers `get/set` API and the 3 C2cMap adapters
  are **gone** (f719986). Yeti has its own `components/yeti/LayerButton.vue`, unchanged.
- `MapDocumentSheet.vue` (477) → `DocumentSheet.vue` (298): the sheet of a clicked document. `PeakSheet.vue` (85) reuses
  DocumentSheet.
- `BiodivInformation.vue` (77), `SwissProtectionAreaInformation.vue` (83): the protection-area popups.
- `MapFlyover.vue` (754, lazy), `MapPanorama.vue` (1123, lazy) + `PanoramaMiniMap.vue` (196), `CameraView.vue` (1735,
  lazy).
- `MapTracksPanel.vue` (~750): the /map side panel. It holds the GPS files (imported through `loadGpsFile`; export,
  merge, colours, profile) **and** the waypoint and overlay-track lists.
- `GpsFileUpload.vue` (~45): the file button, which emits the chosen `File` (event `file`). `GpsUploadModal.vue` (~55):
  the tracker/file modal, which emits a `GpsInput`.

**`src/components/map/` (TS)**
- `map-layers.ts` (446): the layer catalogue as data + `rasterSource`. It is in the entry chunk through
  `stores/offline.ts` → `pwa/offline-assets.ts`.
- `map-layers-ol.ts` (50): OpenLayers layers from the catalogue, **for Yeti only**. Its header is fixed.
- `map-documents.ts` (596): documents → GeoJSON features + MapLibre layer specs, icons, labels. Its header is fixed.
- ~~`map-utils.ts`~~: **deleted** with its spec (it was dead).
- `density-overlays.ts` (284): the Tracks/Routes overlays **and** the page-level filter builders
  (`documentOverlayFilters` / `searchOverlayFilters`, imported by 6 pages).
- `track-editor.ts` (1219, + css 69): the MapLibre geometry editor (a class, no Vue).
- `track-times.ts` (199): the times of an outing at its key points (it uses `distance()`). The drawing loop is still in
  C2cMap.
- `map-url-state.ts` (183), `map-url-keys.ts` (17), `default-extents.ts` (7): the map settings in the URL and
  localStorage.
- `map-slopes.ts` (157), `map-3d-terrain.ts` (154), `map-3d-layers.ts` (141), `map-3d-vector.ts` (110),
  `map-3d-markers.ts` (34, header fixed).
- `map-3d-flight.ts` (433), `map-3d-flight-layers.ts` (346): flights + deck.gl (lazy). `map-3d-flyover.ts` (543),
  `map-3d-prefetch.ts` (191), `map-3d-quality.ts` (96): the flyover (lazy).
- `panorama*.ts`, `panorama.worker.ts`, `sun-position.ts`: the panorama engine. The headers of `panorama-camera.ts`
  (now `CameraView.vue`) and `sun-position.ts` (now `MapPanorama.vue`) are fixed.
- `scroll-passthrough.ts` (84). `maplibre-mock.ts` (341), `test-utils.ts` (60): spec support only.
- `map-controls.css` (202): the look of the OpenLayers controls, with the `ol-*` class names (still to do, §2.3).
- `README.md`: now says what is where, and that `map-layers-ol.ts` and `js/libs/ol.ts` are for Yeti only.

**`src/js/geo/`**
- **`geometry.ts` (new)**: `lineCoordinates()` (the lines of a LineString/MultiLineString), `distance()` (haversine,
  metres), `EARTH_RADIUS`.
- **`gps-file-input.ts` (new)**: `gpsFileAccept()`, `isFitFile`, `readFileContent`, `readGpsContent`, `loadGpsFile`,
  `GpsInput` + `readGpsInput`. GeoJSON is read here without OpenLayers; the other formats lazy-load `gps-file-read`.
- `gps-file.ts` (~200): GpsFile/GpsTrack types, `gpsFileOf` (features → GpsFile, shared by GeoJSON and the OpenLayers
  formats), `readGeoJson`, `parseJsonObject`, extent, `mergeTracks` (by `byStartTime`), figures, GPX export.
- `gps-file-read.ts` (~70): GPX, KML, TCX, FIT read by OpenLayers (lazy). JSON content goes to `readGeoJson`.
- `track-time.ts` (~60): `pointTime` (s/ms), `linesWithSeconds`, and now `startTime`, `endTime`, `byStartTime`.
- `track-statistics.ts` (~370): profile + key figures, now the **only** climb computation (statistics page, /map panel,
  outing form). New: `elevationOf` / `MAX_ELEVATION` (0 and ≥ 9000 m are no elevation). `haversineKm` was replaced by
  `distance()`.
- `track-edit/document-geometry.ts` (~180): API document ↔ EditGeometry, GPS lines → document track (`importedGeometry`,
  `trackTimes` now ms-aware), and **GPS track ↔ EditGeometry** (`gpsTrackEditGeometry`, `gpsTrackGeometry`). Its header
  is fixed.
- `track-edit/track-ops.ts` (~530): the editor operations + `linesOf` / `linesGeometry`. It uses `distance()` from
  `geometry.ts`. `undo-stack.ts` (55).
- `projection.ts`, `formats.ts`, `elevation.ts`, `locate-images.ts` (uses `lineCoordinates`), `simplify.ts`,
  `polyline.ts`: unchanged roles.

**Composables, stores, other**
- **`js/composables/file-drop.ts` (new)**: `useFileDrop(onFiles, enabled?)` → `{ dragging, listeners }`, used by
  WaypointsMapView (drop zone) and MapInputRow.
- `stores/gps-files.ts` (177): the /map GPS files in IndexedDB. `stores/offline.ts` (380): prefetches C2cMap for offline
  use (`:49-53`). **Any chunk split off C2cMap must be added there.**
- `js/outing-fill.ts`: `trackFigures` now goes through `track-statistics`. There is **no more `ol/proj`**.
- `js/libs/ol.ts` (143): OpenLayers, **Yeti only**.
- Map consumers (MapBox, NearbyStopsSection, PlanATripSection, DocumentsView): their map ref is now `mapInstance`
  (formerly `olMap`; `mapView` would resolve the `<map-view>` tag to the ref).

### 2.3 Verdict: does the split follow the features?

Where it does (keep it):
- The pure engines sit next to their views and are tested alone: track-ops/undo-stack ← track-editor ←
  MapEditToolbar, the flyover helpers ← MapFlyover, the panorama code ← MapPanorama, panorama-camera ← CameraView.
- `map-layers.ts` is engine-free data, shared with Yeti. `projection.ts` has no OpenLayers.
- **GPS files now have one entry point** (`gps-file-input.ts`) over `gps-file.ts` / `gps-file-read.ts`. Geometry and
  time helpers each have one home (`geometry.ts`, `track-time.ts`).

Where it still does not:
1. **C2cMap is about 12 features in one component.** Each feature's wiring stays in C2cMap: overlays, geolocation,
   layer panel, track-times drawing, flyover orchestration. See the plan in §3.3.
2. **`density-overlays.ts` mixes map layers and page filters.** This is a cohesion issue: the size cost is small.
3. **MapTracksPanel** holds two features (GPS files, and the waypoint and overlay lists).
4. **OpenLayers leftovers still there**:
   - `map-layers-ol.ts` and `js/libs/ol.ts`: Yeti only, keep them until Yeti moves.
   - `gps-file-read.ts` (GPX/KML/TCX/FIT readers): the real remaining OpenLayers dependency of the document maps.
   - The `ol-*` CSS class names of C2cMap and `map-controls.css`: about 175 uses, specs included. `map-controls.css`
     is written to coexist with the `ol/ol.css` that Yeti loads globally. Renaming them is a follow-up.

   **Done**: `map-utils.ts`, the LayerButton `get/set` API and adapters, the stale headers, the `olMap` refs, and
   `ol/proj` in outing-fill.

---

## 3. C2cMap.vue: size, bundle, refactoring plan

### 3.1 Line counts (measured at dd7e58b: 4815 lines; now ~4780, ranges shifted by up to ~40 lines)

| Part | Lines | Range (dd7e58b) |
|---|---:|---|
| **Template** | 473 | 1-474 |
| ├ root, position line | 37 | 1-37 |
| ├ top-left controls (zoom, fullscreen, pin, compass, locate, camera, layers button) | 79 | 38-116 |
| ├ edit toolbar | 11 | 117-127 |
| ├ 3D / panorama / camera / flyover | 65 | 128-192 |
| ├ layer panel | ~114 | 193-306 |
| ├ filter checkbox, recenter, place search, edit-OSM link | ~54 | 307-360 |
| ├ offline chip, slopes legend, attributions | 48 | 361-408 |
| ├ overlay track panel | 45 | 409-453 |
| └ sheet + protection popups | 20 | 454-473 |
| **Script** | 3533 (now ~3500) | 476-4008 |
| ├ imports, constants, types | 201 | 476-676 |
| ├ props (27) / emits (13) | 152 | 677-828 |
| ├ setup: settings, offline, layer panel state, buttons, attributions | 250 (now ~220: adapters gone) | 829-1078 |
| ├ documents | 80 | 1079-1158 |
| ├ track times | 115 (now ~110) | 1159-1273 |
| ├ view: fit, extents, filter outline, bbox to URL | 255 | 1274-1528 |
| ├ layers & `style()` | 313 | 1529-1841 |
| ├ pointer | 110 | 1842-1951 |
| ├ sheet & click | 170 | 1952-2121 |
| ├ density overlays | 306 | 2122-2168 + 2277-2535 |
| ├ edition | 108 | 2169-2276 |
| ├ geolocation + compass | 239 (now ~230: `distanceBetween` gone) | 2536-2774 |
| ├ place search (photon) | 32 | 2775-2806 |
| ├ public transport stops | 33 | 2807-2839 |
| ├ protection areas | 87 | 2840-2926 |
| ├ fullscreen | 36 | 2927-2962 |
| ├ elevation-profile cursor | 50 | 2963-3012 |
| ├ 3D | 235 | 3013-3247 |
| ├ flyover | 170 | 3248-3279 + 3494-3631 |
| ├ panorama | 116 | 3280-3395 |
| ├ camera | 98 (now ~92) | 3396-3493 |
| ├ north / resize | 26 | 3632-3657 |
| └ lifecycle: watchers (settings/URL sync ~110), onMounted (~100), unmount, expose | 351 | 3658-4008 |
| **Style** | 806 | 4010-4815 |
| ├ base, cursors, scroll, offline chip/status | 65 | 4011-4075 |
| ├ compass + position | 95 | 4076-4170 |
| ├ markers, labels | 63 | 4171-4210, 4638-4660 |
| ├ layer panel | 184 | 4211-4394 |
| ├ panorama/3D/play/flyover buttons | 62 | 4395-4456 |
| ├ filter, recenter, search, edit link | 58 | 4457-4514 |
| ├ track tooltip + panel + sheet placement | 123 | 4515-4637 |
| ├ track times | 81 | 4661-4741 |
| └ 3D markers | 74 | 4742-4815 |

### 3.2 What a document page loads (outing page, production build at dd7e58b, not recomputed)

`OutingView` → `MapBox` → `<map-view>` (async `C2cMap`, `generic-components.ts:32-33`):

| | files | min | gz |
|---|---:|---:|---:|
| Entry (index + vendor + ...) | 17 | 1045.9 KiB | 345.4 KiB |
| OutingView page without the map | 45 | 1623.0 KiB | 511.2 KiB |
| OutingView + C2cMap | 52 | 2943.7 KiB | **928.8 KiB** |
| ⇒ the map's own increment | 7 | 1320.7 KiB | **417.6 KiB** |
| of which `C2cMap-*.js` | 1 | 1185.0 KiB | 331.3 KiB |
| of which **`asset-urls-*.js`** | 1 | 120.5 KiB | **79.1 KiB** |
| of which track-ops, map-3d-terrain, time-zone, ... | 5 | ~15 KiB | ~7 KiB |
| + MapLibre worker (fetched when the map starts) | 1 | 543.6 KiB | 155.6 KiB |
| + `C2cMap-*.css` (70 KiB of it is `maplibre-gl.css`) | 1 | 96.5 KiB | 14.9 KiB |

After the two commits, the production build still reports `C2cMap-*.js` at 1185 KiB (342.0 kB gzip in Vite's output).
The OutingEditionView chunk no longer pulls the OpenLayers `proj` chunk (15.6 KiB min).

**Inside the C2cMap chunk** (visualizer): 1544.6 KiB rendered, of which **maplibre-gl 1302.8 (84 %)**. Our code is
about 242 KiB rendered (~64 KiB gz summed per module): C2cMap script 124.5, track-editor 32.6, MapDocumentSheet 17.9,
MapEditToolbar 12.3, map-3d-flight 9.7, map-3d-flight-layers 8.1, DocumentSheet 4.9, map-slopes 4.7, track-times 4.5,
SwissProtectionAreaInformation 4.1, LayerButton 3.6, map-3d-layers 3.5, BiodivInformation 3.4, map-3d-vector 2.0,
scroll-passthrough 1.9, undo-stack 0.8, map-3d-markers 0.7.

**The `asset-urls` surprise (still open)**: `LayerButton.vue` imports `assetUrl` from `src/js/asset-urls.ts`. That
module eager-globs 6 image folders, and images under 4 KiB are inlined as base64 (37 JPEG + 11 PNG data URIs). Every
page with a map downloads the Yeti layer thumbnails (65.5 KiB rendered), the tracking logos (11.4), and the boxes and
Itinevert images, besides the map layer thumbnails it needs (41.8). **About 60 KiB gz of the 418 KiB map increment are
images of other features.**

**Already lazy**:

| What | Size | Loaded |
|---|---|---|
| MapFlyover | 20.6 KiB min / 8.6 gz, + flyover helpers | on the first play |
| MapPanorama | 21.3 / 8.8, + panorama-peaks 15.2 / 6.6, + worker | when the panorama opens |
| CameraView | 26.2 / 10.6 | when the camera view opens |
| deck.gl | about 1 MB min / ~330 KiB gz | only for a paragliding track in 3D |
| gps-file-read + OpenLayers formats | ~50 KiB gz | on the first GPX/KML/TCX/FIT file; GeoJSON no longer loads it |
| MapLibre worker | 543.6 KiB / 155.6 KiB gz | when the map starts |

**Still static but only needed sometimes**:
- The editor: track-editor + MapEditToolbar + undo-stack ≈ 45.7 KiB rendered / ~10 KiB gz, + the track-ops chunk
  (7.2 KiB min / 3.0 gz). Only MapInputRow and /map need it.
- The flight detection: ≈ 17.8 rendered / ~6 gz, only needed when 3D opens.
- The protection-area popups: ~8 rendered / ~3 gz, only for routes and waypoints.

**Upper bound**: maplibre-gl is 315 of the ~379 KiB gz of the chunk. Lazy-loading every optional feature saves about
**20-25 KiB gz**. The asset-urls fix saves ~60 KiB gz on its own.

### 3.3 Incremental plan (each step shippable alone, ordered by value/risk)

The rules every extraction keeps:
- **The map stays non-reactive** ("Vue proxies break WebGL map objects"). Composables receive a plain context
  `{ map: () => MapLibreMap | null, loaded, is3d, online }`, never a `ref(map)`.
- **Order of events and layers**:
  - `style()` declares every layer in one order.
  - On `load`, `showLayers → drawUserTracks → updateEditor → loadProtectionAreas → updateDensityOverlays` run in that
    order.
  - The `movestart` / `moveend` / `click` handlers mix features.
  - Composables should expose hooks that C2cMap calls in today's order, and should not add layers themselves. (The line
    refs of these handlers are from dd7e58b, ~`:3860-3900` now.)
- **Specs**: `C2cMap.spec.ts` is black-box (the mock state, the DOM, the router, the exposed methods). Async children
  need `flushPromises`. `vi.mock('./CameraView.vue')` is path-based. The mock records layer order.
- **Offline**: add every new lazy chunk to `stores/offline.ts:49-53`.
- **Naming**: a ref or const named like a global component (`mapView` for `<map-view>`) shadows it in `<script setup>`.
  This broke 46 specs during f719986.

| # | Step | Size | C2cMap lines (≈) | Document-page JS | Risk | Status |
|---|---|:--:|--:|--:|---|---|
| 0 | Split `asset-urls.ts` by folder, or give `LayerButton` its own `import.meta.glob('@/assets/img/layers/*')` | S | 0 | **≈ −60 KiB gz** | Low | **To do (next PR)** |
| 1 | Delete `map-utils.ts` + spec, fix the stale headers, rename the `olMap` refs | S | 0 | 0 | None | **Done** (f719986) |
| 2 | `LayerButton` with plain props and `v-model:opacity`, without the 3 adapters | S | −30 | 0 | Low | **Done** (f719986) |
| 3 | **Edition lazy**: `useMapEditor` with `await import('./track-editor')`, `MapEditToolbar` async, the `onEditAction` switch moved into `TrackEditor.apply(action)`, `props.edit` instead of `editor` in the click guards | M | ~−110 | ≈ −13 KiB gz | Medium: offline prefetch, `setPaused` sync on `is3d`, edition specs | To do |
| 4 | **Overlays**: `useDensityOverlays` + `MapOverlayTrackPanel.vue` | M | ~−470 | ~0 (−3 KiB gz with a lazy panel) | Medium: click priority, overlay specs | To do |
| 5 | **Layer panel**: `useMapLayerSettings` + `MapLayerPanel.vue` (the settings object as one prop) | M | ~−420 (adapters already gone) | ~0 | Medium | To do |
| 6 | **Geolocation**: `useFollowPosition` + its CSS | S/M | ~−320 | 0 | Low/medium | To do |
| 7 | Track times: a `TrackTimesLayer` class in `track-times.ts`, CSS in `track-times.css` | S | ~−165 | 0 | Low | To do |
| 8 | `useMapUrlSync` (settings in the URL and storage) | S | ~−110 | 0 | Medium: replaceRoute loops | To do |
| 9 | Flyover orchestration (`startFlyover` / `stopFlyover` / `restoreView` / `currentCamera`) moved to the lazy side | M | ~−140 | −2-3 KiB gz | Medium | To do |
| 10 | `useProtectionAreas` + async popups | S | ~−90 | −3 KiB gz | Low | To do |
| 11 | Flights lazy: `import('./map-3d-flight-layers')` in `open3d` / `redraw3d` | S | ~0 | −6 KiB gz | Low/medium | To do |
| 12 | `MapPlaceSearch.vue` | S | ~−80 | 0 | Low | To do |
| 13 | Rename the `ol-*` classes of C2cMap / `map-controls.css` (+ specs, ~175 uses). Check them against the global `ol/ol.css` of Yeti first | S/M | 0 | 0 | Medium: visual regressions on pages visited after Yeti | To do |
| 14 | Yeti: GPX reading and accept list with `gps-file-input.ts` once Yeti leaves OpenLayers; then replace the OpenLayers readers of `gps-file-read.ts` | L | 0 | 0 | Medium | To do |

Remaining total for steps 3-12: about **−1,900 lines (C2cMap ~4780 → ~2,900)**, approximate. **≈ −85 KiB gz** of the
418 KiB gz map increment of a document page, ~60 of it from step 0, which does not touch C2cMap.

**Not worth splitting**:
- The core (documents, view/fit/filter, `style()` / `showLayers`, pointer, sheet and click; ~1,300 lines).
- 3D as a `use3dView`: only step 11 is worth it.
- CameraView and MapPanorama: already lazy and self-contained.
- Moving `documentOverlayFilters` out of `density-overlays.ts`: cleaner, but no size gain.
