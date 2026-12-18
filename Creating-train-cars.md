How to make a train car interior in Tiled and play it in the game. The technical background (cell catalog, car template format, what the converter checks) is in "Cell types and car templates" and "Car Tiled workflow in detail" in [technical-design.md](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md); this page is the how-to. Maps are on [Creating maps](Creating-maps).

> **Status (2026-10-16):** built in Phase 2 M2 ([PR #17](https://github.com/devlinjunker/train-robber/pull/17)). The car pipeline, `npm run cars:watch`, the `?car=` scene and the starter layouts are all in.

## What you need

- [Tiled](https://www.mapeditor.org/) 1.10 or later.
- The repo checked out with `npm install` done.

A car layout is one Tiled file, `packages/content/cars-src/<id>.tmj`. `npm run cars` turns every layout into `packages/content/base/car-templates.json`, which the game reads. Never edit `car-templates.json` by hand; `npm run check` fails if it is out of date with the `.tmj` files. The file name is the layout id, for example `mail-car-a`: lowercase letters, digits and dashes.

## How cars fit into a train

- Each layout has a **car type** (for example `mail-car`). A train's config asks for an engine, a number of cars of one type and an optional caboose, for example 3 mail cars (`trains.mail-express.carCount`). Each car gets one layout of that type, picked by seed. So adding a `mail-car-f` layout makes runs vary without touching the train config.
- The pick depends only on the seed and the run number. A train shows the layouts of the run you would commit it in, so the doors you see from the horse are the doors you get. The same seed and run number always give the same cars and loot.
- A train config can list exactly which layouts it may pick (`layouts`). The doors-both-sides playtest preset uses this to allow only `mail-car-a`.
- `requireSideDoors` (`both` for the mail train) swaps picks until the train has at least one side door on each side, so a train can always be boarded from either side. Use `one` to need just one side, or `off`.
- `maxSideDoorCars` caps how many cars get side doors; extra door cars are swapped for layouts without, keeping the sides `requireSideDoors` needs. The long-train preset sets 2, so a 6-car train has only one or two ways in.
- All cars in one train must have the same number of rows (width across the train), and their end doors must line up, so they join end to end. `tools validate` checks both.
- One cell is one game tile. x runs along the car's length (column 0 is the front), y across it (row 0 is the left side).

## Quick start: copy a layout

1. Copy a starter, for example `cp packages/content/cars-src/mail-car-a.tmj packages/content/cars-src/mail-car-f.tmj`.
2. Run `npm run cars:watch` in one terminal and `npm run dev` in another.
3. Open the copy in Tiled. Every save rebuilds the cars, and the browser reloads.
4. Open `http://localhost:5173/?car=mail-car-f`. It shows that car alone so you can walk it with WASD or the arrows. Keys 1 to 5 switch the overlay: 1 cell types, 2 cover, 3 noise, 4 the area reachable from the doors (press 4 again to step through one door at a time), 5 loot slots, guard spawns and patrols. 0 hides it. `?car=` with an unknown id lists every car.

### Starter layouts

The starter layouts were generated once as a starting point. Edit them by hand in Tiled. Since sneaking PR 1 ([PR #33](https://github.com/devlinjunker/train-robber/pull/33)) mail cars are 28 × 7, with end doors on rows 2 to 4 at both ends. The bigger cars give room to sneak past guards, with crates, barrels and benches to crouch behind:

| Layout | Side doors | Loot slots | Guards |
| --- | --- | --- | --- |
| `mail-car-a` | Both sides (around column 13) | 7: one hidden, one large | Two spawns, patrols `top` and `bottom` |
| `mail-car-b` | Left side only (around column 9) | 7: two hidden, one large | One spawn, patrolling the `aisle` |
| `mail-car-c` | None (end doors only) | 7: two hidden, one large | Two spawns on a `loop` patrol |
| `mail-car-d` | Both sides | 7: one hidden, one large | Two spawns on `top` and `bottom` patrols; six-wide picture windows at each end of both long walls (`big-windows` preset) |
| `mail-car-e` | Right only | 7: one hidden, one large | One spawn on an `aisle` patrol, one standing; windows along almost the whole of both long walls (`big-windows` preset) |

There are also three non-mail layouts, all 7 rows wide:

- `engine`: 16 × 7 with no side doors. The front is solid wall (the boiler); behind it is a cab you can walk into through a rear end door.
- `caboose`: 12 × 7 with end doors at both ends (the rear one opens onto the platform you can land on from the horse, PR #65), four loot slots (one hidden) and one guard spawn facing the rear door on a short `rear-watch` patrol. That guard only appears when `guards.cabooseChance` puts a guard there (3 times in 10); the caboose never adds to the train's guard count.
- `blank-car`: 28 × 7, side doors mid-car on both sides, end doors, and no loot. Decoy trains use it.

The old 16 × 6 set is kept as `small-mail-car-a`, `-b`, `-c`, `small-blank-car`, `small-engine` and `small-caboose` (car types `small-mail-car` and `small-blank-car`). The [`small-cars`](https://devlinjunker.github.io/train-robber/?preset=small-cars) preset plays with them, to compare.

**Cover** decides what hides a crouched player: a cell whose `cover` is at least `ai.sight.crouchCoverMin` (0.25) blocks a guard's sight of you while you crouch. Crates are 0.5, barrels 0.4 and benches 0.25, so all three hide you; walls always block sight. Overlay 2 in `?car=` shows cover.

The mail train is the engine, 5 mail cars (`trains.mail-express.carCount`) and, on some trains, a caboose (`cabooseShare`: 8 in 10 for a new outlaw, 1 in 5 once they've earned $2,000).

## Starting from an empty file

1. In Tiled, choose File, New, New Map. Set orientation **Orthogonal**, tile size **32 × 32** px, map size **fixed**. Width is the car's length in cells and height its width across, for example 28 × 7.
2. Save it in `packages/content/cars-src/` as `<id>.tmj`.
3. Add a map property `carType` (string), for example `mail-car`.
4. Add the tileset: Map, Add External Tileset, and pick `packages/content/cars-src/cars.tsj`. It has one coloured tile per cell type and is generated from the cell catalog by `npm run tools -- sync-car-tileset`, so never edit it by hand. Tile ids stay the same when cell types are added, so existing layouts keep working.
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

Values are placeholders. Each cell type also has a `colour`, used for its tile in Tiled and for the placeholder art in the game. Changing how loud a rug is, or adding a new cell type, is a catalog edit plus a tileset sync, not a car rebuild. Noise only matters once guards listen (Phase 2 M3), and cover once there is combat (Phase 3).

A car that is one unbroken corridor (no walkable cell has more than two walkable neighbours, so the path is one tile wide everywhere) is an error, because it leaves no room to dodge or hide. If you mean it, add a bool map property `corridor` set to true.

### Doors (entry points)

Doors are the most important part of a layout, because they decide where you can board from the horse and where you can mount it again.

- Put a point object on `entryPoints` for each door. The object name is its id (`side-left`, `side-right`, `front`, `rear`).
- Give it a string property `side`: `left`, `right`, `front` or `rear`.
- It must sit on a `floor` or `door` cell on that edge of the car (`left` on row 0, `right` on the last row, `front` on column 0, `rear` on the last column).
- **Side doors** (`left`, `right`) are where you board from the horse. The game draws them on the outside of the car in the world view, so what you place here is exactly what a rider sees. A layout with no side door on a side cannot be boarded from that side.
- **End doors** (`front`, `rear`) join cars, so you can walk the whole train as one interior. Keep them on rows 2 to 4 like the starters, so every pair of layouts lines up. The engine has no front door, so the train's front is closed. The caboose has a rear door onto its rear platform (PR #65); a train without a caboose ends at the last mail car's rear door.
- At extraction the horse comes up on the side you are nearest when you whistle, so you may need to walk to a car with a door on that side.
- Not every layout needs side doors. Restricted doors are the default design (decided 2026-10-11), so mix layouts with doors on one side, both sides and none. Keep at least one layout with doors on both sides for the doors-both-sides preset.

### Loot slots

Point objects on `lootSlots` with a string property `tags`, comma separated (for example `small,hidden`). An item can land in a slot when one of the item's slot tags is among the slot's tags:

- `small` takes letters, cash bundles, jewellery pouches and parcels.
- `large` takes the heavy prizes, the registered mail sack and the strongbox. Each mail train gets one or two prizes, so give each mail layout at least one `large` slot.
- Add `hidden` for a stash drawn as a plain box, easy to miss. Hidden loot is on by default (`verbs.search.hiddenLoot`). Searching a stash (1.8 s, `verbs.search.hiddenSearchTimeSec`) reveals its item, which you then search again to take.

The train's loot density (0.6 for the mail train) is the share of its small slots that get an item each run.

### Guard spawns and patrols

- Point objects on `guardSpawns` with a string property `facing` (`left`, `right`, `up`, `down`) and an optional string property `patrol`.
- Patrol routes are polylines on `patrol`, named by the id a guard spawn refers to. A guard with no patrol stands watch.
- Guards arrive in Phase 2 M3. Each starter layout has one guard spawn.

### Roof

Ladders and hatches come from config, not from the layout, so you don't place them in Tiled. End ladders go on a share of the cars (`outside.roof.ladderCarShare`, 2 in 3), at the row set by `outside.roof.ladderRow`. One side ladder per train goes up the long side of one of those cars (`outside.roof.sideLadder`, PR #65), and roof hatches go on about half of the prize cars (`outside.roof.hatch`). Which cars, sides and ends is fixed per train. A map property `roofAccess` (comma-separated entry point ids) is still reserved, and the build checks the ids exist, but nothing reads it.

Place points near the middle of a cell. The converter divides pixel positions by the tile size and rounds down.

## What the build checks

`tools build-cars` fails on:

- a missing layer, a missing `carType`, or an unpainted cell, or a cell type not in the catalog;
- a door without a name or a valid `side`, or one not on a floor or door cell on its edge;
- a loot slot or guard spawn on a cell that blocks movement, or two sharing a cell;
- a loot slot without tags, or a guard with a bad `facing` or an unknown `patrol`;
- a loot slot or guard spawn that cannot be reached from any door (closed doors count as passable). This catches the bug that otherwise only shows up in play;
- a patrol route over cells you can't walk on;
- a car that is one unbroken corridor without the `corridor` property.

It warns about a loot tag no loot table uses, and a loot-holding car type (one a train with a loot table uses) with no loot slots. `tools validate` also checks that all cars in a train have the same number of rows, that their end doors line up, and that the train's `requireSideDoors` can be met from its layouts.

## Change log

- 2026-10-11: page created from the Phase 2 plan review (Tiled pipeline, 3 starter layouts, restricted side doors, no all-doors switch, roof and ladders deferred to Phase 3).
- 2026-10-11: updated for Phase 2 M2 as built (PR #17). Planned markers removed; properties are strings; end doors on rows 2-3; engine, caboose and blank car layouts; layouts picked per run with `requireSideDoors`; `small`, `large` and `hidden` tags; the `corridor` property; cell colours; `?car=` overlay keys.
- 2026-10-14: after the M2 playtest: engine cab with a rear door behind a solid boiler, caboose loot slots, `maxSideDoorCars`, hidden stashes that reveal their item.
- 2026-10-20: sneaking PR 1 (PR #33): starters are 28 × 7 (engine 16 × 7, caboose 12 × 7) with end doors on rows 2 to 4; the 16 × 6 set kept as `small-*` with the `small-cars` preset; cover for crouching.
- 2026-12-18: quieter boarding (PR #65): the caboose has a rear door and a guard spawn facing it; ladders and hatches come from config; the mail train has 5 cars and not always a caboose.
