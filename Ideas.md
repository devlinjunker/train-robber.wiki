Every idea that is written down somewhere but not built yet. It covers ideas from playtests and the "later", "possible" and "long-term" items in [requirements.md](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md), [technical-design.md](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md) and the Phase 1 plan. Work already in a phase's build list (countdown, heat, loot, combat, the passenger and bank trains, the continuous world) is not repeated here.

This list is an index, not the source of truth. Where an idea came from a document, that document keeps the detail and decides it. When an idea is scheduled into a phase, move it into the requirements or the design doc, set its Rank here to Scheduled (naming the phase) and keep the row. New ideas from playtests go in the first table with who raised them and when.

Each idea has a rank:

- **Required**: must be built or decided before the prototype is done (an alpha requirement or test variant depends on it).
- **High**: likely next, right after Phase 2 or already being designed.
- **Medium**: worth doing after the prototype.
- **Low**: someday or speculative.
- **Scheduled**: now in a phase's plan (the rank says which); the row is kept for history.

## From playtests

| Idea | Rank | Raised | Notes |
| --- | --- | --- | --- |
| Limited horse boost to catch up with a train | Scheduled (Phase 2 M3, on by default) | Devlin, M3 playtest, 2026-10-09 | A short burst above top speed with a cooldown or a stamina cost. It fits the reserved `handlingModel` variant group (stamina, speed tiers). |
| Resistance while boarding: guards on the train shoot at the rider, perhaps only at higher heat | High | Devlin, M3 playtest, 2026-10-09 | Needs combat (phase 3) and heat (phase 2). A heat threshold in config would let heat make the approach harder as well as the run. |
| More track layouts and terrain, to see whether runs vary enough to stay fun | High (extra maps in [PR #10](https://github.com/devlinjunker/train-robber/pull/10)) | Devlin, M3 playtest, 2026-10-09 | The map pipeline already supports several routes per map, speed zones and terrain zones. This needs new maps drawn in Tiled. See also "World and schedule" below. |
| Moving between cars | Scheduled (Phase 2 M2) | Devlin, M3 playtest, 2026-10-09 | Multi-car interiors were deferred to phase 2. |
| Moving onto the roof | High (built: sneaking PR 3, [PR #36](https://github.com/devlinjunker/train-robber/pull/36)) | Devlin, M3 playtest, 2026-10-09 | The requirements make the roof a traversal route for bypassing or surrounding a car. After the Phase 2 M3 guards playtest (2026-10-17) it is being designed with side ledges and end platforms in the [Outside the train](https://claude.ai/code/artifact/5a6a4ecc-15cc-4747-9326-52c30881cc98) doc, to sneak past guards. |
| A deliberate camera and zoom design for the final game (how far out while riding, aboard and boarding); free wheel zoom is fine for the alpha | Medium | Devlin, M3 playtest, 2026-10-09 | Pairs with the renderer choice under "Presentation, input and platform". The boarding meter was enlarged for the alpha at the same time. |
| Track playtest responses in the repo (answers to each PR's playtest questions, and Playtests page exports, kept as files) | Medium | Devlin, 2026-10-10 | For now the answers go in a PR comment and run history stays local on the Playtests page, with an optional GitHub issue. Doing this means picking a folder layout and possibly a GitHub Action that collects `playtest` issues. |
| Online multiplayer, to look at once all the initial trains work and have been playtested, because it gives the game more staying power | Medium | Devlin, 2026-10-10 | Gang play is already listed under "Presentation, input and platform" below; this sets when to think about it. |
| A rival gangs mode | Low | Devlin's wife, via Devlin, 2026-10-10 | How it works is undecided: other gangs racing you for the same train, or players on opposing gangs. Depends on multiplayer, or on AI gangs if it is single-player. |
| A real horse that rides the terrain to reach the train after a whistle, and with it the world-structure test (separate map vs continuous world) | Required (alpha test variant) | Devlin, Phase 2 plan review, 2026-10-11 | Phase 2 uses a scripted horse. |
| Landing on foot when a guard throws you off the train, then whistling for the horse | Medium | Devlin, Phase 2 plan review, 2026-10-11 | |
| Heat levels: past thresholds guards spot you faster, and at full heat every car is on alert | High | Devlin, Phase 2 plan review, 2026-10-11 | Phase 2 heat only speeds up the clock. |
| Riding back to pick up loot spilled on a good mount | Low | Devlin, Phase 2 plan review, 2026-10-11 | |
| A way for wanted level to come down, such as a clean getaway lowering it by one, or decay over runs or time | Required (before progression) | Devlin, Phase 2 plan review, 2026-10-11 | Phase 2 has no way down. |
| Side ladders as entry points beside doors, so you can board straight onto the roof (or a side ledge) from the horse | High | Devlin, Phase 2 plan review, 2026-10-11; confirmed for later 2026-10-17 | Not part of the first roof and ledge work: you board through doors and climb out from inside (Devlin, Outside the train doc, question O6). Mail car layouts mark roof access so ladders can be added without redoing them. |
| Low bridges and signal arms over the line, as a hazard for anyone up on the roofs | Medium | Devlin, sneaking PR 3 request, 2026-10-21 | Noted as a later idea while building roofs; trackside rocks can't reach the roof today. |
| Terrain height that changes riding: slopes slow the horse uphill and speed it downhill, ledges you can jump off, and track grades that change train speed | Medium | Devlin, mud and boulders playtest, 2026-10-12 | Touches the sim's physics, every map test, the golden replay and decided design-doc values, so it needs planning like a milestone. The visual-only height layer (cliffs and hills you can see, sim unchanged) is being built first, and its height data is what this would build on. |
| Zoom mostly out of the player's control (a small nudge at most), and zooming out when riding on top of a hill because you can see farther | Medium | Devlin, 2026-10-14 | A direction for the "deliberate camera and zoom design" row above. Hill height comes from the visual height layer in [PR #25](https://github.com/devlinjunker/train-robber/pull/25); today the run allows a ±0.3 nudge around a fixed run zoom (`?runZoomRange=`). |
| No train arrows in the final game: ride the plains looking for tracks and a train to board, unless you have a timetable upgrade | Medium | Devlin, 2026-10-14 | The arrows and minimap stay for the alpha. Ties into "Timetables showing upcoming trains, bought with loot" below and the outfitter and hideout map room in the [progression exploration doc](https://claude.ai/code/artifact/3f07eb5c-ed70-4843-aff0-b629edc4f361). Probably wants a config switch so it can be playtested against the arrows. |
| Train whistles as directional sound cues you hear while riding, which sometimes briefly show the train's arrow | Medium | Devlin, 2026-10-14 | The way to find trains without permanent arrows. Needs positional audio, so it pairs with "Sound and music" below. |
| Health that belongs to the whole time on a map, not to the run: you start the map with full health, and crashing into things before you find and commit to a train already hurts you | Medium | Devlin, 2026-10-14 | Today health matters only once a run starts. Changes how crash and scrape damage ([PR #12](https://github.com/devlinjunker/train-robber/pull/12)) and train hit damage ([PR #26](https://github.com/devlinjunker/train-robber/pull/26)) apply, and fits the "No train arrows" row, where riding around looking for a train becomes part of the risk. |
| A better inventory: the current one (I, then 1-9 drops) is a strip of text boxes along the bottom that works but doesn't feel good | Medium | Devlin, Phase 2 M2 playtest, 2026-10-14 | Built in [PR #17](https://github.com/devlinjunker/train-robber/pull/17) as a stopgap. Open questions: item icons, showing weight and value at a glance, dropping by click or drag, and whether it should pause or stay live during a run. |
| Random wildlife on the map: predators (bears, mountain lions) that attack you while you ride, and herds (cattle, buffalo, horses) that get in your way and sometimes block the track enough to slow the train down | Medium | Devlin, 2026-10-20 | Attacks need a horse or rider that can be hurt (see "A horse that can be hurt" and "Health that belongs to the whole time on a map"). A herd that slows the train would change train speed, which today comes only from track speed zones, so it touches the sim and the golden replay. Pairs with the cattle train's stampedes under "Trains" and could be scattered by the map generator. |
| Dust kicked up from the gap between the horse and the train, and wheel rumble that gets louder as you close in, so you can feel how close you are | Low | Devlin, PR #20 playtest, 2026-10-12 | Atmosphere on top of the far-side cues in PR #20 (stretched see-through hole and the glow on the car edge). |

## Riding and boarding

| Idea | Rank | Source |
| --- | --- | --- |
| Stamina-based and speed-tier horse handling as alternatives to arcade handling (the `handlingModel` variant group) | Required (alpha test variant in the requirements) | [requirements: Approach and boarding](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#approach-and-boarding), [design: Riding controls](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#riding-controls) |
| Quick-time button prompts during boarding (`boardingInput: meter-qte`, `boarding.qte.*`) | Required (alpha test variant) | [requirements: Approach and boarding](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#approach-and-boarding), [design: Variant groups](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#variant-groups) |
| A horse that can be hurt | Low | [requirements: Approach and boarding](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#approach-and-boarding) (still to define) |
| Trains that restrict which entry points you can board from | Medium | [requirements: Approach and boarding](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#approach-and-boarding), [design: Trains and boarding cues](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#trains-and-boarding-cues-on-the-world-map) |

## Trains

| Idea | Rank | Source |
| --- | --- | --- |
| Cargo train: throw crates off at drop zones and recover them on horseback, skipping the carry limit | Medium | [requirements: Train types](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#train-types), [edge cases](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#edge-cases-and-open-questions) |
| Bank train: dynamite and a key hunt as alternatives to the vault | Low | [requirements: Train types](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#train-types), [design: flag C4](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#conflicts) |
| Later trains: traveling circus (chaos, animals, distractions), cattle (stampedes, non-cash loot), mining (heavy loot, dynamite, carts), haunted (odd supernatural rules), prison transport (free prisoners as allies or chaos) | Low | [requirements: Train types](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#train-types) |

## Loot and items

All from Devlin, 2026-10-18. Details, first-pick values and the open questions (Q1-Q9) are in the [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797); nothing is decided or built yet.

| Idea | Rank | Source |
| --- | --- | --- |
| More loot: about 24 items, each train type with its own table (mail, passenger, freight, bank, military payroll, plus a few on any train), small quick grabs against heavy, valuable ones | Medium | [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797) |
| Rarity tiers (common, uncommon, rare, legendary) shown as a coloured ring under the item, with rarer pickups raising more heat and at most one legendary per train | Medium | [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797) |
| Rare finds you use this run: consumables (canteen, bandage, sugar cubes, conductor's cap, pocket timetable) and tools (crowbar, conductor's keys, dynamite), with a key to use an inventory slot | Medium | [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797) |
| Gear found aboard (saddlebags, good saddle, quiet boots, spyglass, lucky horseshoe), written as config changes like outfitter upgrades; whether it is kept after the run is open (pick: kept if you extract with it) | Medium | [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797), [progression exploration doc](https://claude.ai/code/artifact/3f07eb5c-ed70-4843-aff0-b629edc4f361) |
| Placeholder 3D shapes per item (sack, chest, bar, bottle and so on) that turn with the car and double as inventory icons, until real art lands | Medium | [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797), thread "Graphics upgrade options" |
| Containers such as a carpetbag that opens into 2-3 small items | Low | [loot and rare items proposal](https://claude.ai/code/artifact/f0d0fdfe-3fc2-4971-911c-473c4c9b1797) |

## Extraction and leaving the train

| Idea | Rank | Source |
| --- | --- | --- |
| Designated jump points, and terrain-dependent jumps from anywhere, as well as whistling for the horse | Medium | [requirements: On-board gameplay](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#on-board-gameplay) |
| Leaving the train on foot mid-run (the frame model allows it through `leaveTrain` without a mount) | Low | [design: Deliberately not supported](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#deliberately-not-supported) |

## Heat, wanted level and run structure

| Idea | Rank | Source |
| --- | --- | --- |
| Bounty hunters who chase you on the map and on trains | Low | [requirements: Time pressure and run end](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#time-pressure-and-run-end) |
| Heat that fades if you lie low, or that you can pay off | Medium | [requirements: Time pressure and run end](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#time-pressure-and-run-end) |
| Wanted level that decays over time | Required (see "A way for wanted level to come down" under [From playtests](#from-playtests)) | [requirements: Time pressure and run end](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#time-pressure-and-run-end), [design: flag U11](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#unclear) |
| Wanted level as a continuous value or named tiers instead of levels | Medium | [requirements: Time pressure and run end](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#time-pressure-and-run-end), [design: flag U11](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#unclear) |
| A wanted-level penalty for cancelling close to expiry, if playtests show cancel abuse (`cancelWantedDelta`, `cancelPenaltyBelowSec`) | Medium (only if playtests show abuse) | [design: flag U6](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#unclear) |
| A roguelike structure where death resets more than the run's loot | High (decision due after playtests) | [requirements: Game structure](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#game-structure-roguelike-option) (open question) |

## World and schedule

| Idea | Rank | Source |
| --- | --- | --- |
| Procedurally generated tracks and terrain | Low | [requirements: World, schedule and progression](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#world-schedule-and-progression) |
| Several routes per map, and routes that are selectable or less predictable | High (junction design in progress) | [design: Map decisions](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#map-decisions) |
| More curves, then hills (an `elevation` layer that slows trains uphill and drives rendered height) | Low | [design: Track model](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#track-model), [Map decisions](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#map-decisions) |
| Timetables showing upcoming trains, bought with loot | Medium | [requirements: World, schedule and progression](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#world-schedule-and-progression) |

## Progression

| Idea | Rank | Source |
| --- | --- | --- |
| Horse upgrades, gear and weapons, a hideout, then reputation and bounty | Medium | [requirements: World, schedule and progression](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#world-schedule-and-progression) |
| A leaderboard tied to accounts instead of local only | Low | [requirements: open questions](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#edge-cases-and-open-questions) |

## Presentation, input and platform

| Idea | Rank | Source |
| --- | --- | --- |
| Pixel art or low-poly 3D in place of placeholder shapes; pre-drawn car sprites for a set of directions | Medium | [requirements: Technical](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#technical-and-non-functional-requirements), [design: Trains and boarding cues](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#trains-and-boarding-cues-on-the-world-map) |
| A 3D renderer (Three.js) over the same sim | Medium | [requirements: Technical](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#technical-and-non-functional-requirements), [design: 3D](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#3d) |
| More occlusion rules beyond hiding the roof, starting with an x-ray silhouette for the player behind walls | Medium | [design: Render pipeline](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#render-pipeline) |
| Online multiplayer with a gang of friends | Medium | [requirements: Vision and pillars](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#vision-and-pillars), [design: Multiplayer](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#multiplayer-gang-play) |
| Gamepad support | Medium | [requirements: Technical](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#technical-and-non-functional-requirements), [design: Mobile browsers](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#mobile-browsers) |
| Touch controls and mobile browsers, after gamepad support | Low | [requirements: Technical](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#technical-and-non-functional-requirements), [design: Mobile browsers](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md#mobile-browsers) |
| An in-game panel for switching variants (URL only in Phase 1) | Medium (Phase 2 uses preset links instead) | Phase 1 plan, decision Q14 |
| Sound and music, and difficulty settings | High | [requirements: open questions](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md#edge-cases-and-open-questions) |
