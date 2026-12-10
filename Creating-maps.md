How to make a new map, from an empty Tiled file to playing it with `?map=`. The technical background (what the converter does, the MapDef format) is in "Tiled workflow in detail" in [technical-design.md](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md); this page is the how-to. Car interiors have their own page, [Creating train cars](Creating-train-cars).

## What you need

- [Tiled](https://www.mapeditor.org/) 1.10 or later.
- The repo checked out with `npm install` done.

A map is one Tiled file, `packages/content/maps-src/<id>.tmj`. `npm run maps` turns it into `packages/content/base/maps/<id>.json`, which the game loads as `?map=<id>`. Both files are committed. The file name is the map id: lowercase letters, digits and dashes.

## Quick start: copy a map

The fastest way to a new map is to copy one that is close to what you want. The copy keeps the layers, the zone tileset and the properties already set up.

1. Copy a source file, for example `cp packages/content/maps-src/alpha-flats.tmj packages/content/maps-src/my-map.tmj`.
2. Run `npm run maps:watch` in one terminal and `npm run dev` in another.
3. Open `my-map.tmj` in Tiled. Every save rebuilds the map, and the browser reloads.
4. Play it at `http://localhost:5173/?map=my-map`. Add `&view=topdown` to start in the top-down view with the map overlay on, which shows zones, the track's control points and the baked curve.

`alpha-flats` is the plainest starting point (one stadium loop, almost no obstacles, no scenery), and `rock-cut` is the same loop with rocks beside one straight. The older example maps (`big-country` with several routes, `tight-loop` with every kind of scenery, `canyon-run` with mesas and hills) were dropped in [#88](https://github.com/devlinjunker/train-robber/pull/88); they are still in the repo history if you want a worked example, and generated maps (`?map=gen`, `?map=line`) make their own scenery and elevation.

## Starting from an empty file

1. In Tiled, choose File, New, New Map. Set orientation **Orthogonal**, tile size **32 × 32** px, map size **fixed** (not infinite). Width and height are in tiles, and one tile is one game tile. `alpha-flats` is 400 × 200.
2. Save it in `packages/content/maps-src/` as `<id>.tmj` (JSON map format).
3. Add the tileset: Map, Add External Tileset, and pick `packages/content/maps-src/zones.tsj`. Its five tiles are the zones `open`, `slow`, `blocked`, `water` and `deep`. For hills and cliffs, also add `elevation.tsj` from the same folder (see Elevation below).
4. Add these layers, named exactly like this (the converter finds them by name):

| Layer | Type | Holds |
| --- | --- | --- |
| `terrain` | Tile layer | Zone tiles |
| `track` | Object layer | One polyline per route |
| `speedZones` | Object layer | Rectangles with `speedScale` (may stay empty) |
| `markers` | Object layer | The `playerSpawn` point |
| `scenery` (optional) | Object layer | Trees, bushes, flowers, bridges and fords; see Scenery below |
| `elevation` (optional) | Tile layer | Ground height levels 0 to 8; see Elevation below |

## Painting terrain

Paint `terrain` with the zone tiles. An unpainted tile counts as `open`.

| Zone | Effect on the horse |
| --- | --- |
| `open` | Full speed |
| `slow` (mud) | Top speed times `horse.slowZoneSpeedScale` (0.5 now: 7 tiles/s, slower than the 9 tiles/s train) |
| `blocked` (rock) | Cannot enter |
| `water` (shallow) | Drops the horse to top speed times `horse.waterSpeedScale` at once (0.25 now: 3.5 tiles/s, slower than mud) |
| `deep` (deep water) | Cannot enter |

A blocked border two tiles wide keeps the rider on the map. Mud right beside the track is a good obstacle, because the rider has to switch sides to keep up with the train.

### What the isometric view draws for each zone

You only paint zones; the view decides how they look:

- **Open** ground is sand with darker and paler spots and a faint grid. Grass tufts and scrub, with a few thick patches, are scattered over it at random each time the map loads, kept 2 tiles clear of the track. They are looks only and never slow the horse. `?groundCover=off` turns them off, and `?groundSeed=<number>` repeats a layout (handy for screenshots).
- **Mud** (`slow`) is darker, with puddles and a wet glint. A horse in mud throws clods, leaves hoof prints and comes out with muddy legs.
- **Rock** (`blocked`) gets 3D boulders of mixed sizes. The two-tile map edge draws as a dark border instead, and forest tiles get trees instead.
- **Shallow water** is pale blue and **deep water** dark blue.

## Drawing a route

On the `track` layer, use Insert Polyline and click the control points. The baked curve passes through every point (a centripetal Catmull-Rom spline), so what you draw is close to the track you get.

- **Closing the loop:** don't click back on the first point. Give the polyline a bool property `closed` = true and the curve wraps from the last point to the first.
- **Naming it:** set a string property `route` (or the object's name). The blank train runs on `main` unless the map lists its own trains, so every map needs a `main` route.
- **Curves:** put a point every 30 degrees or so around a bend, at an even spacing. A long straight next to closely spaced curve points makes the spline kink where they meet. `npm run maps` prints the tightest radius; keep it at 17 tiles or more, because the 16-tile cars cut visibly inside anything tighter.
- **Where it may go:** every part of the curve must be inside the map and off `blocked`, `water` and `deep` tiles.
- **Where the train starts:** at the route's first point, heading towards the second.

## More routes and trains

A map can hold several routes, each its own polyline with its own `route` id.

By default the game starts one blank train on `main`. To choose the trains yourself, give track objects an int property `trains`: that many trains run on that route, spaced evenly round it. An optional string property `trainType` picks the train type from `base/game.json` (default `blank`). Once any route has `trains`, only the listed trains run, so give `main` a count too if it should have one.

Keep parallel tracks at least 16 tiles apart (centre to centre) so the cars and a rider between them fit.

## Junctions (track that loops share)

Use this when two loops should share a stretch of track and trains should choose between them. Maps without it keep working unchanged. The map builder still supports junctions, but no built map uses them since [#88](https://github.com/devlinjunker/train-robber/pull/88) dropped `big-country` (its `.tmj` is in the repo history).

1. **Draw segments.** On the `track` layer, draw each stretch between two junctions as an open polyline and give it a string property `segment` (its id, e.g. `main-north`). Where segments should join, put their end points within half a tile of each other; snap to grid makes this easy. Each place where segment ends meet becomes a junction.
2. **Line branches up.** Where a branch leaves or joins, put its second (or second-last) point roughly in line with the track it joins, within 25 degrees. The build makes the track pass through the junction smoothly.
3. **List services.** Add an object layer named `services`. For each loop, add a point object (anywhere) with:
   - `route` (string): the loop's id, e.g. `west`
   - `path` (string): its segment ids in order, e.g. `main-north west-cut`; it must close back to the start
   - `trains` (int, optional): how many trains start on it, spaced evenly
   - `trainOffset` (float, optional): tiles from the start of the path for the first train, so trains on different loops don't start on top of each other
4. **Save with `npm run maps:watch` running.** Errors name the segment or junction (a gap, a path that doesn't close, an unused segment, a branch too far off the junction's direction).

In the game, a train picks a branch at random (from the seed) just before each split. It skips a branch that would bring it within 12 tiles of another train where that branch rejoins. Each segment two loops share must be longer than the longest train that runs on it plus a tile (a mail train is about 76 tiles). The map overlay (O, or the top-down view V) shows junction ids, their direction, and segment names. With `?trainNames=on`, the edge arrows also show which loop each train is on.

## The spawn

On `markers`, place a point object named `playerSpawn`. The rider starts there mounted and stopped, and Esc returns there. It must be on an `open` tile, with a rideable path to the track.

## Scenery

Scenery is what makes the ground look like somewhere: forests, lone trees, bushes, flowers, bridges and fords. It is drawn only; the sim never reads it, so it can't change a run or a replay. The terrain still decides where the horse can go, and scenery shows why.

Put scenery on one or more object layers whose names start with `scenery` (`scenery`, `scenery-forest`, and so on). Each object needs a kind: set its **Class** in Tiled (or a string property `kind`).

| Kind | Stands on | Looks like |
| --- | --- | --- |
| `tree` | `blocked` tiles | A round, leafy tree |
| `pine` | `blocked` tiles | A tall conifer |
| `bush` | `open` tiles | A low green mound; the horse rides through it |
| `flowers` | `open` tiles | A clump of wildflowers |
| `bridge` | `open` tiles (rectangle only) | A plank deck |

**One item:** Insert Point, set the class. A tree or pine on a tile that isn't `blocked` is an error ("paint it blocked"), and so is a bush or flowers on anything but `open`. An optional float property `size` scales it (1 is normal).

**A patch:** draw a rectangle, ellipse or polygon and set the class. The converter scatters that kind over every tile inside it that suits it: trees and pines only on `blocked` tiles, bushes and flowers only on `open` ones. So a forest is two steps: paint the forest's tiles `blocked`, then draw an ellipse over them with class `tree`, `pine` or `tree,pine` (a comma list mixes kinds). An optional float property `density` sets items per tile (default 0.6 for trees, 0.06 for bushes and flowers; 1 is one per tile, up to 4). A larger `bush` ellipse round a forest gives it a fringe, since bushes only land on the open ground. The scatter is fixed by the object and tile, so rebuilding places the same items; to reshuffle a patch, delete it and draw it again.

**Lakes and rivers** are `deep` tiles with a `water` (shallow) edge one to three tiles wide. A river can't run under the track, because track samples can't sit on water and the cars need clear ground. Where a river meets the track, paint the tiles within about 4 tiles of the track `open` and cover them with a `bridge` rectangle; that's just wide enough for the train, so a rider beside it has to wade the river (keep the water by the bridge shallow) or wait. Give the bridge a string property `along` (`x` or `y`) for the direction you cross; it defaults to the rectangle's longer side. A bridge over a `water`, `deep` or `blocked` tile is an error.

**Fords:** paint a stretch of river `water` all the way across, so the rider can wade over it slowly. Give long rivers a ford or two so the rider isn't walled off.

Keep forests, lakes and rock at least 11 tiles from the track so the lanes beside it stay clear (the map tests check 5.5 tiles), and check the spawn can still reach every route.

`npm run maps` writes the scenery to `packages/content/base/scenery/<id>.json` next to the map, and prints how many items each map has. Commit it with the `.tmj` and the map `.json`; `npm run maps:check` fails if it is stale, missing, or left over after you delete the last scenery layer.

Trees in front of the horse fade so you can still see it.

In the game, `?scenery=off` draws the map without scenery, to compare frame rates or see the zones under the trees. The top-down view (V) shows trees as dots and bridges as outlines over the zones.

## Elevation (cliffs and hills)

Ground height is optional and only changes how the map looks. The sim stays flat, so height never changes speed or a replay.

1. Add the `elevation.tsj` tileset to the map (Map, Add External Tileset, from `packages/content/maps-src`). Its tiles are levels 0 to 8, and each level is 0.6 tiles high.
2. Add a tile layer named `elevation` and paint levels on it. Unpainted tiles are level 0.
3. Run `npm run maps` (or keep `npm run maps:watch` running).

Rules the converter applies:

- **Slopes:** neighbours one level apart make a slope you can ride over. Keep hills rising one level per tile.
- **Cliffs:** neighbours two or more levels apart make a cliff. The tile on top of the cliff is blocked automatically, so riders can't go over the edge.
- **Track:** the track and six tiles either side of it must stay at level 0, so the train cars (three tiles either side, wider on curves) never cut into a slope. The build fails if raised ground comes closer.

How it looks:

- **Hills** are shaded by which way they slope, and keep their spots, mud puddles and water. The horse, its shadow and the meter above it rise and fall with the ground.
- **Mesas:** raised ground with a cliff all the way round draws as a mesa. Its outline is rounded and roughened, so paint it as a blob, not a perfect rectangle. Its cliffs show sandstone layers with a pale lip, and a round hole opens through it when it hides the horse. Ground rising one level per tile toward the cliff foot draws as scree.
- **Rock** (`blocked`) tiles on a mesa get only a few boulders, so the mesa top and its cliff stay visible.
- **Forests** can sit on hills: trees, bushes and flowers stand on the slope, and forest tiles keep the forest floor colour.

In the top-down debug view (V), higher ground is drawn lighter and cliffs have a dark outline.

## Checking a map

- `npm run maps` rebuilds every map and reports each route's length, sample count and the tightest radius. Errors name the file, the route and the sample or tile at fault.
- `npm run maps:check` (part of `npm run check` and CI) fails if a checked-in `.json` doesn't match its `.tmj`. Run `npm run maps` and commit both files.
- `packages/tools/test/all-maps.test.ts` runs against every map in `maps-src`. It checks:
  - there is no rock or water (shallow or deep) under the cars;
  - one side of every track is always open to ride beside, from 3.5 to 5.5 tiles out;
  - the spawn can reach every route;
  - the tightest curve is at least 17 tiles;
  - the sim starts the listed trains and runs a full lap;
  - no two trains come within 12 tiles of each other;
  - the scenery file matches the `.tmj` (and there is none without scenery layers).

  If a test fails, its message names the map, route and sample.

In the game, the top-down view (V) with the overlay (O) shows the zones, the control points, the baked samples and their tangents, so you can compare what the converter made with what you drew.

## Before you open a PR

- Add the map to the table in the Maps section of [playtesting.md](Playtesting), with its `?map=` link.
- Add a layout image to `docs/maps/` if it helps, and link it there too.
- Commit the `.tmj`, the built map `.json` and, if it has scenery, its `base/scenery` file together. `npm run check` should pass.

## Generated maps

You don't have to draw every map: `?map=gen&seed=<anything>` builds one from a seed, with the same zones, elevation, scenery and checks as a Tiled map (see [Generated maps](Playtesting#generated-maps)). The generator lives in `packages/mapgen` and its settings in `packages/content/base/map-gen.json`. `?map=line&seed=<anything>` builds an open railway from a seed instead, with towns along it (see [Open line](Playtesting#open-line)). Hand-made maps are still the place for a set piece you want exactly as drawn.

## Known limits

- Trains run at constant speed. `speedZones` are baked into the route but the sim does not use them yet.
- Routes must be closed loops for now. An open line would need trains to appear and disappear at its ends.
- Height is looks only: riding uphill is no slower, and the track must stay flat.
