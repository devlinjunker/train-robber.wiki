> **Archived 2026-12-12.** Written in October 2026, before the game became a roguelite built around expeditions. It's kept for its ideas and reasoning, not as the plan. The current plan is the [Roadmap](Roadmap), and unscheduled ideas are on [Ideas](Ideas); where this page differs, those win. Other archived pages: [Archive](Archive).

# Progression and replayability: roadmap review

Working review, 2026-10-28. This page puts the ideas from [Progression and replayability](Archived-Progression-and-replayability) at the points in the [Roadmap](Roadmap) where they are most useful to reconsider. The roadmap remains the authority for order, scope and status.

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

## Career return loop: ambition, world response, and a choice

The career should connect three things: **a goal worth pursuing**, **a world that reacts to how the gang pursues it**, and **a quick choice that changes the next day**. The intended loop is:

> The gang hears about a target → chooses how to rob today's train → the railroad/law responds → the gang sees what changed → it chooses one useful next move → the target and career remain available.

The current roadmap has foundations for this loop, but does not yet specify or gate the complete loop. The mechanics below are proposals to test, not a request to add a new phase.

| Ingredient | Already in the roadmap | Needs to be made explicit or tested |
| --- | --- | --- |
| **Persistent ambition** | Saved career (G11b); trains, timetables and towns (G6); rumours and information (G12); later train types and regions (Phases 3–5, G13) | A target or goal stored with the career, a way to reveal it, visible progress, and a satisfying completion/failure outcome. A missed real-world day should not expire it. The current G11b save fields do not yet include a target. |
| **World response** | Wanted persists and adds guards (M5); M6b is planned to make heat affect guards and wanted; Phase 3 adds guards who see, hear, alert and call for help | Show what the gang did, what response it caused and how the response changes a later robbery. Test whether wanted feels like a readable consequence that changes choices, rather than only a hidden difficulty multiplier. More elaborate adaptive security is later scope. |
| **Between-day choice** | Camp-site tradeoffs (G11a); fence, outfitter, rumours, timetables and first upgrades (G12); saved bank and career (M5/G11b) | Give the player a brief choice whose effect is felt on the next day: for example, spend bank on a useful tool/upgrade, buy information about the target, or choose to lie low if that is designed as a wanted-reduction action. Current scope does not define a single competing choice, the costs, or which effects persist. |

### A small test that fits the existing career steps

Keep the first version deliberately narrow; do not build a full quest system, hideout, dynamic railroad simulation or several target trains just to test the hypothesis.

1. **G11b: save the ambition.** Store one optional career target alongside the career. It could be a named prize on an existing train type or another goal supported by the trains available at that point. Show it in the career summary and preserve it across sessions. A complex, bespoke finale can wait for later train content.
2. **G12: reveal and act on it.** Use the planned rumour/timetable interaction to tell the player what the target is and offer one useful next choice. A target should be findable again; do not make a missed train or missed real-world day permanently consume it.
3. **M5/M6b and Phase 3: make the response legible.** Keep the planned wanted/guard response as the first version. At the end of the day, show the robbery behavior or outcome that raised wanted and what practical consequence to expect. Phase 3's alerting guards provide an in-train response; do not add several layers of railroad adaptation before testing this baseline.
4. **G11a/G12: make one quick between-day choice.** Camp choice already trades tomorrow's position against other benefits; the town already plans an outfitter and information. Test a small set of alternatives only when each changes the next day. Do not force a menu choice every night, and avoid offering "lay low" until its cost and effect are distinct from M6b's planned automatic wanted decay.
5. **Step 23: test the loop, not just the save.** Compare a career with the connected goal/response/choice against the same career without that layer, using the same seed where possible. After a successful day, end the session; observe later voluntary return and whether the player resumes the target or follows a new plan. In-session continuation is useful but is not evidence of returning on another real-world day.

**Questions for the career gate:** Can the player name the target and what remains to do? Can they explain why the law or railroad responded? Does the between-day choice change what they do next, rather than just their numbers? After a successful session, do they choose to come back and pursue the goal? If the target is completed, does that feel like a satisfying ending, and can a new career offer a different premise?

### Keep the ingredients distinct

- **Ambition is not a daily checklist.** Prefer one durable target with visible progress over several expiring tasks. Optional objectives can encourage stealth, shooting, blasting or unlocking, but remain supporting prompts.
- **World response is not just more guards forever.** Start with the existing wanted/guard system and make cause and effect visible. Later, test one specific adaptation—such as a decoy car or changed security—only if the baseline produces interesting decisions.
- **A between-day choice is not a mandatory prep phase.** Keep it quick, optional and close to the camp/town flow already planned. Information is valuable only if it changes a train choice; an upgrade is valuable only if it changes a plan; reducing wanted is valuable only if wanted creates a meaningful and recoverable risk.
- **The target is not a real-world time gate.** It should persist when a player is away. The daily demo can have its own shared challenge, but should not make career progress expire at midnight.
- **The later endgame is a separate test.** A named legendary train, a hard finale, retirement, multiple ambitions and an actual second-character pull need more train and region variety. Revisit them after Phases 4–5 and G13/G14; G11b/G12 can only validate a small career loop.

## Completed or already underway: steps 1-8

These are context and review hooks, not requests to reopen completed work. See the roadmap for live status.

### 1. Phase 1: riding and boarding

**Ideas:** The physical thrill of riding, boarding and a narrow escape is a foundation for later recovery, pursuit and Rider builds.

**Questions:** Which moments are fun enough to repeat without rewards? Can players understand why a boarding attempt succeeded or failed? Keep the answers in mind when considering horse upgrades or Pinkerton chases later.

### 2. Phase 2 M1-M4: the first robbery

**Ideas:** Loot, heat, extraction and the horse create the basic opportunity to make a plan and improvise when it goes wrong.

**Questions:** Is it clear what was gained, left behind or risked? Does the horse arrival create exciting decisions rather than frustration? Do not assume recoverable dropped bags or loot transfers exist.

### 3. Phase 2 sneaking

**Career loop:** Done, but the world response needs to know how a robbery was done (quiet or loud). Check that the run record keeps the method, or add it.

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

**Roadmap foundation:** M5 saves bank, lifetime earnings and wanted level and plans an end-of-run summary with outcome, banked loot, time, heat, wanted change and quick retry. This is persistent run history, not yet a career ambition or a world that remembers a specific tactic.

**Questions:** Do players understand what they gained and lost? Does the summary make another attempt appealing? Are wanted and scoring comprehensible? Do not treat shops, objectives or career carry-over as already built.

### 7. G6: towns and timetables

**Career loop:** Timetables and rumours are the likely carrier for the ambition (a named target) and for world response (changed schedules).

**Ideas:** A schedule and town clock can support anticipating a target and choosing where to intercept.

**Questions:** Can players understand when a train reaches town and plan around it? Are information purchases and richer rumours still separate G12 or later questions? Final timing follows the Phase 2 gate.

**Revisit (2026-10-29):** a guard shift change when the train reaches a town. Today reaching a town ends the robbery, so this only works if trains stop and carry on past towns, the same new work as a water tower stop. See [Progression and replayability](Archived-Progression-and-replayability#other-ways-to-make-players-improvise).

### 8. One health bar per day

**Ideas:** Health persisting across a day gives an early robbery consequences for the next one.

**Questions:** Can the player understand the remaining risk and choose whether to continue? Keep character death, day failure and career death distinct.

## 9. Phase 2 M6 and the robbery gate

**Playtest findings so far (2026-10-30):** a tester felt rushed near the end and wanted more time to loot; this is expected to be tuned through the open line generation settings (town spacing, train length). In one run, being spotted through windows made the outside of the train interesting, and a mix of car layouts with big windows pushing play onto the roof was liked. "Not particularly" wanting to go again meant nothing specific was drawing the tester back, not that the run wasn't fun; that is exactly what the "what would you try next time?" question should draw out. A tester also found that at high wanted it is very hard to board unnoticed, and with no payout there is no way to pay wanted down (issue #60). That is recorded as a finding only; the design response is left open.

**Roadmap foundation:** M6a plans to ask what players would try next time and what they left behind, alongside tracking immediate retries. M6b moves wanted and guard difficulty onto later trains and plans a wanted decay variant. This starts to connect one robbery to the next, but does not yet include a target or a between-day purchase.

**Existing gate:** Is a full robbery on the line fun enough to play three times in a row? The planned experiments also tune spacing, train length, the bag, the clock, heat and wanted.

**Review:** Ask after a successful robbery what the player would try differently and whether they want another attempt. Look for an opportunity they saw but left behind, or an escape they want to improve. Consider optional goals and achievements as encouragement, plus style score, hot-loot bonuses, a named prize, medals and personal bests; none is a substitute for the robbery being fun.

**Questions:**

- Did the player notice a meaningful choice among loot, routes and escape timing, and understand why it mattered?
- What was exciting, surprising or frustrating? Did an unfinished opportunity feel tempting rather than like a failed run?
- Would a suggested goal such as a quiet extraction lead to a different attempt, or distract from the player's own plan?
- Would a style or heat-based reward encourage a fun risk, or make players optimize a number or farm heat?

**Possible additional experiment:** Compare the same available mail robbery with and without a simple optional goal, using an existing observable action. Record the chosen approach and player explanation, not just completion. This is not part of the current gate unless separately planned; shooting, vault blasting and unlocking need their respective mechanics first.

**Revisit (2026-10-29):** two cheap additions to the summary screen or Playtests page: show what you missed (the full manifest, the car you never opened) and a short robbery recap to share. Also loot that causes trouble, such as a strongbox with a bell that raises heat. See [Progression and replayability](Archived-Progression-and-replayability#other-ways-to-make-players-improvise).

## 10. G7: replays and logs for long runs

**Career loop:** Logs let a player see how this career differs from the last one, and are the data behind world memory.

**Review:** Plan how future experiments can compare the same seed and record what happened, without requiring the progression systems now.

**Questions:**

- Can logs distinguish robbery, day and career boundaries, success, failure and retry?
- When a later experiment adds choices, tools or objectives, can it record the active setup and relevant events for reproducible comparisons?
- Can we distinguish a quick retry from a voluntary return on another real-world day without treating either as proof of long-term retention?

## 11. G8: the day clock

**Career loop:** The day summary is where the world's response and the next-day choice should first be shown.

**Review:** A day contains several train opportunities and one health bar. Consider the push-your-luck choice between securing a haul and pursuing another target; do not assume multiple train types or a shop exist yet.

**Questions:**

- Do the train clock, day clock and available travel time leave room for a deliberate second plan?
- Does continuing feel like an informed risk, and can players read what is at stake?
- Does a day summary help a player identify a plan for the next in-game day without making a successful day feel incomplete?

**Revisit (2026-10-29):** what falling or being thrown off costs. Note: this differs from what is built (a rock or roof fall costs failure damage and half the loot, you land on your horse, the run continues and the doors stay open), and the fall-cost experiment (#59, #61) is still open. Recommended: it ends that train, your bag drops by the track to ride back for, and the fall costs health for the rest of the day; ending the whole day is a hardcore setting. See [setbacks](Archived-Progression-and-replayability#setbacks-that-make-you-want-to-do-better).

## 12. Phase 3 plan and review

**Review:** Design combat and guard behavior with both stealth and loud approaches in mind. Consider readable guard reactions, non-lethal versus lethal escalation, alert propagation, cover, distraction and fallback plans. A quiet attempt that goes wrong should leave decisions where possible.

**Open question (2026-10-30):** the loot bag is an optional mechanic, not a reason to play by itself. It may help players who keep hitting the weight limit. **Proposal (Devlin, 2026-10-28):** consider a loot bag that can be dropped or thrown off the train and recovered by a rider, so the payroll train can test it. It sits behind several scenarios in [Progression and replayability](Archived-Progression-and-replayability#mechanics-behind-the-most-scenarios): a bag dropped when a player is knocked off, loot stranded on the wrong side of the train, more gold than the crew can carry, and a Rider build. Questions: where does a thrown bag land, how long does it stay, can guards or Pinkertons reach it, and does going back for it feel like a good risk?

**Questions:**

- How does a player tell what a guard noticed, whether the guard will shoot, and whether an alarm has spread?
- Can the payroll train favor fighting while still offering a viable quiet approach?
- Does the proposed downed variant create time to decide what to do, or merely delay failure? A friend's rescue requires additional multiplayer design.
- What evidence would justify a later Ghost-versus-Gunslinger comparison? Which signature tools, if any, would require new behavior?
- Which optional stealth and shooting objectives would be meaningful once both approaches exist?

**Defer:** Character classes, per-guard temperaments, disguises, full rescue and Pinkerton riders are not implied by the Phase 3 plan.

**Revisit (2026-10-29):** besides the loot bag above, a thrown distraction (bottle or rock) and smoke or a broken lantern that blinds a car both build on guard hearing and sight cones. Armoured and decoy cars suit the payroll train. All are rated Small to Medium in [Progression and replayability](Archived-Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

**Revisit (2026-10-29):** random trouble on the train (a guard walking back early, the train lurching, a jammed door, a heavier bag), answered with normal moves or, as a variant to compare, quick-time prompts; both must work in multiplayer. See [Progression and replayability](Archived-Progression-and-replayability#random-trouble-on-the-train-2026-10-29).

**Revisit (2026-10-29), improvising:** the train fights back after the alarm (doors lock, guards move the strongbox, a guard goes up on the roof); workers who walk the train (guards that walk between cars, as rounds and a whole-train walker, are already built in #51; only non-guard workers are new), such as a conductor and brakeman who raise the alarm but don't fight; scarcity (a few bullets, one smoke) as part of the ammo question; a seeded event director for random trouble, whose roof, curve and tunnel events could be tried earlier on the built roofs; and the dropped bag when thrown off, which needs the loot bag. New work here: the event director, locking doors and the loot bag. See [Progression and replayability](Archived-Progression-and-replayability#other-ways-to-make-players-improvise) and [random trouble](Archived-Progression-and-replayability#random-trouble-on-the-train-2026-10-29).

**Connection to the career loop:** Phase 3's alert/alarm and M6b's wanted/guard response are the first world-reaction mechanics. At this stage, test that players can see and understand the response; do not assume the law already remembers a particular robbery style or changes train schedules.

## 13. G9: finding trains

**Career loop:** Finding trains can be the ambition's trail (a lead on the target).

**Review:** Smoke, whistles and track cues should help players find a train while the day clock runs. Later information, rumours and a spyglass may make a particular target worth seeking.

**Questions:** Is searching exciting or aimless? Does a player have enough notice to form an interception plan? With only mail trains, what can actually be learned about choosing different targets? Telling train types apart and spyglass design wait for G13.

**Revisit (2026-10-29):** a named prize you hear about before boarding, and one robbery revealing the next target, both make finding a particular train worth it. They need G12's rumours, so G9 only checks whether hunting a train is fun on its own. See [Progression and replayability](Archived-Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

## 14. G11a: camps at dusk

**Review:** Camp locations already have tradeoffs: the planned choice affects where the gang starts tomorrow, with distance, concealment and nearby opportunities in tension. This is a real between-day choice already in the roadmap. Test whether its consequences are understood and whether it changes tomorrow's plan before adding a second nightly menu of purchases or boons. Event-linked contacts, boons or deals remain possible later additions.

**Questions:**

- Does choosing a camp affect a plan for tomorrow, or feel like an arbitrary penalty?
- Which tradeoffs are readable before the choice, and what should missing a camp cost?
- If camp later offers a boon or lead, should it be random, linked to events, bought or freely chosen? How frequently could it appear without becoming a nightly chore?

## 15. Day gate

**Career loop:** Test whether players name a goal for tomorrow without being prompted.

**Existing gate:** Is the day the right length, and are finding a train and making camp fun?

**Additional questions:** After several robberies and a camp choice, can players name what they want to do on the next in-game day? Do they voluntarily continue? Does a more valuable opportunity feel tempting without making a successful day feel like a failure?

**Limit:** This is not evidence that players return on a later real-world day or want a new character. G11b/G12 and G15 offer later opportunities to test those questions.

## 16. G14a: passing loops and trains both ways

**Career loop:** Nothing yet. Both-way trains widen the choices.

**Review:** Trains traveling in both directions may create new interception choices and opportunities to miss one target in favor of another.

**Questions:** Can players read direction and timing early enough to act? Does the new choice produce plans rather than confusion or unavoidable waiting? Multiple target types and region choices are tested later.

**Revisit (2026-10-29):** jumping across to a train passing the other way mid-robbery. Needs a jump-between-trains move (Medium). See [Progression and replayability](Archived-Progression-and-replayability#other-ways-to-make-players-improvise).

## 17. Phase 3: military payroll and combat gate

**Career loop:** Combat outcomes should leave marks the world can remember (a hurt guard, a bounty).

**Existing gate:** Does combat feel good, and how do the health and downed variants compare?

**Review:** Observe quiet, loud and mixed approaches on the payroll train; guard alert, heat, cover and extraction can produce stories before any character system exists.

**Questions:**

- Did players change plans after detection, or feel a quiet attempt was automatically lost?
- Did gunfire, guard responses and boarding resistance make a memorable challenge rather than simply punish trying combat?
- Do players describe a specific alternative plan after escaping? Could an optional stealth or shooting goal help them try it without dictating the answer?
- Would two contrasting starting setups, such as a Ghost and a Gunslinger, plausibly offer meaningfully different decisions? A proper comparison needs separately implemented setups and the same train and seed.

**Defer:** A full character roster, rescue mechanic, wanted economy and pursuit are separate proposals.

## 18. Two-player network test

**Career loop:** Check whether the shared goal and shared consequences work for two players.

**Existing scope:** Two players on one train through a simple server; keep the test working as new trains arrive. It is not full multiplayer.

**Review:** Observe whether one player draws attention while the other loots or whether players naturally help one another escape. The pinned-down-friend idea is a strong future test, but rescue, dropped-bag recovery and shared progression are not promised by the network test.

**Questions:** Can both players see enough to coordinate? Does each have an engaging action? What happens when one is in trouble while the other can leave? Does a player tell a story or propose another plan afterward?

**Later experiment:** If separately designed and implemented, compare leaving, distraction and rescue routes with a readable window; keep a solo alternative and avoid a mandatory rescue every time.

## 19. Live 3D graphics

**Career loop:** Nothing for the career loop.

**Review:** Preserve the readability on which plans and stories depend as the renderer changes.

**Questions:** Can players see guards, cover, exits, loot, train direction and a friend's position clearly enough to choose? Does the planned combat readability re-check reveal new ambiguity? This is not a request for new progression mechanics.

## 20. G10: land worth riding and map edges

**Career loop:** Nothing yet. Distance supports pushing deeper down the line later.

**Review:** Readable slow spots, terrain and set pieces can make where to intercept, escape or recover loot matter. A pursuit through the landscape is a later candidate.

**Questions:**

- Can players spot a slow bend or other opportunity in time to make a plan?
- Does terrain create different riding and extraction choices rather than just scenery?
- If a bag is someday recoverable, would its location and the risk of returning be understandable?
- Could future pursuers use terrain and break line of sight fairly? Pinkertons need separate design, combat and riding behavior.

Do not assume grades, bag recovery or pursuit are automatically part of G10.

**Revisit (2026-10-29):** more ways onto the train that make the land matter: a clear cue for slow bends, dropping onto the roof from a bridge or a cliff over a tunnel, sneaking aboard at a water tower stop, and a log on the track to make your own slow spot (the last two share trains that stop and restart). See [Progression and replayability](Archived-Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

**Revisit (2026-10-29):** your exit goes wrong: the horse is on the wrong side, a posse waits at the bend, or you jump into a river from a bridge. Needs a land-in-water move. See [Progression and replayability](Archived-Progression-and-replayability#other-ways-to-make-players-improvise).

## 21. G11b: saved careers

**Existing scope:** Save a career including its day, position, bank and regional wanted level; permadeath is a variant. This persists the career but does not yet specify a target/ambition, target progress or what happens when the ambition is completed.

**Main progression review:** Before settling the first career design, revisit the distinction between train, day and career state; death consequences; what a new outlaw retains; and what could make a second career meaningfully different. Also decide whether a career target/ambition belongs in the saved state. See [Career return loop](#career-return-loop-ambition-world-response-and-a-choice).

**Questions:**

- What is lost on a failed train, a failed day or an outlaw's death in each variant? Can the player understand the stakes?
- Is a standard setback or permadeath more exciting, and which makes a player want to start again? Does the answer change after a successful career?
- Which records, trophies or starting options might carry over without permanent stat inflation or requiring players to re-earn essential fun?
- Should an outlaw retire, continue indefinitely or pursue an optional ambition? A major heist needs later content; do not assume it exists in the initial career.
- What would be required to compare a bounded career with an open one? Specify whether its length is measured in trains or days.
- What is the smallest durable goal that can be saved and pursued with the trains already available? Does it have clear progress and completion without a bespoke finale?

**Possible additional slice:** Compare two distinct starting setups or a couple of choices across days if their underlying behavior is available or separately built. Do not equate different starting numbers with proof that a full character or build system works.

**Revisit (2026-10-29):** a career that ends at a hard final target you're unlikely to beat the first time (a win condition, a record of how far you got, rising difficulty down the line), and jail instead of game over, starting with the cheap ways out: pay bail or wait it out and lose days. See [Progression and replayability](Archived-Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

**Revisit (2026-10-29):** a lawman who remembers you: the one who caught you comes back later in the career, tougher. The career save keeps him. See [Progression and replayability](Archived-Progression-and-replayability#other-ways-to-make-players-improvise).

## 22. G12: towns as places

**Existing scope:** Fence, outfitter, rumours, timetables and first upgrades. These are the planned mechanisms for making the bank useful and letting information or equipment affect a future robbery; the exact alternatives, costs and persistence are open.

**Review:** What the bank buys is the first opportunity to test whether progress opens plans rather than only adding power. Revisit small horse and equipment upgrades, information, leads, wanted relief and the original outfitter cost experiment. Use the planned rumour/timetable system to connect a persistent career target to a concrete next train, and make one purchase or camp/town choice alter the next day's plan. See [Career return loop](#career-return-loop-ambition-world-response-and-a-choice).

**Questions:**

- Can a player explain what a purchase will enable and choose between useful alternatives?
- Do rumour and timetable choices lead to a target worth anticipating, without turning the line into a compulsory job menu?
- Does spending create a different next robbery, while riding and looting skill remain important?
- Should wanted fall through the planned day-based decay, payment, lying low or a combination? Compare the planned behavior with alternatives rather than assuming payment is already available.
- If gear can be found as well as purchased, what is kept after extraction or death? How much inventory and loadout choice is readable?
- Can a rumour reveal a useful target or prize without requiring a long prep chain? Does buying that information change which train the player chooses?
- Which single between-day choice is worth making: a tool/upgrade, target information, or a designed way to lie low? Do these choices compete for a scarce bank, and are their effects visible before purchase?
- Does a camp location already provide enough of a next-day decision, or would an additional choice be meaningful rather than repetitive?

**Defer:** Large tool catalogs, full hideouts, rare finds, reputation and sophisticated railroad responses need their own scope and prerequisites.

**Revisit (2026-10-29):** rumours that name a prize, loot that reveals the next target, choosing a fast, strong or steady horse in town, and bail at the town jail. All are rated Small in [Progression and replayability](Archived-Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

## 23. Career gate

**Existing gate:** Do you want to play tomorrow's in-game day?

**Additional review:** This is the first major checkpoint for the return question, but the passenger and bank trains still come later. Test the narrow career that exists, not claims about a full late game.

For the first test, connect one persistent target, one legible wanted/guard response and one quick next-day choice. These mechanics are not all explicit in the current gate; scope them as a small experiment only after confirming the necessary target, save and town interactions.

**Questions and observations:**

- After a successful day, what specifically does the player want to try next? Do they choose to continue without a prompt or reward requirement?
- After a session ends, do players voluntarily return on another real-world day? Ask why they returned or stopped; a quick retry is a different measure.
- If both death variants and a meaningful second start are available, does a player want to start a new outlaw? What would they do differently?
- Does an objective encourage a new approach without making the player's own goal or ordinary success feel secondary?
- Do purchases, leads or choices change decisions, or just increase numbers? Would a player be excited to try a different setup?
- Can players describe the sequence from their robbery to the law's response to their next choice?
- Does an ambition stay interesting after a setback, and can it be resumed after time away?

Compare available variants on the same seeds where practical. Small samples and self-reported intent are useful signals, not proof of long-term retention. A career ambition, multi-day build and real-world return experiment may require additional scope.

**Revisit (2026-10-29):** if the career has a hard final goal, ask whether a failed career feels like progress toward beating it, and whether players want to try again.

## 24. Phase 4: passenger hold-up

**Career loop:** A hold-up is a candidate for a reputation-changing choice and a world response.

**Existing gate:** Is judging passengers a decision rather than a chore?

**Review:** Passenger cues and armed passengers make room to reconsider a Talker, bluff or disguise, quiet versus loud hold-ups, and objectives that encourage different approaches. These are possibilities, not automatic Phase 4 scope.

**Questions:**

- Does a player recognize a valuable opportunity and have a reason to try a different judgment or route next time?
- If a peaceful plan turns dangerous, are the warning signs and available responses readable?
- Could a future Talker or disguise create a genuinely different plan without being required to rob passengers?
- Can optional goals encourage experimenting without rewarding repeated passenger checks as busywork?
- In the continuing network test, do two players coordinate without crowding each other?

**Revisit (2026-10-29):** buying a ticket in town and riding as a passenger, then robbing the train from the inside. It needs trains that stop at stations and a suspicion state for a player in plain sight (Medium to Large). See [Progression and replayability](Archived-Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

## 25. Phase 5: bank train

**Career loop:** The bank train is the natural candidate for a rare conditional heist, the 'cannot always do it' ingredient.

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

**Career loop:** Regions give the world a place to respond differently (local bounties, reputation).

**Review:** Regions and visible train types can make new opportunities, rumours, timetables, spyglass information, rare finds and job choices matter. A new landscape should influence a plan, not just its appearance.

**Questions:**

- Can players recognize enough about an approaching train to decide whether to chase it? What should a spyglass reveal and cost?
- Do different trains and regions offer meaningfully different decisions? Are all approaches still possible?
- Would a rumour or optional contract help choose a real train on the line without forcing a menu-driven mission structure?
- Should trains be unlocked progressively or available earlier? Does a restriction create anticipation or make new careers repeat a thin opening?
- Which seeded twists or loot variations change a choice, and which only change numbers or scenery?

**Revisit (2026-10-29):** fog as a seeded condition that cuts sight both ways (Small in the game logic, Medium to look right in 3D), and decoy cars a careful player can tell apart.

## 27. G14b: forks in the line

**Career loop:** Forks are a between-day choice: which way to go next.

**Review:** A fork could make choosing a region, its train opportunities and associated risks part of a career's identity.

**Questions:** Can players make an informed choice about where a branch leads? Do branches support different ambitions or builds without permanently locking players out of core play? Can a new career offer a different route without replaying a long mandatory opening?

## 28. Choosing-a-train gate

**Career loop:** Ask whether the player's pick reflects their ambition, not only the train.

**Existing gate:** Is choosing between train types fun?

**Additional questions:**

- Can players explain why they chose a train and what plan they expect to use?
- Do they want to return for the train or approach they passed up, or does one option dominate?
- Do optional goals help players discover a different approach without prescribing the only correct choice?
- If different tools or character setups have been separately built, do they change the choice and execution? If not, leave that question open.

## 29. G15: the daily day and gate

**Career loop:** Real-world return test: does the ambition, the world response or the choice bring players back the next day?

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

**Career loop:** Shared ambition and shared consequences for a gang across days.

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

**Career loop:** A shared world lets one gang's actions change another's world, the optional human-rivalry ingredient.

**Existing direction:** A gang shares one day and camp.

**Review:** Revisit gang decisions on the line, a shared camp or hideout, who follows which train and how pursuit or recovery works across locations.

**Questions:** How does a group pick a camp or route without leaving individuals idle? Can players split up and reunite fairly under one day clock? If pursuers or loot recovery are separately added, can each player understand their own risks? Is a permanent hub, moving camp or lighter interface appropriate to an endless line?

## 32. After the prototype: later trains and deeper progression

**Career loop:** Revisit whether the career loop is enough or whether deeper progression is needed.

The order here is not set. These are **separate future reviews**, not a list that all needs to be built. Use evidence from the earlier gates to choose the next small test.

### Later trains and physical opportunities

**Ideas:** Cargo crate drops and horseback recovery, a tycoon's major target, then circus, cattle, mining, haunted and prison trains. Later alternatives to a bank vault may include a key hunt or dynamite.

**Questions:** Does each train introduce a repeatable, understandable decision or interaction? Can a solo player and a gang both participate? For heavy loot, where does the bag land, how is it recovered, and what makes going back worthwhile? For a secured car, are clues, keys, locks and loud alternatives fair and readable?

**Revisit (2026-10-29):** the prison transport train as the jail escape (break out from inside with no gear), the tycoon's private train as a career's final target, and hiding in a crate loaded onto the cargo train. See [Progression and replayability](Archived-Progression-and-replayability#bigger-ideas-a-hard-goal-varied-boarding-and-jail-2026-10-29).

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
