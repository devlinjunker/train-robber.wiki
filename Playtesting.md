How to play a build, switch between variants, change tuning values, and record what you found. The numbers in [technical-design.md](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md) are placeholders for exactly this: Phase 1's gate is a judgement call ("is riding and boarding fun?"), so play, tweak and write down what changed your mind.

## Where to play

- **A pull request:** `https://devlinjunker.github.io/train-robber/pr-preview/pr-<number>/`, linked from a bot comment on the PR. It rebuilds on every push.
- **`main`:** `https://devlinjunker.github.io/train-robber/`.
- **Locally:** `npm install`, then `npm run dev`. Saving a file reloads the page, so this is the fastest loop for tuning values.

## Choosing a setup from the URL

| Parameter | Example | What it does |
| --- | --- | --- |
| `preset` | `?preset=long-train` | Picks a preset: one variant per group, plus any values it sets. Without it the game uses `alpha-default`. See [Presets](#presets). |
| `v` | `?v=throttleModel:hold` | Swaps one group's variant. Repeat it for several groups. See [Variant groups](#variant-groups). |
| `set` | `?set=countdown.scale=4` | Sets any number or switch in `game.json` by its path, on top of the preset. Repeat it for several values, for example `?set=loot.densityScale=2&set=verbs.search.timeScale=1.5`. See [Values you can change](#values-you-can-change). |
| `seed` | `?seed=abc123` | Fixes the seed so a run can be repeated (the same seed and run number give the same cars and loot). Without one the page picks a random seed. |
| `map` | `?map=big-country` | Picks a built map from `packages/content/base/maps` (see [Maps](#maps)). `?map=gen` builds a new map from the seed instead (see [Generated maps](#generated-maps)), and `?map=line` builds an open railway from the seed (see [Open line](#open-line)). |
| `view` | `?view=topdown` | Starts in the top-down debug view instead of the isometric one (V switches either way). |
| `runZoom` | `?runZoom=1.4` | The zoom locked in from commit to run end (default 1 in iso, 1.75 top-down). |
| `runZoomRange` | `?runZoomRange=0` | How far the zoom keys can move the run zoom either side (default 0.3; 0 locks it). |
| `distanceCue` | `?distanceCue=line` | How the gap to the car shows when the car hides you: `world` (default) stretches the see-through hole to the car side and makes the edge glow, `line` draws a line with the gap in tiles, `off` shows neither. |
| `trainNames` | `?trainNames=on` | Shows train names on the off-screen arrows and prompts (hidden by default, so a mix of mail and decoy trains stays a guess). `off` hides them even if a preset turns them on. |
| `minimap` | `?minimap=on` | Starts with the minimap shown (M toggles it). |
| `edgeArrows` | `?edgeArrows=both` | What the screen-edge arrows point at while you ride. On an open line with towns the default is `town`: the next town with its distance, plus your committed train and the Tab switch candidate. `both` adds the four nearest other trains, and `trains` is train arrows only (the default on loops). |
| `debug` | `?debug=on` | Starts with the debug readout shown (backquote toggles it). |
| `car` | `?car=mail-car-a` | Opens one train car on its own instead of the game, with overlays for checking a layout (see [Creating train cars](Creating-train-cars)). `?car=nope` lists the car ids. |
| `scenery` | `?scenery=off` | Draws the bare map without its scenery, to compare frame rates or see the zones underneath. Scenery never affects play. |
| `groundCover` / `groundSeed` | `?groundCover=off`, `?groundSeed=42` | Grass and scrub land differently on every load: `groundSeed` repeats a layout, `groundCover=off` drops it. |
| `mute` | `?mute=1` | Starts with sound muted (U toggles it). |
| `cones` | `?cones=on` | Draws guard sight cones at full strength (the debug readout does the same). `off` hides them. By default they are drawn faintly. |
| `noiseRing` | `?noiseRing=off` | Hides the footstep ring that shows how far guards can hear you. |
| `boostDust` | `?boostDust=0.6` | Scales the boost dust's opacity: 1 is the default, higher is stronger, and 0 hides it. |
| `lostLootText` | `?lostLootText=off` | Hides the "LOST LOOT" text that rises over your head when a good mount spills loot. |
| `rideHoofbeats` | `?rideHoofbeats=0.5` | Scales the hoofbeats you hear while riding: 1 is the default, higher is louder, and 0 turns them off. The called horse's hoofbeats are not affected. |
| `jumpCue` | `?jumpCue=on` | Shows the marker for where a roof jump would land (green on a roof, amber short onto the platform or coupling, red off the train). Off by default since the PR #36 playtest. |
| `roofPeek` | `?roofPeek=on` | Up on a roof, draws the guards in the car under you through its roof. Off by default since the PR #36 playtest. |
| `crouch` | `?crouch=hold` | C crouches only while held, instead of toggling (the default). |
| `carHeight` | `?carHeight=2.4` | How tall cars are drawn in 3D, in tiles (default 5). Visual only. |

Join them with `&`, for example `?preset=long-train&v=throttleModel:hold&seed=test1`. The debug readout's third line shows the preset and the variants that are actually in effect, so check it before you judge a setting.

### Presets

A preset is a named setup to test one question. Every preset except `alpha-default` builds on `alpha-default` (`extends`) and changes only what its question needs, so it combines with `?v=` and `?set=`.

| Preset | What it sets | Question it tests |
| --- | --- | --- |
| [`alpha-default`](https://devlinjunker.github.io/train-robber/) | The default for every group (the first option in each row of [Variant groups](#variant-groups)) | The baseline everything else is compared with |
| [`medium-run`](https://devlinjunker.github.io/train-robber/?preset=medium-run) | `countdown.scale` 4 (a 10-minute run on the mail train) and `loot.densityScale` 4 | Short run against medium run (the Phase 2 gate) |
| [`no-time-aboard-heat`](https://devlinjunker.github.io/train-robber/?preset=no-time-aboard-heat) | `heat.sources.timeAboardPerSec` 0, so heat rises only from what you do | Should heat creep up just for being aboard? |
| [`long-train`](https://devlinjunker.github.io/train-robber/?preset=long-train) | 6 mail cars, side doors on at most 2 of them (`maxSideDoorCars`), `loot.densityScale` 0.7. The countdown is unchanged: add `&set=countdown.scale=4` for a longer run | Does a longer train fill a longer run? |
| [`slow-search`](https://devlinjunker.github.io/train-robber/?preset=slow-search) | Every search takes 2.5 times as long (`verbs.search.timeScale` 2.5), and `countdown.scale` 4 | Does slower looting fill a longer run? |
| [`no-carry-limit`](https://devlinjunker.github.io/train-robber/?preset=no-carry-limit) | `lootCarry: unlimited` | Does carry weight make choices interesting? |
| [`doors-both-sides`](https://devlinjunker.github.io/train-robber/?preset=doors-both-sides) | Every mail car uses `mail-car-a`, which has side doors on both sides | Restricted doors against doors everywhere |
| [`map-trains`](https://devlinjunker.github.io/train-robber/?preset=map-trains) | `trainMix: map`: only the trains the map lists (one mail train on `alpha-flats`, four on `big-country`) instead of the default mix with decoys | Are blank decoy trains interesting? |
| [`heat-only`](https://devlinjunker.github.io/train-robber/?preset=heat-only) | `guardCatch: heat-only`: guards only raise heat, never chase or throw you off | What should an alert guard do before there is combat? |
| [`no-boost`](https://devlinjunker.github.io/train-robber/?preset=no-boost) | `handlingModel: arcade`: no horse boost, and its meter is hidden | Is the horse boost worth having? |
| [`spill-heaviest`](https://devlinjunker.github.io/train-robber/?preset=spill-heaviest) | `mountSpill: heaviest`: a good mount drops your heaviest item | What should a good mount cost? |
| [`spill-share`](https://devlinjunker.github.io/train-robber/?preset=spill-share) | `mountSpill: share`: a good mount loses `extraction.spillShare` (30%) of the carried value | What should a good mount cost? |
| [`small-cars`](https://devlinjunker.github.io/train-robber/?preset=small-cars) | The old 16 × 6 cars (`small-*` layouts) instead of the 28 × 7 ones | Do bigger cars give enough room to sneak? |
| [`big-windows`](https://devlinjunker.github.io/train-robber/?preset=big-windows) | Every mail car is one of the big-window layouts: `mail-car-d` (doors both sides, six-wide windows at each end) or `mail-car-e` (right door only, nearly all window) | Is being spotted through a window easy to read? |
| [`roof-edge-test`](https://devlinjunker.github.io/train-robber/?preset=roof-edge-test) | `playtest.edgeGuards` on: 2 mail cars and 2 guards, the first standing on the first mail car's left ledge (2 tiles from its front, looking back) and the second on that car's rear platform (looking forward); ladders on every car; all-mail trains | Does the middle of a roof feel safe and its edge risky? |

To add a preset, copy one in `packages/content/presets/`, give it a new `id`, keep `"extends": "alpha-default"`, and put the variant swaps under `variants` and any plain values under `values` (a partial `game.json` tree). It is then selectable as `?preset=<id>`, and `npm run check` validates it.

### Variant groups

A variant group is a behaviour choice with named options. Numbers are not variants: change them with `?set=` or a preset's `values`.

| Group | Options (default first) | What it changes |
| --- | --- | --- |
| `steering` | `heading`, `screen` | Heading-relative: A/D turn the horse. Screen-relative: the arrow keys set a direction on screen and the horse turns toward it. |
| `throttleModel` | `coast`, `hold`, `cruise` | What releasing W does. Coast slows under drag, hold keeps your speed, and cruise makes W/S move a target speed the horse settles on. |
| `boardingFailure` | `time-and-damage`, `time-only` | Whether a failed jump costs health as well as time. |
| `collisionDamage` | `on`, `off` | Whether running into a train or a rock costs health (scrapes 1, crashes more with closing speed, train hits up to 45%; off a robbery only crashes at 6 tiles/s or faster), or only stops you. |
| `trainSwitch` | `key`, `auto` | How to move your run to another train before boarding: Tab switches to the highlighted one (`key`), or riding closer to another train switches by itself (`auto`). The countdown keeps running either way. |
| `lootCarry` | `limit-and-slowdown`, `unlimited` | Carry at most 10 weight and 20 items, walking slower from 6 weight, or carry anything with no slowdown. |
| `trainMix` | `mixed`, `map`, `all-mail`, `mostly-blank` | Which trains run. `mixed`: three trains on the main loop, about half of them blank decoys with no loot (greyer cars). `map`: only the trains the map lists. `all-mail`: every train a mail train. `mostly-blank`: about three quarters decoys. |
| `guardCatch` | `thrown-off`, `heat-only` | What an alert guard does: chases you and throws you off (losing some loot, `ai.thrownOffLootShare`), or only raises heat. |
| `handlingModel` | `arcade-boost`, `arcade` | Whether C boosts the horse. |
| `mountSpill` | `random`, `heaviest`, `share` | What a good mount onto your horse costs: one random item, your heaviest item, or a share of the carried value (`extraction.spillShare`). |

### Values you can change

Every number and switch in `base/game.json` can be tried for one session with `?set=path=value`, on top of the preset, or changed for good in `base/game.json` (see [Changing a value](#changing-a-value)). These are the ones worth trying now. Repeat `set` for several, for example `?set=countdown.scale=2&set=heat.heatDrainFactor=0`.

**Run, countdown and heat**

| Path | Default | What it does |
| --- | --- | --- |
| `countdown.scale` | 1 | Multiplies every train's countdown (the mail train's is 150 s). 4 gives a 10-minute run. |
| `countdown.startsAt` | `commit` | `boarding` holds the clock until you land aboard. |
| `countdown.enabled` | true | `false` turns the countdown off, so runs never expire. |
| `countdown.graceSec` | 3 | Extra time to jump when the clock hits 0 while your horse is alongside and you stand at a door on its side. |
| `countdown.lineClock` | `town` | On an open line, `town` makes the clock your train's time to reach the next town (or the end of the line), and heat does not speed it up. `fixed` gives the train's normal clock that heat drains, as on a loop. Loops ignore it. |
| `heat.heatDrainFactor` | 1 | How much heat speeds up the countdown: it drains at 1 + this × heat/100, so 1 means twice as fast at full heat. 0 turns the speed-up off. |
| `heat.sources.timeAboardPerSec` | 0.33 | Heat added per second aboard (about +1 every 3 s). 0 turns it off, like the `no-time-aboard-heat` preset. |
| `heat.sources.lootTaken` | 1 | Heat added per item taken. |
| `commit.cancelInPlace` | true | Esc while you're still on your horse ends the run where you are, not back at the spawn. The train you left won't commit again on its own until you ride out of range (E still works), and recommitting to it picks up where you left off: same clock, heat, health, jump count and meter. Aboard, Esc still sends you to the spawn. `false` = Esc always goes to the spawn. |
| `health.scope` | `day` | `day`: one health bar for the whole day. Robberies don't refill it, and dying ends the day: back at the spawn, full health, the day number goes up. A page reload is a new day. `run`: health refills every time you commit, and riding into things off a robbery is free. |
| `collision.offRunMinImpactTilesPerSec` | 6 | With `health.scope` `day`, a crash while you're not robbing a train only hurts from this closing speed (tiles/s), and then costs the same as during a robbery. Slower bumps and scrapes are free. |
| `playtest.quickRetry`, `playtest.quickRetryGapTiles` | true, 60 | Quick retry on R, and how far behind the train it puts you. |
| `playtest.debugHeatStep` | 10 | Heat the H key adds. 0 turns H and Shift+H off. |
| `playtest.edgeGuards` | false | Puts the first guard on its car's left ledge and the second on that car's rear platform, on watch (preset `roof-edge-test`). |

**Loot and searching**

| Path | Default | What it does |
| --- | --- | --- |
| `loot.densityScale` | 1 | Multiplies how much small loot each train gets. |
| `verbs.search.searchTimeSec` | 1.2 | Seconds of holding E to take an item that has no time of its own. Letters take 0.8 s and the mail sack and strongbox 2.2 s (`items.<id>.searchTimeSec`). |
| `verbs.search.hiddenSearchTimeSec` | 1.8 | Seconds of holding E on a hidden stash to reveal what is in it. The item then lies there to be searched again at its own time. |
| `verbs.search.timeScale` | 1 | Multiplies every search time, hidden stashes included. |
| `verbs.search.hiddenLoot` | true | Whether hidden stashes get loot at all. |

**Trains**

| Path | Default | What it does |
| --- | --- | --- |
| `trains.mail-express.carCount` | 3 | Mail cars between the engine and the caboose. |
| `trains.mail-express.maxSideDoorCars` | none | At most this many cars get side doors. |
| `trains.mail-express.speedTilesPerSec`, `trains.blank.speedTilesPerSec` | 9 | Train speed in tiles per second. |
| `hud.showTrainNames` | false | Train names on the arrows (same as `?trainNames=`). |
| `hud.lootTotalSec` | 4 | How long the LOOT total box shows in the top right after you get away (extract or cash out). |

**Committing**

| Path | Default | What it does |
| --- | --- | --- |
| `commit.rangeTiles` | 12 | How far a commit reaches. The commit prompt shows inside this. |
| `commit.timerSec` | 2 | Seconds you can stay within range of the same train before the run starts by itself (the prompt's bar fills). `null` = only E commits; `0` = commit the moment you're in range (the old auto-commit). |
| `commit.closeRangeTiles` | 4 | Riding this close to the prompted train commits (or switches) at once. `null` = off. |
| `commit.promptSwitch` | true | While approaching your train, riding within range of another free train that's closer than yours shows "Switch to this train?". Tab switches, and the switch timer and close range switch on their own. `false` = only Tab. |
| `commit.switchTimerSec` | 3 | The switch prompt's timer, a little longer than committing. `null` = only Tab or the close range switch. |

**Riding**

| Path | Default | What it does |
| --- | --- | --- |
| `horse.accel` | 7 | How fast the horse gets going, in tiles/s². |
| `horse.brake` | 12 | How hard S stops it, in tiles/s². |
| `horse.maxSpeed` | 14 | Top speed in tiles/s, and so how fast you close on the train. |
| `horse.dragTilesPerSec2` | 3 | How quickly coast bleeds speed. |
| `horse.cruiseTargetRateTilesPerSec2` | 10 | How fast W/S move the cruise target. |
| `horse.turnRateDegPerSec` | 120 | How sharp the horse turns. |
| `horse.slowZoneSpeedScale` | 0.5 | Speed on slow ground. |

**Boarding and aboard**

| Path | Default | What it does |
| --- | --- | --- |
| `boarding.rangeTiles` | 2 | How close to a door counts. |
| `boarding.speedToleranceTilesPerSec` | 2 | How exactly you must match the train's speed. |
| `boarding.meter.matchedSweepPeriodSec` | 1.85 | Seconds for one full back and forth of the meter when speed matched. |
| `boarding.meter.sweepPeriodSec` | 1.3 | The same in range at the wrong speed. |
| `boarding.meter.zoneWidths` | [0.03, 0.15] | Perfect and good band widths (3% and 15%). |
| `boarding.failure.stunSec` | 1.5 | How long a failed jump stuns the horse. |
| `boarding.failure.horseSpeedScale` | 0.5 | Horse speed after a failed jump. |
| `boarding.failure.damageFraction` | 0.15 | Health lost per failed jump, as a fraction of max. |
| `boarding.landing.stumbleSec`, `boarding.landing.stumbleSpeedScale` | 1.5, 0.33 | Good-landing stumble. |
| `boarding.landing.goodStumbleInTiles` | 2 | How far a good landing staggers you into the car, out in the open. A perfect landing leaves you in the doorway. |
| `player.speedTilesPerSec` | 8 | Running speed aboard. Walking is half (`WALK_AXIS` in `packages/client/src/input.ts`). |
| `player.crouch.speedScale` | 0.25 | Crouched speed as a share of running speed (2 tiles/s). |

**Generated maps (`?map=gen`)**

These change the map that `?map=gen` builds. A range like `[0,2]` is written as `[min,max]`, and the map picks a value in it from the seed. The full list is in `packages/content/base/map-gen.json`. A bad value stops the page with an error naming it.

| Path | Default | What it does |
| --- | --- | --- |
| `mapGen.size.cols`, `mapGen.size.rows` | 400, 200 | Map size in tiles. |
| `mapGen.track.curviness` | 0.2 | How far the loop bends in: 0 is a plain oval, 1 the deepest bends. |
| `mapGen.track.maxDent` | 0.8 | How deep the bends can go at full curviness (up to 0.95). |
| `mapGen.track.harmonics` | [4,7] | More gives more, shorter bends. |
| `mapGen.mix.themes` | all six | Themes a map can pick from: `balanced`, `forest`, `rocks`, `mesas`, `water`, `mud`. `["forest"]` forces one. |
| `mapGen.mix.busyness` | [-0.06,0.06] | Busier above 0, emptier below. 0.1 is too busy. |
| `mapGen.mix.boost`, `mapGen.mix.damp` | 0.1, 0.06 | How much more of the theme's feature, and how much less of the others. |
| `mapGen.rivers.count` | [0,2] | Rivers per map; each crosses the track once on a bridge. |
| `mapGen.rivers.fordSpacingTiles`, `mapGen.rivers.fordWidthTiles` | [25,50], 7 | Shallow fords along each river. |
| `mapGen.mesas.threshold` | 0.85 | Mesa clumps: lower gives more. |
| `mapGen.mesas.ridges` | [0,2] | Long thin mesa ridges away from the track. |
| `mapGen.mesas.besideTrack` | [0,2] | Long mesa ridges running beside the track, 10-16 tiles out. |
| `mapGen.mesas.cuts` | [0,1] | Places where the track runs between two mesa walls. |
| `mapGen.forest.threshold`, `mapGen.rocks.threshold`, `mapGen.mud.threshold`, `mapGen.lakes.threshold` | 0.78, 0.85, 0.8, 0.84 | How much of each: lower gives more. |
| `mapGen.corridor.laneTiles` | 7 | The open riding lane beside the track on at least one side. |

**Open line (`?map=line`)**

These change the line that `?map=line` builds; the terrain values above (themes, rivers, mesas and so on) apply to it too. All of them are under `line` in `packages/content/base/map-gen.json`.

| Path | Default | What it does |
| --- | --- | --- |
| `mapGen.line.lengthTiles`, `mapGen.line.widthTiles` | 4000, 800 | Map size in tiles: the line runs along the length. |
| `mapGen.line.direction` | `east` | `west` mirrors the whole map, so trains come in on the right and leave on the left. |
| `mapGen.line.curviness` | 1 | 0 is a straight line; 1 lets each piece of track pick any heading up to `maxHeadingDeg`. |
| `mapGen.line.maxHeadingDeg` | 100 | How far the line may turn from its direction. Past 90 it runs north or south for a while and a little back. 60 gives a gentler line. Up to 120. |
| `mapGen.line.selfGapTiles` | 40 | The line turns away before it comes this close to its own track, so it never crosses itself. |
| `mapGen.line.pieceTiles` | [160,240] | Length of each piece of track. Shorter pieces turn more often. |
| `mapGen.line.trainHeadwayTiles` | 600 | Rough gap between trains along the line. |
| `mapGen.line.trainHeadwaySpreadTiles` | 200 | Each gap is the headway plus or minus up to this. 0 makes the gaps even. |
| `mapGen.line.towns.count` | [1,2] | Towns per line, 0 to 4, for example `[2,2]`. |
| `mapGen.line.towns.along` | [0.3,0.9] | Where along the line towns can sit, as fractions of its length. |
| `mapGen.line.towns.minGapTiles` | 1200 | Least distance between two towns along the track. |
| `mapGen.line.towns.clearingRadiusTiles` | 18 | Size of the flat clearing each town sits in. |

**Guards and boost**

| Path | Default | What it does |
| --- | --- | --- |
| `trains.mail-express.guards.perCar` | 0.67 | Guards per car that has guard spawns (about 2 per 3 cars). |
| `trains.mail-express.guards.base` | 0 | Guards added on top of `perCar`. |
| `ai.sight.rangeTiles` | 10 | How far guards see. |
| `ai.sight.coneHalfAngleDeg` | 55 | Half the width of the sight cone (a 110° cone). |
| `ai.noise.walkRadiusTiles`, `ai.noise.runRadiusTiles` | 1.5, 5 | How far your footsteps carry when walking or running. |
| `ai.noise.crouchRadiusTiles` | 1 | How far crouched footsteps carry: a guard hears you sneak right behind it. |
| `ai.noise.searchRadiusTiles` | 3 | How far searching loot (holding E, hidden stashes too) carries, crouched or not. |
| `ai.sight.crouchCoverMin` | 0.25 | The least cover that hides a crouched player (crates 0.5, barrels 0.4, benches 0.25). |
| `ai.loseSightSec` | 3 | Seconds a chasing guard goes without seeing or hearing you before it gives up and searches where it last saw you (a **?** over it). It stays alert. |
| `ai.alertAfterSec` | 1 | Seconds in view before a guard raises the alarm. |
| `ai.calmSec`, `ai.alertCalmSec` | 4, 6 | Seconds before a guard calms down. |
| `ai.chaseSpeedTilesPerSec` | 4 | How fast an alert guard chases you. |
| `ai.catchRangeTiles` | 0.8 | How close a guard gets to throw you off. |
| `ai.thrownOffLootShare` | 1 | Share of carried items lost when a guard throws you off, picked at random: all of it by default, with ALL LOOT LOST over your head. 0 keeps everything. |
| `ai.fellLootShare` | 0.5 | Share of carried items lost in a fall (a rock off a ledge, a bad roof jump or a slip). |
| `ai.sight.ledgeRangeTiles` | 30 | How far a guard standing on a ledge sees along it (the whole length of a car). |
| `ai.noise.stumbleRadiusTiles` | 5 | How far a landing or mount stumble carries while it lasts, even standing still. |
| `ai.suspiciousApproach` | true | A suspicious guard walks over to where it saw or heard you instead of standing and staring. |
| `ai.suspiciousStepOutside` | true | A suspicious guard whose sighting or sound was outside (platform, coupling, ledge) goes out a door to look there. |

**Extraction (whistle and mount)**

| Path | Default | What it does |
| --- | --- | --- |
| `extraction.meter.sweepPeriodSec` | 1.85 | Seconds for one full back and forth of the mount meter. Lower is harder. |
| `extraction.meter.zoneWidths` | [0.03, 0.15] | Perfect and good band widths on the mount meter (3% and 15%), for example `?set=extraction.meter.zoneWidths=[0.05,0.2]`. The perfect band can't be wider than the good one. |
| `extraction.arrivalDelaySec` | [5, 20] | The shortest and longest wait after F before the horse reaches you. A random delay is picked between them. |
| `extraction.paceWindowSec` | 10 | How long the horse paces beside your car before it drops back. |
| `extraction.rewhistleCooldownSec` | 5 | Wait before F works again after the horse drops back. |
| `extraction.spillShare` | 0.3 | Under `mountSpill: share`, how much of the carried value a good mount loses. |
| `extraction.mountSpill` | `random` | What a good mount costs: `random` (one item), `heaviest` (your heaviest item) or `share` (a share of the value). The `spill-heaviest` and `spill-share` presets set it too. |
| `extraction.spillShare` | 0.3 | Under `share`, how much of the carried value a good mount loses. |
| `extraction.goodMountStunSec` | 1 | How long a good mount stuns the horse (no steering, speed held), like a failed boarding jump. 0 turns it off. |
| `extraction.passThroughBeyondTiles` | 30 | Farther than this from your car (off screen at the run zoom), the called horse rides straight through rocks and water, so it can't get stuck where you can't see it. 0 turns this off. |
| `extraction.dropBackSec` | 3 | How long the horse drops back after the pace window. |
| `extraction.alongsideRangeTiles` | 3 | How close to your car the horse must get to count as alongside. |
| `extraction.mountRangeTiles` | 4 | How close the horse must be to your door for a mount jump. |
| `extraction.doorReachTiles` | 1.5 | How close you must stand to a side door on the horse's side. |
| `extraction.stuckSec` | 3 | Seconds without progress before the HUD says the horse is stuck. |

**Outside the train** (platforms, couplings and ledges)

| Path | Default | What it does |
| --- | --- | --- |
| `outside.platformDepthTiles` | 0.5 | Depth of the platform at each end of a car. Any value over 0 can be walked; 0 with a 0 gap puts cars end to end. |
| `outside.couplingGapTiles` | 1 | The gap between one car's rear platform and the next car's front one. |
| `outside.gangwayWidthTiles` | 3 | Width of the coupling plate you cross the gap on (7 covers the whole car width). |
| `outside.ledgeWidthTiles` | 0.1 | Width of the side ledges. Any value over 0 works; on a ledge you press flat against the wall. |
| `outside.ledges` | true | Whether you can step onto the ledges at all (off draws them darker). |
| `outside.seeThroughDoorways` | true | Doors in a car's outer wall don't block sight, so guards see you on a platform through an end door or on the ledge by a side door. |
| `outside.platformSpeedTilesPerSec` | 4 | Top speed on platforms and the coupling (walking, no running). |
| `outside.ledgeSpeedTilesPerSec` | 1.2 | Top speed on a ledge, walking or running. |
| `outside.platformNoise` | 1 | How loud platform footsteps are, like a floor cell's noise. |
| `outside.ledgeNoiseRadiusTiles` | 1.5 | How far moving on a ledge carries (any pace, crouched too), so a guard just the other side of the wall hears you. Standing still is silent. |
| `outside.scrape.glanceTiles` | 0.3 | How close a trackside rock has to come to scrape you on a ledge (1 health). |
| `outside.scrape.knockOff` | true | A rock right under you knocks you off the ledge onto your horse, stunned, losing half your loot. |
| `outside.scrape.closeDoors` | false | Whether the train shuts its doors after a rock knocks you off, as it does after a guard throws you off. |

**Roofs** (ladders, roof noise and sight, the gap jump, slips)

| Path | Default | What it does |
| --- | --- | --- |
| `outside.roof.enabled` | true | Ladders and roofs on or off. |
| `outside.roof.ladderCarShare` | 0.67 | Share of cars with ladders (2 of 3; at least one; which cars is fixed per train). 1 puts them on every car. |
| `outside.roof.ladderEnds` | both | Which end platforms get a ladder: `both`, `front` or `rear`. |
| `outside.roof.ladderRow` | 1 | Which row across the car the ladder stands in (0 is the left edge). |
| `outside.roof.ladderReachTiles` | 1 | How close to the foot (on the platform) or the top (on the roof) you must be for E to climb. |
| `outside.roof.climbSec` | 1 | How long a climb up or down takes. |
| `outside.roof.speedTilesPerSec` | 5 | Top speed on a roof (inside it is 8). Walking is half that; crouched is that times the crouch speed. |
| `outside.roof.dropStumbleSec` | 0.6 | Stumble after walking off a roof end or landing a jump short. |
| `outside.roof.noise.walkRadiusTiles` | 3 | How far walking on a roof carries. Only a guard inside the car under you hears it. |
| `outside.roof.noise.runRadiusTiles` | 6 | The same, running. |
| `outside.roof.noise.crouchRadiusTiles` | 1.5 | The same, crouched. |
| `outside.roof.noise.landRadiusTiles` | 8 | The thump of landing a jump, heard like a good boarding landing. |
| `outside.roof.noise.landSec` | 1 | How long that thump lasts. |
| `outside.roof.edgeSeenTiles` | 1.5 | A guard out on a platform, the coupling or a ledge sees you on the roof only within this far of the edge on its side. Guards inside never see the roof. |
| `outside.roof.crouchEdgeSeenTiles` | 0.5 | The same, crouched. |
| `outside.roof.guardSightTiles` | 30 | How far a guard up on a roof sees along the roofs, in its cone (the whole car and more). |
| `outside.roof.guardsClimb` | true | A guard who hears or sees you on a roof walks to a ladder and climbs up to check, then climbs back down once it calms. `false`: it only turns toward you. |
| `outside.roof.guardJump.enabled`, `outside.roof.guardJump.shortShare` | true, 0.25 | A guard on a roof runs and jumps the gap to follow you to the next roof, coming down short on the platform this share of the time. It climbs a neighbouring car's ladder to reach a roof without one, and drops off the end of a roof with no ladder down. |
| `outside.roof.jump.airSec` | 0.5 | Time in the air on a roof jump (Space). |
| `outside.roof.jump.pushTiles` | 0.75 | Distance a jump adds on top of your speed. A full run from near the edge clears the 2-tile gap; a walk falls short. |
| `outside.roof.jump.liftTiles` | 0.6 | How high the views lift you at the top of a jump (looks only). |
| `outside.roof.slip.enabled` | true | Slips on curves on or off. |
| `outside.roof.slip.thresholdTilesPerSec2` | 0.9 | How hard the curve must pull (times your share of top speed) to start a slip. Higher is rarer. |
| `outside.roof.slip.slideTilesPerSec` | 3 | How fast a slip slides you toward the outside of the bend. |
| `outside.roof.slip.leanSec` | 0.3 | How long you push the other way to recover. |
| `outside.roof.slip.cooldownSec` | 1 | Time after a recovery before you can slip again. |
| `outside.roof.slip.guards`, `outside.roof.slip.guardCatchSec` | true, 0.8 | Guards on a roof slip too, by the same test at their pace: they slide outward for this long, can't catch you meanwhile, then catch themselves (they never fall). |
| `outside.roof.fallAlert.enabled`, `outside.roof.fallAlert.cars`, `outside.roof.fallAlert.checkSec` | true, 1, 8 | A fall off a roof alerts the guards in that car and this many cars either side: they walk out to the ledge where you went over and look for at least this long. |

| `horse.boost.durationSec` | 1.5 | How long a boost lasts. |
| `horse.boost.topSpeedScale` | 1.4 | Top speed during a boost (1.4 is +40%). |
| `horse.boost.cooldownSec` | 6 | Wait before the next boost. |
| `horse.boost.accelTilesPerSec2` | 20 | How hard the boost pushes the horse up to speed. |

**Getting away (F) and shut doors**

| Path | Default | What it does |
| --- | --- | --- |
| `cashOut.enabled` | true | F on the horse during a run, with loot carried, ends the run and banks what you carry ("Got away"). `false` turns F off. |
| `cashOut.closeDoorsOnThrownOff` | true | When a guard throws you off, the train shuts its doors: you can't jump back on, so Tab to another train or press F. `false` lets you jump straight back on. |
| `cashOut.closeDoors` | true | A cash-out shuts that train's doors, so you can't commit or Tab to it again. |
| `cashOut.doorsReopenSec` | 0 | Seconds until shut doors open again, for both cases. 0 keeps them shut for the rest of the session. While they're shut, a `doors shut` label (with the seconds left) sits over the train, and a notice says when they reopen. |
| `outcomePolicy.cashedOut.bankRunLoot` | true | Whether a cash-out adds the carried value to your bank. |

**Sound**

| Path | Default | What it does |
| --- | --- | --- |
| `audio.volume` | 1 | Volume of every sound (1 is normal, 0 silent). U still mutes. |
| `audio.tickVolume` | 0.6 | Volume of the countdown ticks, times `audio.volume`. |
| `audio.tickEverySec` | 30 | The countdown ticks each time the clock passes a multiple of this (2:00, 1:30, ...). 0 turns these ticks off. |
| `audio.finalCountdownSec` | 30 | In the last this many seconds the ticks speed up. 0 turns the fast ticks off. |
| `audio.finalTickEverySec` | 1 | How often the fast ticks come in the last stretch. |

The ticks follow the countdown clock, so heat makes them come sooner in real time.

## Controls and the debug view

| Key | Action |
| --- | --- |
| W / S | Throttle up / down |
| Arrow keys | Steer (screen-relative). In the isometric view one arrow is that direction on screen, and two arrows ride along the tile axis on that diagonal, the way the track and the cars run |
| A / D | Steer (heading-relative) |
| E | Commit to the train the "Commit to this train?" prompt asks about (outlined pale blue) |
| Space | Boarding jump: samples the meter on that tick |
| C | Boost the horse: 1.5 s at +40% top speed, then a 6 s cooldown (off with `no-boost`) |
| F, on the horse | Get away: after a guard throws you off, end the run and bank the loot you carry. That train shuts its doors (`cashOut`). Does nothing aboard, and nothing with empty pockets |
| F, aboard | Whistle for your horse (again while it comes, to switch it to the side you now stand on) |
| Space, aboard | With your horse alongside and you at a door on its side: jump onto it on the mount meter |
| E, aboard at a ladder | Climb to the roof from an end platform, or climb down from the roof at any car's ladder (1 s) |
| Space, on a roof | Jump the way you are moving. Run (Shift) at the gap from near the edge to clear it: walking is too slow, and the prompt says so near a roof end. Short lands you on the coupling or platform, off the side is a fall |
| C, aboard | Crouch or stand (`?crouch=hold` to hold instead). Crouched you creep at 2 tiles/s, your footsteps barely carry, and crates, barrels and benches hide you from guards |
| W A S D, aboard | Walk inside the car, screen-relative (W+D walks toward the front); hold Shift to run |
| E (hold), aboard | Search the nearest loot within reach. Keep holding for the item's search time; release or step away and the search starts over. A hidden stash (a darker box) takes 1.8 s and only reveals its item, which you then search again to take |
| X, aboard | Drop the last item you picked up, on the floor where you stand, where it can be searched again |
| I, then 1-9 | Open the inventory along the bottom; a number drops that item. I closes it |
| Tab | Before boarding, move your run to the outlined train; also answers the "Switch to this train?" prompt |
| H / Shift+H | Debug: add 10 heat / raise an alarm |
| U | Mute or unmute |
| Esc | Cancel the run. On your horse you stay where you are (`commit.cancelInPlace`); aboard, back to the spawn, mounted and stopped |
| R | Quick retry: ends any run and puts you on the horse, stopped, 60 tiles behind the train on the side you were on |
| Q / Z, `-` / `=`, mouse wheel | Zoom out / in while idle; from commit until the run ends the zoom is locked (1x in iso, 1.75x top-down; `?runZoom=1.4` overrides) |
| V | Switch between the isometric view and the top-down debug view |
| O | Toggle the map overlay (speed zones, track samples, tangents, markers) |
| M | Show or hide the minimap (top right): the whole map turned the same way as the view, the track, every train (gold for the one you committed to), you, and a box for what is on screen. Hidden at start; `?minimap=on` starts it shown |
| B | Show or hide the boarding range circles around every door (hidden at start) |
| backquote (`` ` ``) | Toggle the debug readout (hidden at start; `?debug=on` starts it shown) |
| N | Add a note to the logs at the current tick |
| L, or the Export logs button | Asks for an optional comment, then downloads this session's command and event logs |

### A run

1. Ride within 12 tiles of a train (`commit.rangeTiles`, measured to the nearest car). A flashing "Commit to this train?" banner appears and that train is outlined pale blue. Press E to commit, wait out the bar (`commit.timerSec`, 2 s), or ride within 4 tiles (`commit.closeRangeTiles`). Ride away before then to just look. Once committed the run is in `approach` and the train is yours. Health is not refilled: it lasts the whole day (see `health.scope`).
2. Ride beside a door on either side. The **boarding** line comes from the sim's own rule: `ELIGIBLE` (in range and speed matched), `TOO FAST`, `TOO SLOW` or `TOO FAR`, the side you are on, the distance to the nearest door on that side, and your speed along the car minus the train's.
3. In range, the meter above the horse sweeps back and forth: slowly with a white marker when your speed matches the train's, fast with an orange marker when it doesn't. Out of range it is dim and parked. The green band is perfect, the yellow band around it is good, the rest fails. The bands move to a new random place after every jump, never while you are lining up.
4. Space jumps. Out of range it is refused (`TOO FAR`); at the wrong speed it is allowed, just on the faster meter. A **perfect** landing puts you in the car; a **good** one too, with a 1.5 s stumble at a third of walking speed; a **fail** throws you clear, stuns the horse for 1.5 s at half its speed (it ignores the reins), costs 15 health under `time-and-damage`, and the train pulls ahead. Seven failures from full health kill you: you are back at the spawn and a new day starts at full health.
5. Aboard, walk the car with WASD (Shift runs, C crouches). Out of an end door is the platform (walk only) and the coupling plate to the next car; out of a side door is the narrow ledge along the car, slow but out of sight except through windows and doors. On an end platform a ladder (E) takes you up to the roof: slower going, unseen by guards inside, but the guard in the car below can hear you and will climb up to check. Space jumps the gap to the next roof, and running on a curve can make you slip (push the other way to lean into it). A good landing staggers you two tiles into the car, loudly; a perfect one leaves you in the doorway. The view keeps the train's direction on screen. Esc or R ends the run.
6. If a guard catches you, you're thrown back onto your horse with part of your loot, and the train shuts its doors: its side doors turn to dark barred planks and you can't jump back on. Press F to get away and bank what you carry, or Tab to another train in range. Esc ends the run without banking anything.

When the clock hits 0 while your horse is alongside and you stand at a door on its side, you get 3 s more (`countdown.graceSec`) to jump. "OUT OF TIME: jump now!" with the seconds left shows just above the mount meter. In the last 10 s with the horse alongside, the panel reminds you that a door gives you that extra time.

The HUD shows the phase at the top right and health with the day number under it (always, not just on a robbery), and at the bottom what to do next and the last rejection or jump result. The doors on your side of the train carry markers: dim out of range, an orange ring in range at the wrong speed, and a filled green circle when in range and matched. Under the meter, `MATCHED`, `TOO FAST` or `TOO SLOW` gives your speed against the train's. Off-screen trains get an arrow on the screen edge with their distance, gold for the one you committed to (on an open line it points at the next town instead; see [Open line](#open-line)). Committing to a train locks the zoom for the whole run (1 in iso, 1.75 top-down, or `?runZoom=`), aboard too; the zoom keys and wheel come back when the run ends, at the zoom you rode with. Every zoom change, including those two, eases over about half a second rather than jumping. Aboard, the view stays the same: your car opens up (no roof, low walls) so you can see yourself walking in it, and the camera rides along with the train. When a car is between the camera and your horse and rider (or you, aboard), a round hole is cut through the car around you, so you and the ground behind it show through.

The debug readout (top left, backquote hides it) keeps the details: the `run:` line with the phase and jump count, the `boarding:` line with the door distance and speed difference, the meter position and bands, and the in-zone timer for how long you have held the zone. B shows the boarding range circles around every door; they start hidden.

## Maps

Every map has a closed `main` route, and the rider starts mounted and stopped at `playerSpawn`. Without a train list, one blank train loops on `main`. A map can list its own trains instead: in Tiled, give a track object an int property `trains` (how many, spaced evenly round it) and optionally `trainType` (default `blank`). `big-country` does this. Trains never switch between routes yet. `alpha-flats` stays the default; the others exist to see how the loop's shape, its length and the ground near it change riding and boarding.

| Map | Size | Loop | What it tests |
| --- | --- | --- | --- |
| [`alpha-flats`](https://devlinjunker.github.io/train-robber/?map=alpha-flats) | 400 × 200 | 731 tiles, about 81 s | The baseline stadium: two 240-tile straights, radius-40 U-turns, open ground below the bottom straight. |
| [`tight-loop`](https://devlinjunker.github.io/train-robber/?map=tight-loop) | 400 × 200 | 403 tiles, about 45 s | A short stadium with 120-tile straights and radius-26 U-turns: more time in the curves, and a missed train is back in half the time. A boulder field and two mud flats sit between the spawn and the bottom straight. |
| [`long-sweep`](https://devlinjunker.github.io/train-robber/?map=long-sweep) | 400 × 200 | 811 tiles, about 90 s | An irregular loop with gentle curves (radius 48 to 50) and an S-bend dent on the bottom side around a lake, so the train passes the spawn pocket on three sides. |
| [`canyon-run`](https://devlinjunker.github.io/train-robber/?map=canyon-run) | 400 × 200 | 748 tiles, about 83 s | An irregular loop with a radius-25 hairpin and a kink, and a bottom straight that runs between two rock walls 9 tiles either side of the track. You ride in through gaps in the outer wall, past mud and a creek. |
| [`big-country`](https://devlinjunker.github.io/train-robber/?map=big-country) | 800 × 400 | main 1,767 tiles (~197 s), west 793 (~88 s), east 730 (~81 s) | Twice the width and height of `alpha-flats`, to judge map size, and four trains at once: two on the long `main` loop and one each on two inner loops. The inner loops run 16 tiles inside the main line, then split away around the lakes, so you can ride between two tracks or pick the train going your way. A rock ridge with two passes lies between the spawn and the track. |

Layouts (track in red, the white dot is where the train starts, the red dot is the spawn; grey is blocked, blue water, brown mud): [alpha-flats](https://github.com/devlinjunker/train-robber/blob/main/docs/maps/alpha-flats.png), [tight-loop](https://github.com/devlinjunker/train-robber/blob/main/docs/maps/tight-loop.png), [long-sweep](https://github.com/devlinjunker/train-robber/blob/main/docs/maps/long-sweep.png), [canyon-run](https://github.com/devlinjunker/train-robber/blob/main/docs/maps/canyon-run.png), [big-country](https://github.com/devlinjunker/train-robber/blob/main/docs/maps/big-country.png).

On the four new maps, the track runs past stretches of mud and boulders right beside it, one side at a time: mud in the lane halves the horse's speed (slower than the train), so pick the open side or weave between the rocks while you match speed. A few stretches squeeze both sides with rocks 6 tiles out, leaving a 3-tile lane between car and rock. Every stretch leaves at least one side open.

The loop times are at the blank train's 9 tiles per second. The radii are as drawn; the baked spline is a little tighter where a curve meets a straight (`npm run maps` prints the tightest one), and `packages/tools/test/all-maps.test.ts` keeps every map's tightest curve at 17 tiles or more, keeps rock and water off the cars and one side of the track open to ride beside, and checks the track can be reached from the spawn.

### Generated maps

`?map=gen` builds a new 400 × 200 map from the seed instead of loading a file: a loop with S-bends and kidney shapes, mud, rocks, forest, lakes, sandstone mesas, hills, and rivers that cross the track on bridges with shallow fords along them. The same seed gives the same map on every machine, so `?map=gen&seed=outlaw-7` is always the same map. Without `seed` the page picks one; the debug readout (`?debug=on`) shows it.

Each map picks a theme (forest, rocks, mesas, water, mud or balanced) that gets more of that and less of the rest, plus a busyness that makes it a little denser or sparser. The debug readout shows both on its map line, for example `map gen 400x200 (gen:outlaw-7 rocks -0.048)`. Settings are in [Values you can change](#values-you-can-change), and the log and replays keep them, so a replay rebuilds the same map.

Generated maps keep the same rules as the hand-made ones (an open lane on one side, nothing under the cars, curves of 17 tiles or more), and the tests check 300 seeds. `npm run tools -- gen-map <seed>... --out <dir>` checks seeds and writes a layout picture of each.

### Open line

`?map=line&seed=<anything>` builds an open railway instead of a loop: about 4,000 × 800 tiles, with the track running from off one edge of the map to off the other and the same terrain, themes, rivers and mesas as a generated map. Trains come in at the start of the line, about every 600 tiles (± 200), and leave past the end. The line turns up to 100° from its direction, so it runs north or south for a while, but never crosses itself. Each line has one or two towns: a flat clearing beside the track with a ring and a signboard (placeholders until towns are built).

What's different from a loop:

- **Town arrow.** On the horse, a sand-coloured arrow at the screen edge points at the next town along the line with its distance (`TOWN 1 1094t`), counting down as you ride. Once the town is on screen its label sits over the clearing. Other trains get no arrows; your committed train and the Tab switch candidate still do (`?edgeArrows=` changes this).
- **Town clock.** Once you commit, the clock is your train's time to reach the next town, shown as `to TOWN 1` where the drain rate is on a loop, and heat does not speed it up. When the train gets there the run ends: "The train pulled into Town 1". A town closer than 30 s is skipped. `?set=countdown.lineClock=fixed` gives the loop clock back.
- **End of the line.** A run whose train reaches the end of the line ends as expired.
- **Minimap.** `?minimap=on` shows a window of the line around you. The bar under it is the whole line: the window is shaded, each town is a sand post, and you are the blue dot.
- **Debug readout.** The map line shows `map line 4000x800 (line:<seed> <theme> <busyness>)`.

Only the ground near the screen is built: the iso view builds ground, rocks, trees, hills and mesas as they come near and drops them once they are well behind, so a line loads in a few seconds. The tests check 200 line seeds the same way as generated maps, plus full scripted runs. `npm run tools -- gen-map --line <seed>... --out <dir>` writes a layout picture of each seed. Good seeds to start with, with pictures: [dusty-gulch](https://github.com/devlinjunker/train-robber/blob/claude/procedural-maps-g3-open-line/docs/maps/line/line-dusty-gulch.png), [coyote-creek](https://github.com/devlinjunker/train-robber/blob/claude/procedural-maps-g3-open-line/docs/maps/line/line-coyote-creek.png), [outlaw-7](https://github.com/devlinjunker/train-robber/blob/claude/procedural-maps-g3-open-line/docs/maps/line/line-outlaw-7.png) and [dead-mans-bend](https://github.com/devlinjunker/train-robber/blob/claude/procedural-maps-g3-open-line/docs/maps/line/line-dead-mans-bend.png). Settings are in [Values you can change](#values-you-can-change).

To make a new map, see [Creating maps](Creating-maps). Map changes (zones, the route, the spawn) are made in Tiled: open the `.tmj` in `packages/content/maps-src/` and save, with `npm run maps:watch` rebuilding the map on every save. A new `.tmj` there becomes a new `?map=` id with no other change. See "Tiled workflow in detail" in the design doc.

## Changing a value

All tuning lives in `packages/content`:

- `base/game.json` holds the base value of every key. Keys carry their unit in the name (`Sec`, `PerSec`, `Tiles`, `Deg`). The resolve step turns these into per-tick values, so never write a tick count by hand.
- `variants/*.json` each hold the few values one variant changes, as a `patch` over the base.
- `presets/*.json` pick one variant per group, and may build on another preset (`extends`) and set plain values (`values`). A preset always applies: without `?preset=` the game uses `alpha-default`. See [Presets](#presets).

Keys that a variant group sets (`horse.steering`, `horse.throttleModel`) are decided by the chosen variant, never by `base/game.json`, because every variant in those groups patches the key. To change which steering or throttle model you get by default, edit the group's entry in `presets/alpha-default.json` (for example `"throttleModel": "coast"`). To change it for one session, use `?v=`.

The loop:

1. Edit the value. For a quick experiment, edit `base/game.json`. When you want to compare two settings side by side, make it a variant instead (see below).
2. Play it with `npm run dev`, or push and use the PR preview.
3. When you keep a change, run `npm run golden:update`, then `npm run check`. Any config change alters the config hash, so the golden replay test fails until it is re-recorded. That is expected, and the re-recorded file goes in the same commit.
4. If the value is in the "Starting values" table of `technical-design.md`, update the table in the same PR. The doc is the record of decided values, so a change there should say why (a line in the PR description is enough).

`npm run check` also runs `tools validate`, which resolves every preset with every single-variant swap, so a typo in a key or a value out of range fails there with the file and path.

### Which values to tune

The values worth tuning now are listed under [Values you can change](#values-you-can-change). Try one with `?set=` first, then put it in `base/game.json` once you want to keep it.

Map changes are covered under [Maps](#maps).

### Adding a variant

Copy an existing file in `packages/content/variants/`, name it `<group>-<id>.json`, and give it a new `id` and a `patch` with only the values that differ. For example, a heavier coast:

```json
{
  "schemaVersion": 1,
  "id": "coast-heavy",
  "group": "throttleModel",
  "label": "Coast, heavy drag",
  "question": "What should releasing W do?",
  "patch": { "horse": { "throttleModel": "coast", "dragTilesPerSec2": 8 } }
}
```

It is then selectable as `?v=throttleModel:coast-heavy` with no other change. A new group also needs an entry in every preset, and two groups may not patch the same key. Validation catches both.

## Playtests page

Every run is recorded automatically, whether or not you export logs. The **Playtests** link next to Export logs (or `playtests.html` on any build, including PR previews) opens the history kept in this browser:

- **By setup** groups runs by preset and variant choices: runs, testers, outcomes (died, cancelled, expired, cashed out with F, quick retry, abandoned when the tab closed mid-run), average length, jumps per run, perfect/good/fail share, how often the run got aboard, and the median time from commit to landing aboard (the same measure as `tools report`).
- **Runs** lists each run with its tester, seed, map, train, outcome, jumps, furthest phase, damage and notes, plus **Watch** and its `.log` files while the session is still among the newest 20 kept in storage. Watch opens the run in the game's replay viewer at its commit (runs recorded before the viewer open at the start of the session).
- Filters narrow both tables by tester, outcome, game version, map or any variant group.
- Set **Your name** once per browser so runs from different testers stay apart.
- **Download CSV / JSON** exports the filtered runs. **Import JSON** merges another tester's JSON export into your view.
- **Send to GitHub** opens a new issue prefilled with the summary table and every note; attach the `.log` files of any run worth replaying.

Run summaries are small and are never pruned, unlike the full logs.

## Watching a run

The game can replay a commands log so you see exactly what the player saw, drawn by the normal game view:

- **Watch** on the Playtests page replays a run stored in this browser.
- **Drop a `.commands.log` file** anywhere on the game page (for example one attached to a GitHub issue) to watch it. The page reloads into the replay; `?replay=file` keeps showing that file in the same tab.

The bar at the bottom has play/pause, speed (0.5x to 8x), a seek bar over the whole log (notes are yellow marks), previous and next note, and a tick and time readout. The notes panel on the right lists every note with its time; click one to jump there.

| Key | Does |
| --- | --- |
| Space | Play / pause |
| ← / → | Back / forward 5 s |
| , / . | One tick back / forward (pauses) |
| ↑ / ↓ | Faster / slower |
| [ / ] | Previous / next note |
| V, O, B, `, Q/Z | View keys, as in the game |

The game keys do nothing while watching, and nothing is logged or recorded. The bar also checks the replay against the log's state hashes: **in sync** means it matches what was played; **desync at tick N** (a red mark on the seek bar) means this build plays it differently from that tick on, usually because the code or config changed. A yellow ⚠ warning appears when the log's config hash, game version, tick rate or map differ from this build; "N parameters differ" expands to each changed value. `npm run tools -- replay <file>` still does the same check from the command line.

## Recording a session

When a PR comes with playtest questions, it has a comment listing each question with a space for the answer: copy it into a new comment (or edit it) and fill it in.

1. Press N whenever something is worth remembering ("missed the jump, meter looked off"). The note is saved in both logs at that tick.
2. Press L to export the logs. It first asks for a comment on the run (optional; cancel skips it), then downloads `<session>.commands.log` and `<session>.events.log`. They are NDJSON with a `.log` extension so GitHub accepts them as issue and PR attachments. The command log replays the session exactly: drop it onto the game page to watch it, or run `npm run tools -- replay <file>.commands.log` to recheck every state hash and print the notes. That is the way to hand over a bug: "it happened near the end of this log."
3. The log header records the setup: the preset, every variant choice (from the preset and `?v=`), any overrides, the seed, the map, the page's URL (including client-only options such as `?runZoom=`) and the full resolved config values. If the config has changed since, `tools replay` lists each parameter that differs.
4. If the PR has a playtest comment with questions, answer them there. Otherwise write down what you tried and how it felt, alongside the setup. Ideas for new features go on the [Ideas](Ideas) page. Short notes are fine, for example "coast + heading-relative, seed test1: matching 9 tiles/s is easy, staying in the zone for 1 s is hard."

The event log carries `RunStarted`, `RunPhaseChanged`, `BoardingAttempt` (result, attempt number, meter position), `DamageDealt`, `CommandRejected` (with the reason), `RunEnded` (outcome `died` or `cancelled`, length, jumps, and whether it was a quick retry) and `PersistentChanged`. To get the playtest numbers, run the report over one or more exported event logs:

```
npm run tools -- report ~/Downloads/*.events.log
```

It prints runs and how many boarded, outcomes (with quick retries counted), jumps per run with perfect, good and fail counts and the fail rate, rejections by command and reason, and the median time from commit to landing aboard. The gate has no pass mark, so read these beside how it felt.

`npm run bots` prints the same report for each bot kind over 1,000 seeds, which is a quick read on how a change moves the numbers before anyone plays it (the chaser bot jumps at a random moment in range, so its fail rate reflects the band widths rather than a player's skill).

On the dev server (`npm run dev`, not the PR preview), `window.trainRobber.sim` is the live sim, for poking at state from the browser console.
