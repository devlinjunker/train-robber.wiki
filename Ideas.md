Every idea that is written down somewhere but not built yet. It covers ideas from playtests and the "later", "possible" and "long-term" items in [requirements.md](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md), [technical-design.md](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md) and the Phase 1 plan. Work already in a phase's build list (countdown, heat, loot, combat, the passenger and bank trains, the continuous world) is not repeated here.

This list is an index, not the source of truth. Where an idea came from a document, that document keeps the detail and decides it. When an idea is scheduled into a phase, move it into the requirements or the design doc, set its Rank here to Scheduled (naming the phase) and keep the row. New ideas from playtests go in the first table with who raised them and when.

Each idea has a rank:

- **Required**: must be built or decided before the prototype is done (an alpha requirement or test variant depends on it).
- **High**: likely next, right after Phase 2 or already being designed.
- **Medium**: worth doing after the prototype.
- **Low**: someday or speculative.
- **Scheduled**: now in a phase's plan (the rank says which); the row is kept for history.

Each idea also has a status:

- **Done**: built and merged. Done ideas move to the [Done](#done) table at the bottom of the page.
- **Partly**: some of it is built, and the status says what is left.
- **In progress**: an open PR is building it.
- **Declined**: we decided not to do it; the status says where.
- **Open**: not built yet.

Ideas we said no to that never had a row are under [Declined](#declined).

Some ideas have their own page: [Map edges](Map-edges) (what stops you riding off the side of the line) and [Progression and replayability](Archived-Progression-and-replayability) (archived; careers, memorable robberies and reasons to return).

## From playtests

| Idea | Rank | Status | Raised | Notes |
| --- | --- | --- | --- | --- |
| A real horse that rides the terrain to reach the train after a whistle, and with it the world-structure test (separate map vs continuous world) | Required (alpha test variant) | Partly: the whistled horse is physical and rides the terrain ([#29](https://github.com/devlinjunker/train-robber/pull/29), v0.2.4); the separate map vs continuous world test is not done (the open line [#34](https://github.com/devlinjunker/train-robber/pull/34) points toward one continuous world) | Devlin, Phase 2 plan review, 2026-10-11 | Phase 2 uses a scripted horse. |
| A way for wanted level to come down, such as a clean getaway lowering it by one, or decay over runs or time | Required (before progression) | Partly: 1 level off each new day by default ([#58](https://github.com/devlinjunker/train-robber/pull/58), merged); the `wanted-decay` experiment compares none, per-day and per-quiet-day | Devlin, Phase 2 plan review, 2026-10-11 | The experiment does not add a way to pay wanted down; that remains open. |
| Resistance while boarding: guards on the train shoot at the rider, perhaps only at higher heat | High | Partly: the `heat.boardingResistanceAt` hook is in ([#16](https://github.com/devlinjunker/train-robber/pull/16), off); the shooting waits for Phase 3 combat | Devlin, M3 playtest, 2026-10-09 | Needs combat (phase 3) and heat (phase 2). A heat threshold in config would let heat make the approach harder as well as the run. |
| Moving onto the roof | High (built: sneaking PR 3, [PR #36](https://github.com/devlinjunker/train-robber/pull/36)) | Done: [#36](https://github.com/devlinjunker/train-robber/pull/36), merged 2026-10-28 | Devlin, M3 playtest, 2026-10-09 | The requirements make the roof a traversal route for bypassing or surrounding a car. After the Phase 2 M3 guards playtest (2026-10-17) it is being designed with side ledges and end platforms in the [Outside the train](https://claude.ai/code/artifact/5a6a4ecc-15cc-4747-9326-52c30881cc98) doc, to sneak past guards. |
| Heat levels make guards sharper as heat rises | High | Done in M6b, [#58](https://github.com/devlinjunker/train-robber/pull/58), merged 2026-12-11: heat no longer affects the clock; it sharpens guards by band, and the end-of-run heat roll can add wanted | Devlin, Phase 2 plan review, 2026-10-11 | M6 does not automatically put every car on alert; the gate experiment still needs to decide whether the tuning is fun. |
| Side ladders as entry points beside doors, so you can board straight onto the roof (or a side ledge) from the horse | High | Open (Phase 3) | Devlin, Phase 2 plan review, 2026-10-11; confirmed for later 2026-10-17 | Not part of the first roof and ledge work: you board through doors and climb out from inside (Devlin, Outside the train doc, question O6). Mail car layouts mark roof access so ladders can be added without redoing them. |
| A deliberate camera and zoom design for the final game (how far out while riding, aboard and boarding); free wheel zoom is fine for the alpha | Medium | Partly: run zoom locked at commit with a small nudge ([#20](https://github.com/devlinjunker/train-robber/pull/20)); the final-game design is open | Devlin, M3 playtest, 2026-10-09 | Pairs with the renderer choice under "Presentation, input and platform". The boarding meter was enlarged for the alpha at the same time. |
| Track playtest responses in the repo (answers to each PR's playtest questions, and Playtests page exports, kept as files) | Medium | Partly: the Playtests page and log export ([#8](https://github.com/devlinjunker/train-robber/pull/8)) keep runs locally; nothing is kept in the repo yet | Devlin, 2026-10-10 | For now the answers go in a PR comment and run history stays local on the Playtests page, with an optional GitHub issue. Doing this means picking a folder layout and possibly a GitHub Action that collects `playtest` issues. |
| Online multiplayer, to look at once all the initial trains work and have been playtested, because it gives the game more staying power | Medium | Open | Devlin, 2026-10-10 | Gang play is already listed under "Presentation, input and platform" below; this sets when to think about it. |
| Landing on foot when a guard throws you off the train, then whistling for the horse | Medium | Open (Phase 2 lands you back on your horse instead, plan G5) | Devlin, Phase 2 plan review, 2026-10-11 | |
| Low bridges and signal arms over the line, as a hazard for anyone up on the roofs | Medium | Open | Devlin, sneaking PR 3 request, 2026-10-21 | Noted as a later idea while building roofs; trackside rocks can't reach the roof today. |
| Terrain height that changes riding: slopes slow the horse uphill and speed it downhill, ledges you can jump off, and track grades that change train speed | Medium | Partly: the visual height layer is in ([#25](https://github.com/devlinjunker/train-robber/pull/25)); the sim ignores height | Devlin, mud and boulders playtest, 2026-10-12 | Touches the sim's physics, every map test, the golden replay and decided design-doc values, so it needs planning like a milestone. The visual-only height layer (cliffs and hills you can see, sim unchanged) is being built first, and its height data is what this would build on. |
| Zoom mostly out of the player's control (a small nudge at most), and zooming out when riding on top of a hill because you can see farther | Medium | Partly: the run zoom is fixed with a ±0.3 nudge ([#20](https://github.com/devlinjunker/train-robber/pull/20)); zooming out on hills is not built | Devlin, 2026-10-14 | A direction for the "deliberate camera and zoom design" row above. Hill height comes from the visual height layer in [PR #25](https://github.com/devlinjunker/train-robber/pull/25); today the run allows a ±0.3 nudge around a fixed run zoom (`?runZoomRange=`). |
| No train arrows in the final game: ride the plains looking for tracks and a train to board, unless you have a timetable upgrade | Medium | Open (arrows stay for the alpha) | Devlin, 2026-10-14 | The arrows and minimap stay for the alpha. Ties into "Timetables showing upcoming trains, bought with loot" below and the outfitter and hideout map room in the [progression exploration doc](https://claude.ai/code/artifact/3f07eb5c-ed70-4843-aff0-b629edc4f361). Probably wants a config switch so it can be playtested against the arrows. |
| Train whistles as directional sound cues you hear while riding, which sometimes briefly show the train's arrow | Medium | Open | Devlin, 2026-10-14 | The way to find trains without permanent arrows. Needs positional audio, so it pairs with "Sound and music" below. |
| Health that belongs to the whole time on a map, not to the run: you start the map with full health, and crashing into things before you find and commit to a train already hurts you | Medium | Open | Devlin, 2026-10-14 | Today health matters only once a run starts. Changes how crash and scrape damage ([PR #12](https://github.com/devlinjunker/train-robber/pull/12)) and train hit damage ([PR #26](https://github.com/devlinjunker/train-robber/pull/26)) apply, and fits the "No train arrows" row, where riding around looking for a train becomes part of the risk. |
| A better inventory: the current one (I, then 1-9 drops) is a strip of text boxes along the bottom that works but doesn't feel good | Medium | Open (the stopgap from [#17](https://github.com/devlinjunker/train-robber/pull/17) is still in) | Devlin, Phase 2 M2 playtest, 2026-10-14 | Built in [PR #17](https://github.com/devlinjunker/train-robber/pull/17) as a stopgap. Open questions: item icons, showing weight and value at a glance, dropping by click or drag, and whether it should pause or stay live during a run. |
| Random wildlife on the map: predators (bears, mountain lions) that attack you while you ride, and herds (cattle, buffalo, horses) that get in your way and sometimes block the track enough to slow the train down | Medium | Open | Devlin, 2026-10-20 | Attacks need a horse or rider that can be hurt (see "A horse that can be hurt" and "Health that belongs to the whole time on a map"). A herd that slows the train would change train speed, which today comes only from track speed zones, so it touches the sim and the golden replay. Pairs with the cattle train's stampedes under "Trains" and could be scattered by the map generator. |
| A rival gangs mode | Low | Open | Devlin's wife, via Devlin, 2026-10-10 | How it works is undecided: other gangs racing you for the same train, or players on opposing gangs. Depends on multiplayer, or on AI gangs if it is single-player. |
| Riding back to pick up loot spilled on a good mount | Low | Open | Devlin, Phase 2 plan review, 2026-10-11 | |
| Dust kicked up from the gap between the horse and the train, and wheel rumble that gets louder as you close in, so you can feel how close you are | Low | Open | Devlin, PR #20 playtest, 2026-10-12 | Atmosphere on top of the far-side cues in PR #20 (stretched see-through hole and the glow on the car edge). |
| More distraction rocks (4 or more) as a temporary or permanent character boost | Medium | Open (2 a run since [#68](https://github.com/devlinjunker/train-robber/pull/68)) | Devlin, PR #68 playtest, 2026-12-14 | Fits the outlaw pick and shop tools. |
| Guards a little slower than you outside the cars (0.9x your pace) as a character boost, worded so it makes sense in the story | Low | Open (`ai.matchPlayerSpeed.scale` is 1 since [#68](https://github.com/devlinjunker/train-robber/pull/68)) | Devlin, PR #68 playtest, 2026-12-14 | Movement on a turning train also needs better controls: hard to keep top speed in the right direction. |

## Riding and boarding

| Idea | Rank | Status | Source |
| --- | --- | --- | --- |
| Stamina-based and speed-tier horse handling as alternatives to arcade handling (the `handlingModel` variant group) | Required (alpha test variant in the requirements) | Open (`handlingModel` has only `arcade-boost` and `arcade`, [#28](https://github.com/devlinjunker/train-robber/pull/28)) | [requirements: Approach and boarding](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#approach-and-boarding), [design: Riding controls](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#riding-controls) |
| Quick-time button prompts during boarding (`boardingInput: meter-qte`, `boarding.qte.*`) | Required (alpha test variant) | Open | [requirements: Approach and boarding](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#approach-and-boarding), [design: Variant groups](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#variant-groups) |
| A horse that can be hurt | Low | Open | [requirements: Approach and boarding](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#approach-and-boarding) (still to define) |

## Trains

| Idea | Rank | Status | Source |
| --- | --- | --- | --- |
| Cargo train: throw crates off at drop zones and recover them on horseback, skipping the carry limit | Medium | Open | [requirements: Train types](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#train-types), [edge cases](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#edge-cases-and-open-questions) |
| Bank train: dynamite and a key hunt as alternatives to the vault | Low | Open | [requirements: Train types](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#train-types), [design: flag C4](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#conflicts) |
| Later trains: traveling circus (chaos, animals, distractions), cattle (stampedes, non-cash loot), mining (heavy loot, dynamite, carts), haunted (odd supernatural rules), prison transport (free prisoners as allies or chaos) | Low | Open | [requirements: Train types](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#train-types) |

## Loot and items

All from Devlin, 2026-10-18. Details, first-pick values and the open questions (Q1-Q9) are in the [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797); nothing is decided or built yet.

| Idea | Rank | Status | Source |
| --- | --- | --- | --- |
| More loot: about 24 items, each train type with its own table (mail, passenger, freight, bank, military payroll, plus a few on any train), small quick grabs against heavy, valuable ones | Medium | Open | [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797) |
| Rarity tiers (common, uncommon, rare, legendary) shown as a coloured ring under the item, with rarer pickups raising more heat and at most one legendary per train | Medium | Open | [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797) |
| Rare finds you use this run: consumables (canteen, bandage, sugar cubes, conductor's cap, pocket timetable) and tools (crowbar, conductor's keys, dynamite), with a key to use an inventory slot | Medium | Open | [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797) |
| Gear found aboard (saddlebags, good saddle, quiet boots, spyglass, lucky horseshoe), written as config changes like outfitter upgrades; whether it is kept after the run is open (pick: kept if you extract with it) | Medium | Open | [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797), [progression exploration doc](https://claude.ai/code/artifact/3f07eb5c-ed70-4843-aff0-b629edc4f361) |
| Placeholder 3D shapes per item (sack, chest, bar, bottle and so on) that turn with the car and double as inventory icons, until real art lands | Medium | Open | [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797), thread "Graphics upgrade options" |
| Containers such as a carpetbag that opens into 2-3 small items | Low | Open | [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797) |

## Extraction and leaving the train

| Idea | Rank | Status | Source |
| --- | --- | --- | --- |
| Designated jump points, and terrain-dependent jumps from anywhere, as well as whistling for the horse | Medium | Partly: whistling for the horse is in ([#29](https://github.com/devlinjunker/train-robber/pull/29)); jump points and terrain jumps are not | [requirements: On-board gameplay](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#on-board-gameplay) |
| Leaving the train on foot mid-run (the frame model allows it through `leaveTrain` without a mount) | Low | Open | [design: Deliberately not supported](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#deliberately-not-supported) |

## Heat, wanted level and run structure

| Idea | Rank | Status | Source |
| --- | --- | --- | --- |
| Wanted level that decays over time | Required (see "A way for wanted level to come down" under [From playtests](#from-playtests)) | Open | [requirements: Time pressure and run end](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#time-pressure-and-run-end), [design: flag U11](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#unclear) |
| A roguelike structure where death resets more than the run's loot | High (decision due after playtests) | Partly decided: the map doc picks death ending the outlaw, as a variant (2026-10-18); not built | [requirements: Game structure](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#game-structure-roguelike-option) (open question) |
| Heat that fades if you lie low, or that you can pay off | Medium | Open | [requirements: Time pressure and run end](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#time-pressure-and-run-end) |
| Wanted level as a continuous value or named tiers instead of levels | Medium | Open | [requirements: Time pressure and run end](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#time-pressure-and-run-end), [design: flag U11](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#unclear) |
| The daily's seed sets the starting wanted level, so some dailies are "the law is out in force today". Everyone in a daily starts at the same level (your career wanted level never carries in, per D2), so it stays fair and adds variety | Medium (with G15, the daily day) | Open | Devlin, 2026-10-27, in the thread "Open line map generator"; see [Roadmap](Roadmap) |
| A wanted-level penalty for cancelling close to expiry, if playtests show cancel abuse (`cancelWantedDelta`, `cancelPenaltyBelowSec`) | Medium (only if playtests show abuse) | Open (no abuse seen yet) | [design: flag U6](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#unclear) |
| Bounty hunters who chase you on the map and on trains | Low | Open | [requirements: Time pressure and run end](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#time-pressure-and-run-end) |

## Expeditions, camps and towns

From the thread on camping after every train and looping back to the same spot (2026-12-12). The five core rules come first; the rest are later layers, each added only when a playtest shows it's needed. Every rule must show on screen when it changes something.

| Idea | Rank | Status | Source |
| --- | --- | --- | --- |
| Core expedition rules (scheduled): camp stashes your saddlebag for a supplies fee ($100 + $50 per wanted level) and doesn't heal; bandages ($75, town store only) and the town doctor ($200 + $75 per wanted level) heal; taking the stage home from a town station banks the stash, heals you and ends the expedition; dying loses everything not banked | Scheduled (steps 8, 10a) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Trip payout: one loot multiplier per expedition (x1.0, 1.25, 1.5, 1.8, 2.0) that rises only when you rob a named stretch you haven't robbed this expedition. Shown on the stretch banner ("new ground" or "robbed this trip"), the summary and a HUD chip | Scheduled (step 10b) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Telegraph office: wire part of your stash home for a 20% fee without ending the expedition. Add if losing a big stash on death feels too harsh | Medium (later layer, when a playtest asks) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Pick 1 of 3 temporary upgrades after a robbery (extra saddlebag, quick hands, fast getaway, better awareness, quiet tools), lost when you go home. Add if the payout alone doesn't make the next train tempting | Medium (later layer) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Stretch heat: robbing the same stretch again puts it on alert (+1 guard and +10 starting heat per level, up to 3, cooling 1 a day), shown as "on alert" on the banner, never a number. Add if players still loop | Medium (later layer) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Cheaper camp supplies bought in town ($50 vs $100 at camp) | Medium (later layer) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Station tips on the next special train ($100) | Medium (after train variety) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Lie low: skip a day at camp to rest up to a 30% health floor, never a full heal. Add if hurt riders far from a town get stuck | Low (later layer) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Camping only at dusk, and wanted that cools with distance ridden instead of once a day (`wanted.decay per-distance`) | Low (experiments) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Going home from any camp instead of only a station (`expedition.homeFrom camp`) | Low (experiment) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Train variety on the existing line: 3 train setups, weighted random spawning instead of even spacing, occasional special shipments that are gone if you don't chase them; the expedition level later shifts the weights toward richer trains | Scheduled (step 10c, with train traits) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Train intel in levels (unknown, identified, scouted) from lookouts, station workers, informants and whistles | Medium | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Bounty multiplies no loot: fame makes richer trains more likely, adds guards, raises town and camp prices and gets you recognised in town faster (replaces today's +25% loot per wanted level) | Scheduled (step 12, bounty) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Legacy cache: 30% of a dead outlaw's stash can be found by the next outlaw | Scheduled (step 16, outlaw pick) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Gang and hideout progression that lasts across outlaws: hideout upgrades, recruits, contacts, trophies and the posters of fallen outlaws; friends join the gang in multiplayer | Scheduled (step 22a, after the life gate) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |
| Stakes 2: a fast exposed route and a slow safe one off the line (was Roadmap step 11). Unclear now that you camp anywhere and go home by stage; may fold into riding between trains | Low (needs rethinking) | Open | Devlin, 2026-11-12; moved off the Roadmap 2026-12-12 |
| Lawmen on hot stretches, or the railroad answering with an express that doesn't slow, if looping still wins | Low (only if needed) | Open | Devlin, 2026-12-12, [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8) |

## World and schedule

| Idea | Rank | Status | Source |
| --- | --- | --- | --- |
| Map edges: each region stops you riding off the side of the line with its own edge (river, mesa wall, canyon, badlands and more), with no invisible walls. Full list on [Map edges](Map-edges) | Scheduled (Roadmap step 25, land worth riding) | Open | Devlin, procedural maps review, 2026-10-27; moved off the Roadmap 2026-10-28 |
| A spyglass for reading trains from far off. How it works and what it shows still needs design | Medium | Open (needs design) | Devlin, roadmap review, 2026-10-28: taken out of finding trains (step 22); telling train types apart is in regions (step 29) |
| Tall named landmarks to steer by along the line (was G10c) | Medium | Open | Was on the Roadmap as G10c, G14a, G14b; moved to Ideas 2026-12-12 |
| Passing loops so trains run both ways on the line (was G14a) | Medium | Open | Was on the Roadmap as G10c, G14a, G14b; moved to Ideas 2026-12-12 |
| Forks in the line leading to different regions (was G14b) | Low | Open | Was on the Roadmap as G10c, G14a, G14b; moved to Ideas 2026-12-12 |
| Timetables showing upcoming trains, bought with loot | Medium | Open | [requirements: World, schedule and progression](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#world-schedule-and-progression) |
| Procedurally generated tracks and terrain | Low | Partly: generator spike [#31](https://github.com/devlinjunker/train-robber/pull/31) merged (`?map=gen`); the open line [#34](https://github.com/devlinjunker/train-robber/pull/34) (`?map=line`) passed its gate and is open | [requirements: World, schedule and progression](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#world-schedule-and-progression) |
| More curves, then hills (an `elevation` layer that slows trains uphill and drives rendered height) | Low | Partly: more curves in the new maps ([#10](https://github.com/devlinjunker/train-robber/pull/10)) and visible hills ([#25](https://github.com/devlinjunker/train-robber/pull/25)); hills don't slow trains | [design: Track model](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#track-model), [Map decisions](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#map-decisions) |

## Progression

| Idea | Rank | Status | Source |
| --- | --- | --- | --- |
| Horse upgrades, gear and weapons, a hideout, then reputation and bounty | Medium | Open | [requirements: World, schedule and progression](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#world-schedule-and-progression) |
| Optional goals, objectives and achievements that encourage trying different approaches such as stealth, shooting, blasting vaults and unlocking doors | Medium | Open; supportive of experimentation rather than the main reason to play | Devlin, 2026-10-28; [Progression and replayability](Archived-Progression-and-replayability#goals-objectives-and-achievements) |
| A leaderboard tied to accounts instead of local only | Low | Open | [requirements: open questions](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#edge-cases-and-open-questions) |

## Presentation, input and platform

| Idea | Rank | Status | Source |
| --- | --- | --- | --- |
| Sound and music, and difficulty settings | High | Partly: countdown ticks ([#16](https://github.com/devlinjunker/train-robber/pull/16), [#32](https://github.com/devlinjunker/train-robber/pull/32)) and hoofbeats ([#29](https://github.com/devlinjunker/train-robber/pull/29)); no music or difficulty settings | [requirements: open questions](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#edge-cases-and-open-questions) |
| Pixel art or low-poly 3D in place of placeholder shapes; pre-drawn car sprites for a set of directions | Medium | Open | [requirements: Technical](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#technical-and-non-functional-requirements), [design: Trains and boarding cues](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#trains-and-boarding-cues-on-the-world-map) |
| A 3D renderer (Three.js) over the same sim | Medium | Open (live 3D recommended in the art plan, not decided) | [requirements: Technical](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#technical-and-non-functional-requirements), [design: 3D](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#3d) |
| More occlusion rules beyond hiding the roof, starting with an x-ray silhouette for the player behind walls | Medium | Partly: a see-through hole around the player ([#7](https://github.com/devlinjunker/train-robber/pull/7), [#20](https://github.com/devlinjunker/train-robber/pull/20)); no x-ray silhouette | [design: Render pipeline](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#render-pipeline) |
| Online multiplayer with a gang of friends | Medium | Open | [requirements: Vision and pillars](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#vision-and-pillars), [design: Multiplayer](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#multiplayer-gang-play) |
| Gamepad support | Medium | Open | [requirements: Technical](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#technical-and-non-functional-requirements), [design: Mobile browsers](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#mobile-browsers) |
| An in-game panel for switching variants (URL only in Phase 1) | Medium (Phase 2 uses preset links instead) | Declined: preset links on the [Playtesting](Playtesting) page instead (Phase 2 plan G7, 2026-10-11) | Phase 1 plan, decision Q14 |
| An in-game options menu for every graphics setting (graphics level, render scale, frame cap and so on), so players can see what each one does | Not ranked | Open | Devlin, 2026-12-09, after [#83](https://github.com/devlinjunker/train-robber/pull/83) |
| Real lines of chatter in the guards' speech bubbles when they stop to talk | Not ranked | Open | Devlin, PR #51 playtest, 2026-12-10 |
| Touch controls and mobile browsers, after gamepad support | Low | Open | [requirements: Technical](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#technical-and-non-functional-requirements), [design: Mobile browsers](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#mobile-browsers) |

## Declined

Ideas we decided against. They are kept so they don't come up again without a reason.

| Idea | Decided | Why |
| --- | --- | --- |
| An in-game panel for switching variants | Devlin, Phase 2 plan review, 2026-10-11 (G7) | Ready-made preset links on the [Playtesting](Playtesting) page do the job. The row above is kept. |
| Friends' ghost riders in the daily demo, replayed from their runs | Devlin, procedural maps review, 2026-10-18 (D3) | Feels weird. Showing friends' choices on the result screen may come later. |
| +5 starting heat per trip payout level | Devlin, 2026-12-13, simplify the expedition plan | Players never see it, and a long trip is already riskier because you carry more. |
| Bandages heal double when used at camp | Devlin, 2026-12-13, simplify the expedition plan | A hidden multiplier. A bandage heals a set amount instead. |
| A day limit on an expedition or a life (`life.days`) | Devlin, 2026-12-12 | Not sold on it; the stage home and the cost of camping end expeditions instead. |
| A camp peddler selling bandages, or bandages found on trains | Devlin, 2026-12-12 | Towns are the only source, so there's a reason to go into them. |
| A separate 1.25x fresh-ground loot bonus | Devlin, 2026-12-12 | Folded into the trip payout, so there's only one multiplier. |
| A fixed hideout you ride back to | Devlin, 2026-12-12 | Riding back to a fixed spot was a chore in #72; the stage home from a town station replaces it. |
| Healing fully at camp | Devlin, 2026-12-12 | Camps never fully heal; bandages, the doctor and the stage home do. |
| Free multiplayer in the demo without progression | Devlin, procedural maps review, 2026-10-18 (D6) | It removes the reason to buy. An occasional free gang weekend replaces it. |

## Done

Ideas that are built and merged, moved here from the tables above.

| Idea | Was under | Built in |
| --- | --- | --- |
| Limited horse boost to catch up with a train | From playtests | [#28](https://github.com/devlinjunker/train-robber/pull/28), v0.2.3 (Shift key since [#54](https://github.com/devlinjunker/train-robber/pull/54), was C; `?v=handlingModel:arcade` turns it off) |
| More track layouts and terrain, to see whether runs vary enough to stay fun | From playtests | Four extra maps [#10](https://github.com/devlinjunker/train-robber/pull/10), scenery [#23](https://github.com/devlinjunker/train-robber/pull/23), junctions [#24](https://github.com/devlinjunker/train-robber/pull/24), generated maps [#31](https://github.com/devlinjunker/train-robber/pull/31); the open line [#34](https://github.com/devlinjunker/train-robber/pull/34) is open |
| Moving between cars | From playtests | [#17](https://github.com/devlinjunker/train-robber/pull/17), v0.2.2 |
| Trains that restrict which entry points you can board from | Riding and boarding | Mail car layouts set their doors with `entryPoints` ([#17](https://github.com/devlinjunker/train-robber/pull/17), plan G21) |
| Several routes per map, and routes that are selectable or less predictable | World and schedule | Junctions where trains pick a branch ([#24](https://github.com/devlinjunker/train-robber/pull/24)) |
