# PMTiles WLX  

A read-only Total Commander Lister for local PMTiles v3 files. Tiles are read directly from the file; no server or internet access is required. The map starts at the position and zoom level stored in the archive.  

![prev](prev.png)

---

## Usage  

- Drag with the left mouse button: move the map. A short click on a named street displays its name as a tooltip at the click point; a dragging motion does not open a tooltip.  
- Mouse wheel or `+` / `-`: zoom; after reaching the highest archive zoom level, further zooming increases to 200 % (`ZL15+`) and 400 % (`ZL15++`). Arrow keys: move.  
- `Home`: return to the archive's starting position.  
- For vector maps, **Labels** in the bottom right opens a window for individual categories and all labels. It can also be accessed via right-click or, when the map has focus, by pressing `L`, and remains open when switching maps. Clicking the button again, the close cross, or **Close** closes the window. Changes apply immediately to all open maps and zoom levels. The plugin saves them in `PMTiles.ini` next to the plugin file; if it cannot write there, an error message appears.  
- Zoom, usage hint, and source attribution are displayed together on one line below the map; the source attribution is located immediately to the left of **Labels**.  

## Supported Data and Limitations  

PMTiles v3 with uncompressed, gzip-, Brotli-, and Zstandard-compressed directories and tiles are supported. PNG, JPEG, WebP, AVIF, and MVT as well as MLT tiles with layer tag 0x01 or 0x02 are rendered. For WebP and AVIF, the included decoder DLL is used; transparency is blended with the map background color.  

The built-in vector style is generic: polygons, lines, and points are colored according to source layers. Names and references from all layers are drawn as a separate layer above the areas and can cross tile boundaries. The categories group source layers: places (`place`, `places`, `locality`), water bodies (`water`, `water_name`), roads and paths (`roads`, `transportation_name`), other POIs (`pois`), shops, buildings (`buildings`), and others. Shops are recognized based on matching `shop`, `kind`, `class`, or `subclass` attributes as well as corresponding layer names; if such features are missing, POIs remain under other POIs. The assignment takes layer names into account; name fields must actually be present in the tiles. The selection window toggles the labels, while map areas and lines remain visible. In case of collisions, places take precedence over water bodies, roads, other POIs, shops, buildings, and others. At 96 DPI, this provides for 15 pixels bold, 13, 12, and 11 pixels respectively; sizes scale with the window DPI. Text fields `name`, `name:latin`, `name:de`, `name:en`, `name:nonlatin`, and `ref` are considered in this order. If the visible vector tiles contain no renderable labels, a notice appears in the status bar. Metadata may announce fields that are not contained in the actual tiles. It does not replicate a complete MapLibre style or external symbols or font packages. MLT-v2 is converted to MVT for 2D display by the official Rust decoder; three-dimensional geometry and nested properties are not fully reproduced by the 2D view. PMTiles prior to version 3 and tiles of unknown type are not rendered.  

Areas are colored based on their usage attributes: residential areas neutral, commercial and industrial in muted tones, parks, forest, and meadows in different shades of green, as well as agriculture and sports facilities in distinct tones. `kind_detail`, `subclass`, `class`, `kind`, `landuse`, `natural`, and `leisure` are taken into account. Missing or unknown usage types receive a neutral color; thus, unclassified Hamburg areas are not generally depicted as green spaces. The assignment depends on the information actually contained in the tiles and applies to both light and dark modes.  

Road and traffic lines are styled based on `kind_detail`, `subclass`, `class`, or `kind`. Motorways appear orange, main roads yellow to cream-colored, minor roads light, service roads gray, and footpaths subdued brown; cycle paths and ferry connections receive distinct colors, railway lines are dashed. Width increases with road significance and zoom level. A neutral minor road style is used for unknown or missing attributes. Colors are adapted for light and dark mode; buildings lie above areas and below roads; labels lie above the geometry. The assignment depends on the attributes actually contained in the tiles.  

The road tooltip uses the line geometry of the nearest named street from the already loaded vector tiles. `name`, `name:latin`, `name:de`, `name:en`, `name:nonlatin`, and alternatively `ref` are considered. It works even when street labels are hidden; there is no street name for unnamed streets and raster tiles. The tooltip disappears after five seconds or upon a new map action. Hit data is prepared in the background along with the tiles and counts towards the limited cache. Per tile, a maximum of 16,384 named line objects and 200,000 line segments are stored for hit testing; names are limited to 256 characters.  

The maximum data zoom level comes from the archive header and is additionally technically limited to 26. Beyond this, two further zoom levels enlarge the same map section and labels to 200 % and 400 %; the status display shows approximately `ZL15+` or `ZL15++`. Vector tiles are redrawn in the background for the required screen resolution so that their geometry remains sharp even when enlarged. For this, a maximum of 2048 × 2048 pixels per tile is used, and possibly fewer depending on the available cache and visible section. Raster tiles are enlarged and may become pixelated. No additional map details are created. Individual compressed blocks are limited to 16 MiB, decompressed data to 32 MiB, and raster images to 1024 × 1024 pixels. The 127-byte header is read synchronously when opening; directories, metadata, as well as loading, decompressing, and preparing the tiles are processed in the background. After closing, the plugin DLL remains loaded during ongoing work until the worker ends. Missing tiles remain empty.  

## Settings and Languages  

The optional `PMTiles.ini` next to the plugin DLL takes precedence over the INI path passed by Total Commander. The template [PMTiles_default.ini](PMTiles_default.ini) is not automatically read or written:  

```ini
[Viewer]
Language=auto
Theme=auto
LabelMask=127
```

`Language=auto` selects the Windows language; otherwise, the name of a language file under `lang/` is used, e.g., `de`, `en`, or `da`; English serves as the fallback for missing texts. `Theme` can be `auto`, `light`, or `dark`. `auto` follows the dark mode transmitted by Total Commander. Additional language files can be added without code changes. `LabelMask` stores the enabled categories as a bitmask: Places 1, Waterways 2, Roads 4, other POIs 8, Shops 16, Buildings 32, and Others 64. `127` activates all. The plugin manages this value itself when toggling.  

## Build and Test  

`./build.ps1` builds both variants into `build/win32/PMTiles.wlx` and `build/win64/PMTiles.wlx64` and copies the appropriate codec DLLs, language files, and license notices into the build directories. The included codec builds can be recreated from the vendored sources if needed using `third_party/build-codecs32.cmd` and `third_party/build-codecs64.cmd`. These scripts require Visual Studio 2022 Build Tools with CMake/Ninja as well as Perl. `third_party/build-mlt.ps1` builds the two MLT DLLs using the project-local Rust toolchain and local Cargo cache. Details on versions and licenses are available in [third_party/THIRD_PARTY.md](third_party/THIRD_PARTY.md).  

`./test/run_tests.ps1` builds and tests both variants; generating test data requires Python with Pillow. Optionally, `./test/run_tests.ps1 -RealArchive <Path>` opens a local archive in both test hosts. `./test/run_tc_test.ps1 -Archive <Path>` tests the 64-bit Total Commander with an isolated test configuration; `-VerifyTooltip` with `test/road_click.pmtiles` checks the road tooltip; `-VerifyAreas` with `test/areas_berlin.pmtiles` checks area colors; `-VerifyBuildings` with `test/buildings_order.pmtiles` checks building overlays; `-VerifyRoads` with `test/roads_hamburg.pmtiles` or `test/roads_berlin.pmtiles` checks road colors; `-VerifyLabels` checks that the category window remains open; `-VerifyZoom` with `test/zoom.pmtiles` additionally checks actual test pixels before and after zooming; `-VerifyOverscale` with `test/overscale.pmtiles` checks the 200% and 400% levels and the return path; `-VerifyVectorOverscale` with `test/overscale_vector_edge.pmtiles` checks the resolution of enlarged vector geometry.  

For manual installation, both plugin files, `PMTilesCodecs32.dll`, `PMTilesCodecs64.dll`, `PMTilesMLT32.dll`, `PMTilesMLT64.dll`, `lang/`, and `licenses/` must reside together in the desired plugin directory. Copying and TC configuration are performed exclusively by the user.  

The format is described in the [PMTiles-v3 specification](https://github.com/protomaps/PMTiles/blob/main/spec/v3/spec.md). Current status and remaining open tests are listed in [STATUS.md](STATUS.md).  
