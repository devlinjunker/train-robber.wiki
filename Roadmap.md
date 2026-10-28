What's coming next for Train Robber: the rest of Phase 2, Phase 3, the generated-maps work (the G series) and multiplayer. Last updated 2026-10-27.

The repo has the full detail: the [requirements](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md) (the phase roadmap), the [technical design](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md) and the [phase plans](https://github.com/devlinjunker/train-robber/tree/main/docs/plans). Ideas that aren't scheduled yet are on the [Ideas](Ideas) page.

## Where things stand

| Track | Done | In progress | Next |
|---|---|---|---|
| Phase 1: riding and boarding | Everything; the gate passed | | |
| Phase 2: the mail train | M1 countdown and heat, M2 mail train and loot, M3 guards and boost, M4 extraction, sneaking PRs 1 and 2 | Sneaking PR 3: roofs ([#36](https://github.com/devlinjunker/train-robber/pull/36), waiting on a playtest) | M5 wanted level and saving, M6 tests and the Phase 2 playtest |
| Phase 3: military payroll | | | A plan first; no plan exists yet |
| Multiplayer | Groundwork in the sim since Phase 0 | | A network test right after Phase 3; full multiplayer at the end |
| Generated maps | G0 docs, G1 generator ([#31](https://github.com/devlinjunker/train-robber/pull/31)), G2 checks over seeds (inside G1), G3 the open line ([#34](https://github.com/devlinjunker/train-robber/pull/34)) | G4 chunks ([#38](https://github.com/devlinjunker/train-robber/pull/38), waiting on a playtest), then G5 streaming | G6 towns and timetables |

Versions follow `0.<phase>.<milestone>`: Phase 2 M5 will be 0.2.5, and Phase 3 starts at 0.3.x.

## Phase 2: what's left

Phase 2 is the first full run on the mail train. Its gate is to compare short and medium runs and pick a target run length.

**Sneaking PR 3: train roofs** ([#36](https://github.com/devlinjunker/train-robber/pull/36), draft)
- Ladders at both ends of two of every three cars, and walking, running and crouching on the roofs.
- Guards in the car below hear you on the roof; guards can see you at the roof edge and climb up after you.
- Jumping the gap between cars, and slipping on curves.
- Side ladders (boarding straight onto the roof from the horse) are left for Phase 3.

**M5: wanted level, saving and score**
- Your progress is saved in the browser between runs: wanted level, bank and lifetime earnings. A broken or newer save is backed up and reset, with a notice.
- Wanted level (0 to 5) goes up with your robberies and puts more guards on the trains.
- Every way a run ends (extracted, expired, died, cancelled) has clear rules for what you keep.
- A local leaderboard: score, seed, settings and date. `?wanted=` plays any wanted level for practice, and those runs save nothing.
- An end-of-run summary screen: outcome, loot banked, time, heat, the change in wanted level, and quick retry.

**M6: tests, tuning and the playtest**
- A recorded golden run on the mail train, and a test that saves and restores a run in the middle of an extraction.
- Bots over 1,000 seeds: an idle bot that must run out of time, and a looter that must sometimes get away.
- Run reports: run length, how often runs finish, time to first loot and heat at the end, plus robbery time, loot value per minute and cars per train.
- Ready-made presets for the main questions, linked from [Playtesting](Playtesting).
- **The Phase 2 gate:** compare short and medium runs and pick a target robbery time. This is provisional: on the open line the robbery length comes from town spacing and train speed (G6), so M6 also records loot per minute and the cars per train that fit, for G6 and G8 to re-test.

### How the time questions connect

Three gates ask about time at three scales. **Phase 2 M6:** how long should one robbery be, and how much train fits in it? **G6:** do town spacing and timetables set a good rhythm on the line? **G8:** do the day's robberies fit in about 12 minutes?

M6's answer feeds G6, which feeds G8. The robbery time sets town spacing. Town spacing and the day clock set how many trains fit in a day. Train length (cars and loot) has to match that time. The heat-driven countdown is Phase 2 only: on the open line the train clock replaces it, and heat will change guard behaviour instead (Phase 3).

## Phase 3: the military payroll train and combat

Phase 3 adds fighting. Its gate: combat feels good, and the two health models have been compared. There's no Phase 3 plan yet; like Phases 1 and 2, it starts with a plan and a review of its open questions.

- **The military payroll train.** Soldiers as guards and a big payout. It's the train that favours fighting, but sneaking should still work.
- **Full guard AI.** This builds on the Phase 2 guards: they notice you by sight and sound, go from suspicious to alert, and call others, which raises the alarm.
- **Combat.** Aim and fire with the mouse, with bullets that travel and can miss, and a close-range melee attack. Car layouts already mark what blocks sight and shots and how much cover each spot gives.
- **Health.** A real health bar replaces the placeholder. A "downed" variant is tried against it: you get about 6 s to recover, and you lose your loot only if that runs out.
- **Moved here from Phase 2.** Guards shooting at you while you board at high heat, and side ladders onto the roof.
- **Heat and guards.** On the open line the clock no longer speeds up with heat, so heat should change how guards behave instead (from the G3 playtest).

**Open questions for the Phase 3 plan:** ammo limits (the alpha default is unlimited), knocking guards out as well as killing them, healing items as loot, and how to keep sneaking workable on a train built for fighting.

## Generated maps: the G series

The plan is the [procedural maps options doc](https://claude.ai/artifact/7qncafySjNAx8pW92fVcXg), "a day on the line". Its 16 review decisions are recorded in its "Decisions from review" table and in the requirements under "World structure: a day on the line".

**A day on the line.** The game has three time scales:
- **A train:** one robbery, a few minutes.
- **A day:** a run, about 12 minutes from dawn to dusk, with several trains passing.
- **A career:** many days, until your outlaw dies (permadeath is a variant).

The world is one seeded railway that runs on forever, with terrain around it, towns every few thousand tiles and trains on a seeded timetable. You find the track, scout or wait, and pick a train, sometimes the wrong or a tougher one. You tell train types apart by sight at first, and later by rumours, timetables and a spyglass. At dusk you pick a camp off the line, and tomorrow starts from there. Each career gets a new world.

**Daily and friends.** The free demo is a daily day: everyone gets the same seed, with a streak, a wanted poster and a community line that everyone moves along together. Your record carries into the full game when you buy it. Owners can ride the daily as a gang with friends who don't own the game, and the occasional free gang weekend lets free players ride together. Ghost riders were declined.

The plan has five stages, and each one ends with a playtest gate:

| Step | What it builds | Needs first | Status |
|---|---|---|---|
| **Stage 1: generated maps** | **Gate: do generated maps play as well as the hand-made ones?** | | Passed |
| G0 | Decisions written into the requirements and design docs | | Done |
| G1 | Generator: seeded track and terrain as a loop (`?map=gen`) | | Done (#31) |
| G2 | Map checks over hundreds of seeds | G1 | Done (in #31) |
| **Stage 2: the endless line** | **Gate: does an open line with towns feel better than a loop?** | | Passed |
| G3 | The open line (`?map=line`): a track that can grow forever, open routes, town spots, the town clock | G1 | Done (#34) |
| G4 | Terrain built in chunks looked up by position; the map's id comes from the seed, generator version and settings | G3 | In review ([#38](https://github.com/devlinjunker/train-robber/pull/38)) |
| G5 | The game builds chunks as you ride instead of all at load: faster loading and much longer lines | G4 | In progress (after G4) |
| G6 | Towns and timetables: trains run to a seeded timetable, and towns replace the end of the line. Town spacing comes from the Phase 2 target robbery time, and the cars per train are re-tested against it | G4, Phase 2 M6 | |
| G7 | Replays and logs that handle 15-minute runs over thousands of tiles | G6 | |
| **Stage 3: the day** | **Gate: is choosing a train fun, and is the day the right length?** | | |
| G8 | Day clock: dawn to dusk, several trains a day, being thrown off ends that train only, a day summary. Checks that the robbery time fits several trains into the day | G6 | |
| G9 | Finding and reading trains: smoke, whistles, telegraph poles, telling train types apart by sight, a spyglass | G8 | |
| G10 | Land worth riding: biomes, places where trains slow, hand-made set pieces, pacing along the line, and the first map edges (see below) | G5 | |
| **Stage 4: the career** | **Gate: do you want to play tomorrow's day?** | | |
| G11 | Camps and careers: pick a camp at dusk; a saved career (day, place on the line, bank, wanted level per region); permadeath as a variant | G8, Phase 2 M5 | |
| G12 | Towns as places: fence, outfitter, rumours and timetables to buy, upgrades | G11 | |
| G13 | Regions down the line that change which trains run | G10, Phases 3-5 trains | |
| G14 | Junctions and two-way traffic: passing loops, trains both ways, then forks | G6 | |
| **Stage 5: daily and friends** | **Gate: do people come back tomorrow, and bring friends?** | | |
| G15 | The daily day: a daily seed, a community line, a streak and wanted poster, a share card. Everyone starts the daily at the same wanted level (yours never carries in); an idea is for the day's seed to set it, so some days the law is out in force | G8, G7 | |
| G16 | Shared world online: your gang shares one day and camp | Multiplayer | |

Ideas from the G3 playtest for later steps: day and night setting how long a run lasts (G8), and biomes with green ground (G10).

### Map edges

Something has to stop you riding off the side of the line, with no invisible walls and no warning popups. The pick is that each region chooses its own edge, and the two sides of the line can be different: a canyon region could have a mesa wall on one side and a great river on the other. You should be able to see an edge coming before you reach it: heat shimmer over the desert, a line of mesas on the horizon, the sound of the river. Camps sit inside the edges.

The first edges come in G10, because the map already has everything they need (deep water, cliffs, blocked, slow and mud ground):

| Edge | How it stops you | Kind |
|---|---|---|
| Great river | Wide deep water, with fords only near the line | Hard wall |
| Mesa wall | A long cliff or row of mesas blocks the whole side | Hard wall |
| Mountain range | Snowy peaks rise to impassable rock | Hard wall |
| Deep canyon | A gorge runs beside the line; the far rim can't be reached | Hard wall |
| Badlands | Broken ground, mud and rock: very slow, and nothing out there | Soft |
| Marsh or bog | Mud everywhere slows you to a crawl | Soft |

The others need systems that come later, so they arrive with those:

| Edge | How it stops you | Arrives with |
|---|---|---|
| Endless desert | No water; your horse tires and slows until it won't go on | A horse stamina step after G10 |
| Dense forest | Slow riding, and the trees hide train smoke on the horizon | G9 (smoke) |
| Salt flats | Fast and open, but with no cover chasers spot you from far off | Pinkertons, after Phase 3 |
| The law's reach | The further from the line, the more posses ride | G11-G12 (bounty hunters, wanted level per region) |
| Ranch land, army territory | Fences and ranchers who shoot; patrols that raise your wanted level | After Phase 3 combat |
| Wild animals | Wolves or rattlesnakes spook the horse and can throw you | After G10 (a horse spook and throw) |
| Dust storm wall | A storm front you can't see or steer in turns you back | Weather or night, after G8 |

**Pinkertons** aren't scheduled yet. They need guards who ride and fight, so they come with or after Phase 3 combat, and they get better with G10's terrain.

## Multiplayer

Riding as a gang with friends is part of the plan from the start ("multiplayer-ready by design" in the requirements). It comes in two steps (decided 2026-10-27):
- **A network test right after Phase 3.** Two players on one train through a simple server, with no lobby. Combat is the hardest part to get right over a network (shots, melee, guards reacting to several players), so it gets tested as soon as it exists. The test keeps running as Phases 4 and 5 add the passenger and bank trains, so each new train is checked over the network as it's built.
- **Full multiplayer at the end, after the prototype.** Lobbies, accounts, lag handling and the rest come then.

**Already in place** (since Phase 0, so adding it later isn't a rewrite):
- Every command and everything a player owns carries a player id. The run state is split into shared parts (countdown, heat, the train) and per-player parts (health, carried loot).
- The game logic has no global state, so one server can host several games.
- Commands are stamped with the tick they happen on, and the host owns the clock.
- The state is plain data, so snapshots are cheap to send.
- The model is a server in charge with prediction on each player's machine (not lockstep), so small differences between browsers only cause small corrections.

**Still to build:** sending the game over the network, lobbies, handling lag, cheat protection, accounts and per-player saves.

**Design questions still open:** how loot is split, whose heat counts, and where saves live once there are accounts.

**Where it shows up:**
- **After Phase 3:** the network test, kept working through Phases 4 and 5.
- **After the prototype:** full online multiplayer.
- **G15, the daily day:** owners can ride the daily as a gang with friends who don't own the game, and an occasional free gang weekend lets free players ride together.
- **G16, shared world online:** your gang shares one day and camp, a server checks the chunks near each player, and Pinkertons split up to chase each player.

## How the tracks fit together

The G series and the phases mostly don't touch, so they can be worked on side by side. The network test waits on Phase 3, and full multiplayer on the prototype. G4 to G10 can go ahead at any time. These steps wait on phase work:
- G11 (careers) needs Phase 2 M5 saving.
- G13 (regions) needs more train types from Phases 3 to 5.
- G15's gang daily and G16 (shared world) need online multiplayer.

## After Phase 3

- **The network test.** Two players on one train over a simple server (see Multiplayer above). It comes before Phase 4, and each later phase checks its train with it.
- **Phase 4: the passenger hold-up.** Reading passengers by sight, an inspect action, and armed passengers. Gate: judging passengers is a decision, not a chore.
- **Phase 5: the bank train.** Cracking the vault while guards interrupt. Gate: the minigame holds up under time pressure, and each train clearly favours a different playstyle.
- **After the prototype.** Cargo and tycoon trains, the later trains, progression, 3D graphics and full online multiplayer.

These proposals are written up, but their questions are still open:
- [Progression and reasons to play](https://claude.ai/code/artifact/3f07eb5c-ed70-4843-aff0-b629edc4f361)
- [Graphics upgrade options](https://claude.ai/code/artifact/eeb02aaf-38e7-4bab-ab38-40892d4bad4a) (recommends live 3D)
- More loot and rare finds (tools, consumables and gear), tracked under "Loot and items" on [Ideas](Ideas)
