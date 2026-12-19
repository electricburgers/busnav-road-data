# BusNav road data

Offline road data for the [BusNav](https://github.com/electricburgers/busnav) school bus navigation app. The files are in the
[road-data release](../../releases/tag/road-data):

Pick one state, or both together if you drive in both. The app installs one pack at a time, and a new download replaces the one you have.

| Pack | Files | Size |
|---|---|---|
| New Jersey | `nj-valhalla_tiles.tar`, `nj-clearances.json` | 363 MB |
| Pennsylvania | `pa-valhalla_tiles.tar`, `pa-clearances.json` | 717 MB |
| New Jersey + Pennsylvania | `njpa-valhalla_tiles.tar`, `njpa-clearances.json` | 1.08 GB |

`catalog.json` lists the packs, with their sizes and SHA-256 checksums, and is what the app reads. A `*-valhalla_tiles.tar` is the road graph for the Valhalla routing engine. A `*-clearances.json` is the low bridges, tunnels and railroad crossings for that pack.

## Read this before you drive

**Bridge and tunnel heights come from the U.S. Federal Highway Administration's National Bridge Inventory (NBI).**
They are only as good as that data. Records can be wrong, out of date, or missing, and a road resurfaced since the
survey may be lower than listed. Heights marked in OpenStreetMap are volunteer-entered and have the same limits.

**Always follow posted signs, and know how tall your vehicle is.** The driver is responsible for the route taken.
Nothing here guarantees that a route is clear for your vehicle.

## Licenses and attribution

Different parts have different licenses. The MIT license does **not** cover the data.

- **Files in this repository** (this README, the `catalog.json` layout): MIT, see [LICENSE](LICENSE).
- **Road data** in the `*-valhalla_tiles.tar` files, and the height tags and railroad crossings in the `*-clearances.json` files:
  © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the
  [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). If you adapt this data, you must
  credit OpenStreetMap and share your version under the same license. Extracts from [Geofabrik](https://download.geofabrik.de/).
- **Bridge heights** in the `*-clearances.json` files: U.S. Federal Highway Administration, National Bridge Inventory,
  via the USDOT [NTAD](https://www.bts.gov/ntad) service. U.S. government data.
- **Routing engine** that reads the graph: [Valhalla](https://github.com/valhalla/valhalla), MIT license, © Valhalla contributors.
  The graph was built with Valhalla 3.9.1.
- **The BusNav apps** that use these files, and their own third-party notices: [BusNav](https://github.com/electricburgers/busnav) (MIT).

Map date: 2026-12-18.
