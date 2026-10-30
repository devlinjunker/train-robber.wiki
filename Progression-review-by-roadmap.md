# Progression and replayability: roadmap review

Working review, 2026-10-28. This page puts the ideas from [Progression and replayability](Progression-and-replayability) at the points in the [Roadmap](Roadmap) where they are most useful to reconsider. The roadmap remains the authority for order, scope and status.

**A review point is not a commitment to implement an idea.** Existing gate questions are identified as such; additional questions and experiments below are proposals. If a test needs a new tool, character, interaction, UI or save field, it is additional scope to decide and plan, not something implied by a roadmap step. In particular, many ideas need the passenger and bank trains, multiple regions or full multiplayer and cannot be settled at the first career gate.

The recurring question is: **after a robbery, does the player have a story to share, want to do it again, or have a specific idea for next time?** Objectives and achievements can encourage experimentation, but are not the primary reason to play. A fun in-game next day, a voluntary return on another real-world day, and excitement about starting a new outlaw are distinct things to observe.

## Priority review points

Devlin picked these three as the most important progression checks (2026-10-28). The rest of this page stays useful, but these come first.

| Step | What to check | Why it matters |
| --- | --- | --- |
| [9. Robbery gate](#9-phase-2-m6-and-the-robbery-gate) | After each robbery, ask "what would you try next time?" and note any prize or route left behind | An idea for a new plan is the main reason to return; if the robbery doesn't produce one, progression can't fix it |
| [18. Two-player network test](#18-two-player-network-test) | Watch what players do when one is in trouble and the other could leave | Friends add the most interesting dynamics; this is the first chance to see them |
| [23. Career gate](#23-career-gate) | Compare careers with and without a few build choices (a tool, a camp choice, a rumour) on the same seed | Shows whether careers diverge enough to make another one appealing |

One mechanic is also proposed for an earlier review: a loot bag that can be dropped or thrown off the train and recovered by a rider, raised at [step 12](#12-phase-3-plan-and-review).

## Completed or already underway: steps 1-8

These are context and review hooks, not requests to reopen completed work. See the roadmap for live status.

### 1. Phase 1: riding and boarding

**Ideas:** The physical thrill of riding, boarding and a narrow escape is a foundation for later recovery, pursuit and Rider builds.

**Questions:** Which moments are fun enough to repeat without rewards? Can players understand why a boarding attempt succeeded or failed? Keep the answers in mind when considering horse upgrades or Pinkerton chases later.

### 2. Phase 2 M1-M4: the first robbery

**Ideas:** Loot, heat, extraction and the horse create the basic opportunity to make a plan and improvise when it goes wrong.

**Questions:** Is it clear what was gained, left behind or risked? Does the horse arrival create exciting decisions rather than frustration? Do not assume recoverable dropped bags or loot transfers exist.

### 3. Phase 2 sneaking

**Ideas:** Crouch, cover, roofs and ledges offer alternatives to a direct route and a basis for future stealth objectives and character builds.

**Questions:** Can players notice and deliberately use an alternative route? Does it generate an idea for another attempt? Shooting, disguises and deliberate guard distractions are separate later questions.

### 4. G0-G3: generated maps and open line

**Ideas:** A seeded line can vary riding, timing and where a robbery happens.

**Questions:** Does the variation change decisions, or only scenery? A new seed alone is not a repeat-play hook.

### 5. G4-G5: chunks, streaming and performance

**Ideas:** A long line supports later careers and regions.

**Questions:** Can performance and loading support a day and, later, a long career without interrupting play? This is a technical foundation, not a progression feature.

### 6. Phase 2 M5: wanted, saving and score

**Ideas:** A bank, wanted level, run results and quick retry provide the basis for future purchases, consequences and mastery. Status is on the roadmap.

**Questions:** Do players understand what they gained and lost? Does the summary make another attempt appealing? Are wanted and scoring comprehensible? Do not treat shops, objectives or career carry-over as already built.

### 7. G6: towns and timetables

**Ideas:** A schedule and town clock can support anticipating a target and choosing where to intercept.

**Questions:** Can players understand when a train reaches town and plan around it? Are information purchases and richer rumours still separate G12 or later questions? Final timing follows the Phase 2 gate.

**Revisit (2026-10-29):** a guard shift change when the train reaches a town. Today reaching a town ends the robbery, so this only works if trains stop and carry on past towns, the same new work as a water tower stop. See [Progression and replayability](Progression-and-replayability#other-ways-to-make-players-improvise).

### 8. One health bar per day

**Ideas:** Health persisting across a day gives an early robbery consequences for the next one.

**Questions:** Can the player understand the remaining risk and choose whether to continue? Keep character death, day failure and career death distinct.

## 9. Phase 2 M6 and the robbery gate

**Existing gate:** Is a full robbery on the line fun enough to play three times in a row? The planned experiments also tune spacing, train length, the bag, the clock, heat and wanted.

**Review:** Ask after a successful robbery what the player would try differently and whether they want another attempt. Look for an opportunity they saw but left behind, or an escape they want to improve. Consider optional goals and achievements as encouragement, plus style score, hot-loot bonuses, a named prize, medals and personal bests; none is a substitute for the robbery being fun.

**Questions:**

- Did the player notice a meaningful choice among loot, routes and escape timing, and understand why it mattered?
- What was exciting, surprising or frustrating? Did an unfinished opportunity feel tempting rather than like a failed run?
- Would a suggested goal such as a quiet extraction lead to a different attempt, or distract from the player's own plan?
- Would a style or heat-based reward encourage a fun risk, or make players optimize a number or farm heat?

**Possible additional experiment:** Compare the same available mail robbery with and without a simple optional goal, using an existing observable action. Record the chosen approach and player explanation, not just completion. This is not part of the current gate unless separately planned; shooting, vault blasting and unlocking need their respective mechanics first.

**Revisit (2026-10-29):** two cheap additions to the summary screen or Playtests page: show what you missed (the full manifest, the car you never opened) and a short robbery recap to share. Also loot that causes trouble, such as a strongbox with a bell that raises heat. See [Progression and replayability](Progression-and-replayability#other-ways-to-make-players-improvise).

## 10. G7: replays and logs for long runs

**Review:** Plan how future experiments can compare the same seed and record what happened, without requiring the progression systems now.

**Questions:**

- Can logs distinguish robbery, day and career boundaries, success, failure and retry?
- When a later experiment adds choices, tools or objectives, can it record the active setup and relevant events for reproducible comparisons?
- Can we distinguish a quick retry from a voluntary return on another real-world day without treating either as proof of long-term retention?

## 11. G8: the day clock

**Review:** A day contains several train opportunities and one health bar. Consider the push-your-luck choice between securing a haul and pursuing another target; do not assume multiple train types or a shop exist yet.

**Questions:**

- Do the train clock, day clock and available travel time leave room for a deliberate second plan?
- Does continuing feel like an informed risk, and can players read what is at stake?
- Does a day summary help a player identify a plan for the next in-game day without making a successful day feel incomplete?

**Revisit (2026-10-29):** what falling or being thrown off costs. Recommended: it ends that train, your bag drops by the track to ride back for, and the fall costs health for the rest of the day; ending the whole day is a hardcore setting. See [setbacks](Progression-and-replayability#setbacks-that-make-you-want-to-do-better).

## 12. Phase 3 plan and review

**Review:** Design combat and guard behavior with both stealth and loud approaches in mind. Consider readable guard reactions, non-lethal versus lethal escalation, alert propagation, cover, distraction and fallback plans. A quiet attempt that goes wrong should leave decisions where possible.

**Proposal (Devlin, 2026-10-28):** consider a loot bag that can be dropped or thrown off the train and recovered by a rider, so the payroll train can test it. It sits behind several scenarios in [Progression and replayability](Progression-and-replayability#mechanics-behind-the-most-scenarios): a bag dropped when a player is knocked off, loot stranded on the wrong side of the train, more gold than the crew can carry, and a Rider build. Questions: where does a thrown bag land, how long does it stay, can guards or Pinkertons reach it, and does going back for it feel like a good risk?

**Questions:**

- How does a player tell what a guard noticed, whether the guard will shoot, and whether an alarm has spread?
- Can the payroll train favor fighting while still offering a viable quiet approach?
- Does the proposed downed variant create time to decide what to do, or merely delay failure? A friend's rescue requires additional multiplayer design.
- What evidence would justify a later Ghost-versus-Gunslinger comparison? Which signature tools, if any, would require new behavior?
- Which optional stealth and shooting objectives would be meaningful once both approaches exist?

**Defer:** Character classes, per-guard temperaments, disguises, full rescue and Pinkerton riders are not implied by the Phase 3 plan.

**Revisit (2026-10-29):** besides the loot bag above, a thrown distraction (bottle or rock) and smoke or a broken lantern that blinds a car both build on guard hearing and sight cones. Armoured and decoy cars suit the payroll train. All are rated Small to Medium in [Progression and replayability](Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

**Revisit (2026-10-29):** random trouble on the train (a guard walking back early, the train lurching, a jammed door, a heavier bag), answered with normal moves or, as a variant to compare, quick-time prompts; both must work in multiplayer. See [Progression and replayability](Progression-and-replayability#random-trouble-on-the-train-2026-10-29).

**Revisit (2026-10-29), improvising:** the train fights back after the alarm (doors lock, guards move the strongbox, a guard goes up on the roof); workers who walk the train, such as a conductor and brakeman who raise the alarm but don't fight; scarcity (a few bullets, one smoke) as part of the ammo question; a seeded event director for random trouble, whose roof, curve and tunnel events could be tried earlier on the built roofs; and the dropped bag when thrown off, which needs the loot bag. New work here: the event director, locking doors and the loot bag. See [Progression and replayability](Progression-and-replayability#other-ways-to-make-players-improvise) and [random trouble](Progression-and-replayability#random-trouble-on-the-train-2026-10-29).

## 13. G9: finding trains

**Review:** Smoke, whistles and track cues should help players find a train while the day clock runs. Later information, rumours and a spyglass may make a particular target worth seeking.

**Questions:** Is searching exciting or aimless? Does a player have enough notice to form an interception plan? With only mail trains, what can actually be learned about choosing different targets? Telling train types apart and spyglass design wait for G13.

**Revisit (2026-10-29):** a named prize you hear about before boarding, and one robbery revealing the next target, both make finding a particular train worth it. They need G12's rumours, so G9 only checks whether hunting a train is fun on its own. See [Progression and replayability](Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

## 14. G11a: camps at dusk

**Review:** Camp locations already have tradeoffs. Consider camps as a possible future place for event-linked choices, contacts, boons or deals, but do not assume those choices are built as part of the first camp.

**Questions:**

- Does choosing a camp affect a plan for tomorrow, or feel like an arbitrary penalty?
- Which tradeoffs are readable before the choice, and what should missing a camp cost?
- If camp later offers a boon or lead, should it be random, linked to events, bought or freely chosen? How frequently could it appear without becoming a nightly chore?

## 15. Day gate

**Existing gate:** Is the day the right length, and are finding a train and making camp fun?

**Additional questions:** After several robberies and a camp choice, can players name what they want to do on the next in-game day? Do they voluntarily continue? Does a more valuable opportunity feel tempting without making a successful day feel like a failure?

**Limit:** This is not evidence that players return on a later real-world day or want a new character. G11b/G12 and G15 offer later opportunities to test those questions.

## 16. G14a: passing loops and trains both ways

**Review:** Trains traveling in both directions may create new interception choices and opportunities to miss one target in favor of another.

**Questions:** Can players read direction and timing early enough to act? Does the new choice produce plans rather than confusion or unavoidable waiting? Multiple target types and region choices are tested later.

**Revisit (2026-10-29):** jumping across to a train passing the other way mid-robbery. Needs a jump-between-trains move (Medium). See [Progression and replayability](Progression-and-replayability#other-ways-to-make-players-improvise).

## 17. Phase 3: military payroll and combat gate

**Existing gate:** Does combat feel good, and how do the health and downed variants compare?

**Review:** Observe quiet, loud and mixed approaches on the payroll train; guard alert, heat, cover and extraction can produce stories before any character system exists.

**Questions:**

- Did players change plans after detection, or feel a quiet attempt was automatically lost?
- Did gunfire, guard responses and boarding resistance make a memorable challenge rather than simply punish trying combat?
- Do players describe a specific alternative plan after escaping? Could an optional stealth or shooting goal help them try it without dictating the answer?
- Would two contrasting starting setups, such as a Ghost and a Gunslinger, plausibly offer meaningfully different decisions? A proper comparison needs separately implemented setups and the same train and seed.

**Defer:** A full character roster, rescue mechanic, wanted economy and pursuit are separate proposals.

## 18. Two-player network test

**Existing scope:** Two players on one train through a simple server; keep the test working as new trains arrive. It is not full multiplayer.

**Review:** Observe whether one player draws attention while the other loots or whether players naturally help one another escape. The pinned-down-friend idea is a strong future test, but rescue, dropped-bag recovery and shared progression are not promised by the network test.

**Questions:** Can both players see enough to coordinate? Does each have an engaging action? What happens when one is in trouble while the other can leave? Does a player tell a story or propose another plan afterward?

**Later experiment:** If separately designed and implemented, compare leaving, distraction and rescue routes with a readable window; keep a solo alternative and avoid a mandatory rescue every time.

## 19. Live 3D graphics

**Review:** Preserve the readability on which plans and stories depend as the renderer changes.

**Questions:** Can players see guards, cover, exits, loot, train direction and a friend's position clearly enough to choose? Does the planned combat readability re-check reveal new ambiguity? This is not a request for new progression mechanics.

## 20. G10: land worth riding and map edges

**Review:** Readable slow spots, terrain and set pieces can make where to intercept, escape or recover loot matter. A pursuit through the landscape is a later candidate.

**Questions:**

- Can players spot a slow bend or other opportunity in time to make a plan?
- Does terrain create different riding and extraction choices rather than just scenery?
- If a bag is someday recoverable, would its location and the risk of returning be understandable?
- Could future pursuers use terrain and break line of sight fairly? Pinkertons need separate design, combat and riding behavior.

Do not assume grades, bag recovery or pursuit are automatically part of G10.

**Revisit (2026-10-29):** more ways onto the train that make the land matter: a clear cue for slow bends, dropping onto the roof from a bridge or a cliff over a tunnel, sneaking aboard at a water tower stop, and a log on the track to make your own slow spot (the last two share trains that stop and restart). See [Progression and replayability](Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

**Revisit (2026-10-29):** your exit goes wrong: the horse is on the wrong side, a posse waits at the bend, or you jump into a river from a bridge. Needs a land-in-water move. See [Progression and replayability](Progression-and-replayability#other-ways-to-make-players-improvise).

## 21. G11b: saved careers

**Existing scope:** Save a career including its day, position, bank and regional wanted level; permadeath is a variant.

**Main progression review:** Before settling the first career design, revisit the distinction between train, day and career state; death consequences; what a new outlaw retains; and what could make a second career meaningfully different.

**Questions:**

- What is lost on a failed train, a failed day or an outlaw's death in each variant? Can the player understand the stakes?
- Is a standard setback or permadeath more exciting, and which makes a player want to start again? Does the answer change after a successful career?
- Which records, trophies or starting options might carry over without permanent stat inflation or requiring players to re-earn essential fun?
- Should an outlaw retire, continue indefinitely or pursue an optional ambition? A major heist needs later content; do not assume it exists in the initial career.
- What would be required to compare a bounded career with an open one? Specify whether its length is measured in trains or days.

**Possible additional slice:** Compare two distinct starting setups or a couple of choices across days if their underlying behavior is available or separately built. Do not equate different starting numbers with proof that a full character or build system works.

**Revisit (2026-10-29):** a career that ends at a hard final target you're unlikely to beat the first time (a win condition, a record of how far you got, rising difficulty down the line), and jail instead of game over, starting with the cheap ways out: pay bail or wait it out and lose days. See [Progression and replayability](Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

**Revisit (2026-10-29):** a lawman who remembers you: the one who caught you comes back later in the career, tougher. The career save keeps him. See [Progression and replayability](Progression-and-replayability#other-ways-to-make-players-improvise).

## 22. G12: towns as places

**Existing scope:** Fence, outfitter, rumours, timetables and first upgrades.

**Review:** What the bank buys is the first opportunity to test whether progress opens plans rather than only adding power. Revisit small horse and equipment upgrades, information, leads, wanted relief and the original outfitter cost experiment.

**Questions:**

- Can a player explain what a purchase will enable and choose between useful alternatives?
- Do rumour and timetable choices lead to a target worth anticipating, without turning the line into a compulsory job menu?
- Does spending create a different next robbery, while riding and looting skill remain important?
- Should wanted fall through the planned day-based decay, payment, lying low or a combination? Compare the planned behavior with alternatives rather than assuming payment is already available.
- If gear can be found as well as purchased, what is kept after extraction or death? How much inventory and loadout choice is readable?

**Defer:** Large tool catalogs, full hideouts, rare finds, reputation and sophisticated railroad responses need their own scope and prerequisites.

**Revisit (2026-10-29):** rumours that name a prize, loot that reveals the next target, choosing a fast, strong or steady horse in town, and bail at the town jail. All are rated Small in [Progression and replayability](Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

## 23. Career gate

**Existing gate:** Do you want to play tomorrow's in-game day?

**Additional review:** This is the first major checkpoint for the return question, but the passenger and bank trains still come later. Test the narrow career that exists, not claims about a full late game.

**Questions and observations:**

- After a successful day, what specifically does the player want to try next? Do they choose to continue without a prompt or reward requirement?
- After a session ends, do players voluntarily return on another real-world day? Ask why they returned or stopped; a quick retry is a different measure.
- If both death variants and a meaningful second start are available, does a player want to start a new outlaw? What would they do differently?
- Does an objective encourage a new approach without making the player's own goal or ordinary success feel secondary?
- Do purchases, leads or choices change decisions, or just increase numbers? Would a player be excited to try a different setup?

Compare available variants on the same seeds where practical. Small samples and self-reported intent are useful signals, not proof of long-term retention. A career ambition, multi-day build and real-world return experiment may require additional scope.

**Revisit (2026-10-29):** if the career has a hard final goal, ask whether a failed career feels like progress toward beating it, and whether players want to try again.

## 24. Phase 4: passenger hold-up

**Existing gate:** Is judging passengers a decision rather than a chore?

**Review:** Passenger cues and armed passengers make room to reconsider a Talker, bluff or disguise, quiet versus loud hold-ups, and objectives that encourage different approaches. These are possibilities, not automatic Phase 4 scope.

**Questions:**

- Does a player recognize a valuable opportunity and have a reason to try a different judgment or route next time?
- If a peaceful plan turns dangerous, are the warning signs and available responses readable?
- Could a future Talker or disguise create a genuinely different plan without being required to rob passengers?
- Can optional goals encourage experimenting without rewarding repeated passenger checks as busywork?
- In the continuing network test, do two players coordinate without crowding each other?

**Revisit (2026-10-29):** buying a ticket in town and riding as a passenger, then robbing the train from the inside. It needs trains that stop at stations and a suspicion state for a player in plain sight (Medium to Large). See [Progression and replayability](Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

## 25. Phase 5: bank train

**Existing gate:** Does vault cracking hold up under pressure, and does each train favor a distinct playstyle while other approaches still work?

**Review:** A visible locked car, a key elsewhere, a vault interrupted by guards, heavy loot left behind and alternative tools could generate memorable plans. The baseline vault minigame is planned; a key hunt, lockpick, dynamite, loot transfer and recovery are separate later possibilities.

**Questions:**

- Is the prize tempting and the time-to-town readable? Is taking a smaller haul still a satisfying success?
- Can a player articulate a plan to reach or escape with more loot, and would that plan actually be possible with the tools available?
- If later alternatives are tested, do key, lockpick and blasting offer different risks rather than a single best answer?
- Would a Demolitionist or other character change the method without making the bank inaccessible to others?
- Could a vault objective invite experimentation rather than make every player repeat the same solution?
- In the continuing network test, can one player cover or distract while another works the vault?

## 26. G13: regions and telling trains apart

**Review:** Regions and visible train types can make new opportunities, rumours, timetables, spyglass information, rare finds and job choices matter. A new landscape should influence a plan, not just its appearance.

**Questions:**

- Can players recognize enough about an approaching train to decide whether to chase it? What should a spyglass reveal and cost?
- Do different trains and regions offer meaningfully different decisions? Are all approaches still possible?
- Would a rumour or optional contract help choose a real train on the line without forcing a menu-driven mission structure?
- Should trains be unlocked progressively or available earlier? Does a restriction create anticipation or make new careers repeat a thin opening?
- Which seeded twists or loot variations change a choice, and which only change numbers or scenery?

**Revisit (2026-10-29):** fog as a seeded condition that cuts sight both ways (Small in the game logic, Medium to look right in 3D), and decoy cars a careful player can tell apart.

## 27. G14b: forks in the line

**Review:** A fork could make choosing a region, its train opportunities and associated risks part of a career's identity.

**Questions:** Can players make an informed choice about where a branch leads? Do branches support different ambitions or builds without permanently locking players out of core play? Can a new career offer a different route without replaying a long mandatory opening?

## 28. Choosing-a-train gate

**Existing gate:** Is choosing between train types fun?

**Additional questions:**

- Can players explain why they chose a train and what plan they expect to use?
- Do they want to return for the train or approach they passed up, or does one option dominate?
- Do optional goals help players discover a different approach without prescribing the only correct choice?
- If different tools or character setups have been separately built, do they change the choice and execution? If not, leave that question open.

## 29. G15: the daily day and gate

**Existing gate:** Do people come back tomorrow and bring friends? The current design has a common daily seed and shared starting wanted level; the exact daily experience remains subject to design and playtest.

**Review:** The demo needs to show a self-contained robbery with multiple legible plans and a story worth sharing. Consider daily goals, a result that shows a concrete opportunity left behind, or friends' choices on the result screen. Ghost riders were declined.

**Questions:**

- After a successful daily, what high or idea makes someone want to return on another real-world day? Observe actual voluntary return and ask why; a streak or an extra attempt alone is not the answer.
- Does tomorrow's scenario offer a different decision, rather than only a new seed? Can a new player enjoy any day on its own?
- Would an optional lead, preparation and score sequence add anticipation? How can it survive missed days without making progress a calendar chore?
- If prior choices or equipment change a scored robbery, how are categories separated so shared-board comparisons stay fair? A separate follow-up is another possibility.
- Do goals, medals, share cards or friend results encourage experiments and conversation without making ordinary success feel incomplete?
- How do the daily experience and the full game's evolving career differ in a way a player can understand?

Daily access, attempts and paid/friend access rules should be checked against the current requirements and reviewed separately; do not treat historical proposals as newly decided.

## 30. Full online multiplayer

**Review:** Revisit the social high and systems that the early two-player test could not answer: lobbies, saves, gang rewards, optional roles, shared planning and friends with different availability or progress.

**Questions:**

- Can a player who scouts, rides, distracts, rescues or recovers a bag feel as valuable as the player carrying loot?
- Should loot be shared, individually kept or configurable? Who owns shared tools, upgrades, bank and reputation?
- How does a new friend join an established gang without losing agency or unexpectedly changing their own career?
- How does the gang handle a downed or dead player, a rescue decision, or someone missing an evening? Compare death variants fairly.
- How do train length, number of players, guards and escape routes scale without crowding or mandatory classes?
- Can a group name a plan for its next session and choose to return to try it?

AI rivals and PvPvE are optional separate directions; they are not required to validate cooperative play.

**Revisit (2026-10-29):** the gang robbing the prison train to free a jailed friend, once the solo prison escape exists.

## 31. G16: shared world online

**Existing direction:** A gang shares one day and camp.

**Review:** Revisit gang decisions on the line, a shared camp or hideout, who follows which train and how pursuit or recovery works across locations.

**Questions:** How does a group pick a camp or route without leaving individuals idle? Can players split up and reunite fairly under one day clock? If pursuers or loot recovery are separately added, can each player understand their own risks? Is a permanent hub, moving camp or lighter interface appropriate to an endless line?

## 32. After the prototype: later trains and deeper progression

The order here is not set. These are **separate future reviews**, not a list that all needs to be built. Use evidence from the earlier gates to choose the next small test.

### Later trains and physical opportunities

**Ideas:** Cargo crate drops and horseback recovery, a tycoon's major target, then circus, cattle, mining, haunted and prison trains. Later alternatives to a bank vault may include a key hunt or dynamite.

**Questions:** Does each train introduce a repeatable, understandable decision or interaction? Can a solo player and a gang both participate? For heavy loot, where does the bag land, how is it recovered, and what makes going back worthwhile? For a secured car, are clues, keys, locks and loud alternatives fair and readable?

**Revisit (2026-10-29):** the prison transport train as the jail escape (break out from inside with no gear), the tycoon's private train as a career's final target, and hiding in a crate loaded onto the cargo train. See [Progression and replayability](Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

### Tools, finds and character builds

**Ideas:** Crowbar, conductor's keys, dynamite, lasso, disguises, consumables, saddlebags, quiet boots and a spyglass; rare finds and their persistence; character starting tools; a choice of camp boons, event-linked offers, deals and possibly stacking tags.

**Questions:** Which new verb creates a plan unavailable before? Can combinations be learned and reproduced? Can two careers with the same starting character diverge, and can a new character start fun without re-earning essentials? Are limited slots and tradeoffs meaningful rather than restrictive? Do tags add insight beyond direct interactions? Are rare finds exciting because of what they do, not merely their rarity color?

### Reputation, reactions and pursuit

**Ideas:** Railroad security, decoys, altered schedules, distinctive loot and buyers, contacts, outlaw rank, bounty hunters and Pinkertons.

**Questions:** What behavior triggers a response, what warns the player, and how can they avoid or embrace it? Do notoriety and violent play open interesting opportunities as well as risks? Does a chase reward route choice and create a story, or feel like a recurring punishment?

### Ambitions, legacy and longer-term goals

**Ideas:** A major score assembled from leads, a satisfying retirement, career records or trophies, starting circumstances, optional multi-stage goals, achievements and collections.

**Questions:** Does the goal culminate in a distinctive playable robbery? Can the player complete a career and then be excited by another approach? What carries over without making later outlaws categorically stronger? Do collections and achievements inspire experiments rather than grind?

### Events, rivals and business options

**Ideas:** Sandstorms, night, armored cars, rival gangs or a passing train; optional extraction with at-risk gear or PvPvE; expanded demo and full-game access, friend passes, packs, hosting and cosmetics.

**Questions:** Does each event create a decision rather than random disruption? Can players understand and respond to it? Would rivals improve the train story without making solo or cooperative play dependent on populated servers? Which business or access option supports the actual game and friend groups without pay-to-win or splitting a gang?

Open frontier scope, PvPvE and monetization remain separate decisions. Legal, platform and AI-content claims in the historical proposal require current independent verification, not a roadmap assumption.

## Coverage check

| Idea or question | Primary review points |
| --- | --- |
| Repeatable robbery, visible missed opportunity and optional objectives | 9, 17, 23-25, 28-29 |
| Day rhythm, camp choices, leads and information | 7, 11, 13-15, 20, 22, 26-27 |
| Characters, tools, boons, tags, deals and new starts | 12, 17, 21-23, 24-25, 32 |
| Career stakes, permadeath, retirement, legacy and ambition | 21-23, 32 |
| Wanted, guard responses, reputation and Pinkertons | 6, 12, 17, 20, 22, 32 |
| Locked car, vault, dropped bag, rescue and terrain | 18, 20, 24-25, 30-32 |
| Train and region variety, twists, contracts and later trains | 16-17, 24-28, 32 |
| Daily, fair comparison and real-world return | 9-10, 23, 29 |
| Gang roles, rewards, shared camp, mismatched progress and failure | 18, 24-25, 30-31 |
| Medals, style, hot loot, jackpots, collections and achievements | 9, 23-25, 28-29, 32 |
| Hideout, rival gangs, PvPvE, demo access and other business questions | 29-32 |
| A hard final goal and jail instead of game over (2026-10-29) | 21-23, 30, 32 |
| More ways onto the train: bends, bridge drops, water tower, log on the track, ticket as passenger, crate (2026-10-29) | 20, 24, 32 |
| Distraction, smoke, decoy and armoured cars, fog, named prize, leads, horse choice (2026-10-29) | 12-13, 22, 26 |
| Improvising: random trouble, the train fighting back, workers, scarcity, exits going wrong, passing trains, shift changes, a lawman who remembers you, what you missed, recaps (2026-10-29) | 7, 9, 12, 16, 20, 21 |
| Setbacks: what falling, being caught, reaching town, going loud, dying and losing the horse cost (2026-10-29) | 11, 21-23 |

When an idea is actually scheduled, update the roadmap, relevant plan and [Ideas](Ideas) status rather than treating this review map as a build list.
