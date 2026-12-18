What's being built now, what comes next and what's done. Last updated 2026-12-18.

**Where things are.** Riding, robbing a mail train, sneaking, heat and the open line with towns are built. The outlaw's life (loot at risk, permadeath, the day clock) is built for **expeditions** and is now the default ([play it on the open line](https://devlinjunker.github.io/train-robber/?map=line)). Everything up to the **life gate** serves one question: after one outlaw's life, do you want to play another?

**Jump to:** [Now](#now-in-review) · [Next](#next-up-to-the-life-gate) · [After the life gate](#after-the-life-gate) · [Step notes](#step-notes) · [Done](#done)

Step numbers stay the same when the order changes, because other pages and plans refer to them. "Plan only" means the plan is written, but no code starts until what it waits on is merged and Devlin says go.

## The current plan: expeditions

Decided 2026-12-12, because playtests showed no reason not to camp after every train and loop back to the same spot. Full reasoning is in the [camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8). A life is a run of expeditions, with five core rules:

1. **Camp** stashes your loot for a supplies fee. It doesn't heal.
2. **Bandages and the town doctor** heal. Bandages are only sold in town.
3. **The stage home** from a town station banks the stash, heals you and ends the expedition.
4. **The trip payout** (x1.0 to x2.0) rises with each robbery. Robbing a stretch you already robbed this expedition heats it up (stretch heat), so moving on is the default rather than a bonus (changed 2026-12-16).
5. **Dying** loses everything not banked.

Anything beyond these is a later layer, added only when a playtest asks for it.

## Now: in review

| # | Step | PR | Waits on |
|---|---|---|---|
| 10e | **Renderer prep** (added 2026-12-16): organise the client so a future renderer could replace Pixi. Not a switch: Pixi stays for the foreseeable future. All of its steps are in review: 0–3, 5 and 7, then 4 and 6 together, then 8 | [#94](https://github.com/devlinjunker/train-robber/pull/94), [#95](https://github.com/devlinjunker/train-robber/pull/95), [#96](https://github.com/devlinjunker/train-robber/pull/96), [#97](https://github.com/devlinjunker/train-robber/pull/97), [#98](https://github.com/devlinjunker/train-robber/pull/98), [#99](https://github.com/devlinjunker/train-robber/pull/99), [#105](https://github.com/devlinjunker/train-robber/pull/105), [#106](https://github.com/devlinjunker/train-robber/pull/106) | |

## Next: up to the life gate

| # | Step | Status | Waits on |
|---|---|---|---|
| 10f | **A longer line** (added 2026-12-16): lengthen the open line and start near its middle, so riding back to find the next train doesn't hit the west edge (today you start only 400–1,000 tiles in). Map settings and the generator only, so it can go alongside 10e | Not started | |
| 13 | **Combat test** (moved up 2026-12-16): one gun on the mail train, guards shoot back at high heat. It asks whether combat makes trains feel like different options | Plan only ([plan](https://claude.ai/artifact/DhjLUMZxAVzdAFBh1R1sx5)) | 10e |
| 13a | **A second line** (added 2026-12-16): a parallel eastbound line with its own towns and an offset timetable, so instead of waiting ~2.5 minutes for the next train you can ride over to the other line. The map gets wider (map width and the gap between lines are settings to playtest; a 500–600 tile gap is a 35–45 s ride). Stretch heat comes with it, since fresh ground is always in reach. May move ahead of 13 if waiting for trains gets in the way of testing combat | Not started | 13 |
| 12 | **Bounty replaces wanted**. The law changes per bounty tier, and the tier sets how rich trains are, how many guards ride and the camp fee. It multiplies no loot | Plan only ([plan](https://claude.ai/artifact/92LwMDQ1LrJihgS37h31uy)) | 13a |
| 10a | Core towns: doctor, store (bandages) and station with the stage home. The stage takes you to the **hideout**: a simple screen where the stash is banked, your posters hang and you set out on the next expedition. Adds the bounty's town effects: prices and how fast you're recognised | Not started | 12 |
| 10b | Trip payout: rises with each robbery; repeat stretches are held back by stretch heat (13a) | Not started | 10a |
| 10c | Mail train variety, a light version of train types: the mail train in 3 setups, weighted spawning, special shipments and traits (was step 15), using the cars and guards we already have. The real train types (payroll, passenger, bank) come with Phases 3–5 | Plan only ([traits plan](https://claude.ai/artifact/4TsmoWkfMzkSgSwQ9hjL1N)) | 10b |
| 11 | **Core loop check** (a playtest, not a build). The core loop is nailed down when, over three expeditions on the `roguelite` preset, players usually ride on after a robbery instead of camping, rob at least three different stretches per expedition, use both lines, and go into a town on purpose at least once per expedition. After each robbery, also ask "what would you try next time?"; a loop worth replaying gets a concrete answer. If not, tune the numbers or add one later layer (10d) and check again | | 10c |
| 10d | Later layers, one at a time: telegraph wire home, 1-of-3 trip upgrades, cheaper town supplies, station tips, lie low ([Ideas](Ideas#expeditions-camps-and-towns)) | Only when a playtest asks | 11 |
| 14 | Shop tools in the town store: crowbar, dynamite, conductor's cap | Plan only ([plan](https://claude.ai/artifact/26MXeiHEfxUnTpbJyrXwoi)) | 7c, 10a |
| 16 | Pick an outlaw: 1 of 3 kits, ticket unlocks, 30% of a dead outlaw's stash to find | Plan only ([plan](https://claude.ai/artifact/2jbaFSUeinEx6LK6VafExR)) | 9, 14 |
| 17 | Gate prep: tests, presets and the gate experiments (0.2.6) | Not started | 16 |
| 18 | **The life gate.** Five outside players each play a life. Do they want to play another outlaw? Also compare two outlaw picks (16) on the same seed: did the pick lead to different decisions, and which would they choose next? | | 17 |

## After the life gate

The order of step 22 is set at the gate. The rest is a rough order.

| # | Step | Waits on |
|---|---|---|
| 19 | Decide the parked drafts: set pieces ([#70](https://github.com/devlinjunker/train-robber/pull/70), paused 2026-12-12: the results aren't right yet) and the boarding plan ([#71](https://github.com/devlinjunker/train-robber/pull/71), on #70) | 18 |
| 20 | Phase 3 plan and review, built on the combat test | 13, 18 |
| 21 | Phase 3: the military payroll train and full combat, and **the Phase 3 gate** | 20 |
| 22a | **Gang and hideout.** Banked money buys lasting hideout upgrades, recruits and contacts; trophies and the posters of fallen outlaws fill the hideout; each new outlaw is a gang member. Built so friends can join the gang when multiplayer comes | 18 |
| 22 | Held back, order set at the gate: finding trains (smoke on the horizon, whistles, telegraph poles), [riding between trains](https://claude.ai/artifact/SGRCpgGzu2Mc2QjWdve4ek), more set pieces, rarer loot, a view cone through windows | 18 |
| 23 | Network test: two players on one train. Watch what a player does when their friend is in trouble (pinned down, thrown off, caught) | 21, 22a |
| 24 | Graphics upgrade to live 3D | 23 |
| 25 | Land worth riding: biomes, hand-made set pieces, pacing along the line, camp spots that come from the land, and the first [map edges](Map-edges) | 24 |
| 26 | More in towns: a fence, an outfitter, rumours and timetables to buy | 14 |
| 27 | Phase 4: the passenger hold-up, and its gate | 21 |
| 28 | Phase 5: the bank train, and its gate (the prototype's last) | 27 |
| 29 | Regions down the line that change which trains run, and telling train types apart by sight | 25, 27, 28 |
| 31 | **Gate: choosing a train.** Is choosing between train types fun? | 29 |
| 32 | The daily day: a daily seed, a community line, a share card, with replays and logs that handle long runs. Everyone starts the daily at the same bounty. And **its gate**: do people come back tomorrow, and bring friends? | 10 |
| 33 | Full online multiplayer | 23 |
| 34 | Shared world online: your gang shares one day and camp | 33 |
| 35 | Cargo and tycoon trains, the later trains, deeper progression | Order not set |

## Why this order

- **Finish the open PRs first,** because the life stack and everything after it build on them.
- **Renderer prep straight after the life stack,** so new features land in organised places. Its biggest steps touch the same code as 8–10, so they wait for those to merge. Pixi stays; this only makes a later switch possible.
- **A longer line alongside it,** because hitting the west edge while riding back for a train gets in the way of every playtest, and it doesn't touch the client.
- **The combat test next,** to see whether gunfights make trains feel like different options before building more around them. Full Phase 3 builds on what it shows.
- **Then the second line,** which goes at the wait between trains: you get a choice instead of a 2.5-minute wait. Its drawing lands after the renderer prep. Stretch heat comes with it, because once fresh ground is a short ride away, repeating a stretch should cost you rather than fresh ground paying a bonus.
- **The bounty comes before towns and train variety,** because it shapes how trains, prices and the law work on every expedition. Building those first would mean redoing them.
- **Then towns, the trip payout and mail train variety.** Without them, camping after every train and looping back are the best play.
- **Shop tools and the outlaw pick come before the gate,** because they give you a reason to start another outlaw.
- **The gang and hideout come after the gate.** The gate first checks that one life is worth playing; a simple hideout screen (10a) is enough until then. Gang progression then gives a reason to play the next life, and it's the home that multiplayer friends join.
- **Anything that doesn't make a life more fun waits until after the gate.**
- **The network test follows Phase 3,** while combat is fresh. 3D comes before land worth riding, since that step is mostly art.

## Step notes

### The outlaw's life (steps 8–18)

- **Stakes** (8): loot from a train rides in your saddlebag. You make camp on a stopped horse, far enough off the line. A hard crash spills some loot, and being thrown off costs health. Reworked in [#72](https://github.com/devlinjunker/train-robber/pull/72): camp moves the saddlebag into a stash for $100 + $50 per wanted star and doesn't heal; holding C in any town takes the stage home, which banks and heals, standing in for the station until 10a. Maps with no towns (alpha-flats) still bank at camp, with no fee and no heal. Merged 2026-12-16; the supplies cost at most a quarter of the saddlebag, so camping always costs less than nightfall takes.
- **The roguelite life** (9): one outlaw with a seeded name and face. Dying ends the life and shows their wanted poster. Buying a ticket out of the territory in a town ends it alive. Merged 2026-12-16 with one $1,500 ticket and permadeath on by default; the three-tier tickets are still a setting.
- **The day clock** (10, [plan](https://claude.ai/artifact/NMP9nKuZKuQGi4WUniyBMi)): a day of daylight, then dusk with a richer, better-guarded last train, then nightfall with a short grace to make camp. Merged 2026-12-16: a night (camp, the stage home or nightfall) moves the trains on 10 minutes, so the ones you saw are gone in the morning.
- **Mail train variety** (10c): a light version of train types. Each mail train rolls one or two traits (express, night mail, double guard, locked doors, decoy prize car, heavy payroll chest) that you can read before you commit, weighted by bounty tier. It tests whether variety makes the next train tempting before any new train is built. The real types come later: the military payroll train (Phase 3), the passenger train (Phase 4) and the bank train (Phase 5), and regions (29) decide which run where.
- **Bounty** (12, moved ahead of 10a): a dollar bounty that rises as you bank. It's your score, the poster reward and the difficulty dial, and cash is a separate wallet. It multiplies no loot: it makes richer trains likelier, adds guards, raises prices and gets you recognised faster in town.
- **Gang and hideout** (22a): the stage home takes you to the hideout. Before the gate it's a simple screen; after it, banked money builds lasting upgrades and the gang that later outlaws (and multiplayer friends) belong to. Ideas: hideout upgrades, recruits, contacts, trophies, a part of a dead outlaw's stash recovered.
- **Shop tools** (14): tools are lost when the outlaw dies.
- **Pick an outlaw** (16): the tickets you've reached open new kits, traits and car layouts, never more power.
- **The life gate** (18): passes if players want to start another outlaw. It also sets the day length, the ticket prices and the bounty tiers.

**Questions about time.** Step 10 asks how long a day is and how many robberies fit before you must make camp. The life gate asks how many days make a good life.

### Phase 3: the military payroll train and combat (steps 13, 20 and 21)

There's no Phase 3 plan yet. It starts with a plan and a review, built on the combat test.

- **The military payroll train.** Soldiers as guards and a big payout. It favours fighting, but sneaking should still work.
- **Combat.** Aim and fire with the mouse, bullets that travel and can miss, and a close-range melee attack. Guards can shoot at you while you board at high heat.
- **Full guard AI,** built on the Phase 2 guards.
- **Health.** A real health bar, tried against a "downed" variant: you get about 6 s to recover before you lose your loot.

**Gate:** combat feels good, and the two health models have been compared. **Open questions:** ammo limits, knocking guards out as well as killing them, healing items as loot (the expedition rules sell bandages only in town), and keeping sneaking workable.

### Phases 4 and 5 (steps 27 and 28)

- **The passenger hold-up.** Reading passengers by sight, an inspect action, and armed passengers. Gate: judging passengers is a decision, not a chore.
- **The bank train.** Cracking the vault while guards interrupt. Gate: the minigame holds up under time pressure, and each train favours a different playstyle.

### Generated maps

The October world design is on [A day on the line](Archived-A-day-on-the-line) (archived). The old G numbers map onto the steps above: day clock (10), finding trains (22), land worth riding (25), more in towns (26), regions (29), the daily day (32) and shared world (34). The second line (13a) is the first step past a single line; landmarks, trains both ways and forks in the line are still on [Ideas](Ideas).

### Multiplayer and 3D (steps 23, 24, 33 and 34)

- **Network test:** two players on one train over a simple server, with no lobby. What's in place and the open questions are on [Multiplayer](Multiplayer).
- **3D:** the [art plan](https://claude.ai/code/artifact/eeb02aaf-38e7-4bab-ab38-40892d4bad4a) recommends a live 3D world (three.js) with the HUD kept in Pixi. Its questions A1–A6 need a review first. Only the drawing changes, so it ends with a check that shots and cover still read clearly.

## Not scheduled

- [Ideas](Ideas): every idea with its rank, and the ones we decided against
- [Archive](Archive): [Progression and replayability](Archived-Progression-and-replayability) and older pages, kept for their ideas
- [Map edges](Map-edges), including Pinkertons, who come with or after Phase 3 combat

The repo has the full detail: [requirements](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md), [technical design](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md) and [phase plans](https://github.com/devlinjunker/train-robber/tree/main/docs/plans). Versions follow `0.<phase>.<milestone>`: the gate prep is 0.2.6, and Phase 3 starts at 0.3.x.

## Done

| # | Step | PRs |
|---|---|---|
| 1 | Phase 1: riding and boarding; gate passed | |
| 2 | Phase 2 M1–M4: countdown and heat, mail train and loot, guards and boost, extraction | [#16](https://github.com/devlinjunker/train-robber/pull/16), [#17](https://github.com/devlinjunker/train-robber/pull/17), [#28](https://github.com/devlinjunker/train-robber/pull/28), [#29](https://github.com/devlinjunker/train-robber/pull/29) |
| 3 | Sneaking: crouch and cover, platforms and ledges, roofs | [#33](https://github.com/devlinjunker/train-robber/pull/33), [#35](https://github.com/devlinjunker/train-robber/pull/35), [#36](https://github.com/devlinjunker/train-robber/pull/36) |
| 4 | G0–G5: generator, map checks, the open line, chunks, streaming, performance | [#31](https://github.com/devlinjunker/train-robber/pull/31), [#34](https://github.com/devlinjunker/train-robber/pull/34), [#38](https://github.com/devlinjunker/train-robber/pull/38), [#40](https://github.com/devlinjunker/train-robber/pull/40), [#42](https://github.com/devlinjunker/train-robber/pull/42) |
| 5 | M5: wanted level, saving and score; one health bar per day | [#46](https://github.com/devlinjunker/train-robber/pull/46), [#45](https://github.com/devlinjunker/train-robber/pull/45) |
| 6 | M6a: the Playtests page | [#55](https://github.com/devlinjunker/train-robber/pull/55) |
| 7a | The whistled horse no longer gets stuck | [#62](https://github.com/devlinjunker/train-robber/pull/62) |
| 7b | M6b: heat drives guards and wanted | [#58](https://github.com/devlinjunker/train-robber/pull/58) |
| 7c | Core loop: prizes in guarded cars (slow, loud, heavy), mouse-aimed distraction rocks, roof hatches on half the prize cars, loot at risk, a heard whistle, guards no faster than you outside, and a peek into the next car | [#68](https://github.com/devlinjunker/train-robber/pull/68) |
| 7q | Town limits and the law sweep: trains slow in town, lawmen wait on the platform and walk the train (one from the caboose at high heat), witnesses, a quiet window after each train, outskirts with roads, solid buildings, 5-car trains | [#92](https://github.com/devlinjunker/train-robber/pull/92), [design](https://claude.ai/artifact/8q5TCkUaCFnf76r4rW787Y) |
| 7o | Guards search where they lost you: the last spot first, then doorways, the gap between cars and behind crates; also where a distraction rock lands | [#90](https://github.com/devlinjunker/train-robber/pull/90) |
| 7d | Guards walk between cars | [#51](https://github.com/devlinjunker/train-robber/pull/51) |
| 7e | Fall test setup (rock-cut map) | [#61](https://github.com/devlinjunker/train-robber/pull/61) |
| 7f | G6: towns and timetables | [#47](https://github.com/devlinjunker/train-robber/pull/47) |
| 7g | G10a: named stretches on the open line | [#69](https://github.com/devlinjunker/train-robber/pull/69) |
| 7i | Playtest defaults: filters in the URL, all-mail trains on alpha-flats, 6-car trains | [#80](https://github.com/devlinjunker/train-robber/pull/80) |
| 7j | Open line stutter fix | [#83](https://github.com/devlinjunker/train-robber/pull/83) |
| 7k | Jagged ground strip fix | [#84](https://github.com/devlinjunker/train-robber/pull/84) |
| 7l | What a good mount cost is readable; 30% spill by default | [#81](https://github.com/devlinjunker/train-robber/pull/81) |
| 7m | A roof fall costs all the loot | [#87](https://github.com/devlinjunker/train-robber/pull/87) |
| 7n | Old loop maps dropped: alpha-flats, rock-cut and the line stay | [#88](https://github.com/devlinjunker/train-robber/pull/88) |
| 7p | Warning when a train is about to come into view | [#91](https://github.com/devlinjunker/train-robber/pull/91) |
| 7r | The horse shies from rocks and rock crashes cost 1–5 health, so most damage comes from the train | [#104](https://github.com/devlinjunker/train-robber/pull/104) |
| 8 | Stakes: loot rides in a saddlebag; camp off the line stashes it for supplies (at most a quarter of the saddlebag) and doesn't heal; the stage home from a town banks and heals; crash spill; guard throw-offs cost 35% health | [#72](https://github.com/devlinjunker/train-robber/pull/72) |
| 9 | Roguelite life: permadeath (the default), one $1,500 ticket out bought in town, wanted posters and the poster wall, a reload keeps the day and stash; rocks can't kill you | [#73](https://github.com/devlinjunker/train-robber/pull/73) |
| 7s | Quieter ways aboard (issue #60): land on the caboose's rear platform or one side ladder per train (perfect zone only), cabooses common early in a life, a guard sometimes in the caboose, safe more than 30% up a ladder, and a peek at the guards through the side door you ride beside. Pulled forward from the parked list (was step 19) | [#65](https://github.com/devlinjunker/train-robber/pull/65) |
| 7t | The before-release list: every debug key, URL option, preset and playtest tool, with what happens to it before release | [#100](https://github.com/devlinjunker/train-robber/pull/100) |
| 10 | The day clock: dusk and the last train, nightfall (half the saddlebag lost if you haven't camped, no healing), and a night moves the trains on so a new set is on the line in the morning | [#74](https://github.com/devlinjunker/train-robber/pull/74) |

**Big changes of direction**

- **2026-12-16:** renderer prep (10e) and a longer line (10f) added after the life stack; the combat test (13) moved ahead of the bounty and towns; a second, parallel line with a wider map and stretch heat (13a) added after it. The trip payout now rises with every robbery, and repeating a stretch is penalised by stretch heat instead of fresh stretches earning the bonus.
- **2026-12-12:** a life became a run of expeditions ([camping and looping doc](https://claude.ai/artifact/Sgs7uVNYoNAWDRGX31uTD8)). The bounty moved ahead of towns; train traits moved from step 15 into 10c; gang and hideout added as 22a; Stakes 2 (step 11) moved to [Ideas](Ideas); the combat test and later layers moved after the core loop; the G series folded into the steps, with landmarks, trains both ways and forks moved to Ideas.
- **2026-11-12:** the game became a roguelite, and the life gate replaced the Phase 2 gate ([design and build order review](https://claude.ai/artifact/AVUuNMEaWwgEJfWV6v42pg)).
