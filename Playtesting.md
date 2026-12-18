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
| `map` | `?map=rock-cut` | Picks a built map from `packages/content/base/maps` (see [Maps](#maps)). `?map=gen` builds a new map from the seed instead (see [Generated maps](#generated-maps)), and `?map=line` builds an open railway from the seed (see [Open line](#open-line)). Without `map` the game opens on the open line (`line`). Experiment Play links and PR test links name `alpha-flats` when they test one mechanic. |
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
| `wanted` | `?wanted=3` | Plays every run at this wanted level as practice: the save, bank and leaderboard stay as they were (short for `?set=wanted.forceLevel=3`). See [Wanted level, saving and the run summary](#wanted-level-saving-and-the-run-summary). |
| `summary` | `?summary=off` | Hides the end-of-run summary panel. |
| `remembers` | `?remembers=off` | Hides the red eye over guards that remember you. |
| `resetSave` | `?resetSave=1` | Asks, then resets the save (wanted level, bank, lifetime, leaderboard). The old save is kept as a backup in local storage. |
| `townEta` | `?townEta=on` | Shows the next-town ETA line under the clock on an open line (hidden by default since the PR #47 playtest, `hud.showTownEta`). |
| `graphics` | `?graphics=low` | The graphics level for this visit: `auto` (default), `high`, `medium` or `low`. G cycles it in game and remembers it. See [Graphics and frame rate](#graphics-and-frame-rate). |
| `renderScale` | `?renderScale=0.5` | Draws at a fixed resolution (0.1 to 2) instead of the graphics level's. If the frame time drops a lot at 0.5, the graphics card is the limit, not the CPU. |
| `farFps` | `?farFps=30` | A frame cap from 0.7x zoom out for this visit (0 turns it off). J toggles a 30 fps cap in game and remembers it. |
| `farDetail` | `?farDetail=off` | Hides grass, scrub, bushes and flowers at the farthest zoom (0.35 and below); `?farDetail=0.5` picks the zoom. Wins over the graphics level. |
| `landBands` | `?landBands=off` | Draws the land in one band, as before PR #42, to compare frame times. |
| `stream` | `?stream=off` | Builds a whole generated line at load instead of chunk by chunk as you ride. Slow to load; for comparing. |
| `leaveNotes` | `?leaveNotes=off` | Stops the notes prompt when you close the tab after a run (see [Recording a session](#recording-a-session)). |
| `exp`, `setup`, `pr` | `?exp=fall-cost&setup=half&pr=87` | Written by Play links on the [Playtests page](#playtests-page): the run is filed under that experiment and setup, and `pr` links it to a pull request. |

Join them with `&`, for example `?preset=long-train&v=throttleModel:hold&seed=test1`. The debug readout's third line shows the preset and the variants that are actually in effect, so check it before you judge a setting.

### Presets

A preset is a named setup to test one question. Every preset except `alpha-default` builds on `alpha-default` (`extends`) and changes only what its question needs, so it combines with `?v=` and `?set=`.

| Preset | What it sets | Question it tests |
| --- | --- | --- |
| [`alpha-default`](https://devlinjunker.github.io/train-robber/) | The default for every group (the first option in each row of [Variant groups](#variant-groups)), plus the outlaw's life (permadeath, one $1,500 ticket) and the day clock (since #72–#74). Per map: on `alpha-flats` every train is a mail train (`trainMix: all-mail`) | The baseline everything else is compared with |
| [`medium-run`](https://devlinjunker.github.io/train-robber/?preset=medium-run) | `countdown.scale` 4 (a 10-minute run on the mail train) and `loot.densityScale` 4 | Short run against medium run (the Phase 2 gate) |
| [`long-train`](https://devlinjunker.github.io/train-robber/?preset=long-train&map=alpha-flats) | 6 mail cars (now the default too, since PR #80), side doors on at most 2 of them (`maxSideDoorCars`), `loot.densityScale` 0.7. The countdown is unchanged: add `&set=countdown.scale=4` for a longer run | Does a longer train fill a longer run? |
| [`slow-search`](https://devlinjunker.github.io/train-robber/?preset=slow-search) | Every search takes 2.5 times as long (`verbs.search.timeScale` 2.5), and `countdown.scale` 4 | Does slower looting fill a longer run? |
| [`no-carry-limit`](https://devlinjunker.github.io/train-robber/?preset=no-carry-limit) | `lootCarry: unlimited` | Does carry weight make choices interesting? |
| [`doors-both-sides`](https://devlinjunker.github.io/train-robber/?preset=doors-both-sides) | Every mail car uses `mail-car-a`, which has side doors on both sides | Restricted doors against doors everywhere |
| [`doors-only`](https://devlinjunker.github.io/train-robber/?preset=doors-only&wanted=5) | Boarding from the horse only at side doors: no caboose platform and no side ladder, as before PR #65 | Do the quieter ways aboard help at high wanted? |
| [`map-trains`](https://devlinjunker.github.io/train-robber/?preset=map-trains) | `trainMix: map`: only the trains the map lists (one mail train on `alpha-flats`) instead of the default mix with decoys | Are blank decoy trains interesting? |
| [`heat-only`](https://devlinjunker.github.io/train-robber/?preset=heat-only) | `guardCatch: heat-only`: guards only raise heat, never chase or throw you off | What should an alert guard do before there is combat? |
| [`no-boost`](https://devlinjunker.github.io/train-robber/?preset=no-boost) | `handlingModel: arcade`: no horse boost, and its meter is hidden | Is the horse boost worth having? |
| [`spill-heaviest`](https://devlinjunker.github.io/train-robber/?preset=spill-heaviest) | `mountSpill: heaviest`: a good mount drops your heaviest item | What should a good mount cost? |
| [`spill-share`](https://devlinjunker.github.io/train-robber/?preset=spill-share) | `mountSpill: share`: a good mount loses `extraction.spillShare` (30%) of the carried value, the default since #81 | What should a good mount cost? |
| [`spill-random`](https://devlinjunker.github.io/train-robber/?preset=spill-random) | `mountSpill: random`: a good mount drops one random item (the default before #81) | What should a good mount cost? |
| [`mount-meter-wide`](https://devlinjunker.github.io/train-robber/?preset=mount-meter-wide) | The wider mount meter tried in #81: 8% and 25% bands, 2.4 s sweep | Is the mount meter too hard? |
| [`small-cars`](https://devlinjunker.github.io/train-robber/?preset=small-cars) | The old 16 × 6 cars (`small-*` layouts) instead of the 28 × 7 ones | Do bigger cars give enough room to sneak? |
| [`big-windows`](https://devlinjunker.github.io/train-robber/?preset=big-windows) | Every mail car is one of the big-window layouts: `mail-car-d` (doors both sides, six-wide windows at each end) or `mail-car-e` (right door only, nearly all window) | Is being spotted through a window easy to read? |
| [`roof-edge-test`](https://devlinjunker.github.io/train-robber/?preset=roof-edge-test) | `playtest.edgeGuards` on: 2 mail cars and 2 guards, the first standing on the first mail car's left ledge (2 tiles from its front, looking back) and the second on that car's rear platform (looking forward); ladders on every car; all-mail trains | Does the middle of a roof feel safe and its edge risky? |
| [`fall-test`](https://devlinjunker.github.io/train-robber/?map=rock-cut&preset=fall-test) | All-mail trains with a ladder on every car (`outside.roof.ladderCarShare` 1), so you can climb up and fall off a roof straight away. Use it with `?map=rock-cut` | What should falling off the train cost? (see [Testing falls off the train](#testing-falls-off-the-train)) |
| [`guards-home`](https://devlinjunker.github.io/train-robber/?preset=guards-home&map=alpha-flats) | `ai.rounds.share` 0 and `ai.rounds.walkerChance` 0: every guard stays in its own car, as before PR #51 | Do guards walking between cars make a robbery better? |
| [`train-walker`](https://devlinjunker.github.io/train-robber/?preset=train-walker&map=alpha-flats) | Builds on `long-train`: every train has one walker (a guard who walks every guarded car end to end) and no rounds | Is a whole-train walker readable and fair? |
| [`start-aboard`](https://devlinjunker.github.io/train-robber/?preset=start-aboard&map=alpha-flats) | All-mail trains, and the first run begins standing in a side door of the first guarded car (`playtest.startAboard`) | For testing guards without boarding first |
| [`fixed-clock`](https://devlinjunker.github.io/train-robber/?preset=fixed-clock&map=line) | `trainClock: fixed-countdown`: on an open line the run gets the train's normal countdown, as on a loop, and the end of the line still ends the run | Should the run's clock be a fixed countdown or the time to the next town? (Decided in the PR #47 playtest: next-town) |
| [`wanted-3`](https://devlinjunker.github.io/train-robber/?preset=wanted-3&map=alpha-flats) | `wanted.forceLevel` 3 (practice: saves nothing) | How does a high wanted level play? |
| [`heat-guards-off`](https://devlinjunker.github.io/train-robber/?preset=heat-guards-off&map=alpha-flats) | Heat bands and guard memory off | Gate 5 baseline: guards as before M6b |
| [`heat-bands-only`](https://devlinjunker.github.io/train-robber/?preset=heat-bands-only&map=alpha-flats) | Guard memory off, heat bands on | Do the bands alone make heat matter? |
| [`heat-harsh`](https://devlinjunker.github.io/train-robber/?preset=heat-harsh&map=alpha-flats) | `heat.sources.lootTaken` 3, `heat.lootHeatScale` 1.5, guard memory +8 sight and ×1.5 hearing | Is a harsher heat curve still fun? |
| [`wanted-decay-none`](https://devlinjunker.github.io/train-robber/?preset=wanted-decay-none&map=alpha-flats) | Starts at wanted 3, practice level moves, no decay | Gate 6: how should the wanted level come down? |
| [`wanted-decay-per-day`](https://devlinjunker.github.io/train-robber/?preset=wanted-decay-per-day&map=alpha-flats) | Starts at wanted 3, practice level moves, 1 level off each new day | Gate 6 |
| [`wanted-decay-quiet`](https://devlinjunker.github.io/train-robber/?preset=wanted-decay-quiet&map=alpha-flats) | Starts at wanted 3, practice level moves, 1 level off after each quiet day | Gate 6 |
| [`roguelite`](https://devlinjunker.github.io/train-robber/?preset=roguelite&map=line) | The outlaw's life as `alpha-default` now plays it: permadeath and one $1,500 ticket out. Kept so older links and experiments still name it | After one outlaw's life, do you want to play another? |
| [`short-day`](https://devlinjunker.github.io/train-robber/?preset=short-day&map=line) | A 4-minute day: 1 minute of dusk, 30 s grace at nightfall | For testing dusk, the last train and nightfall quickly |

To add a preset, copy one in `packages/content/presets/`, give it a new `id`, keep `"extends": "alpha-default"`, and put the variant swaps under `variants` and any plain values under `values` (a partial `game.json` tree). For a default that only applies on some maps, use `mapVariants` (variant picks per map id) and `mapValues` (values per map id, over `values`), as `alpha-default` does; a later preset in the `extends` chain that picks the group itself, or `?v=`, still wins. It is then selectable as `?preset=<id>`, and `npm run check` validates it.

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
| `trainMix` | `mixed`, `map`, `all-mail`, `mostly-blank` | Which trains run. `mixed`: three trains on the main loop, about half of them blank decoys with no loot (greyer cars). `map`: only the trains the map lists. `all-mail`: every train a mail train (the default on `alpha-flats`). `mostly-blank`: about three quarters decoys. |
| `guardCatch` | `thrown-off`, `heat-only` | What an alert guard does: chases you and throws you off (losing some loot, `ai.thrownOffLootShare`), or only raises heat. |
| `handlingModel` | `arcade-boost`, `arcade` | Whether Shift boosts the horse. |
| `mountSpill` | `random`, `heaviest`, `share` | What a good mount onto your horse costs: one random item, your heaviest item, or a share of the carried value (`extraction.spillShare`). |
| `trainClock` | `next-town`, `fixed-countdown` | The run's clock on an open line. `next-town`: your train's time to reach the next town, which heat does not speed up, and the run ends when the train pulls in. `fixed-countdown`: the train's normal countdown, as on a loop. Loops have no towns, so they always use the fixed countdown. |
| `guards` | `on`, `none` | `none` takes every guard off every train, whatever the preset or wanted level says, to test boarding, looting and the outside of the train on its own (`ai.guardsEnabled`). |
| `timer` | `on`, `off` | `off` turns the run countdown off, so a run never expires, to test the train at your own pace (`countdown.enabled`). |

### Values you can change

Every number and switch in `base/game.json` can be tried for one session with `?set=path=value`, on top of the preset, or changed for good in `base/game.json` (see [Changing a value](#changing-a-value)). These are the ones worth trying now. Repeat `set` for several, for example `?set=countdown.scale=2&set=heat.sources.lootTaken=2`.

**Run, countdown and heat**

| Path | Default | What it does |
| --- | --- | --- |
| `countdown.scale` | 1 | Multiplies every train's countdown (the mail train's is 150 s). 4 gives a 10-minute run. |
| `countdown.startsAt` | `commit` | `boarding` holds the clock until you land aboard. |
| `countdown.enabled` | true | `false` turns the countdown off, so runs never expire. |
| `countdown.graceSec` | 3 | Extra time to jump when the clock hits 0 while your horse is alongside and you stand at a door on its side. |
| `countdown.townClock.enabled` | false | The old #69 stopgap, off since the town law (#92) replaced it: with `true` (and `?set=townLaw.enabled=false`) the next-town clock counts until the train's last car reaches the town, and within 30 s of that you can't commit or Tab to it. |
| `countdown.lineClock` | (unset) | Replaced by the `trainClock` variant group in G6; still read so older logs replay (`town` is `next-town`, `fixed` is `fixed-countdown`). Use `?v=trainClock:` instead. |
| `items.<id>.heat` | letter 1, parcel 2, cash 5, jewellery 8, mail sack 12, strongbox 18 | Heat taking that item adds. Heat also comes from alarms, being spotted and shots; it no longer rises just for being aboard, and never touches the clock. |
| `heat.sources.lootTaken` | 2 | Heat for an item without its own `heat`. |
| `heat.lootHeatScale` | 1 | Multiplies all loot heat (1.5 in `heat-harsh`). |
| `heat.bandEdgeShares` | `[0.3333, 0.6667]` | Where the mid and high heat bands start, as shares of max heat (also the meter's tick marks). Guards get sharper in each band. |
| `commit.cancelInPlace` | true | Esc while you're still on your horse ends the run where you are, not back at the spawn. The train you left won't commit again on its own until you ride out of range (E still works), and recommitting to it picks up where you left off: same clock, heat, health, jump count and meter. Aboard, Esc still sends you to the spawn. `false` = Esc always goes to the spawn. |
| `health.scope` | `day` | `day`: one health bar for the whole day. Robberies don't refill it, and dying ends the day: back at the spawn, full health, the day number goes up. A page reload is a new day. `run`: health refills every time you commit, and riding into things off a robbery is free. |
| `collision.offRunMinImpactTilesPerSec` | 6 | With `health.scope` `day`, a crash while you're not robbing a train only hurts from this closing speed (tiles/s), and then costs the same as during a robbery. Slower bumps and scrapes are free. |
| `playtest.quickRetry`, `playtest.quickRetryGapTiles` | true, 60 | Quick retry on R, and how far behind the train it puts you. |
| `playtest.debugHeatStep` | 10 | Heat the H key adds. 0 turns H and Shift+H off. |
| `playtest.endDayKey` | true | K ends the day off a run (debug): full health, day + 1, and wanted decay runs, just like dying. |
| `playtest.initialLifetimeEarned` | null | Start a practice session as if this outlaw had already earned this much (`?set=playtest.initialLifetimeEarned=2000` checks the caboose odds at $2,000). Its runs save nothing. |
| `playtest.startAboard` | false | The first run begins standing in a side door of the first guarded car (preset `start-aboard`). |
| `playtest.edgeGuards` | false | Puts the first guard on its car's left ledge and the second on that car's rear platform, on watch (preset `roof-edge-test`). |

**Loot and searching**

| Path | Default | What it does |
| --- | --- | --- |
| `loot.densityScale` | 1 | Multiplies how much small loot each train gets. |
| `verbs.search.searchTimeSec` | 1.2 | Seconds of holding E to take an item that has no time of its own. Letters take 0.8 s and the mail sack and strongbox 2.2 s (`items.<id>.searchTimeSec`). |
| `verbs.search.hiddenSearchTimeSec` | 1.8 | Seconds of holding E on a hidden stash to reveal what is in it. The item then lies there to be searched again at its own time. |
| `verbs.search.timeScale` | 1 | Multiplies every search time, hidden stashes included. |
| `verbs.search.hiddenLoot` | true | Whether hidden stashes get loot at all. |
| `loot.prizePlacement` | `guarded` | Where the prizes (gold strongbox, mail sack) go: `guarded` puts them in the car with the most guards; `any` is anywhere, as before #68. |
| `loot.prize.searchTimeScale`, `loot.prize.searchNoiseTiles` | 2.7, 6 | A prize takes this many times longer to search (about 6 s), and the search carries this far instead of `ai.noise.searchRadiusTiles`. |
| `carry.prizeSpeedScale` | 0.7 | Carrying a prize slows you to this share, on top of the weight slowdown, roofs included (the HUD shows `speed 70%`). |
| `verbs.throw.perRun` | 2 | Distraction rocks per run: click aboard to throw one where you point (0 turns rocks off). The HUD shows `rocks N`. Works while your horse is coming too. |
| `verbs.throw.rangeTiles` | 9 | How far a rock flies; the crosshair stops and dims past this or behind a wall. |
| `verbs.throw.overFurniture` | true | Rocks fly over crates and barrels; walls, windows and shut doors still stop them. |
| `verbs.throw.noiseRadiusTiles`, `verbs.throw.checkSec` | 6, 6 | Guards (not already alert) this close to where it lands turn suspicious and go to look there for at least this long. |

**Trains**

| Path | Default | What it does |
| --- | --- | --- |
| `trains.mail-express.carCount`, `trains.blank.carCount` | 5 | Cars between the engine and the caboose (6 since PR #80, 5 since the town law #92). |
| `trains.mail-express.maxSideDoorCars` | none | At most this many cars get side doors. |
| `trains.mail-express.cabooseShare` | 0.2 | Share of trains with a caboose once the outlaw has earned enough (`=1` puts one on every train). Rolled when a train appears and kept for that train. |
| `trains.mail-express.cabooseEarly.share`, `.untilEarned` | 0.8, 2000 | Share with a caboose for an outlaw who has earned nothing this life, falling in a straight line to `cabooseShare` by `untilEarned` dollars earned. Each new outlaw starts with cabooses common again. |
| `trains.mail-express.guards.cabooseChance` | 0.3 | How often one of the train's guards stands in the caboose (pacing a short beat by its rear door) instead of in another car. |
| `trains.mail-express.speedTilesPerSec`, `trains.blank.speedTilesPerSec` | 9 | Train speed in tiles per second. |
| `hud.showTrainNames` | false | Train names on the arrows (same as `?trainNames=`). |
| `hud.lootTotalSec` | 4 | How long the LOOT total box shows in the top right after you get away (extract or cash out). |
| `hud.showTownEta` | false | The next-town ETA line under the clock on an open line (same as `?townEta=`). |
| `hud.peekNextCar.enabled`, `hud.peekNextCar.rangeTiles` | true, 9 | Inside a car, or on its end platform or the coupling, with a clear line through the end doors, the near part of the next car opens up out to this far from you (no loot shown), with its guards and their cones. |
| `hud.peekNextCar.matchGuardSight` | true | A guard in another car shows through the doorways as far away as it could see you (its heat and memory sight bonuses included). `false`: only the base `ai.sight.rangeTiles`. |
| `hud.peekNextCar.coneMarginTiles` | 4 | A guard you can't see yet shows its cone alone, over the roof, once it is within its reach plus this many tiles of you. 0 turns the early cones off. |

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
| `camera.scoutZoomOnlyStill` | true | The farthest (scouting) zoom only while you stand still: riding eases the view in to `camera.ridingMinZoom`, and it stays there when you stop until you zoom out by hand. `false` lets you ride at any zoom. |
| `camera.ridingMinZoom` | 0.45 | The farthest zoom while riding (since #69; was 0.5). |
| `camera.stillTilesPerSec` | 0.5 | Below this speed you count as standing still for the scouting zoom. |
| `horse.shy.enabled`, `.steer` | true, true | The ridden horse shies from rocks, trees and mesas ahead (#104): it reins in, and with `steer` veers toward the clearer side. Trains and water aren't avoided. |
| `horse.shy.lookaheadSec`, `.minLookTiles` | 0.25, 1.5 | How far ahead it looks: this many seconds of travel, at least this many tiles. |
| `horse.shy.safeSpeedTilesPerSec`, `.brakeTilesPerSec2`, `.turnTicks` | 5, 25, 1 | It reins in toward this speed (slower, it doesn't shy, so you can walk up to a rock), this hard, and veers this many ticks of its turn rate on top of yours. |
| `collision.obstacleDamageFraction` | 0.05 | A full-speed rock, tree or mesa crash costs this share of max health (about 1–5). |
| `collision.obstacleCanKill` | false | Off: a rock crash leaves you at 1 health at worst. |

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
| `boarding.targets.doors`, `.platforms`, `.sideLadders` | true, `caboose`, true | Where a jump from the horse can land: side doors, the caboose's rear platform (`none`, `caboose`, `train-end` for the last car's rear whatever it is, `all` for every car end but the engine's front) and the side ladder. Preset `doors-only` turns the last two off. |
| `boarding.ladderPerfectOnly` | true | Only the meter's perfect zone lands on the side ladder (false: it uses the door meter). |
| `boarding.doorPeek.enabled` | true | Riding beside your committed train, see the guards inside through a side door near you, drawn through the roof with their cones. |
| `boarding.doorPeek.rangeTiles`, `.coneHalfAngleDeg`, `.sightTiles` | 6, 60, 10 | How close to the door the horse must be, the cone's width each side of straight in, and how deep into the car it reaches (walls block it). Guards out on a platform or the coupling also show within `rangeTiles`. |
| `boarding.doorPeek.nearOpeningTiles` | 2.5 | A guard this close to that nearby door shows too, and so does one this close to the caboose's rear door while you ride behind it (0: off). |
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
| `mapGen.line.trainHeadwayTiles` | 1400 | Rough gap between trains along the line (was 600 before the town law). The town law's quiet window can move all gaps up a little. |
| `mapGen.line.trainHeadwaySpreadTiles` | 100 | Each gap is the headway plus or minus up to this. 0 makes the gaps even. |
| `mapGen.line.towns.count` | [1,2] | Towns per line, 0 to 4, for example `[2,2]`. |
| `mapGen.line.towns.along` | [0.3,0.9] | Where along the line towns can sit, as fractions of its length. |
| `mapGen.line.towns.minGapTiles` | 1200 | Least distance between two towns along the track. |
| `mapGen.line.towns.clearingRadiusTiles` | 18 | Size of the flat clearing each town sits in. |
| `mapGen.line.towns.sizeWeights` | `{"halt":1,"village":2,"town":1}` | How often each town size comes up: a halt is a station and a water tower, a village has a few buildings, a town a street of them. Set one with `?set=mapGen.line.towns.sizeWeights.town=0`. |
| `mapGen.line.towns.outskirts.lots` | `[5,10]` | Lots around each town (shacks, corrals, a windmill with hay, a cemetery, stock pens, haystacks, wagons), joined to the main street by dirt roads that run beside the track. `[0,0]` gives none. |
| `mapGen.line.towns.outskirts.alongTiles`, `.outTiles`, `.farSideShare` | `[-80,140]`, `[0,14]`, 0.25 | Where lots can sit along the track around the town and how far out, and how many are across the track. |
| `mapGen.line.towns.solidBuildings` | true | Town buildings (not the platform) are solid: you crash into them like a rock. |
| `mapGen.line.towns.endTowns` | true | A town off each end of the line, where trains set out from and arrive. `false` takes them away, and the end of the line ends a run again. |
| `mapGen.line.stretches.enabled` | true | Named stretches along the line (G10a). `false` gives back the line from before stretches, tile for tile. |
| `mapGen.line.stretches.lengthTiles` | `[200,500]` | Length of each stretch. |
| `mapGen.line.stretches.townApproach.profile`, `.lengthTiles` | `flats`, `[700,1000]` | The open flats stretch before each town. An empty profile lets towns fall in any stretch. |
| `mapGen.line.stretches.profiles.<kind>.*` | see `map-gen.json` | Each kind of stretch (`flats`, `broken`, `timber`, `river`, `mesa`): how often it comes up (`weight`), its names, and how much more or less mud, rocks, forest, lakes, mesas, rivers and cuts it has. |
| `hud.stretchZoom` | `auto` | The camera zooms itself to suit the stretch. `cap` only limits how far you can zoom out; `off` drops the limit. |
| `hud.stretchZoomOut` | flats 0.35, broken 0.6, river 0.6, mesa 0.7, timber 0.8 | The farthest zoom in each kind of stretch, for example `?set=hud.stretchZoomOut.mesa=0.6`. |
| `hud.stretchZoomEaseSec` | 4 | How long the zoom takes to ease to a new stretch's zoom. |
| `hud.stretchBannerSec`, `hud.stretchSigns` | 4, true | How long a stretch's name shows as you ride in, and whether a sign stands at each stretch's start. |

**Town law** (#92, [design](https://claude.ai/artifact/8q5TCkUaCFnf76r4rW787Y)): on the open line, trains slow through towns and the town's lawmen sweep the train. See [Open line](#open-line).

| Path | Default | What it does |
| --- | --- | --- |
| `townLaw.enabled` | true | `false` with `?set=countdown.townClock.enabled=true` gives back #69's stopgap clock. |
| `townLaw.limitsBeforeTiles`, `townLaw.limitsAfterTiles` | 60, 120 | Where the town limits start before the platform and end after it (the far sign, where lawmen step off). |
| `townLaw.yardSpeedTilesPerSec`, `townLaw.easeTiles`, `townLaw.yardTailTiles` | 3.5, 60, 200 | Train speed through town, how far it eases down before the near sign (and back up after), and the slow stretch past the far sign. |
| `townLaw.quietAfterSec` | 60 | After a train clears a town, no train reaches it for this long. The timetable moves every gap up as far as that needs, so gaps still vary. 0 turns it off. |
| `townLaw.walkTilesPerSec`, `townLaw.pauseSec` | 1.75, 2 | Lawmen's walking pace and their pause in each car. They walk every car, caboose included. |
| `townLaw.boardAt` | `[0,0,0.5]` | Where lawmen board, as shares along the guarded cars: two at the front, one at the middle. |
| `townLaw.boardAtByHeatBand`, `townLaw.fromBackByHeatBand` | `[[],[],[]]`, `[0,0,1]` | Extra lawmen per heat band (low, mid, high): the first boarding like the ones above, the second at the caboose, walking forward. |
| `townLaw.outsideSeenSec` | 2.5 | Time out on a platform, coupling, ledge or roof inside the limits before every lawman aboard sees you. A warning bar counts it down. |
| `townLaw.catchEndsRun` | true | Caught by a lawman ends the run as caught. |
| `townLaw.witness.heatShare` | 0.3334 | Committing with the train inside the limits starts heat at this share of max (the low band full). |
| `townLaw.promptOnlyInLimits` | true | Inside the limits the commit prompt has no timer and only commits on E. |

**Guards and boost**

| Path | Default | What it does |
| --- | --- | --- |
| `trains.mail-express.guards.perCar` | 0.67 | Guards per car that has guard spawns (about 2 per 3 cars). |
| `trains.mail-express.guards.base` | 0 | Guards added on top of `perCar`. |
| `ai.guardsEnabled` | true | `false` takes every guard off every train (the `guards: none` variant). |
| `ai.rounds.share` | 0.5 | Share of guards with a patrol route that walk rounds: through the end doors and over the platforms and couplings (never the ledges) to a stop in the next car and back. |
| `ai.rounds.reachCars` | 1 | How many cars each way rounds go. |
| `ai.rounds.walkerChance` | 0.5 | Chance a train has one walker who covers the whole train, end to end. |
| `ai.rounds.pauseSec` | 8 | Pause at each stop. |
| `ai.rounds.walkerSpeedTilesPerSec` | 1.5 | The walker's pace (the same as a patrol). Faster read as too fast in the PR #51 playtest. |
| `trains.mail-express.guards.rounds.*` | (unset) | Per-train override of `share`, `reachCars` and `walkerChance`. |
| `ai.talk.enabled` | true | Two guards who meet stop to talk for a while, with a speech bubble, and their sight cone shrinks to a quarter of its length meanwhile (`ai.talk.sightScale`). Real lines of chatter are an idea for later. |
| `ai.talk.rangeTiles`, `ai.talk.durationSec`, `ai.talk.cooldownSec` | 2.5, 8, 20 | How close guards must be to start talking, how long they talk, and the wait before a guard talks again. |
| `ai.heatGuards.enabled` | true | Heat bands change every guard on the train (below). Off in `heat-guards-off`. |
| `ai.heatGuards.sightBonusTiles` | `[0,2,4]` | In-car sight added per heat band (low, mid, high). Ledge and roof sight and the cone angle don't change. |
| `ai.heatGuards.calmBonusSec` | `[0,1,2]` | Added to `ai.calmSec` per band. |
| `ai.heatGuards.searchBonusSec` | `[0,1,2]` | Added to the look-around after losing you (`ai.search.lookAroundSec`, or `ai.alertCalmSec` with search off) per band. |
| `ai.heatGuards.hearingScale` | `[1,1.15,1.3]` | Hearing reach per band. |
| `ai.heatGuards.chaseBonusTilesPerSec` | `[0,0.5,1]` | Added to the chase speed per band. |
| `ai.heatGuards.roundsBonusShare` | `[0,0.25,0.5]` | Added to `ai.rounds.share` per band: more unaware guards walk rounds as heat rises. |
| `ai.guardMemory.enabled` | true | A guard that goes alert remembers you for the rest of the run, with a red eye over it (`?remembers=off` hides it). A different train has fresh guards. |
| `ai.guardMemory.sightBonusTiles`, `ai.guardMemory.hearingScale` | 5, 1.25 | Extra sight and hearing for a guard that remembers you, on top of the band. |
| `ai.search.enabled` | true | **Guard search** ([#90](https://github.com/devlinjunker/train-robber/pull/90)): a guard that loses you walks to the last spot it saw or heard you without calming down on the way, then looks around: out of nearby doors (then both ways along the platform or ledge), across the gap to the next car's platform and along the sides, and past crates on both sides. Then it sweeps slowly where it stands. Off: it walks to the spot and sweeps until `ai.alertCalmSec`. |
| `ai.search.whenSuspicious` | true | A guard that remembers you (red eye) searches the same way when it only hears or glimpses you. |
| `ai.search.distractions` | true | A guard that hears a distraction rock land searches round where it landed the same way. Off: it walks over and looks, then calms down. |
| `ai.search.lookAroundSec` | 5 | How long it looks around once at the spot, plus `ai.heatGuards.searchBonusSec` per band (6 / 7 s at mid / high heat). |
| `ai.search.reachTimeoutSec` | 10 | Gives up reaching the spot after this and looks around where it is. |
| `ai.search.radiusTiles`, `ai.search.maxSpots` | 12, 5 | How far from the spot (in walking steps) it checks hiding places, and how many it checks. |
| `ai.search.peekSec` | 0.75 | How long it looks each way at a hiding place (a doorway or the gap has three ways). |
| `ai.search.places.doors`, `.gaps`, `.cover` | true, true, true | Which kinds of hiding place it checks. |
| `ai.search.speedTilesPerSec` | 2.5 | Pace while searching. |
| `ai.search.afterSearch` | `sweep` | After the look-around, until it calms down: `sweep` slowly back and forth, or `stand` still facing the way it last looked. |
| `ai.search.sweepTurnRateDegPerSec`, `ai.search.sweepSec` | 30, 2.5 | How fast it turns when sweeping, and how long before it turns back (about 75° each way). |
| `ai.talk.sightScale` | 0.25 | A talking guard's sight range as a share of its normal range: a quarter-length cone. |
| `ai.sight.rangeTiles` | 10 | How far guards see. |
| `ai.sight.coneHalfAngleDeg` | 55 | Half the width of the sight cone (a 110° cone). |
| `ai.noise.walkRadiusTiles`, `ai.noise.runRadiusTiles` | 1.5, 5 | How far your footsteps carry when walking or running. |
| `ai.noise.crouchRadiusTiles` | 1 | How far crouched footsteps carry: a guard hears you sneak right behind it. |
| `ai.noise.searchRadiusTiles` | 3 | How far searching loot (holding E, hidden stashes too) carries, crouched or not. |
| `ai.noise.whistleRadiusTiles`, `ai.noise.whistleSec` | 3.75, 1.5 | Whistling for your horse (F aboard) makes this much noise for this long (0 is silent). |
| `ai.sight.crouchCoverMin` | 0.25 | The least cover that hides a crouched player (crates 0.5, barrels 0.4, benches 0.25). |
| `ai.loseSightSec` | 3 | Seconds a chasing guard goes without seeing or hearing you before it gives up and searches where it last saw you (a **?** over it). It stays alert. |
| `ai.alertAfterSec` | 1 | Seconds in view before a guard raises the alarm. |
| `ai.calmSec`, `ai.alertCalmSec` | 4, 6 | Seconds before a guard calms down. |
| `ai.chaseSpeedTilesPerSec` | 4 | How fast an alert guard chases you. |
| `ai.matchPlayerSpeed.outside`, `.inside`, `.scale` | true, false, 1 | A chasing guard out on a platform, ledge, coupling or roof goes no faster than scale x the speed you could go there, slowed by what you carry (not by crouching or searching). `inside` applies it in the cars too. |
| `ai.catchRangeTiles` | 0.8 | How close a guard gets to throw you off. |
| `ai.thrownOffLootShare` | 1 | Share of carried items lost when a guard throws you off, picked at random: all of it by default, with ALL LOOT LOST over your head. 0 keeps everything. |
| `ai.fellLootShare` | 0.5 | Share of carried items lost when a rock knocks you off a ledge. |
| `ai.roofFallLootShare` | 1 | Share of carried items lost in a roof fall (a bad gap jump or a slip): all of it by default, with ALL LOOT LOST over your head (PR #87, after issue #85). |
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
| `extraction.mountSpill` | `share` | What a good mount costs: `share` (a share of the value), `random` (one item) or `heaviest` (your heaviest item). The `spill-random` and `spill-heaviest` presets set it too. |
| `extraction.spillShare` | 0.3 | Under `share`, how much of the carried value a good mount loses. |
| `hud.lostLootSec` | 3.5 | After a good mount, LOST LOOT over your head names what fell and what you kept, for this long. |
| `hud.summaryDelaySec` | 3.5 | The run summary waits this long after a good mount, so you see LOST LOOT first; it lists Carried off the train and Lost on the landing. 0 shows it at once. |
| `extraction.goodMountStunSec` | 1 | How long a good mount stuns the horse (no steering, speed held), like a failed boarding jump. 0 turns it off. |
| `extraction.passThroughBeyondTiles` | 30 | Closer than this the called horse finds its way round rocks, water and the cars (tile pathfinding) and never rides through terrain on screen. Farther (off screen at the run zoom) it may ride straight through, so it can't get stuck where you can't see it. 0 turns this off. |
| `extraction.unstick` | `off` | What a stuck horse does: `off` keeps pushing toward you; `reroute` backs off 4 tiles first and tries another way. Either way the HUD says to cross to the other side of the car and whistle (F). |
| `extraction.paceClockRangeTiles` | 5 | The pace window only counts down while the horse is this close and level with you or gaining. |
| `extraction.paceResetTiles` | 10 | If the horse falls this far behind, it comes again with a fresh pace window (no notice). |
| `extraction.mudSpeedScale` | 0.75 | How much mud slows the called horse. |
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
| `outside.roof.sideLadder.perTrain` | 1 | Side ladders per train, each up the long side of a car that has end ladders (PR #65). |
| `outside.roof.sideLadder.end`, `.fromEndTiles` | `either`, `[2,5]` | Which car end it is measured from (`front`, `rear` or `either`, picked per train) and how far in, as a number or a `[min,max]` range picked per train. |
| `outside.roof.climbSafeShare` | 0.3 | More than this share of the way up any ladder, a guard at its foot can't grab you. |
| `outside.roof.hatch.cars`, `outside.roof.hatch.share` | `prize`, 0.5 | Which cars can have a roof hatch (`prize` cars, `all` or `none`) and the chance each really gets one, rolled per run. E on the trapdoor drops you in (a loud stumble); E on the lit floor under it climbs out. Guards don't use hatches. |
| `outside.roof.hatch.climbSec`, `outside.roof.hatch.reachTiles` | 1.5, 1 | How long going through a hatch takes, and how close E works. |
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
| `outside.roof.fallAlert.landedCar` | true | Dropping off a roof onto a platform or coupling (a short jump, or walking off the end) keeps your loot, but every guard in the car you land on comes to check. |

**Horse boost** (Shift while riding)

| Path | Default | What it does |
| --- | --- | --- |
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
| `cashOut.shutDoorsEndRun` | true | A guard throw that shuts the doors ends the run there as **caught**, and what the guard left you is banked. `false`: you stay on the horse and can cash out (F) or Tab to another train. |

**Wanted level and saving**

| Path | Default | What it does |
| --- | --- | --- |
| `wanted.forceLevel` | none | Every run uses this wanted level and saves nothing (practice). `?wanted=` is the short form. |
| `wanted.guardBonus` | `[0,1,1,2,2,3]` | Extra guards per train at each wanted level; the last entry covers higher levels. A train never gets more guards than its cars have guard spots. |
| `wanted.maxLevel` | 5 | The highest wanted level. |
| `wanted.perThrowOff` | 1 | Wanted levels each guard throw-off adds at the end of the run. |
| `wanted.perHeatRoll` | 1 | Wanted levels a hit heat roll adds (see below). |
| `wanted.heatRollStacks` | false | On: the heat roll adds to wanted the run already gained. Off: a run that already gained wanted doesn't roll. |
| `outcomePolicy.<outcome>.heatRoll` | true | Whether that ending rolls heat for wanted. |
| `wanted.decay`, `wanted.decayPerDay` | `per-day`, 1 | How the wanted level comes down at each new day (death or K): `per-day`, `per-quiet-day` (only after a day where no run added wanted) or `none`. |
| `wanted.practiceMoves` | false | With `?wanted=`, the practice level moves (outcomes, rolls, decay) without saving. The `wanted-decay-*` presets turn it on. |
| `trains.mail-express.guards.perWantedLevel` | 0 | More guards on this train per wanted level, on top of the bonus. |
| `outcomePolicy.<outcome>.wantedDelta`, `.bankRunLoot` | expired +1, others 0; extracted, cashedOut and caught bank | What each ending does to the wanted level and the bank. Outcomes: `died`, `cancelled`, `expired`, `extracted`, `cashedOut`, `caught`. |

**The outlaw's life** (see [The outlaw's life](#the-outlaws-life))

| Path | Default | What it does |
| --- | --- | --- |
| `bank.atCamp` | true | Loot rides in the saddlebag until you camp or take the stage home. `false` banks at the run's end, as before #72. |
| `bank.campHoldSec`, `bank.campStopSpeedTilesPerSec`, `bank.campLeaveTiles` | 3, 1, 10 | How long to hold C, how slow counts as stopped, and how far you ride before the camp is left behind. |
| `bank.campDistanceTiles`, `bank.campDistancePerWantedTiles` | 60, 10 | How far from the track you must be to camp, plus this per wanted star. |
| `bank.coverDistanceScale`, `bank.coverRadiusTiles`, `bank.coverMinTiles` | 0.5, 3, 6 | In cover (at least 6 blocked tiles within 3) the distance is halved. |
| `bank.campGroundRadiusTiles` | 2 | No water or mud this close. |
| `bank.trainSightTiles` | 40 | The train you robbed blocks camping this close, unless you're in cover. |
| `bank.crashSpillShare`, `bank.crashSpillMinImpactTilesPerSec` | 0.25, 6 | A crash this hard spills this share of the saddlebag. |
| `bank.campStash` | true | Camp moves the saddlebag into the stash (on maps with towns). `false`: camp banks. |
| `bank.campFee`, `bank.campFeePerWanted`, `bank.campFeeMaxShare` | 100, 50, 0.25 | The night's supplies, paid from the stash, at most this share of the saddlebag you camp with. |
| `bank.campHeals` | false | Whether a camp refills health. |
| `bank.stageHome`, `bank.stageTownTiles` | true, 30 | Hold C within this many tiles of a town to take the stage home. |
| `ai.thrownOffDamageFraction` | 0.35 | Health a guard throw-off costs, as a share of max. |
| `wanted.lootBonusPerLevel` | 0.25 | Extra loot value per wanted star. |
| `life.mode` | `permadeath` in `alpha-default`, `day` in base | `day`: dying ends the day only, as before. |
| `life.tickets` | one: $1,500 | The tickets out, each `{id, name, stamp, price}`. Empty: no tickets. |
| `life.days`, `life.trainsPerDay` | 0, 0 | A fixed-length life (the Nth night rides off alive), and a stand-in dusk after N runs. 0 is off. |
| `life.seedPerLife`, `life.resumeOnReload` | true, true | A new map per outlaw; a reload resumes the day. |
| `score.cashWeight`, `score.perRobbery`, `score.perDay` | 1, 0, 0 | How a life is scored for the top lives. |
| `day.clock` | true in `alpha-default`, false in base | The day clock. |
| `day.lengthSec`, `day.duskSec`, `day.nightGraceSec` | 720, 120, 60 | Dawn to nightfall, the dusk at its end, and the grace to camp after nightfall. |
| `day.nightLossShare` | 0.5 | Share of the saddlebag lost when the grace runs out. |
| `day.dawnHour`, `day.nightfallHour` | 6, 20 | The clock face. |
| `day.campTimelapseSec` | 4 | The night time-lapse after camping. 0: none. |
| `day.nightSkipSec` | 600 | Train time a night skips, so a new set of trains is on the line. 0 leaves them where they were. |
| `day.lastTrain.enabled`, `.lootMult`, `.extraGuards`, `.startHeat` | true, 1.5, 1, 10 | The last train at dusk. |

**Sound**

| Path | Default | What it does |
| --- | --- | --- |
| `audio.volume` | 1 | Volume of every sound (1 is normal, 0 silent). U still mutes. |
| `audio.tickVolume` | 0.6 | Volume of the countdown ticks, times `audio.volume`. |
| `audio.tickEverySec` | 30 | The countdown ticks each time the clock passes a multiple of this (2:00, 1:30, ...). 0 turns these ticks off. |
| `audio.finalCountdownSec` | 30 | In the last this many seconds the ticks speed up. 0 turns the fast ticks off. |
| `audio.finalTickEverySec` | 1 | How often the fast ticks come in the last stretch. |

**Train approach warning** (#91): a train closing on the edge of the view rumbles, louder as it nears and panned to its side, sounds a distant steam whistle, and keeps a quiet rumble while on screen. An optional orange edge glow shows where it will come in. U mutes it, and all sound stops while the tab is hidden.

| Path | Default | What it does |
| --- | --- | --- |
| `trainApproach.sound`, `trainApproach.volume` | true, 0.9 | Rumble and whistle on or off, and their loudness at the edge (times `audio.volume`). |
| `trainApproach.rumbleVolume`, `trainApproach.whistleVolume` | 1, 1 | Rumble and whistle on their own, times `volume` (0 turns that part off). |
| `trainApproach.triggerTiles` | 60 | The rumble starts this many tiles beyond the screen edge. |
| `trainApproach.whistle`, `trainApproach.whistleTiles` | true, `[60,15]` | The distant whistle, and the distances it sounds at, apart from the rumble (`?set=trainApproach.whistleTiles=[250,18]`). |
| `trainApproach.edgeGlow.enabled`, `.startTiles` | false, 40 | The edge glow, and how far out it starts. `.far` and `.near` (`scale`, `opacity`, `pulseHz`: 0.6, 0.45, 1.6 and 1, 1, 1.6) set its look where it starts and at the screen edge. |
| `trainApproach.holdSec`, `trainApproach.onScreenVolume` | 1.5, 0.15 | How long the rumble eases down once the train is on screen, and its share while on screen. |

The ticks follow the countdown clock, which heat no longer speeds up (since M6b).

### Values in open pull requests

These are only on each PR's preview until it merges. When one merges, its rows move into the tables above. Last checked 2026-12-18.

None right now.

## Controls and the debug view

| Key | Action |
| --- | --- |
| W / S | Throttle up / down |
| Arrow keys | Steer (screen-relative). In the isometric view one arrow is that direction on screen, and two arrows ride along the tile axis on that diagonal, the way the track and the cars run |
| A / D | Steer (heading-relative) |
| E | Commit to the train the "Commit to this train?" prompt asks about (outlined pale blue) |
| Space | Boarding jump: samples the meter on that tick. You land at the nearest door, the caboose's rear platform or the side ladder on your side (the prompt says which) |
| Shift, riding | Boost the horse: 1.5 s at +40% top speed, then a 6 s cooldown (off with `no-boost`). Aboard, Shift runs instead |
| F, on the horse | Get away: end the run with the loot you carry, which goes into your saddlebag. That train shuts its doors (`cashOut`). Does nothing aboard, and nothing with empty pockets |
| C, on a stopped horse | Hold 3 s off a run: make camp (far enough off the line, on dry ground, out of the robbed train's sight), or in a town take the stage home. Either ends the day. See [The outlaw's life](#the-outlaws-life) |
| T, in a town | Open the ticket panel: buy a ticket out of the territory to end the life alive (on a map with no towns, at camp) |
| F, aboard | Whistle for your horse (again while it comes, to switch it to the side you now stand on) |
| Space, aboard | With your horse alongside and you at a door on its side, or at the corner of the caboose's rear platform on its side: jump onto it on the mount meter |
| E, aboard at a ladder | Climb to the roof from an end platform or from the side ledge beside a side ladder, or climb down from the roof at any car's ladder (1 s) |
| E, at a roof hatch | On some prize cars: drop in through the trapdoor from the roof (a loud stumble), or climb out from the lit floor under it (1.5 s) |
| Mouse click, aboard | Throw a distraction rock where you point (a yellow crosshair follows the mouse; 2 a run). Guards near where it lands go to look |
| Space, on a roof | Jump the way you are moving. Run (Shift) at the gap from near the edge to clear it: walking is too slow, and the prompt says so near a roof end. Short lands you on the coupling or platform, off the side is a fall |
| C, aboard | Crouch or stand (`?crouch=hold` to hold instead). Crouched you creep at 2 tiles/s, your footsteps barely carry, and crates, barrels and benches hide you from guards |
| W A S D, aboard | Walk inside the car, screen-relative (W+D walks toward the front); hold Shift to run |
| E (hold), aboard | Search the nearest loot within reach. Keep holding for the item's search time; release or step away and the search starts over. A hidden stash (a darker box) takes 1.8 s and only reveals its item, which you then search again to take |
| X, aboard | Drop the last item you picked up, on the floor where you stand, where it can be searched again |
| I, then 1-9 | Open the inventory along the bottom; a number drops that item. I closes it |
| Tab | Before boarding, move your run to the outlined train; also answers the "Switch to this train?" prompt |
| H / Shift+H | Debug: add 10 heat / raise an alarm |
| K | Debug: end the day (only off a run): full health, day + 1, and the wanted level decays |
| U | Mute or unmute |
| Esc | Cancel the run. On your horse you stay where you are (`commit.cancelInPlace`); aboard, back to the spawn, mounted and stopped |
| R | Quick retry: ends any run and puts you on the horse, stopped, 60 tiles behind the train on the side you were on |
| Q / Z, `-` / `=`, mouse wheel | Zoom out / in while idle; from commit until the run ends the zoom is locked (1x in iso, 1.75x top-down; `?runZoom=1.4` overrides). The farthest zoom is for scouting while you stand still: riding eases it in to 0.45 (`camera.scoutZoomOnlyStill`) |
| G | Cycle the graphics level: Auto, High, Medium, Low (remembered in this browser; see [Graphics and frame rate](#graphics-and-frame-rate)) |
| J | Turn the 30 fps frame cap from 0.7x zoom out on or off (remembered, off by default) |
| V | Switch between the isometric view and the top-down debug view |
| O | Toggle the map overlay (speed zones, track samples, tangents, markers) |
| M | Show or hide the minimap (top right): the whole map turned the same way as the view, the track, every train (gold for the one you committed to), you, and a box for what is on screen. Hidden at start; `?minimap=on` starts it shown |
| B | Show or hide the boarding range circles around every door (hidden at start) |
| backquote (`` ` ``) | Toggle the debug readout (hidden at start; `?debug=on` starts it shown). It has a frame line and the **Reset save** button at the bottom left |
| N | Add a note to the logs at the current tick (saved on the run's Playtests row straight away) |
| L, or the Export logs button | Asks for an optional comment, then downloads this session's command and event logs |

**Before release.** Many of these keys and URL options are for testing only (Esc cancel, R, K, H, B, O, V, `, L, N, and most `?` options). The list of what gets removed, hidden behind a dev flag or moved to an options menu lives in the repo: [docs/before-release.md](https://github.com/devlinjunker/train-robber/blob/main/docs/before-release.md).

### A run

1. Ride within 12 tiles of a train (`commit.rangeTiles`, measured to the nearest car). A flashing "Commit to this train?" banner appears and that train is outlined pale blue. Press E to commit, wait out the bar (`commit.timerSec`, 2 s), or ride within 4 tiles (`commit.closeRangeTiles`). Ride away before then to just look. Once committed the run is in `approach` and the train is yours. Health is not refilled: it lasts the whole day (see `health.scope`).
2. Ride beside a door on either side, or line up with the caboose's rear platform or the side ladder (see [Quieter ways aboard](#quieter-ways-aboard)). The **boarding** line comes from the sim's own rule: `ELIGIBLE` (in range and speed matched), `TOO FAST`, `TOO SLOW` or `TOO FAR`, the side you are on, the distance to the nearest door on that side, and your speed along the car minus the train's.
3. In range, the meter above the horse sweeps back and forth: slowly with a white marker when your speed matches the train's, fast with an orange marker when it doesn't. Out of range it is dim and parked. The green band is perfect, the yellow band around it is good, the rest fails. The bands move to a new random place after every jump, never while you are lining up.
4. Space jumps. Out of range it is refused (`TOO FAR`); at the wrong speed it is allowed, just on the faster meter. A **perfect** landing puts you in the car; a **good** one too, with a 1.5 s stumble at a third of walking speed; a **fail** throws you clear, stuns the horse for 1.5 s at half its speed (it ignores the reins), costs 15 health under `time-and-damage`, and the train pulls ahead. Seven failures from full health kill you: you are back at the spawn and a new day starts at full health.
5. Aboard, walk the car with WASD (Shift runs, C crouches). Out of an end door is the platform (walk only) and the coupling plate to the next car; out of a side door is the narrow ledge along the car, slow but out of sight except through windows and doors. On an end platform a ladder (E) takes you up to the roof: slower going, unseen by guards inside, but the guard in the car below can hear you and will climb up to check. Space jumps the gap to the next roof, and running on a curve can make you slip (push the other way to lean into it). A good landing staggers you two tiles into the car, loudly; a perfect one leaves you in the doorway. The view keeps the train's direction on screen. Esc or R ends the run.
6. If a guard catches you, you're thrown back onto your horse with part of your loot, and the train shuts its doors: its side doors turn to dark barred planks and you can't jump back on. The run ends there as **caught**, and whatever the guard left you is banked (`cashOut.shutDoorsEndRun`; with it off you stay on the horse, and F gets away and banks what you carry or Tab moves to another train in range). Esc ends the run without banking anything.

**Calling your horse (F aboard).** The called horse finds its way round rocks, water and the cars and never rides through terrain on screen; only far off screen (`extraction.passThroughBeyondTiles`) may it pass through. If it gets stuck it keeps pushing, and the HUD tells you to cross to the other side of the car and whistle again. The pace window only counts down while it is close and level or gaining; if it falls well behind it comes again with a fresh window. After you board or the window runs out it peels away only where the ground is clear, and only disappears once off screen. Mud slows it to 0.75.

When the clock hits 0 while your horse is alongside and you stand at a door on its side, you get 3 s more (`countdown.graceSec`) to jump. "OUT OF TIME: jump now!" with the seconds left shows just above the mount meter. In the last 10 s with the horse alongside, the panel reminds you that a door gives you that extra time.

The HUD shows the phase at the top right and health with the day number under it (always, not just on a robbery), and at the bottom what to do next and the last rejection or jump result. The doors on your side of the train carry markers: dim out of range, an orange ring in range at the wrong speed, and a filled green circle when in range and matched. Under the meter, `MATCHED`, `TOO FAST` or `TOO SLOW` gives your speed against the train's. Off-screen trains get an arrow on the screen edge with their distance, gold for the one you committed to (on an open line it points at the next town instead; see [Open line](#open-line)). Committing to a train locks the zoom for the whole run (1 in iso, 1.75 top-down, or `?runZoom=`), aboard too; the zoom keys and wheel come back when the run ends, at the zoom you rode with. Every zoom change, including those two, eases over about half a second rather than jumping. Aboard, the view stays the same: your car opens up (no roof, low walls) so you can see yourself walking in it, and the camera rides along with the train. Near an end door you can see into the next car: its near part opens up out to 9 tiles from you, with its guards, and a guard's cone shows over the roof before it can reach you (`hud.peekNextCar`). Carrying anything, the HUD reads CARRYING with its value, and turns red with AT RISK while a guard is alert. When a car is between the camera and your horse and rider (or you, aboard), a round hole is cut through the car around you, so you and the ground behind it show through.

The debug readout (top left, backquote hides it) keeps the details: the `run:` line with the phase and jump count, the `boarding:` line with the door distance and speed difference, the meter position and bands, and the in-zone timer for how long you have held the zone. B shows the boarding range circles around every door; they start hidden.

### Quieter ways aboard

Since PR #65 a jump from the horse lands at the nearest of three targets on your side, and the prompt says which ("Space: jump for the ladder!"). Preset [`doors-only`](https://devlinjunker.github.io/train-robber/?preset=doors-only&wanted=5) brings back doors only. Settings: [Boarding and aboard](#values-you-can-change) and the roof table.

- **Side doors**, as before.
- **The caboose's rear platform**, on the same meter as a door. You land half a tile out from the end wall, by its rear door. Not every train has a caboose: 8 in 10 do for a new outlaw, falling to 1 in 5 by $2,000 earned this life, and a train keeps its caboose (or lack of one) from run to run. About 3 times in 10 one of the train's guards paces a short beat by that rear door. With your horse alongside you can mount it from the platform's corner on its side.
- **The side ladder**: one per train, up the long side of a car that has end ladders, 2 to 5 tiles in from one end (picked per train). Only the meter's perfect zone lands on it, and landing climbs straight to the roof. From the side ledge beside it, E climbs it too.

More than 30% of the way up any ladder, a guard at its foot can't grab you. Riding beside your committed train you can **peek through a side door**: guards in a 60° cone through a door within 6 tiles of the horse, up to 10 tiles in, show through the roof with their cones, and so does any guard within 2.5 tiles of that door. Riding behind the caboose, a guard close to its rear door shows the same way. Windows don't count. Shut doors show nothing.

### Wanted level, saving and the run summary

The game remembers you between sessions, in this browser: your **wanted level** (0 to 5), your **bank** and your **lifetime earned**, plus a local leaderboard of your 20 best banked runs.

- **What each ending does.** Extracting or getting away on F puts the loot you carried out into your saddlebag (it banks only at the stage home; see [The outlaw's life](#the-outlaws-life)). Running out of time loses the loot and adds a wanted level. Every guard throw-off adds a wanted level when the run ends, and the run ends there as **caught**: you keep and bank whatever the guard left you (`ai.thrownOffLootShare`: 1 by default takes everything). Dying or cancelling loses the loot and nothing else. Loot a guard took, or that spilled on a good mount, is gone before banking. All of this is `outcomePolicy` in `base/game.json`.
- **Wanted level means more guards.** Each level adds guards to every train (`wanted.guardBonus`: +0, +1, +1, +2, +2, +3 for levels 0 to 5), up to the guard spots the cars have. It comes down at each new day (see the next point).
- **Heat roll.** At the end of every run, your heat as a share of max is the chance of +1 wanted level, extractions included. A run that already gained wanted (out of time, caught, thrown off) doesn't roll on top. The summary shows the chance and whether it hit, and replays roll the same.
- **Wanted level comes down** by 1 at each new day (death, or K off a run) under `wanted.decay` `per-day`. The `wanted-decay-*` presets compare that with `none` and `per-quiet-day`.
- **Heat drives the guards** (M6b). Heat no longer touches the clock. Each item adds its own heat, and the heat meter has three bands: in each one every guard on the train sees further in the car, calms down and gives up searching more slowly, hears further, chases faster, and more of them walk rounds. A guard that goes alert also remembers you for the rest of the run (+5 sight, ×1.25 hearing, a red eye). Wanted level adds guards but doesn't make them sharper. Old links or logs with `heat.heatDrainFactor`, `heat.sources.timeAboardPerSec` or `?preset=no-time-aboard-heat` still load, with a notice that those are ignored.
- **The HUD** shows WANTED as stars and your BANK next to the run phase at the top.
- **End-of-run summary.** When a run ends a panel shows the outcome, loot banked (or lost), loot lost on the way, items, time, heat at the end, the wanted level change, your bank and lifetime, and your best runs, with **Quick retry (R)** and **Close**. A quick retry gets none, and the next commit closes it. `?summary=off` hides it.
- **Practice at any wanted level.** `?wanted=3` (or the `wanted-3` preset) plays every run at that level without touching the save; the HUD (blue "practice"), the run start and the summary say so.
- **Reset save.** Open the debug readout (`` ` ``) and click **Reset save** at the bottom left, or open the game with `?resetSave=1`. Both ask first, and the old save is kept as a backup. A broken save (or one from a newer version) is backed up and reset, with a red notice saying so.

### The outlaw's life

Since #72–#74 every game is one outlaw's life on the open line. Each outlaw has a seeded name and face, and the HUD shows the day and a sun bar with the time of day.

- **Saddlebag.** Loot you get away with rides in your saddlebag (the gold box) until you stop for the night. Dying loses it all, a crash at 6 tiles/s or more spills a quarter, and you can take it into the next robbery. Loot robbed at a higher wanted level is worth more (+25% per star). A guard throw-off costs 35% of your health.
- **Making camp.** Stop the horse off a run and hold **C** for 3 s: at least 60 tiles from the track plus 10 per wanted star (half that in cover), on dry ground, and out of sight of the train you robbed. The saddlebag goes into your **stash**, which is safe from crashes and throw-offs but lost if you die. The night's supplies cost $100 plus $50 per wanted star, and never more than a quarter of the saddlebag you camp with (an empty saddlebag camps free). Camps don't heal.
- **The stage home.** Hold **C** in a town: the saddlebag and stash bank, health refills, and the day ends. On a map with no towns (alpha-flats), camp banks instead, with no fee.
- **The day clock.** A 12-minute day from 6:00 AM. In the last 2 minutes (dusk) one train is marked **LAST TRAIN**: an extra guard, starts at 10 heat, pays ×1.5 loot. At nightfall (8:00 PM) nothing new can be committed to and you have 60 s to make camp or take the stage home; if the grace runs out you lose half the saddlebag and the next day starts where you are, without healing. A robbery in progress holds the clock.
- **The night.** Making camp or taking the stage home plays a short dusk-to-dawn time-lapse, and the trains move on 10 minutes: the ones you saw are gone and a new set from the timetable is on the line.
- **Dying** ends the life: the wanted poster comes up (reward = cash banked this life, robberies, best haul, where and how you died), and **Ride again** starts a new outlaw on a new map with bank 0. Rocks can't kill you (`collision.obstacleCanKill`). The **Posters** button shows every past outlaw and the top lives.
- **A ticket out.** In a town press **T**: a $1,500 ticket out of the territory ends the life alive, with a GOT OUT stamp on the poster.
- A reload resumes the outlaw's day, health and stash on the same map. Practice (`?wanted=`) and R quick retry never touch the life; Reset save also clears the poster wall.

Experiments on the Playtests page: `getaway-stakes`, `camp-stash`, `life-permadeath`, `score-robbery-bonus`, `day-length`, `last-train`.

### Graphics and frame rate

On the open line new ground is built a little at a time over several frames, ready ahead of you, so riding doesn't stutter on mid-range computers. If it still runs slow:

- **G** cycles the graphics level: **Auto** (default: lowers the ground's resolution while frames run slow, and draws grass, bushes and flowers plainly at the farthest zoom), **High**, **Medium** (ground at 3/4 resolution) and **Low** (ground at half resolution, no smoothing). Only the ground and land (hills, rocks, mesas, trees) are lowered; trains, figures and text stay sharp. It is remembered in this browser; `?graphics=` sets it for one visit.
- **J** turns a 30 fps frame cap on or off from 0.7x zoom out, riding included (remembered, off by default; `?farFps=` for one visit). Auto keeps adjusting under it.
- `?debug=on` shows a frame line: `frames (last 300): usual X ms  worst Y ms  over 33 ms: N`, with the graphics level and the current resolution.
- `?renderScale=0.5` tells graphics-card cost from CPU cost; `?farDetail=`, `?landBands=off` and `?stream=off` switch single parts off to compare.

## Maps

Every map has a closed `main` route, and the rider starts mounted and stopped at `playerSpawn`. Without a train list, one blank train loops on `main`. A map can list its own trains instead: in Tiled, give a track object an int property `trains` (how many, spaced evenly round it) and optionally `trainType` (default `blank`). Trains never switch between routes yet. Without `?map=` the game opens on the open line (`line`); `alpha-flats` is the default for experiments, PR test links and replays of old logs. `rock-cut` is for fall tests. The older loops (`tight-loop`, `long-sweep`, `canyon-run`, `big-country`, `big-country-parallel`) were dropped in PR #88, since playtests only use `alpha-flats` and the open line.

| Map | Size | Loop | What it tests |
| --- | --- | --- | --- |
| [`alpha-flats`](https://devlinjunker.github.io/train-robber/?map=alpha-flats) | 400 × 200 | 731 tiles, about 81 s | The baseline stadium: two 240-tile straights, radius-40 U-turns, open ground below the bottom straight. |
| [`rock-cut`](https://devlinjunker.github.io/train-robber/?map=rock-cut&preset=fall-test) | 400 × 200 | as `alpha-flats` | The `alpha-flats` loop with rocks along the **inside** of the top straight, for testing falls: step out onto the inside ledge there and a rock knocks you off within a few seconds. The outside of the loop is clear to ride beside. |

Layout (track in red, the white dot is where the train starts, the red dot is the spawn; grey is blocked, blue water, brown mud): [alpha-flats](https://github.com/devlinjunker/train-robber/blob/main/docs/maps/alpha-flats.png).

#### Testing falls off the train

- `?map=rock-cut&preset=fall-test` together: rocks to knock you off a ledge, and a ladder on every car so you can fall off a roof (a short jump between cars, or a slip on a curve) straight away. The **What falling off the train costs** experiment (`fall-cost`) on the Playtests page uses them as its base.
- Every fall costs failure damage and the doors stay open. A roof fall loses all your loot (`ai.roofFallLootShare` 1); a rock knocking you off a ledge loses half (`ai.fellLootShare` 0.5). [Compare roof falls at half](https://devlinjunker.github.io/train-robber/?map=rock-cut&preset=fall-test&set=ai.roofFallLootShare=0.5). A roof fall also alerts the guards in that car and the next one; a rock fall does not.
- Dropping off a roof onto the platform or coupling keeps your loot, but every guard in the car you land on comes to check (`outside.roof.fallAlert.landedCar`).

The loop times are at the blank train's 9 tiles per second. The radii are as drawn; the baked spline is a little tighter where a curve meets a straight (`npm run maps` prints the tightest one), and `packages/tools/test/all-maps.test.ts` keeps every map's tightest curve at 17 tiles or more, keeps rock and water off the cars and one side of the track open to ride beside, and checks the track can be reached from the spawn.

### Generated maps

`?map=gen` builds a new 400 × 200 map from the seed instead of loading a file: a loop with S-bends and kidney shapes, mud, rocks, forest, lakes, sandstone mesas, hills, and rivers that cross the track on bridges with shallow fords along them. The same seed gives the same map on every machine, so `?map=gen&seed=outlaw-7` is always the same map. Without `seed` the page picks one; the debug readout (`?debug=on`) shows it.

Each map picks a theme (forest, rocks, mesas, water, mud or balanced) that gets more of that and less of the rest, plus a busyness that makes it a little denser or sparser. The debug readout shows both on its map line, for example `map gen 400x200 (gen:outlaw-7 rocks -0.048)`. Settings are in [Values you can change](#values-you-can-change), and the log and replays keep them, so a replay rebuilds the same map.

Generated maps keep the same rules as the hand-made ones (an open lane on one side, nothing under the cars, curves of 17 tiles or more), and the tests check 300 seeds. `npm run tools -- gen-map <seed>... --out <dir>` checks seeds and writes a layout picture of each.

### Open line

`?map=line&seed=<anything>` builds an open railway instead of a loop: about 4,000 × 800 tiles, with the track running from off one edge of the map to off the other and the same terrain, themes, rivers and mesas as a generated map. Trains come in at the start of the line, about every 1,400 tiles (± 100), and leave past the end. The line turns up to 100° from its direction, so it runs north or south for a while, but never crosses itself. Each line has one or two towns, each a flat clearing beside the track with a name (Dusty Gulch, Stony Wells), a size (halt, village or town) and buildings: a platform beside the track, the station with its name board, a water tower, and a dirt street with stores, a saloon, a church, a stable and houses. A town off each end of the line, off the map, is where trains set out from and arrive. Around each town, 5 to 10 lots (shacks, corrals, a windmill, a cemetery, stock pens, haystacks, wagons) sit along the track, joined to the main street by dirt roads that run beside the track. Town buildings are solid (not the platform), and trains slow through town but don't stop. Every train keeps to the seed's timetable, so the same seed always sends the same trains past the same towns at the same times, whatever you do. Towns are at least 1,200 tiles apart along the track (`mapGen.line.towns.minGapTiles`).

What's different from a loop:

- **Town arrow.** On the horse, a sand-coloured arrow at the screen edge points at the next town along the line with its name and distance (`STONY WELLS 1094t`), counting down as you ride. Once the town is on screen its label sits over the clearing. Other trains get no arrows; your committed train and the Tab switch candidate still do (`?edgeArrows=` changes this).
- **Town clock** (`trainClock: next-town`, the default). Once you commit, the clock counts down to your train's engine reaching the next town's platform, shown as `law boards at STONY WELLS`, and heat does not speed it up. Past the last town on the map, the clock runs to the town at the end of the line. The ETA line under the clock is hidden by default (`?townEta=on` shows it). The [`fixed-clock`](https://devlinjunker.github.io/train-robber/?preset=fixed-clock&map=line) preset (or `?v=trainClock:fixed-countdown`) gives the loop clock back; then a run whose train reaches the end of the line ends as expired.
- **Stretches** (G10a). The line is cut into named stretches 200 to 500 tiles long: open flats, broken country, timber, river valley and mesa country ("Rattlesnake Flats"). Riding into one shows its name, a sign stands at its start, and the run summary says where the run went. A stretch of open flats ends 300 to 400 tiles before each town, so the easy boarding is a little before a town; flats are rarer elsewhere, and timber is dense with gaps. The camera eases its zoom over 4 s to suit the stretch, and riding it won't zoom out past 0.45.
- **Town law** (#92). A town's limits run from 60 tiles before its platform to 120 after it, marked by signs ("STONY WELLS / TOWN LIMITS") and a banner as you ride in. Trains ease down to 3.5 tiles/s through town. While a train is in town its lawmen (tan coat, pale hat, star) wait on the platform, and each steps on as his car passes: two at the front car and one at the middle, plus one at the caboose walking forward when your heat is high. They walk the train like guards and step off at the far sign. Caught by one, the run ends as caught. If they don't see you, the run carries on and the clock runs to the next town. Out on a platform, coupling, ledge or roof inside the limits for 2.5 s (a warning bar counts it down), every lawman aboard comes after you. Committing while the train is inside the limits is witnessed (heat starts with the low band full), and the prompt there waits for E. Esc on a commit prompt declines that train until you ride out of range. After a train clears a town, the next one doesn't arrive for at least 60 s. Settings: [Town law](#values-you-can-change).
- **Try a town:** [`?map=line&seed=line-1&set=mapGen.line.spawnAlong=[0.825,0.825]`](https://devlinjunker.github.io/train-robber/?map=line&seed=line-1&set=mapGen.line.spawnAlong=[0.825,0.825]) starts beside Stony Wells, a village.
- **Minimap.** `?minimap=on` shows a window of the line around you. The bar under it is the whole line: the window is shaded, each town is a sand post, and you are the blue dot.
- **Debug readout.** The map line shows `map line 4000x800 (line:<seed> <theme> <busyness>)`.

Only the ground near the screen is built: the iso view builds ground, rocks, trees, hills and mesas as they come near, a little each frame, and drops them once they are well behind, so a line loads in a few seconds and riding doesn't stutter (see [Graphics and frame rate](#graphics-and-frame-rate)). The tests check 200 line seeds the same way as generated maps, plus full scripted runs. `npm run tools -- gen-map --line <seed>... --out <dir>` writes a layout picture of each seed. Good seeds to start with, with pictures: [dusty-gulch](https://github.com/devlinjunker/train-robber/blob/claude/procedural-maps-g3-open-line/docs/maps/line/line-dusty-gulch.png), [coyote-creek](https://github.com/devlinjunker/train-robber/blob/claude/procedural-maps-g3-open-line/docs/maps/line/line-coyote-creek.png), [outlaw-7](https://github.com/devlinjunker/train-robber/blob/claude/procedural-maps-g3-open-line/docs/maps/line/line-outlaw-7.png) and [dead-mans-bend](https://github.com/devlinjunker/train-robber/blob/claude/procedural-maps-g3-open-line/docs/maps/line/line-dead-mans-bend.png). Settings are in [Values you can change](#values-you-can-change).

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

Every run is recorded automatically, whether or not you export logs. The **Playtests** link next to Export logs (or `playtests.html` on any build, including PR previews) opens the history kept in this browser. Set **Your name** once per browser so runs from different testers stay apart. The filters sit on one line above everything, version first; they narrow the experiment cards, the run list and every export. Filters and the run view are kept in the page's URL, so a filtered page can be bookmarked or linked: `version=`, `tester=`, `outcome=`, `experiment=`, `map=`, `runPr=`, `practice=`, `save=`, `v=group:id` and `view=`.

### Experiments

An experiment is a question plus 2-4 named setups to compare, for example "Medium run vs default countdown". Each setup is a preset plus variant picks plus `?set=` values, shown as its difference from the default (`medium-run`, `throttleModel:hold, countdown.scale=2`). Every setup builds on the experiment's **base** setup.

- **Play** on a setup opens the game with that setup. The link adds `?exp=<experiment>&setup=<setup>`, which is written into each run and its log header, so the run lands in the right card, even when another tester imports it on their page.
- The card shows the setups side by side with only the numbers the experiment names, the notes from each setup's runs (N in game), and session pull: how often a new run started within 30 s of the last one ending (the summary screen), and which outcome ended each session.
- Under the numbers, an answer box: your answer to the question, plus "What would you try next time?", "Did you see a prize or route you left behind?" and "Did you want to go again? Why?". Answers stay in this browser and go out with **Copy notes** and **Send to GitHub**.
- **Repo experiments** ship in `packages/content/playtests/*.json` and are read-only on the page. **Edit base** changes the base for you only (to the spacing an earlier experiment picked, say); **Reset** puts the repo base back.
- **New experiment** builds your own on the page: a title, the question, the base and each setup (preset and variant dropdowns, `?set=` rows with path suggestions), and up to 6 numbers to compare. Your own are saved in this browser, with **Edit** and **Delete**.
- An experiment is **open** or **done**. Finished ones (their file says `"status": "done"` with a `conclusion`, or you pressed **Mark done**) fold into **Finished experiments** at the bottom, showing the conclusion with the numbers and answers behind a toggle. **Reopen** brings one back. The repo ships experiments built from earlier PRs' playtest questions; when a PR leaves a question open, add it as an open experiment.
- **Send to GitHub** on a card opens a new issue with just that experiment's results table and your answers. **Mark done** offers the same issue titled "Experiment done", with the experiment file to commit (`"status": "done"` and your answer as the `conclusion`), so it can be finished for everyone. **Copy as file** on a finished card includes the status and conclusion too.
- **Duplicate** makes your own editable copy of any experiment. **Copy as file** copies it as JSON, ready to commit to `packages/content/playtests/` (`npm run validate` checks it).
- **Links from a PR.** `playtests.html?exp=<id>` opens the page on one experiment: only its card and only its runs, with **Show all experiments** to go back. Add `&pr=<n>` to link the page to that pull request (remembered until you press **Unlink** next to your name). While linked, every card has **Send to PR #n**, which copies that experiment's results and your answers and opens the PR in a new tab to paste them as a comment (GitHub can't prefill a PR comment), and the Export menu has **Send notes to PR #n**. Play links pass the PR on, so those runs record it. An experiment file can also name its PR with `"pr": n`.
- Play links open `alpha-flats` when a setup names no map, so a mechanic test isn't spread over the open line.
- **Share link** copies a link that carries the whole experiment. Opening it on the Playtests page, opening a Play link made from it, or importing its file saves the experiment to that person's own experiments. Nothing is duplicated if they already have it; if they have a different experiment with the same id, they are asked to keep both or replace theirs. A shared repo experiment is just a link to the repo copy.

### Runs

The run list has three views, about 8 columns each. Click a run to expand everything it recorded: seed, preset, variants, `?set=` values, experiment, loot carried, banked and left on the train, damage, jumps, refused commands, notes, **Watch**, its `.log` files and **Play this setup again**.

A totals strip above the list sums the visible runs for the current view. Variant filters sit in the **Variants** menu at the end of the filter row.

- **Robbery** (default): when (with the save and day under it; click the save to see only that save's runs, in order), setup, outcome (a resumed run says "resumes run N"; click it to open that run), length, loot carried (and lost on the way), loot left on the train, wanted level (`1 → 2`, or `3 practice`) and bank after the run. Time left and heat are in the totals strip and the expanded run.
- **Boarding**: the Phase 1 numbers: jumps (perfect/good/fail), furthest phase, time from commit to aboard (the same measure as `tools report`), damage, train.
- **All**: version, tester, setup, map, outcome, length and note count.

Watch opens the run in the replay viewer at its commit while the session is still among the newest 20 kept in storage. Run summaries are small and are never pruned, unlike the full logs.

**Rule for new numbers:** a milestone adds its numbers to a view and to the expanded run, never as a new column in every view. If a milestone needs a set of numbers that fits no view, it adds a view.

### Export

The **Export** menu holds Copy notes and Download notes (Markdown for a PR comment: each experiment's table and answers, then every run note grouped by version), Send to GitHub (a new issue prefilled with the same, plus runs outside experiments), Download runs as CSV or JSON, and Import runs or an experiment file. Copy notes and Send to GitHub leave out finished experiments and their runs; CSV and JSON keep everything. Importing another tester's JSON merges their runs into your view, and brings along any of their own experiments the runs were played from.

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

1. Press N whenever something is worth remembering ("missed the jump, meter looked off"). The note is saved in both logs at that tick, and on the run's Playtests row straight away.
   Closing or reloading the tab after a run asks first (the browser's own **Leave site?**). Choose **Stay** and a notes box opens; **Save notes** stores it like an N note, **Skip** stops it asking until the next run, and **Leave** closes as before. It only asks when a run started since your last note. `?leaveNotes=off` turns it off.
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
