# Pakistan-National-Grid-Mapping

> **Note.** Sections 1–6 below are the **original proposal** that started this
> project. The implemented library, [`pakgrid`](#pakgrid-library-v01), keeps
> its idea (four quadrants, ~1 km cells, ~200 m sub-cells) but differs in
> several details. The authoritative description is [project.md](project.md);
> its §17 lists every change. In particular:
>
> - **IDs:** a cell ID is a 22-bit integer (2-bit quadrant, 10-bit row,
>   10-bit column) and a sub-cell ID is 27 bits (cell ID × 32 + 0–24). Both
>   fit a 32-bit `INT` (store them as `INTEGER`), not `SMALLINT`/`TINYINT`:
>   two 10-bit values need 20 bits.
> - **Geometry:** there is no sinusoidal projection; rows and columns are
>   measured on the WGS 84 ellipsoid, so every boundary is a latitude or
>   longitude line.
> - **Personal data:** the grid database holds no personal data. **CNIC numbers
>   and other identity data belong only in the app's own database**, under its
>   own consent, access control, encryption and retention rules. A grid code
>   is a location, and not an anonymisation of anyone.

Pakistan Custom Spatial Grid Library: Architectural Specification (original proposal)


1. Executive Summary & Core Objective

The purpose of this library is to replace traditional, unstructured street text addresses with a hyper-efficient, highly deterministic Discrete Global Grid System (DGGS) tailored specifically for Pakistan's borders.
By mapping raw GPS coordinates into fixed-size grid matrices and bit-packing the indices, the library eliminates address parsing ambiguity, clusters shipping routes automatically, and links a user's geographical location directly to their CNIC (Identity Card) number inside your database.

2. Global Bounding Box & Shard Partitioning

To eliminate processing overhead and reduce database index sizes, the master bounding box of Pakistan is split into 4 horizontal quadrants (shards) based on national geographic midlines. Each quadrant functions as an independent grid coordinate sheet.

📐 Global Matrix Boundaries

• South-West Anchor (Tropic of Cancer): Latitude 23.436° N, Longitude 60.800° E
• North-East Anchor (China Border): Latitude 37.080° N, Longitude 78.000° E
• Global Midlines (The Splits): Latitude 30.258° N | Longitude 69.400° E

🗂️ Quadrant Table Mapping


Quadrant Shard Code	Regional Alignment	Database Shard Table Target
00
	South-West (Karachi / Quetta / Gwadar)	master_cells_q00
01
	North-West (Pishin / Chaman / Afghan Border)	master_cells_q01
10
	South-East (Multan / Bahawalpur / Thar)	master_cells_q10
11
	North-East (Lahore / Islamabad / Peshawar / GB)	master_cells_q11


3. Two-Layer Grid Hierarchy

To handle both macro-logistics routing (van dispatching) and micro-logistics routing (final package drop-off), the library defines two rigid geometric layers. Earth curvature errors are corrected programmatically at the library level using a sinusoidal metric projection to ensure cells touch perfectly edge-to-edge with no dead space.
+───────────────────────────────────────────────────────────+
│ MACRO CELL BLOCK [1km × 1km]                              │
│                                                           │
│ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│ │ Sub-Cell│ │         │ │         │ │         │ │         │ │
│ │ (0,4)   │ │         │ │         │ │         │ │         │ │
│ ├─────────┤ └─────────┘ └─────────┘ └─────────┘ └─────────┘ │
│ │   ...   │                                               │ │
│ ├─────────┤                                               │ │
│ │ Sub-Cell│                                               │ │
│ │ (0,0)   │ ◄── [200m × 200m Block Center]                │ │
│ └─────────┴───────────────────────────────────────────────┘ │
│ (Local X=0, Y=0)                                          │
+───────────────────────────────────────────────────────────+

🟩 Macro Cells (1km × 1km)

• Purpose: Fleet dispatching, sorting delivery bags, and inventory fulfillment planning.
• Layout: Sliced into continuous 1,000-meter increments tracking horizontally (Local X) and vertically (Local Y) starting from (0,0) at each quadrant's individual bottom-left origin.
• Scale: Max span inside a single quadrant is under 1,024 km, keeping the grid bounds compact.

🟦 Sub-Cells (200m × 200m)

• Purpose: Precise final drop-off location clustering (City Block / Sector Sub-Block level).
• Layout: Every Macro Cell is divided into a rigid 5 × 5 matrix along each axis, producing exactly 25 sub-cells per kilometer block.
• Scale: Sub-cell indices (Sub_X, Sub_Y) range purely from 0 to 4.

4. Digital Token & Bit-Packing Architecture

Rather than storing coordinates as heavy, performance-sapping text strings (e.g., "004512"), identifiers are compressed into memory-optimized integers.

🔑 Cell ID (16-bit Local Integer)

Unique only within its respective quadrant table. It packs the local kilometer positions into a 2-byte storage unit using a 10-bit offset bit-shift.
• Mathematical Formula:
\(\text{cell\_id}=(\text{Local\ X}\ll 10)\mid \text{Local\ Y}\)
• Database Data Type: SMALLINT (2 Bytes).

🔑 Sub-Cell ID (8-bit Tiny Integer)

Unique only within its parent macro cell. It maps the 5 × 5 grid sequence into a 1-byte relative position.
• Mathematical Formula:
\(\text{sub\_cell\_id}=(\text{Sub\_X}\times 5)+\text{Sub\_Y}\)
• Database Data Type: TINYINT (1 Byte, range 0–24).

🌍 The Global Complete Address Token Tuple

Across the entire application framework, any specific 200m city block in Pakistan is completely defined by a 3-part spatial composite key:
\(\big[\,\text{Quadrant\ Shard}\;\mathbf{,}\;\text{cell\_id}\;\mathbf{,}\;\text{sub\_cell\_id}\,\big]\)

5. Storage Sizing & Infrastructure Footprint

Because the engine uses an optimized relational schema layout and basic integer keys, database size remains microscopic even as your operations scale to millions of users.
• Server Core RAM Footprint: < 50 Megabytes. Lookups do not require heavy, active spatial processing elements (like PostGIS). The entire system relies on blazing-fast CPU arithmetic registers.
• Data Record Size Per User Address: ~100 Bytes (including UUIDs, CNIC strings, and raw coordinate backups).
• Storage Metrics Scale:
	• 1,000,000 Registered Profiles: ~100 Megabytes of drive space.
	• 10,000,000 Registered Profiles: ~1 Gigabyte of drive space.

6. App Interaction Lifecycle (The Logistics Flow)

[ User App Profile Screen ]
  ├── 1. User inputs: CNIC, Text Address Notes
  └── 2. User sets manual Map Pin (Lat/Lon Map Drop)
            │
            ▼
[ Mobile App ──► Sends Payload to API Backend ]
            │
            ▼
[ Core Grid Mapping Library Processing ]
  ├── 3. Compares Lat/Lon against midlines to find Shard ('00', '01', '10', '11')
  ├── 4. Translates GPS degree vectors into metric distance from Shard Origin
  ├── 5. Computes Local X/Y to pack local 16-bit cell_id (SMALLINT)
  ├── 6. Computes Sub X/Y to generate local 8-bit sub_cell_id (TINYINT)
            │
            ▼
[ Database Storage Committal ]
  └── 7. Saves row containing [User_ID, Shard, Cell_ID, Sub_Cell_ID, CNIC, Notes]
            │
            ▼
[ Courier App Routing Lookup ]
  └── 8. Driver queries database. System returns immutable, pre-calculated 
         fixed center GPS coordinates of that block for absolute route stability.

---

## `pakgrid` library (v0.1)

[![Tests](https://github.com/sahir2947/Pakistan-National-Grid-Mapping/actions/workflows/tests.yml/badge.svg)](https://github.com/sahir2947/Pakistan-National-Grid-Mapping/actions/workflows/tests.yml)

The grid described above is implemented as the Python package `pakgrid`.
Full design documentation: [project.md](project.md). What has changed: [CHANGELOG.md](CHANGELOG.md).

**Requirements:** Python 3.10+, no other dependencies. The optional Django
app for walkthroughs needs `pip install "pakgrid[django]"`.

### Features

Each feature stands alone: an app uses only what it needs. Full details are
in the linked sections of [project.md](project.md).

| Feature | Python | Command line | Map viewer | Docs |
|---|---|---|---|---|
| Locate a GPS point (sub-cell, offset, GPS confidence) | `grid.locate`, `locate_many` | `pakgrid locate` | tap, **My location** | [§8–§9](project.md#8-how-a-lookup-works) |
| Cells, sub-cells, neighbours, areas | `grid.cell`, `sub_cell`, `children`, `neighbours`, `cells_in_area` | `pakgrid show` | tap, search | [§7.1](project.md#71-python-library) |
| Grid addresses (`11-0140-0471-00 W23 S18`), no database | `address_from_point`, `parse_address`, `resolve_address` | | details panel | [§4.4](project.md#44-readable-codes) |
| Pakistan border flags and the Pakistan edition | `grid.in_pakistan`, `pakistan_flags` | `pakgrid build --pakistan-only` | **Pakistan only** | [§5.6](project.md#56-pakistan-border-flags) |
| Place names (province, district, tehsil, locality) | `grid.place`, `find_places`, `cells_in_place` | `pakgrid places` | **Places**, search | [§5.7](project.md#57-layers-on-the-grid-and-the-places-layer) |
| User localities | `user.add`, … | `pakgrid user-places add` | **Draw** | [§5.8](project.md#58-user-places-localities-drawn-by-an-apps-users) |
| User roads | `user.add_road`, … | `pakgrid user-places add-road` | **Roads** | [§5.9](project.md#59-user-roads-streets-drawn-and-named-by-an-apps-users) |
| What can drive through a street | `user.set_access`, `access_at` | `pakgrid user-places access` | **Roads** | [§5.9](project.md#59-user-roads-streets-drawn-and-named-by-an-apps-users) |
| Walkthroughs (photos from the road to the door) | `grid.walkthrough`, `WalkthroughGuide` | `pakgrid walkthrough` | **Walk** | [§5.10](project.md#510-walkthroughs-photos-from-the-road-to-the-door), [rider rule](conformance/WALKTHROUGH.md) |
| Radius search, cell-to-cell distance | `grid.cells_within`, `distance` | `pakgrid within`, `distance` | **Around this point**, **Measure** | [§7.5](project.md#75-radius-search-and-cell-to-cell-distances) |
| Custom zones (delivery areas) | `grid.zone`, `ZoneIndex` | `pakgrid zone` | **Zone** | [§7.6](project.md#76-custom-zones) |
| GeoJSON for any map | `grid.geojson`, `cells_geojson`, `place_geojson`, `zone.to_geojson` | `pakgrid geojson` | **Download GeoJSON** | [§7.7](project.md#77-geojson) |
| Nearest lookup (riders, shops, localities) | `grid.point_index`, `nearest`, `nearest_places` | `pakgrid nearest` | **Nearest places** | [§7.8](project.md#78-nearest-lookup) |
| Custom blocks, described | `grid.block_set`, `describe_zone` | `pakgrid blocks` | **Blocks** | [§7.9](project.md#79-custom-blocks) |
| Rider navigation, no database | `direction`, `NavigationSession`, `format_distance` | | **Navigate here** | [§10](project.md#10-rider-navigation), [rules](conformance/NAVIGATION.md) |
| Building and verifying the database | | `pakgrid build`, `build-places`, `verify`, `info` | | [§5](project.md#5-pre-built-catalogue-and-database) |
| Ports to other languages (e.g. Dart) | | `pakgrid export-conformance` | | [conformance/](conformance/) |
| Using it in a backend | | | | [docs/django.md](docs/django.md) |
| Taking an app to production | | | | [docs/integrating.md](docs/integrating.md) |

The viewer's JavaScript (`viewer/pakgrid.js`) repeats the grid, addresses,
navigation, zones, GeoJSON, nearest lookup, blocks, roads, street access and
the walkthrough rider rule, tested against the Python library.

```bash
pip install -e .                 # from this repository
pakgrid build                    # writes pakgrid_v1.sqlite (~837 MB, ~2 min)
pakgrid build -o pk.sqlite --pakistan-only   # only cells touching Pakistan (~327 MB), same IDs
pakgrid verify                   # checks the file against the grid rules and the official checksum
pakgrid locate 31.5204 74.3587 --accuracy 5
pakgrid show 11-0140-0471-00
```

```python
from pakgrid import Grid, direction

with Grid.open("pakgrid_v1.sqlite") as grid:
    loc = grid.locate(31.5204, 74.3587, accuracy_m=5)
    loc.code                         # '11-0140-0471-00'
    loc.offset.text                  # 'W23 S18'  (metres from the block's centroid)
    loc.confident                    # True
    grid.cell(loc.cell_id).centroid  # (31.5241703, 74.3631579)
    grid.neighbours(loc.cell_id)     # touching cells, across quadrant lines too
    loc.in_pakistan                  # True (exact, using Pakistan's border line)
    grid.cell(loc.cell_id).pakistan  # 'inside' ('border' or 'outside' elsewhere)
    loc.place.label                  # 'Lahore Cant, Lahore Cantt, Lahore, Punjab'
                                     # (locality, tehsil, district, province)
    grid.cells_in_place("punjab/lahore")   # every cell of Lahore district
    grid.cells_within(31.5204, 74.3587, 2000)              # cells within 2 km, nearest first
    grid.distance("11-0140-0471", "11-0150-0480").text     # '13.8 km NE'  (centre to centre)
    zone = grid.zone(polygon=[(31.50, 74.33), (31.50, 74.38), (31.54, 74.38), (31.54, 74.33)])
    zone.contains(31.5204, 74.3587)        # True: the pin is in this delivery zone
    zone.to_geojson()                      # its outline as GeoJSON, for any map (Google Maps, Mapbox, Flutter)
    grid.place_geojson("punjab/lahore")    # Lahore district's exact outline
    riders = grid.point_index([("r1", 31.5210, 74.3570), ("r2", 31.5300, 74.3600)])
    riders.nearest(31.5204, 74.3587, k=1)[0].text            # '170 m WNW': the nearest rider
    grid.nearest_places(31.5204, 74.3587, k=5)               # the 5 nearest localities
    blocks = grid.block_set("territories")                   # your own named blocks
    blocks.add("LHR-01", name="Gulberg North", cells=["11-0140-0471", "11-0140-0472"])
    blocks.describe("LHR-01")["label"]     # 'Lahore Cant, Lahore Cantt, Lahore, Punjab' (+ cells, size, city ...)

direction(31.5215, 74.3570, 31.5204, 74.3587, heading=90).turn   # 'bear right'
```

Grid addresses and navigation need no database, so they work in any app:

```python
from pakgrid import NavigationSession, address_from_point, format_distance, resolve_address

address_from_point(31.5204, 74.3587).text        # '11-0140-0471-00 W23 S18'
resolve_address("11-0140-0471-00 W23 S18")       # ≈ (31.5204034, 74.3587052)

nav = NavigationSession(31.5204, 74.3587)        # guide a rider to this pin
s = nav.add_fix(31.5180, 74.3560, accuracy=8, speed=6.1, heading=40)   # each GPS reading
format_distance(s.distance_m), s.compass_short, s.turn, s.status       # ('370 m', 'NE', 'ahead', 'navigating')
```

The same functions exist in JavaScript in `viewer/pakgrid.js`
(`grid.addressFromPoint`, `PakGrid.NavigationSession`, …), tested against Python.

**Porting to your app's language:** [conformance/](conformance/) has the
exact rules for rider navigation and for the walkthrough rider rule, with test
files of expected results (about 2,000 and 610 cases), so a port (for example
in Dart for a Flutter app) can prove it matches pakgrid.

**Using it in a backend:** [docs/django.md](docs/django.md) sets up `pakgrid`
in a Django REST Framework backend step by step: install, build and verify the
database (against the official checksums), Docker, thread-safe sharing,
models, endpoints and errors. [docs/integrating.md](docs/integrating.md) is the
next step: what an app team (Dukaandaari first) does to run it in production,
from permission rules and limits to monitoring, rollout and a checklist.

**Map viewer:** `viewer/index.html` shows the rectangle, quadrants, cells and
sub-cells on OpenStreetMap; tap anywhere to see its grid code. Run
`python3 -m http.server -d viewer 8000` and open http://localhost:8000, or
publish the repository with GitHub Pages. See [viewer/README.md](viewer/README.md).

**Place names:** every cell and sub-cell is tagged with its tehsil, district
and province (UN OCHA boundaries), and with its locality: one of 32,512
cities, towns, villages, neighbourhoods and residential areas from
OpenStreetMap, with Urdu names where mapped (`near Chak 25 (1.4 km SE)` when
a block is just outside one). It is a layer on the grid that can be updated
without changing any ID (project.md §5.7). Sources and known limitations:
[pakgrid/data/PLACES_SOURCE.md](pakgrid/data/PLACES_SOURCE.md).

**User places:** an app's authorised users can draw a polygon around cells
and sub-cells and name a locality the official data misses. It is stored in a
separate file, located from known localities by distance and direction
(`Gali 7, 500 m SW of Askari 2`), and every change is kept with its author
(project.md §5.8).

**User roads:** authorised users can draw roads and streets and name them, in
English and Urdu, with optional details (one-way, surface, allowed
vehicles). The library records the sub-cells each road passes through, its
length, places and junctions, and adds the nearest street to location
lookups: `Street 7, Lahore Cant, Lahore Cantt, Lahore, Punjab` (project.md §5.9).

**What can drive through:** shop owners and residents answer one question
with a tap, "What can drive through this street?" (foot, bicycle, motorbike,
rickshaw, car, pickup, truck), for a user road or any street on the app's
map. Lookups then tell riders `Up to rickshaw size` within 25 m of that
street (project.md §5.9).

**Walkthroughs:** a shop owner films the walk from the road to their door
once, with the phone's GPS. The library cleans the track and picks the photos
to take from the video, every 5 m and at each turn, each with a step such as
`In 25 m, turn right`. Riders then see the photo that matches where they are
standing. The rider rule runs on the phone, and comes with a conformance file
for the Flutter port. An optional Django app (`pip install "pakgrid[django]"`)
handles the upload, the photo job, the owner's approval and delivery to riders
(project.md §5.10, docs/django.md).

**Border flags:** every cell and sub-cell is flagged `inside`, `border` or
`outside` Pakistan, using the geoBoundaries / OpenStreetMap border (including
AJK and Gilgit-Baltistan). Border data © OpenStreetMap contributors, ODbL, via
geoBoundaries; see [pakgrid/data/BOUNDARY_SOURCE.md](pakgrid/data/BOUNDARY_SOURCE.md).

For tests or a pilot, build part of the grid, for example
`pakgrid build -o lahore.sqlite --quadrant 11 --rows 135:146`.

**Tests:** `pip install -e ".[test]"`, then `pytest`. GitHub Actions runs them on
Python 3.10–3.14 for every push to `main` and every pull request, together with
the `ruff` linter and the `mypy` type check (every function has type hints, and
the package ships `py.typed`).

**Contributing:** bug reports and suggestions are welcome as issues. Code
changes are by the owner's permission only; see [CONTRIBUTING.md](CONTRIBUTING.md).
Report security problems privately ([SECURITY.md](SECURITY.md)).

**Download:** each [release](https://github.com/sahir2947/Pakistan-National-Grid-Mapping/releases/latest)
carries the Python package and both grid databases. How to download them and
prove they are the official ones, with the exact identities of v0.1.0:
[docs/downloadguide.md](docs/downloadguide.md).

**Licence:** *Pakgrid Org License 1.0* ([LICENSE](LICENSE)), © 2026 Ali Hassan.
It is not an open-source licence: free for non-commercial use; commercial use needs
a paid licence (a 30-day evaluation in testing and staging is allowed); apps must
show `Location grid: Pakgrid © Ali Hassan`; the grid must never be changed, and
changes, resale, a hosted API or use of the name need permission. The border and
place data keep their own licences (ODbL, CC BY-IGO 3.0), listed in the LICENSE.
Commercial licences and permissions: sahir2947@gmail.com.
