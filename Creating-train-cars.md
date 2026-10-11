How to make a train car interior in Tiled and play it in the game. The technical background (cell catalog, car template format, what the converter checks) is in "Cell types and car templates" and "Car Tiled workflow in detail" in [technical-design.md](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md); this page is the how-to. Maps are on [Creating maps](Creating-maps).

> **Status (2026-10-11): planned, not built yet.** The car pipeline (`tools build-cars`, `npm run cars:watch`, `?car=`) and the three starter mail car layouts arrive in Phase 2 M2. Until then the engine and blank car are generated in code. This page follows the [Phase 2 plan](https://claude.ai/code/artifact/b87c9954-66b4-4b7d-b759-0f74a8eaf0fd) and is updated whenever a car decision changes. Items marked *(planned)* may still shift.

## What you need

- [Tiled](https://www.mapeditor.org/) 1.10 or later.
- The repo checked out with `npm install` done.

A car layout is one Tiled file, `packages/content/cars-src/<id>.tmj`. `npm run cars` *(planned)* turns every layout into `packages/content/base/car-templates.json`, which the game reads. Never edit `car-templates.json` by hand. The file name is the layout id, for example `mail-car-a`: lowercase letters, digits and dashes.

## How cars fit into a train

- Each layout has a **car type** (for example `mail-car`). A train's config asks for cars by type and count, for example 3 mail cars, and the seeded run generator picks one layout of that type for each car. So adding a second `mail-car` layout makes runs vary without touching the train config.
- A train config can also list exactly which layouts it may pick. The doors-both-sides playtest preset uses this to compare restricted doors with doors everywhere.
- All cars in one train must have the same number of rows (width across the train), so they line up end to end. Keep cars of one type the same size.
- One cell is one game tile. x runs along the car's length (front to rear), y across it (left side to right side).

## Quick start: copy a layout

1. Copy a starter, for example `cp packages/content/cars-src/mail-car-a.tmj packages/content/cars-src/mail-car-d.tmj`.
2. Run `npm run cars:watch` in one terminal and `npm run dev` in another *(planned)*.
3. Open the copy in Tiled. Every save rebuilds the cars, and the browser reloads.
4. Open `http://localhost:5173/?car=mail-car-d` *(planned)*. It shows that car alone, so you can walk it and check sight lines without a run. The debug overlay colours cells by type and can show cover, noise, the area reachable from each door, loot slots and guard spawns.

### Starter layouts

The three starter mail car layouts are generated once as a starting point, then edited by hand in Tiled. They differ on purpose:

| Layout | Side doors | Idea |
| --- | --- | --- |
| `mail-car-a` | Both sides | Open sorting floor; the doors-both-sides preset uses it |
| `mail-car-b` | One side | Shelving makes aisles and hiding spots |
| `mail-car-c` | None (end doors only) | You reach it only by walking through from a neighbour car |

*(Planned. Final details come with the M2 PR.)*

## Starting from an empty file

1. In Tiled, choose File, New, New Map. Set orientation **Orthogonal**, tile size **32 × 32** px, map size **fixed**. Width is the car's length in cells and height its width across, for example 16 × 6.
2. Save it in `packages/content/cars-src/` as `<id>.tmj`.
3. Add a map property `carType` (string), for example `mail-car`.
4. Add the tileset: Map, Add External Tileset, and pick `packages/content/cars-src/cars.tsj`. It has one tile per cell type and is generated from the cell catalog by `npm run tools -- sync-car-tileset` *(planned)*, so never edit it by hand.
5. Add these layers, named exactly like this:

| Layer | Type | Holds |
| --- | --- | --- |
| `cells` | Tile layer | Every cell of the car |
| `entryPoints` | Object layer | Doors you can board or leave by |
| `lootSlots` | Object layer | Where loot can be placed |
| `guardSpawns` | Object layer | Where guards start |
| `patrol` | Object layer | Optional guard patrol routes |

A `seats` layer is reserved for the passenger car in Phase 4.

## What you draw

### Cells

Paint every cell on `cells`: walls around the edge, floor inside, then props. An unpainted cell is an error, because a hole in a car is never intended. Cell types come from `packages/content/base/cell-types.json`:

| Cell type | Walk through | See through | Cover | Notes |
| --- | --- | --- | --- | --- |
| `floor` | Yes | Yes | 0 | |
| `wall` | No | No | 1.0 | |
| `door` | Yes | No | 0 | Opens on interact; a little louder (noise 1.5) |
| `window` | No | Yes | 0 | Can be shot through |
| `crate-stack` | No | Yes | 0.5 | |
| `barrel` | No | Yes | 0.4 | |
| `bench` | Yes | Yes | 0.25 | |
| `rug` | Yes | Yes | 0 | Quiet (noise 0.5) |
| `creaky-boards` | Yes | Yes | 0 | Loud (noise 2.0) |

Values are placeholders. Changing how loud a rug is, or adding a new cell type, is a catalog edit plus a tileset sync, not a car rebuild. Noise only matters once guards listen (Phase 2 M3) and cover once there is combat (Phase 3).

### Doors (entry points)

Doors are the most important part of a layout, because they decide where you can board from the horse and where you can mount it again.

- Put a point object on `entryPoints` for each door. The object name is its id (`side-left`, `side-right`, `front`, `rear`).
- Give it an enum property `side`: `left`, `right`, `front` or `rear`.
- It must sit on a `floor` or `door` cell on the car's edge.
- **Side doors** (`left`, `right`) are where you board from the horse. The game draws them on the outside of the car in the world view, so what you place here is exactly what a rider sees. A layout with no side door on a side cannot be boarded from that side.
- **End doors** (`front`, `rear`) join cars, so you can walk the whole train as one interior.
- At extraction the horse comes up on the side you are nearest when you whistle, so you may need to walk to a car with a door on that side.
- Not every layout needs side doors. Restricted doors are the default design (decided 2026-10-11), so mix layouts with doors on one side, both sides and none. Keep at least one layout with doors on both sides for the doors-both-sides preset.

### Loot slots

Point objects on `lootSlots` with a string property `tags`, comma separated (for example `small,hidden`). The tags decide which items from the train's loot table can land there. Mail cars hold mostly small items plus one or two heavy prizes per train. `hidden` slots are only used when hidden loot is on (the slow-search preset).

### Guard spawns and patrols

- Point objects on `guardSpawns` with an enum property `facing` (`left`, `right`, `up`, `down`) and an optional string property `patrol`.
- Patrol routes are polylines on `patrol`, named by the id a guard spawn refers to. A guard with no patrol stands watch.
- Guards arrive in Phase 2 M3. Each starter layout has one guard spawn.

### Roof

Not used in Phase 2. A map property `roofAccess` (comma-separated entry point ids) is reserved. Roof access, including side ladders for climbing straight onto the roof from the horse, is planned for Phase 3 (see [Ideas](Ideas)).

Place points near the middle of a cell. The converter divides pixel positions by the tile size and rounds down.

## What the build checks

`tools build-cars` fails on:

- an unpainted cell, or a cell type not in the catalog;
- a door that is not on a floor or door cell on the car's edge;
- a loot slot or guard spawn on a cell that blocks movement, or two sharing a cell;
- a loot slot or guard spawn that cannot be reached from any door (closed doors count as passable). This catches the bug that otherwise only shows up in play;
- a patrol route over cells you can't walk on.

It warns about a loot tag no loot table uses, and a layout with too few loot slots for the train's loot density. `tools validate` also checks that all cars in a train have the same number of rows.

## Change log

- 2026-10-11: page created from the Phase 2 plan review (Tiled pipeline, 3 starter layouts, restricted side doors, no all-doors switch, roof and ladders deferred to Phase 3).
