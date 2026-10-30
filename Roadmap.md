The order Train Robber gets built in: the rest of Phase 2, Phase 3 and the later phases, the generated-maps steps (the G series), the 3D graphics and multiplayer, as one sequence. Last updated 2026-10-28.

The design behind it is on its own pages: [A day on the line](A-day-on-the-line) (the world, days and careers that the G series builds), [Multiplayer](Multiplayer) and [Map edges](Map-edges). Ideas that aren't scheduled yet are on [Ideas](Ideas). The [progression roadmap review](Progression-review-by-roadmap) maps open questions to these steps without scheduling new work. The repo has the full detail: the [requirements](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md), the [technical design](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md) and the [phase plans](https://github.com/devlinjunker/train-robber/tree/main/docs/plans).

## Order of work

One line per step, in the order they're planned. Steps marked "alongside" can run at the same time as the step above them. Gates are playtests that decide whether to go on. Each step's detail is under [Step notes](#step-notes).

| # | Step | Status | Waits on |
|---|---|---|---|
| 1 | Phase 1: riding and boarding | Done; gate passed | |
| 2 | Phase 2 M1–M4: countdown and heat, mail train and loot, guards and boost, extraction | Done ([#16](https://github.com/devlinjunker/train-robber/pull/16), [#17](https://github.com/devlinjunker/train-robber/pull/17), [#28](https://github.com/devlinjunker/train-robber/pull/28), [#29](https://github.com/devlinjunker/train-robber/pull/29)) | |
| 3 | Phase 2 sneaking: crouch and cover, platforms and ledges, roofs | Done ([#33](https://github.com/devlinjunker/train-robber/pull/33), [#35](https://github.com/devlinjunker/train-robber/pull/35), [#36](https://github.com/devlinjunker/train-robber/pull/36)) | |
| 4 | G0–G3: generator, map checks, the open line. Gates passed: generated maps play as well as hand-made ones, and an open line beats a loop | Done ([#31](https://github.com/devlinjunker/train-robber/pull/31), [#34](https://github.com/devlinjunker/train-robber/pull/34)) | |
| 5 | G4 chunks, G5 streaming, open line performance | Done ([#38](https://github.com/devlinjunker/train-robber/pull/38), [#40](https://github.com/devlinjunker/train-robber/pull/40), [#42](https://github.com/devlinjunker/train-robber/pull/42)) | |
| 6 | Phase 2 M5: wanted level, saving and score | Done ([#46](https://github.com/devlinjunker/train-robber/pull/46), v0.2.5) | |
| 7 | G6: towns and timetables | In review ([#47](https://github.com/devlinjunker/train-robber/pull/47)); final town spacing waits on step 9 | G4 |
| 8 | One health bar per day | Done ([#45](https://github.com/devlinjunker/train-robber/pull/45)) | |
| 9a | Phase 2 M6a: Playtests page with experiments and run views | In review ([#55](https://github.com/devlinjunker/train-robber/pull/55); plan [#52](https://github.com/devlinjunker/train-robber/pull/52) merged) | |
| 9b | Phase 2 M6b: heat drives guards and wanted level | In review ([#58](https://github.com/devlinjunker/train-robber/pull/58); plan [#57](https://github.com/devlinjunker/train-robber/pull/57) merged) | M5 |
| 9c | Phase 2 M6c: tests, presets and the gate experiments (0.2.6) | | G6, 9b |
| 9d | **Gate: the Phase 2 gate.** Is a robbery on the line fun enough to play three times in a row? | | 9c |
| 10 | G7: replays and logs for long runs | | G6 |
| 11 | G8: the day clock | | G6, step 9 |
| 12 | Phase 3 plan and its review (alongside steps 10–15) | No plan yet | Step 9 |
| 13 | G9: finding trains while the day clock runs | | G8 |
| 14 | G11a: camps at dusk | | G8 |
| 15 | **Gate: the day.** Is the day the right length, and are finding a train and making camp fun? | | G9, G11a |
| 16 | G14a: passing loops and trains both ways | | Step 15 |
| 17 | Phase 3: the military payroll train and combat, and **the Phase 3 gate** | | Step 12 |
| 18 | Network test: two players on one train | | Phase 3 |
| 19 | Graphics upgrade to live 3D | Art plan questions open | Network test |
| 20 | G10: land worth riding, with the first map edges (see [Map edges](Map-edges)) | | 3D |
| 21 | G11b: careers | | G11a, M5 |
| 22 | G12: towns as places | | G11b |
| 23 | **Gate: the career.** Do you want to play tomorrow's day? | | G12 |
| 24 | Phase 4: the passenger hold-up, and its gate | | Step 23 |
| 25 | Phase 5: the bank train, and its gate (the prototype's last) | | Phase 4 |
| 26 | G13: regions down the line, and telling train types apart | | G10, Phases 3–5 trains |
| 27 | G14b: forks in the line | | G13 |
| 28 | **Gate: choosing a train.** Is choosing between train types fun? | | G13 |
| 29 | G15: the daily day, and **its gate** (do people come back tomorrow, and bring friends?) | | G8, G7 |
| 30 | Full online multiplayer | | Network test |
| 31 | G16: shared world online | | Full multiplayer |
| 32 | After that: cargo and tycoon trains, the later trains, deeper progression | Order not set | |

Versions follow `0.<phase>.<milestone>`: Phase 2 M5 is 0.2.5, and Phase 3 starts at 0.3.x.

### How the time questions connect

Three gates ask about time at three scales. **Phase 2 M6 (step 9):** how long should one robbery be, and how much train fits in it? **G6 (step 7):** do town spacing and timetables set a good rhythm on the line? **G8 and the day gate (steps 11 and 15):** do the day's robberies fit in about 12 minutes?

M6's answer feeds G6, which feeds G8. The robbery time sets town spacing. Town spacing and the day clock set how many trains fit in a day. Train length (cars and loot) has to match that time. Heat no longer shortens any clock: from M6 it changes guard behaviour and the chance of a wanted level, and Phase 3 adds shooting.

### Why this order

- **G7 and G8 come before Phase 3.** G8 re-tests M6's robbery time against a whole day. M6 changes heat from a clock effect to guard behavior and a wanted roll; Phase 3 adds combat and its interaction with guards. The Phase 3 plan is written alongside G7 and G8, since the two barely depend on each other.
- **Finding trains (G9) comes before Phase 3, but telling train types apart doesn't.** The hunt against the day clock works with mail trains alone. Telling types apart needs several types, and the 3D graphics will make them much easier to read from outside, so it moves to G13.
- **Camps (G11a) come right after finding trains,** because choosing a camp and racing the dusk to it is part of the day. The first version picks from a few seeded spots; G10's land later turns it into a real search. Saved careers (G11b) stay before Phase 4, since several days in one sitting don't need a save.
- **Trains both ways (G14a) come after the day gate.** The gate first checks the hunt with one-way trains; forks wait for regions, where they lead somewhere different.
- **The network test comes straight after Phase 3,** while combat is fresh, and keeps working through Phases 4 and 5.
- **3D comes before G10.** The game logic doesn't change with the graphics, so combat isn't rebuilt (only its effects, mouse aim and animations are redrawn). G10 is mostly art, so it's built once, in 3D.
- **Careers (G11, G12) come before Phase 4,** so the passenger and bank trains are playtested inside a career, where choosing a train has stakes.

## Step notes

### Phase 2: the mail train (steps 2–9)

Phase 2 is the first full run on the mail train.

**M5: wanted level, saving and score** ([#46](https://github.com/devlinjunker/train-robber/pull/46), in review)
- Your progress is saved in the browser between runs: wanted level, bank and lifetime earnings. A broken or newer save is backed up and reset, with a notice.
- Wanted level (0 to 5) goes up with your robberies and puts more guards on the trains.
- Every way a run ends (extracted, expired, died, cancelled) has clear rules for what you keep.
- A local leaderboard: score, seed, settings and date. `?wanted=` plays any wanted level for practice, and those runs save nothing.
- An end-of-run summary screen: outcome, loot banked, time, heat, the change in wanted level, and quick retry.

**One health bar per day** ([#45](https://github.com/devlinjunker/train-robber/pull/45), merged 2026-10-28): health lasts the whole day instead of resetting each robbery, death ends the day, and hard crashes hurt even when you're not robbing.

**M6: tests, tuning and the line gate, steps 9a-9d** (planned 2026-10-28, [#52](https://github.com/devlinjunker/train-robber/pull/52))
- **9a, M6a, the Playtests page:** experiments (a question plus 2-4 setups, each shown as its difference from default, with a Play button and an answer box), built on the page or shipped in the repo. A shared experiment link saves the experiment on the page of whoever opens it. Each experiment tracks whether you start another run straight away, and asks what you'd try next time and what you left behind. The run list splits into Robbery, Boarding and All views, and you click a run for the rest.
- **9b, M6b, heat and wanted:** heat no longer touches the clock. It makes guards sharper (longer alert, more sight and hearing, faster chase, more patrols), and heat at the end of a robbery is the percent chance of +1 wanted level, even after a clean getaway. Wanted can drop on its own (no decay, one a day, or one after a quiet day; the gate picks). Time-aboard heat goes.
- **9c, M6c, tests and the gate:** golden runs on a loop map and on the line, a looter bot over 1,000 loop and 25 line seeds, `tools report --line`, and the gate as six experiments on the line, played in order: town spacing, train length, the bag, reading the clock, heat and guards, the wanted roll, plus an optional seventh: three trains in a row with or without a pick of boons between them, an early read on a roguelite career versus arcade mastery. Version 0.2.6.
- **9d, the Phase 2 gate, passes** when a full robbery on the line (find, board, loot, get off before the town) is fun enough to play three times in a row. It sets town spacing for G6, cars per train and baseline carry, and measures how many robberies fit in a day for G8.

**Ideas to look into (not scheduled):** show what you missed and a robbery recap on the summary screen, and loot that causes trouble. See [Progression and replayability](Progression-and-replayability#other-ways-to-make-players-improvise).

### Generated maps: the G series

The design is on [A day on the line](A-day-on-the-line), from the [procedural maps options doc](https://claude.ai/artifact/7qncafySjNAx8pW92fVcXg).

| Step | What it builds |
|---|---|
| G0 | Decisions written into the requirements and design docs |
| G1 | Generator: seeded track and terrain as a loop (`?map=gen`) |
| G2 | Map checks over hundreds of seeds (built inside G1) |
| G3 | The open line (`?map=line`): a track that can grow forever, open routes, town spots, the town clock |
| G4 | Terrain built in chunks looked up by position; the map's id comes from the seed, generator version and settings |
| G5 | The game builds chunks as you ride instead of all at load: faster loading and much longer lines. Followed by an open line performance pass ([#42](https://github.com/devlinjunker/train-robber/pull/42)) |
| G6 | Towns and timetables: named towns with buildings, trains on a seeded timetable, and the train clock counting down to the next town. Town spacing comes from the Phase 2 target robbery time, and the cars per train are re-tested against it |
| G7 | Replays and logs that handle 15-minute runs over thousands of tiles |
| G8 | Day clock: dawn to dusk, several trains a day, being thrown off ends that train only, a day summary. Checks that the robbery time fits several trains into the day. Day and night setting how long a day lasts is an idea from the G3 playtest |
| G9 | Finding trains: smoke on the horizon, whistles, telegraph poles, hearing a train before you see it |
| G10 | Land worth riding: biomes (including green ground, from the G3 playtest), places where trains slow, hand-made set pieces, pacing along the line, and the first [map edges](Map-edges). Camp spots start coming from the land (shelter, canyons, river bends), so finding a camp becomes a search, and its playtest re-checks that finding a camp is fun |
| G11a | Camps: at dusk you ride for one of 2 or 3 seeded camp spots, each with a trade-off (near the line, far and hidden, near a town, by a slow spot), and the next day starts there. The line gets wide enough for camps 300–800 tiles off it. A bad camp costs a long ride to tomorrow's trains, and not reaching one before dark could cost health. **Open question for its plan:** what exactly does a bad camp cost? Posses finding your camp come later, with the law's reach (G12 and after Phase 3) |
| G11b | Careers: a saved career (day, place on the line, bank, wanted level per region); permadeath as a variant |
| G12 | Towns as places: fence, outfitter, rumours and timetables to buy, the first upgrades |
| G13 | Regions down the line that change which trains run, and telling train types apart by sight. The spyglass still needs design (see [Ideas](Ideas)) |
| G14a | Passing loops, so trains can run both ways on the line |
| G14b | Forks in the line, leading to different regions |
| G15 | The daily day: a daily seed, a community line, a streak (doubtful, an open question) and wanted poster, a share card. Everyone starts the daily at the same wanted level (yours never carries in); an idea is for the day's seed to set it, so some days the law is out in force |
| G16 | Shared world online: your gang shares one day and camp |

**Ideas to look into (not scheduled):** G6, a guard shift change at towns (needs trains that stop and carry on); G8, what being thrown off costs (end the train, drop the bag by the track, day-long injury); G10, more ways on and off the train (bridge drops, water tower stops, jumping into a river); G11b, a hard final goal for a career, jail, and a lawman who remembers you; G12, rumours that name a prize, leads, horse choice and bail; G13, fog and decoy cars; G14a, jumping across to a passing train. See [Progression and replayability](Progression-and-replayability) and the [roadmap review](Progression-review-by-roadmap).

### Phase 3: the military payroll train and combat (steps 12 and 17)

Phase 3 adds fighting. Its gate: combat feels good, and the two health models have been compared. There's no Phase 3 plan yet; like Phases 1 and 2, it starts with a plan and a review of its open questions.

- **The military payroll train.** Soldiers as guards and a big payout. It's the train that favours fighting, but sneaking should still work.
- **Full guard AI.** This builds on the Phase 2 guards: they notice you by sight and sound, go from suspicious to alert, and call others, which raises the alarm.
- **Combat.** Aim and fire with the mouse, with bullets that travel and can miss, and a close-range melee attack. Car layouts already mark what blocks sight and shots and how much cover each spot gives.
- **Health.** A real health bar replaces the placeholder. A "downed" variant is tried against it: you get about 6 s to recover, and you lose your loot only if that runs out.
- **Moved here from Phase 2.** Guards shooting at you while you board at high heat, and side ladders onto the roof.
- **Heat and guards.** On the open line the clock no longer speeds up with heat, so heat should change how guards behave instead (from the G3 playtest).

**Open questions for the Phase 3 plan:** ammo limits (the alpha default is unlimited), knocking guards out as well as killing them, healing items as loot, and how to keep sneaking workable on a train built for fighting.

**Ideas to look into for the Phase 3 plan (not scheduled):** a loot bag you can throw to a rider or drop when thrown off (optional and an open question; it may help with the weight limit, but isn't a reason to play); random trouble on the train, answered with normal moves (quick-time prompts as a variant); the train fighting back after the alarm (locked doors, a moved strongbox); workers who walk the train; a thrown distraction and smoke; armoured and decoy cars; scarcity. See [Progression and replayability](Progression-and-replayability#random-trouble-on-the-train-2026-10-29).

### Network test and multiplayer (steps 18, 30 and 31)

Two players on one train over a simple server, with no lobby, straight after Phase 3, and kept working as Phases 4 and 5 add their trains. Full online multiplayer comes later. What's already in place, what's left and the open questions are on [Multiplayer](Multiplayer).

**Ideas to look into (not scheduled):** a friend pinned down on the train, and the gang robbing the prison train to free a jailed friend. See [Progression and replayability](Progression-and-replayability).

### Graphics upgrade (step 19)

The [art plan](https://claude.ai/code/artifact/eeb02aaf-38e7-4bab-ab38-40892d4bad4a) recommends a live 3D world (three.js) with the HUD kept in Pixi. Its questions A1–A6 need a review before work starts. Only the drawing changes, so the step ends with a quick re-check that shots and cover still read clearly in combat.

### Phases 4 and 5 (steps 24 and 25)

- **Phase 4: the passenger hold-up.** Reading passengers by sight, an inspect action, and armed passengers. Gate: judging passengers is a decision, not a chore.
- **Phase 5: the bank train.** Cracking the vault while guards interrupt. Gate: the minigame holds up under time pressure, and each train clearly favours a different playstyle.

**Ideas to look into (not scheduled):** Phase 4, buying a ticket and robbing the train from the inside; Phase 5, a locked car with the key elsewhere on the train. See [Progression and replayability](Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

### Proposals not yet scheduled

These are written up, but their questions are still open:
- [Progression and replayability](Progression-and-replayability), including the earlier [progression and reasons to play proposal](https://claude.ai/code/artifact/3f07eb5c-ed70-4843-aff0-b629edc4f361)
- More loot and rare finds (tools, consumables and gear), tracked under "Loot and items" on [Ideas](Ideas)
- Pinkertons, who need guards that ride and fight, so they come with or after Phase 3 combat (see [Map edges](Map-edges))
