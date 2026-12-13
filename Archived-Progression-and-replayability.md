> **Archived 2026-12-12.** Written in October 2026, before the game became a roguelite built around expeditions. It's kept for its ideas and reasoning, not as the plan. The current plan is the [Roadmap](Roadmap), and unscheduled ideas are on [Ideas](Ideas); where this page differs, those win. Other archived pages: [Archive](Archive).

# Progression and reasons to return

Working exploration, October 2026. This document collects the earlier progression proposal and the subsequent discussion about why someone would return on another real-world day or start a new character. Ideas and examples here are **proposals to playtest**, not scheduled features or new decisions. The [requirements](https://github.com/devlinjunker/train-robber/blob/main/docs/requirements.md) and [technical design](https://github.com/devlinjunker/train-robber/blob/main/docs/technical-design.md) remain the sources of truth for decided behavior; the [Roadmap](Roadmap) keeps the build order.

The earlier [progression and reasons to keep playing proposal](https://claude.ai/code/artifact/3f07eb5c-ed70-4843-aff0-b629edc4f361) contains the original catalog and historical context. Some of its assumptions predate the current day-on-the-line design. [Ideas](Ideas) indexes unscheduled ideas; this document does not schedule them.

For when to revisit each idea, its dependencies and the questions to ask, see [Progression and replayability: roadmap review](Archived-Progression-review-by-roadmap). That review does not change the roadmap or schedule the proposals.

The smallest proposed career loop—one persistent ambition, a legible world response and one quick between-day choice—is detailed in the review's [Career return loop](Archived-Progression-review-by-roadmap#career-return-loop-ambition-world-response-and-a-choice) section.

## Current leanings

Devlin's working leanings as of 2026-10-28. They guide what to try first; they are not decisions, and playtests can overturn any of them.

- **Structure: open, leaning roguelite.** A career is a run of days on the line, with permadeath and a standard setback both kept as variants. A player could also choose a permadeath career when starting one, like Minecraft's hardcore mode, rather than permadeath being the only rule.
- **Improvising on the train is the main draw (2026-10-29).** Planning stays small and optional: a quick choice of which train and how to get on, never a required prep phase. Friends mostly want to get to the action, so ideas that create surprises and choices aboard (guard reactions, plans going wrong, the loot bag, Pinkertons, decoy cars) come before planning tools (leads, timetables, a spyglass).
- **Why people return, in order:** first, a trick or situation to handle better next time, mostly on the train itself ("next time I'll throw the bag to you", "next time I'll smoke the car before they turn"); second, friends, who add more interesting dynamics but are not enough on their own to bring people back; third, a different outlaw to try.
- **Options before numbers.** Progression should open new plans (tools, information, routes) before it adds stats.
- **Variety comes from situations and verbs, not random rolls.** A prize left behind, a train slowing at a bend or a locked car does more for replay than a random boon.
- **The world reacts.** Wanted, guard escalation and pursuits such as the Pinkertons should be readable and escapable, and both quiet and loud play need a way forward.
- **Goals invite rather than dictate.** Objectives and achievements encourage trying stealth, shooting, blasting or unlocking, but are not the main reason to play.

## The question

A successful train robbery should feel complete, but it should also leave the player with something they are excited to try:

> "We barely got away with the payroll. Next time let's try to take the whole vault without firing a shot."

The hoped-for high is **a daring plan coming together, or a memorable recovery when it goes wrong**. The player understands what happened, feels their own decisions mattered, and can imagine a different or more ambitious plan. With friends, the stories and the desire to try another plan together are part of the reason to return.

Streaks, scores, objectives, unlocks and rewards can support this feeling; they cannot substitute for it. A reminder or an unfinished progress bar is not the same as wanting to play again.

Three questions still organize the design:

| Question | Timescale | What might answer it |
| --- | --- | --- |
| Why this robbery? | Minutes | A tempting prize, a visible opportunity, risk and a plan |
| What do I do next? | A session or several in-game days | Spend or use what I found, follow a lead, adapt to consequences, try a different method |
| Why come back tomorrow or start again? | Real-world days and new careers | A story to share, an idea to try, a more ambitious goal, a different outlaw or a plan with friends |

These are hypotheses, not guarantees. A player may enjoy a completed career and be done; the goal is to make another career genuinely appealing, not to make completion feel impossible.

## Design principles

- **Skill remains central.** Riding, boarding, judging risks, looting and escaping should matter throughout a career. The original proposal suggested testing a rough 15-20% cap on individual stat changes; it is a guardrail, not a decided rule.
- **Options before numbers.** A key, a distraction or a new way to extract can make a job feel different. Small stat improvements can still feel good, but should not be the only source of progression.
- **Make possibilities visible and understandable.** A locked car, an open vault with gold left behind, or a train slowing at a bend can make the player think of another approach. Players need to understand enough of the rules to form and execute a plan.
- **Make room for improvisation.** Plans should sometimes go wrong while leaving players meaningful choices. A partial success or an escape with a story can be fun; arbitrary, unreadable punishment is not.
- **Keep choices optional and quick.** The player can linger over planning, but a quick retry and short runs should survive. Avoid mandatory chores between robberies or days.
- **Keep every train approachable.** Characters and gear can favor a method without making a particular character mandatory or eliminating other approaches.
- **Streaks are doubtful (2026-10-30).** They mostly reward the most dedicated players, so they are an open question rather than a planned feature.
- **Do not punish absence.** A missed real-world day should not erase a player's lead or make a streak feel like a failed obligation.
- **Test, don't presume.** A roguelite, standard career, character roster, progression and multiplayer rules are still design questions.

## Earlier ideas, reviewed one by one

The test for each idea is not merely "does it add content?" but **can it produce an exciting moment, an idea for another attempt, or enthusiasm for a different outlaw?** These assessments are working recommendations, not decisions, priorities or proof that an idea will work.

### Robbery and career ideas from the discussion

| Idea | How it fits and what to watch |
| --- | --- |
| Several tempting opportunities on one train | **Strong fit.** A visible prize or route left behind can inspire another plan. Avoid making a normal successful escape feel like failure because everything could not be collected. |
| Distinct train types and their favored verbs | **Strong fit.** Different targets change what players plan and practice. Keep other approaches viable and make each train fun repeatedly, not only the first time. |
| A career that moves from scrappy jobs to ambitious heists | **Strong fit.** Later play should involve new choices and coordination, not only larger numbers. Test whether those choices emerge naturally rather than forcing a linear story. |
| Character starting identities plus customization | **Strong fit.** A recognizable tool and weakness can make a new outlaw appealing, while later finds make two careers diverge. No character should be required for a train or gang. |
| Tools that combine with terrain and each other | **Strong fit.** Keys, a slow bend and a loot pickup can create a plan players feel they invented. The interactions must be consistent, legible and actually supported. |
| Small stat upgrades | **Supporting idea.** They can make investment satisfying or soften an edge, but alone rarely create a new story. Keep riding and robbery skill important. |
| Camp offers arising from events and contacts | **Promising.** A choice connected to the day's robbery gives players something to look forward to. Avoid a mandatory nightly menu of routine bonuses. |
| Random one-of-three boons | **Worth comparing.** They may make careers diverge quickly, but weak or repetitive rolls can become chores; compare event-linked and freely chosen alternatives. |
| Stacking build tags | **Defer until tested.** Direct interactions are easier to relate to the fiction; tags may help communicate synergies later, but matching labels alone is not a compelling plan. |
| Devil's deals with a cost and a reward | **Promising when legible.** A risky offer can prompt an unusual plan; avoid deals that simply disable a favorite mechanic without a fun alternative. |
| Rumours, timetables and leads | **Strong supporting idea.** They give the player a concrete target to anticipate. Information should affect a real choice, not just point at the next mandatory job. |
| Player-chosen career ambitions and a major score | **Strong candidate.** An optional climax gives preparation a purpose and a satisfying ending. It must pay off in a distinctive robbery, not only a bigger payout. |
| Retirement and career records | **Supporting idea.** A wanted poster and a chosen ending celebrate a story and make space for the next one. They do not create the next story on their own. |
| New starting circumstances and legacy | **Promising.** A different initial tool, contact or complication can spark a new career. Prefer new options to permanent power, and do not lock basic fun behind repeated resets. |
| Permadeath | **Open test.** It can heighten risk and make an outlaw's story matter, but the loss may discourage another attempt, particularly with friends. It is not itself a source of variety. |
| A standard career with setbacks | **Open comparison.** Keeping the outlaw can preserve momentum, but extraction and failure still need stakes. Compare directly with permadeath rather than deciding by label. |
| The world reacting to the gang | **Strong candidate.** Changed security, a pursuit or a contact can turn yesterday's choice into tomorrow's problem or opportunity. Responses need warnings and ways to recover. |
| Wanted payout multiplier | **Useful experiment, weaker fiction.** It makes risk measurable, but a richer target, pursuit or exclusive lead may be more memorable. Test rather than assuming either version works. |
| Pinkerton chase | **Strong candidate.** It turns consequences into a ride and a possible escape story. Test whether pursuit is exciting, readable and avoidable rather than a recurring tax. |
| Shared gang progress and a hideout | **Supporting social hook.** A place and shared goal can make a group feel invested. Settle ownership and participation for absent or newer friends; do not assume a fixed hub fits the moving line. |
| Daily scenario with several approaches | **Strong demo candidate.** A complete shared situation can produce stories and comparisons. A new seed alone is not enough if the decision stays the same. |
| A multi-day lead or three-part score | **Conditional fit.** It can create anticipation, but it does not replace a fun robbery and should not expire when a player misses a real-world day. Preserve fair daily comparisons. |
| Friends' results and stories | **Promising.** Seeing another approach can spark "how did you do that?" Keep shared daily comparisons fair and do not introduce ghost riders, which were declined. |

### Progression catalog from the earlier proposal

| Idea | How it fits and what to watch |
| --- | --- |
| Goals, objectives and achievements | **Good supporting idea.** Encourage players to try stealth, shooting, vault blasting, unlocking and other approaches they might otherwise miss. They can spark a new plan and recognize experimentation, but should not become the main reason to play or a mandatory checklist. See [Goals, objectives and achievements](#goals-objectives-and-achievements). |
| Style score | **Supporting mastery.** Reward clean execution if it feels good, but a multiplier alone does not produce a new heist or story. |
| Hot-loot bonus | **Worth testing.** Greater reward at high heat can create a push-your-luck moment; it should not make deliberately farming heat the obvious play. |
| Named jackpot | **Strong situational hook.** A known prize can invite a plan before boarding; keep other loot and approaches worthwhile. |
| Item collections | **Weaker fit for the core high.** They can add longer-term curiosity, but completing a set is not a substitute for interesting decisions on a train. |
| Outfitter and purchases | **Supporting system.** Spending the bank matters when a purchase enables a plan or meaningful tradeoff, not just another stat increment. |
| Wanted as a risk dial | **Promising if it changes play.** Allow recovery and make the consequences readable; compare direct rewards with opportunities and responses in the world. |
| Job board and twists | **Promising with adaptation.** Offered jobs can frame choices, but should fit real trains and the day clock on the line. Twists need to change a plan rather than just add a penalty. |
| Medals and personal bests | **Useful for mastery-minded players.** They give a clean reason to improve, but should not be the only return hook. |
| Daily seed | **Useful infrastructure, not a hook by itself.** Shared conditions make comparison possible; the scenario still needs a compelling choice and a memorable outcome. |
| Progressive train unlocks | **Uncertain.** Discovering a new target can excite, but withholding too much variety makes new careers feel like starting over. Test against having trains available earlier. |
| Reputation, bounty and hunters | **Strong when reactive.** They can give a career identity and produce encounters; a title or counter alone is less compelling. |
| Hideout and rooms | **Supporting expression and gang investment.** Trophies and facilities can make progress tangible; consider how a hub fits a gang moving down an endless line. |
| Bounded career with carry-over | **Worth testing.** An ending and a fresh start can frame a story, provided starting again offers a different proposition and not merely lost progress. |
| Territory and regions | **Promising variety.** Different routes, trains and terrain can invite different plans; new scenery alone will not sustain replay. |

## How a career can change

The current world design nests a train robbery inside a roughly 12-minute day, and days inside a career. These time scales and their tuning remain subject to playtests. An early, middle and late career should pose different questions, not just add guards or bigger payouts.

| Stage | Player's question | Example |
| --- | --- | --- |
| Starting out | Can I pull this off and get away? | Improvise a small robbery, learn to read the train and terrain, make a modest score matter. |
| Building a name | Which opportunity fits our crew, and what will we risk? | Choose leads, equip tools, develop contacts and respond to wanted attention. |
| Going out in style | Can we pull off the job we have prepared for? | Combine information, tools and a crew plan against a major target. |

An established outlaw should not merely rob the same mail train faster. They might deliberately intercept a payroll train at a slow bend, steal a key for a later target, organize a loot pickup or attempt a vault while the law is looking for them.

### A destination and a satisfying ending

An endless line need not mean an aimless career. A player could choose an optional **ambition** such as a legendary vault, surviving a major pursuit, or robbing a railroad magnate's private train. Preparation could use existing verbs: obtain a timetable, find a key, learn the route, choose an interception point and make the attempt.

Afterward, let the outlaw retire with a record of the career or continue riding. An ending gives the player something to complete; different ambitions, tools, choices and starting circumstances can give them a reason to begin another career.

The earlier proposal included a fixed eight-job career experiment. That is a useful controlled test, not necessarily the final shape. A test must say whether a job means **one train** or **one day**; the current world design distinguishes the two.

## Roguelite, standard or both?

The earlier proposal recommended a light roguelite career: build an outlaw over several days, use finds and camp choices to develop a build, and end the career on death with some carry-over. A pure roguelike would need much more decision-changing variety than the game currently has.

The discussion favors testing that direction seriously, but does not settle death rules. The current requirements keep permadeath and a standard setback as configurable variants. Compare them:

- **Permadeath:** ending the outlaw creates tension and a reason to start fresh, but can make a long investment or a friend's mistake feel costly.
- **Standard setback:** losing the day's unbanked loot, and perhaps another cost, can preserve momentum, but needs enough stakes to make extraction and preparation matter.

Neither death nor resetting creates variety by itself. A new career needs a different starting proposition, developing build, world and/or ambition. For multiplayer, test what happens to one player who fails while friends continue; do not assume everyone must lose a character together.

## Building an outlaw

### Characters as starting points

The earlier character ideas are starting concepts, not final classes or balanced designs:

| Character | Starting identity and possible signature tool | Possible tradeoff |
| --- | --- | --- |
| Ghost | Quiet movement and search; a lockpick opens suitable locks silently | Less resilient or less effective in a fight |
| Gunslinger | Combat and a suppressive burst | Gunfire is loud and draws attention |
| Rider | Reaching trains and extracting; a lasso or other riding tool | Less carrying capacity |
| Demolitionist | Opening secured targets with dynamite | Noise, heat or slower movement |
| Talker | Reading passengers and bluffing or conducting hold-ups | Weaker in a fight |

Players should be able to customize these starting points through gear, finds, contacts and career choices. A Rider could specialize in heavy-loot recovery or become an expert at quiet boarding. A Ghost could choose a louder backup plan. Everyone should retain useful ways to participate on every train.

A character should be fun immediately. Do not make a new outlaw re-earn essential controls, conveniences or a lengthy tutorial. A player might start a Rider because their Ghost kept leaving heavy loot behind: a new character is then a new answer to a problem they care about, not a weaker copy of the last one.

### Finds, purchases and combinations

Outfitters, towns and loot can offer horse upgrades, gear, weapons, information and tools. Examples from the original proposal include saddlebags, quiet boots, a spyglass, a timetable, a crowbar, conductor's keys, dynamite and a lasso. Whether found gear persists after extraction remains open.

An exciting build can come from several understandable effects working together:

1. Find conductor's keys to enter appropriate locked cars quietly.
2. Obtain a tip about where a payroll train slows down.
3. Bring a way to move heavy loot off the train, with a friend ready to recover it.

The crew can now attempt a job differently, not just perform the old job with higher numbers. None of these example mechanics is assumed to be built or finally specified.

The earlier proposal suggested a choice of one of three boons at camp, optional deals with costs, and stacking tags such as quiet, fast, loud and greedy. Camp is a natural point to try choices, but a nightly menu of small stat increases could become routine. Offers might instead represent a contact, discovery or preparation arising from play. Prototype a few interactions directly before deciding whether tag thresholds make builds clearer or more fun.

### Legacy without starting from scratch

A retired or fallen outlaw might leave a wanted poster, a career record, trophies, cosmetics or a new starting circumstance. Examples of starting circumstances include a railway worker with a timetable contact but more company scrutiny, a fugitive with a good horse and existing attention, or a safecracker with a tool but little money.

Prefer new options and stories over permanent power inflation. Exactly what carries over, how it is earned, and how much is available from the beginning remain open. There should be compelling starting choices before a player has completed several careers.

## A world that responds

Wanted level should create understandable choices, not merely punish success. The earlier proposal's experiment offered higher payout per wanted level and a way to pay it down. An alternative is to make consequences and opportunities tangible:

- A railroad changes schedules, uses decoy cars or increases security after repeated robberies.
- Loud violence brings a posse; a different pattern of robberies might attract an investigation.
- A notorious gang hears about richer, more dangerous targets or receives a lead from an outlaw contact.
- A distinctive prize needs a special buyer, creating a choice between a quick sale and a bigger opportunity.

An automatic payout multiplier may still be worth testing if players need a clearer reason to accept danger. Responses should be telegraphed and escapable: lie low, pay for help, move on or deliberately meet the challenge. Do not counter a preferred playstyle so aggressively that players feel punished for choosing it.

The original guard proposal starts guards non-lethal, escalates after violence, and explores heat, witnessed actions and seeded guard temperaments. Cues must make likely reactions readable. Quiet and loud play both need ways forward, including a way for wanted attention to decrease.

**Pinkerton pursuit** is a particularly promising test: at high heat, riders might leave a horse car and chase an escaping outlaw. Breaking sight, using mud or rocks, and choosing a route would turn the response into riding gameplay. Trigger, number and speed of pursuers, how they lose sight, costs of being caught and whether they split between players are all open playtest questions.

## Moments that make a player want another attempt

These are scenario ideas, not promises that the necessary mechanics exist. The common shape is a visible opportunity, more than one plausible response, and an outcome players can understand and retell.

| Situation | Immediate choice and fit | Possible next-time thought |
| --- | --- | --- |
| A friend is pinned down on the moving train | **Strong social moment:** escape, draw guards away, board to help or create an escape route. Make the danger and rescue window readable; do not require a friend to rescue every downed player. | "Let's have a backup plan if someone gets stuck." |
| A valuable car is locked and the conductor has the key elsewhere | **Strong planning hook:** search, use another tool or leave it. Make the clue and alternatives discoverable, and allow time for a useful decision. | "Find the conductor before we reach the vault." |
| A heavy bag is dropped after a player is knocked off | **Strong riding choice:** keep the haul already secured or risk a ride back. The bag must be recoverable and the danger communicated. | "Keep them busy; I can get the bag." |
| Loot is stranded on the wrong side of a guarded train | **Strong coordination:** draw guards away, move through the train or arrange a pickup. Avoid trapping a solo player with no plausible escape. | "Let's split up before we open that car." |
| A train slows for a bend or grade | **Strong terrain hook:** board, move loot or escape during the opening. The slowdown must be visible and long enough for a deliberate response. | "Let's intercept it at the bend." |
| A distraction draws guards toward one end of a car | **Strong interaction:** exploit another route or adapt if the plan fails. Guard reactions need consistent, readable rules. | "You draw them forward; I'll use the roof." |
| A quiet plan is discovered | **Strong improvisation:** escape, rescue a friend or switch to a louder plan. Detection should not make a whole quiet career irrecoverable. | "What should our fallback be?" |
| A player can bluff or disguise their way inside | **Promising new verb:** open a route for friends or retreat if discovered. It needs cues and counterplay, not an unexplained pass/fail roll. | "I'll get inside first, then signal you." |
| A more valuable train appears while the gang carries loot | **Promising risk choice:** bank the current haul or risk it on a new target. Players need enough notice and a realistic chance to act within the day clock. | "Should we have gone for it?" |
| The vault is open but there is more gold than the crew can carry | **Strong next-plan hook:** leave with a safe share or improvise a pickup before town. A useful extraction method must actually be possible. | "Next time bring a rider to recover the bags." |
| A peaceful passenger robbery turns dangerous | **Promising adaptation:** leave with a modest haul or handle an alarm. The warning signs and available responses should be clear. | "Let's try a different approach on that train." |
| Different tools open the same secured car | **Strong character hook:** choose a lockpick, key or explosive with distinct tradeoffs. Avoid making one tool an objectively better answer in every situation. | "We've blown it open; let's try it quietly." |

Players should sometimes leave something behind without feeling that the game cheated them. The situation must also allow the plan they imagine to work when its conditions are met.

### Mechanics behind the most scenarios

The thrown or dropped loot bag below is an optional, open question (2026-10-30). It is not a reason to play on its own; it may help players who keep hitting the weight limit.

Two mechanics, neither on the [Roadmap](Roadmap) yet, sit behind several of the scenarios above. That makes them the best candidates to propose first.

| Mechanic | Scenarios it enables | Where to propose it |
| --- | --- | --- |
| A loot bag that can be dropped or thrown off the train and picked up by a rider | A heavy bag dropped after a player is knocked off; loot stranded on the wrong side of a guarded train; more vault gold than the crew can carry; a Rider who specializes in recovery | Phase 3 plan review ([roadmap step 12](Archived-Progression-review-by-roadmap#12-phase-3-plan-and-review)), so the payroll train can test it (Devlin, 2026-10-28) |
| A locked car opened by a key held elsewhere, or by another tool | A valuable car locked with the conductor's key elsewhere; different tools opening the same secured car; Ghost and Demolitionist identities | No step yet; the bank train (step 25) is the natural review point |

## Bigger ideas: a hard goal, varied boarding, and jail (2026-10-29)

Devlin's feedback on a long idea list: most items added content or work for a basic mechanic rather than a reason to come back, and boarding is one-track. These three ideas aim at that. None is decided. Effort is measured against what the [Roadmap](Roadmap) already plans:

- **Small:** mostly reuses planned pieces and config; it fits inside an existing step.
- **Medium:** a new verb or system built from existing pieces, roughly a milestone.
- **Large:** a new train type or major system, roughly a phase.

### A goal you can't beat the first time

Many games people love aren't beaten on the first try, so they come back to beat them. A career could end at a clear, hard target: rob the gold express (or the tycoon's private train) at the end of the line, then escape. Most first careers fail on the way, or at the final job. What carries over is mostly the player's own skill and knowledge of the line, as in Hades or Celeste, plus perhaps a starting option.

| Piece | Builds on | Extra effort |
| --- | --- | --- |
| A win condition and ending for a career | G11b careers | Small |
| Difficulty that rises down the line (more guards, wanted, tougher trains) | Wanted level (M5), regions (G13) | Small: mostly tuning |
| The final target train | The tycoon's private train, already planned after the prototype (step 32) | Large, but already planned; the extra is making it a finale |
| Knowing how far you got: a career record and best distance | Score and saves (M5), the daily's community line (G15) | Small |

Question to test at the career gate (step 23): does a visible final goal make a failed career feel like progress toward beating it?

### Many ways onto the train

Boarding from a horse is the only way on today. Each new entry point would open the robbery differently, so choosing how to board becomes part of the plan.

| Way on | What changes | Builds on | Extra effort |
| --- | --- | --- | --- |
| Jump from your horse | Today's boarding | Built | None |
| Drop onto the roof from a bridge, or a cliff over a tunnel | A quiet, timed entry with no horse to whistle back; you choose where to wait | Terrain height, roofs (built), set pieces in G10 | Small to Medium: bridges and cuts in the generator, and a drop verb reusing the landing meter |
| Sneak aboard while it stops at a water tower | Trains stop mid-line, giving a slow, risky window | Towns and timetables (G6), slow spots (G10) | Medium: trains that stop and restart, and a stop on the timetable |
| Buy a ticket in town and ride as a passenger, then rob it from the inside | Starts the robbery already aboard and unsuspected; getting off becomes the hard part | Towns (G6, G12), passenger cars (Phase 4), guard sight (built) | Medium to Large: trains stopping at stations, and a "suspicion" state for a player in plain sight. Best tested with Phase 4 |
| Hide in a crate loaded at the station | Starts inside the freight car, hidden but boxed in | The cargo train (planned after the prototype) | Large: needs station loading and the cargo train |

The drop from a bridge and the water tower stop are the cheapest, and both make the land matter. They fit naturally in G10's set pieces and G6's timetables.

### Jail instead of game over

Getting caught could land the outlaw in jail, turning failure into a new situation instead of a restart. It does not need to be a separate game: the requirements already list a prison transport train, so jail can be a train robbery turned inside out.

| Way out | How it plays | Builds on | Extra effort |
| --- | --- | --- | --- |
| Pay bail | Lose most of the bank, keep the career | Bank (M5), careers (G11b) | Small: a choice on the summary screen |
| Wait it out | Lose several days; wanted may decay according to the rule selected at the M6 gate. Heat is per-robbery and does not persist to decay between days. | Day clock (G8), wanted decay (M6b) | Small |
| Escape the prison train from inside | Start aboard with no gear: pick a lock, sneak past guards, jump off | Train interiors, guards and sneaking (built), lockpick or key verb | Medium: a prison car layout, starting without gear, and a key or lockpick verb |
| The gang robs the prison train to free you | Friends ride up and rob the train you're on, while you work from inside | Full multiplayer (step 30), the prison train above | Medium on top of the solo escape |

What jail costs has to stay fair: it should feel like a setback with a story, not a punishment that ends the fun. The permadeath variant could skip jail entirely.

### Picks from the longer idea list

From a list of 55 "next time, let's try..." ideas, these are the ones that change a player's plan and cost Small to Medium on top of the Roadmap. Ideas already covered on this page (the thrown loot bag, Pinkertons, objectives, gang roles) aren't repeated.

| Idea | The "next time" thought | Builds on | Extra effort |
| --- | --- | --- | --- |
| Board where the train slows at a bend or grade | "Catch it at the slow spot" | Slow spots in G10 | Small: G10 plans them; the extra is a clear cue you can read from a distance |
| A log or barrier on the track that slows the train | "Make our own slow spot" | Train speed zones; trains that stop and restart (shared with the water tower stop) | Medium, mostly shared with the water tower stop |
| A distraction: throw a bottle or rock to pull guards away | "Pull them forward, loot the back" | Guard hearing and noise (built), Phase 3 guard AI | Small to Medium: a throw verb and a noise event |
| Smoke, or a broken lantern, to blind a car | "Cut their sight cones" | Sight cones (built), consumable finds | Small to Medium: a consumable that blocks sight in a car for a few seconds |
| A named prize you know about before boarding | "Go straight for the deed box" | Prize loot (built), rumours (G12) | Small: show the prize in a rumour or on the timetable |
| One robbery reveals the next target | "That letter mentioned a gold shipment" | Rumours and timetables (G12) | Small: a loot item that adds a rumour |
| Decoy and armoured cars | "Which car is real?" | Car layouts and train mix (built) | Small: a car type with guards and no loot, plus a tell an attentive player can spot |
| Fog that cuts sight both ways | "Use the fog to get close" | Guard sight range (built), seeded day conditions | Small in the game logic (a sight multiplier); Medium for the look in 3D |
| Choose your horse: fast, strong or steady | "Faster horse, fewer bags" | Horse handling and carry values, outfitter (G12) | Small: config differences picked at career start or in town |

Left out as too much work for what they add: uncoupling cars, taking the engine, disguises, night lighting, bounty hunters at camp and rival gangs. Left out as not changing a plan enough: medals, style score and collections.

## Random trouble on the train (2026-10-29)

Devlin: some trouble each robbery should come from the train, not only from the player's mistakes, so there is always something to improvise against. He suggested quick-time events to decide how each one turns out. None of this is decided.

A seeded event director drops one or two surprises into a robbery, each with a short, readable warning. There are two ways a player could answer them, worth comparing:

- **With normal moves (recommended default).** The trouble is a situation, and you answer it with what you already have: run, hide, shoot, throw, jump, go back for the bag. This keeps improvising in the player's hands and fits "variety comes from situations and verbs". Short timing moments appear only for physical actions, like the boarding landing meter does today: grabbing a rail on a bend, ducking a tunnel, catching a thrown bag, jumping a gap between cars.
- **With quick-time prompts that decide the outcome.** A prompt appears and success or failure decides what happens. It is quicker to read, but it tells the player what to do, so there is less to improvise, and in multiplayer the game must decide whose input counts.

| Event | Answered with normal moves | Timing moment (physical) |
| --- | --- | --- |
| The train lurches on a curve while you're on the roof or a platform | Get off the roof, or brace and keep going | Grab a rail, or fall and catch the train again |
| A tunnel or low bridge ahead while you're on the roof | Climb down in time | Duck, or be knocked off and hurt |
| A guard walks back early, or a sleeping guard wakes | Hide, run, or deal with him | None |
| A brakeman climbs onto the roof | Avoid him or get past | None |
| A car door jams | Find another way: the roof, the next car, a window | None |
| The bag is heavier than it looked | Drop something, or throw it to a rider | Catching a thrown bag |
| A passenger reaches for a hidden gun (Phase 4) | Take cover, talk, or fight | None |
| Your horse spooks while riding alongside | Steer back, or whistle again | None |

**In multiplayer**, trouble happens to whoever is nearest and is answered by whoever is there, solo or together. Timing moments belong to the one player doing the action, and the world never pauses. All inputs go through the game logic, so the server and replays stay in step.

**Effort:** most of these situations are Small to Medium, because they reuse guards, sight cones, roofs and the landing meter. A full quick-time system that decides outcomes, synced in multiplayer, is Medium.

**Switches to test it:** `events.enabled`, `events.perRobbery` (0, 1 or 2), and a variant group `events.response` with `moves` and `qte`, so both answers can be compared.

**Watch for:** each event needs a visible warning, and failing has to make a story, not just a penalty.

**When to revisit:** the Phase 3 plan (step 12), since most events involve guards; the roof, curve and tunnel events could be tried earlier with the sneaking roofs.

### Other ways to make players improvise

Quick-time events are one idea, not a decision. These alternatives make the train itself the problem to improvise against, and each one gives a "next time" thought. Effort is measured against the Roadmap, as above.

| Idea | What the player has to deal with | Why they come back | Builds on | Extra effort |
| --- | --- | --- | --- | --- |
| The train fights back during the robbery | After the first alarm, guards lock doors, move the strongbox to another car, or post a guard on the roof | "Next time, hit the strongbox before the alarm" | Heat drives guards (M6b), Phase 3 guard AI | Small to Medium |
| Shift change at a town | New guards board at the station, and the train changes partway through the robbery | "Get out before the next town" | Towns and the train clock (G6) | Small |
| Workers who walk the train | A conductor checking tickets, a brakeman on the roofs: not guards, but they raise the alarm if they see you | "Wait for the conductor to pass" | Guard patrols (built, including guards who walk between cars, #51; only non-guard workers are new) | Small |
| Your exit goes wrong | The horse arrives on the wrong side, the line crosses a river, or a posse waits at the bend, so you need another way off, such as jumping into the river from a bridge | "Jump at the river next time" | Physical horse (built), terrain and bridges (G10) | Small to Medium |
| Loot that causes trouble | A strongbox with a bell, marked bills the law can trace, a parcel that's heavier than it looked | "Leave the noisy one" | Loot (built) | Small |
| A second train passes the other way | A chance to jump across to a richer train mid-robbery | "We could have switched trains" | Two-way trains (G14a) | Medium |
| Scarcity | A few bullets, one smoke, a carry limit, so you can't solve everything the same way | "Save the smoke for the payroll car" | Carry limit (built), combat (Phase 3) | Small: mostly config |
| A lawman who remembers you | The guard or lawman who caught you comes back later in the career, tougher and with a grudge | "I'm getting him this time" | Careers (G11b), wanted level | Small to Medium |
| Show what you missed | After the robbery, the full manifest: the car you never opened, the gold left behind | "That car had the payroll" | Loot (built), summary screen (M5) | Small |
| A robbery recap | A short timeline of what happened, to retell and share | Friends compare stories | Run logs (built) | Small |

## Setbacks that make you want to do better

A good setback costs time and opportunity, not long-term progress. It should be readable (you can see why it happened), recoverable (there's a way back, often with a story), and scaled to the risk you chose. A harsh rule can be an opt-in variant, as permadeath is.

**Falling or being thrown off the train.** The day design already says being thrown off ends that train only (G8), and health lasts the whole day. Options, compared:

| Option | What you lose | How it feels | Switch |
| --- | --- | --- | --- |
| A. Ends that train (current plan) | The rest of this robbery; what's already banked is kept | Mild: try another train today | `outcomePolicy.thrownOff: endTrain` |
| B. Ends the day | Every train left today | Harsh for a 12-minute day: one slip costs a lot of play. Better as a hardcore variant | `endDay` |
| C. You drop what you carry beside the track (recommended) | The bag lands by the track. Ride back for it before guards or Pinkertons reach it, or leave it | Turns failure into a chase and a choice, and uses the proposed loot bag | `dropBag` |
| D. An injury that lasts the day | Health, and maybe speed or aim, for the rest of the day | The next train is riskier, so you play more carefully | Day health (built) |

Note (2026-10-30): the built behavior differs. A rock or roof fall costs failure damage and half the loot, you land on your horse, the run continues and the doors stay open; the fall-cost experiment (#59, #61) is still open. The recommendation stands as a proposal.

Recommendation: A plus C plus D. Being thrown off ends that train, your bag lands by the track to recover if you're quick, and the fall costs health that lasts the day. Ending the whole day (B) is a variant for players who want it harder.

**Other setbacks, and what each could cost:**

| What went wrong | Cost that pushes you to do better | Recoverable by |
| --- | --- | --- |
| Caught by guards | Jail (bail, wait it out, or escape the prison train) | Paying, waiting, or breaking out |
| The train reaches town with you aboard | A posse at the station, and a wanted roll | Getting off in time next time |
| Loud or violent robbery | Guards sharper on that line, Pinkertons at high heat | Lying low, or a quieter approach |
| Died | Ends the day; with permadeath on, ends the outlaw | A new day, or a new outlaw with a legend poster |
| Lost the horse | A long walk, or a whistle that takes longer | Stealing a horse, or the next town |

## Gang play

The goal is more than adding more guns to the same train. A gang can create stories by splitting tasks: scout, board, distract, loot, ride alongside, recover a bag or rescue a friend. Roles should be useful without being mandatory; everyone should have something engaging to do.

The earlier proposal explored a shared gang bank, hideout, reputation, session-sized goals, shared camp and friend stories. A small hideout or hub could give a group something to build together without turning the game into a general open-world frontier game. With the current endless-line plan, whether a hideout is a fixed location, travels with the gang, or is represented another way needs design.

Open multiplayer questions include:

- How to reward scouting, rescue and riding as well as carrying loot; test shared gang progress alongside individual recognition.
- Whether loot is shared evenly, kept by the carrier or configurable, and who owns shared equipment and upgrades.
- How newer friends participate in an established gang without losing agency or unintentionally changing their own career.
- How one person's failure, absence or character death affects the others.
- How trains, guards, space and extraction scale for larger gangs without simply making everything crowded.

The existing plan calls for a two-player network test after Phase 3 and full multiplayer later. Rival gangs and PvPvE extraction are separate possible directions, not prerequisites for cooperative play.

## The daily demo

The current plan is a free daily day with a common seed, a community line and a record that carries into the full game; owners can ride the daily with free friends under the planned access rules. Friends' choices on a result screen are a possibility; ghost riders were declined. The daily's exact format and attempt limits remain to be tested.

The demo should show the reason to return: a complete, exciting robbery with several legible approaches, a chance for plans to go wrong, and something worth discussing afterward. A different daily situation should change decisions, not merely reshuffle scenery. A result screen could report concrete outcomes such as an opened vault with gold left behind, and eventually show how friends approached the same opportunity. It should not present a single prescribed solution.

One exploratory idea is a short sequence of related opportunities:

| Opportunity | Example | Reason to return |
| --- | --- | --- |
| The lead | A mail robbery reveals evidence of a payroll shipment. | See the opportunity the robbery uncovered. |
| Preparation | Intercept a payroll train or pursue a safer lead. | Apply the information to a larger plan. |
| The score | Attempt the target with an opportunity shaped by an earlier choice. | See how the plan plays out, alone or with friends. |

This sequence is an experiment, not a decision to gate career progress by calendar days. Each daily should stand alone; a missed day should not erase a lead. If the daily has a fair shared leaderboard, keep the scored train and conditions comparable. A saved lead could be a separate follow-up or reward; if prior choices change a scored robbery, use a separate category or score rather than treating unequal conditions as identical.

The full game can offer the player's own evolving crew, choices and ambitions rather than requiring them to wait for the next daily scenario. A daily reminder or streak may help discovery, but is not the primary source of excitement.

## Earlier idea catalog

The original proposal grouped options by the question they answer. These remain possible experiments, not a commitment to build everything.

- **Why this robbery:** optional objectives, style scoring, a reward for hot loot, a visible named jackpot, and item collections. Objectives might ask for a registered letter, no alarm or a fast extraction; collections require persistent progress.
- **What next:** an outfitter, a wanted risk dial, a choice of jobs with twists, medals and personal bests, and a daily seed. In the current continuous world, job offers or rumours need to fit finding and choosing real trains rather than assuming a separate mission menu.
- **Where am I headed:** progressive access to trains, reputation and bounty, a hideout, a career structure, and territories or regions. Restricting trains behind reputation is an option to test, not a decision; avoid making early careers feel artificially thin.
- **Variety:** tools and boons, job twists, mid-run events such as rivals or a pursuit, train makeup and seeded terrain. Night, sandstorms, armored cars, short clocks and extra guards were proposed twists. Any modifier needs to change an understandable decision, not just add a number.

Alternative structures in the earlier exploration included arcade mastery, a cooperative heist hub, an open frontier, and extraction with at-risk gear and rival gangs. They can overlap. A broad open world and PvPvE introduce substantial scope and should not be assumed necessary to prove the train-robbery loop.

## Goals, objectives and achievements

Devlin's direction, 2026-10-28: goals, objectives and achievements are a good way to **encourage players to try different things**, even though they are not the main reason to play. A player might discover a new favorite approach because the game suggested it, then return because that approach was exciting or inspired a better plan.

Possible examples, once the relevant mechanics exist:

- **Stealth:** extract a valuable item without raising an alarm.
- **Shooting:** hold off guards while another gang member escapes, or complete a robbery after choosing to fight.
- **Blasting:** open a vault with dynamite and escape with part of its contents.
- **Unlocking:** find a key or use a lockpick to open a secured car.
- **Experimentation and teamwork:** recover a dropped bag, rescue a stranded friend, or try different approaches to the same target.

These can operate at different scales: an optional objective on a robbery or day suggests something to try now; a longer-term goal can suggest a character or gang plan; an achievement can recognize something memorable afterward. The exact categories, rewards and persistence are open. Multiplayer goals need to recognize supporting actions such as riding, distraction and rescue, not only the person who carries the prize.

Objectives should offer invitations, not dictate the only correct way to play. They should fit the opportunities and mechanics actually available, avoid repetitive busywork, and leave an ordinary successful robbery satisfying even when no objective is completed. Rewards can recognize a challenge or encourage experimentation, but should not make one approach mandatory or overwhelm the value of the robbery itself. If objectives affect a shared daily score, preserve comparable conditions or use separate categories.

Playtest objectives against the same robbery without them: do players voluntarily try a different method, enjoy the attempt, and get an idea for another plan? Also observe whether objectives distract from their own plans or make success feel incomplete. Include an objective to try stealth and another to try a louder approach where both are viable; compare what players actually do, not just whether they collect a reward.

## How to test the ideas

The current roadmap has robbery, day and career playtest gates. Build on those rather than assuming a progression layer can repair a repetitive core loop.

**Start with three of these (Devlin, 2026-10-28):** test 1 at the robbery gate (step 9), asking "what would you try next time?"; test 6 at the two-player network test (step 18), watching what players do when a friend is in trouble; and test 3 at the career gate (step 23). The [roadmap review](Archived-Progression-review-by-roadmap#priority-review-points) lists what to ask at each.

1. **Robbery and day:** Does finding, boarding, looting and escaping remain fun over repeated trains and days?
2. **Different characters:** Try two characters such as Ghost and Gunslinger on the same train and seed. Did they lead to different decisions? Which would the player choose next?
3. **An evolving build:** Across several days, offer a few distinct tools, a camp choice and a rumour. Compare with the same seed and opportunities without build choices. Do two careers with the same starting character develop differently?
4. **Consequences and opportunity:** Compare simple wanted-based difficulty with a visible response such as a pursuit or changed opportunity. Do players understand the response and voluntarily engage with it?
5. **Career and return:** Compare standard and permadeath consequences, and a career with a meaningful ambition or ending. After a successful session, can players name what they want to try next? Do they voluntarily return on another real-world day or start a different character?
6. **Gang stories:** Test a locked car, a recoverable dropped bag and a friend in trouble when their prerequisites exist. Do players propose and execute their own plans? Does the rider or rescuer feel as useful as the looter?
7. **Daily:** Compare a standalone score result with a concrete opportunity or follow-up. Does it inspire a plan or story, and do players come back without a streak or expiring lead forcing the issue?

The earlier experiments can still be tested separately where useful: E1 objectives and medals, E2 style and hot-loot scoring, E3 outfitter costs and upgrades, E4 wanted rewards and payoff, E5 job choices, and E6 a bounded career with carry-over. Their original phase and dependency estimates predate the current roadmap; revisit them rather than treating them as scheduled.

Useful observations include runs or days per session, voluntary returns, quit outcomes, chosen approaches and tools, time spent choosing, and completion with and without upgrades for the same player. A quick-retry rate is useful but does not measure returning tomorrow. Ask what players wanted to do next, why they returned or stopped, and whether they would pick a different character. Small playtest samples provide signals, not proof of long-term retention.

For reproducible experiments, keep persistent state separate from run state, record active settings and upgrades in replay headers, and retain the established no-save behavior for forced practice profiles. Config switches and presets can compare numerical deltas and variants, but new verbs, guard responses, pursuits and feedback require actual gameplay implementation and testing; they are not free merely because their parameters are configurable.

## Open decisions and other context

- Which combinations and situations most reliably create a story, a plan for next time and a voluntary return?
- Should camp choices be random, linked to the day's events, bought, or a mixture? How often should they appear?
- Which character differences are fixed and which emerge from a career? What, if anything, carries between careers?
- What should wanted, violence and guard temperament do, and how can players return to a quieter approach?
- Does a bounded career, an optional ambition, an endless career or a combination best support satisfying endings and replay?
- Which progress belongs to an individual versus a gang, and what happens when friends have different progress or schedules?
- How should the daily demonstrate varied plans while preserving fair comparison and access after missed days?

The earlier proposal also explores demo and full-game access, friend passes, train packs, cosmetics, hosting, platform options, and concerns about copying and AI-made content. These are separate business and legal questions, not conclusions of this design discussion. Their details and historical assumptions are in the earlier proposal; any legal, platform or commercial claims need current independent verification before use.
