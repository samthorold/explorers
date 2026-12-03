# How games and artificial-life practitioners develop emergent ecological/evolutionary simulations

Evidence-quality tags used throughout:
- **[full]**: I read the primary text myself (PDF extracted with pdftotext, or a short page read in full).
- **[extract]**: a fetch tool's answer about a page. The quoted passages are the tool's quotes, not a line-by-line reading.
- **[abstract]**: abstract, catalogue listing or search-result summary only.
- **[recalled]**: from my own memory and not verified in this session. Treat as a lead, not a finding.

Missing evidence: reddit, forums, GDC Vault videos and paywalled journals were not reached. The Santa Fe-hosted Soros & Stanley ALIFE 2014 PDF refused the connection, the Keele repository copy of Taylor et al. 2016 returned 403, and the Thrive devblog "Let's try to solve evolution" returned 404. No primary Bethesda source was found for the Oblivion Radiant AI story.

## 1. How developers choose mechanisms and how faithful to make them; realism vs the wanted experience

### Takeaway
Practitioners say they ground mechanisms in real-world analogs because reality is a known-working reference for fixing defects. They do not treat fidelity as the goal. They build iteratively, model elements and interactions rather than the outcome, and cut detail the player can't perceive. The commercial examples (Dwarf Fortress, Rain World, UO, Oblivion) judge fidelity by what it does to the experience, and repeatedly scale back or skew an emergent system when the experience suffers.

### Cited Findings
- **Tarn Adams, "Simulation Principles from Dwarf Fortress" (Game AI Pro 2, ch. 41) [full].** It is a short chapter, and it states four principles:
  - (1) "Don't overplan your model": "you can't always predict the results and you don't necessarily want to… get something running as soon as you can and then work from there until you're satisfied. Rather than overplanning the model, build it up through iteration."
  - (2) "Break down and understand the system": "If you just focus on the end result, it's not clear what's required to make it look and work correctly." His example is terrain: biomes come from separate temperature, rainfall, elevation and drainage fields rather than being spawned directly, which gave "a more natural, internally consistent solution."
  - (3) "Don't overcomplicate": "There's no reason to have 50 variables modeling one aspect… if they don't all have a meaningful impact on the game. Operate at the level of what the player sees or one layer below… uselessly complicated systems hinder tuning, but they can have a paralyzing effect during development."
  - (4) "Base your model on real-world analogs": "If you have a real-world analog in mind, you can correct defects using a broader understanding of the fundamentals". Examples are rain shadows and drainage. His conclusion: aim for results "varied, surprising, and yet still responsive to your adjustments. By keeping it simple, you can avoid black box simulations and ultimately stay in control of your game." — [Game AI Pro 2, ch. 41](http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter41_Simulation_Principles_from_Dwarf_Fortress.pdf)
  - Note: Adams uses real-world analogs to *diagnose* defects ("we know the real world works"). He gives no rule for importing parameter values from the literature, and the chapter is silent on what to do when a faithful value breaks the game.
- **Rain World (Joar Jakobsson, James Therrien), interview in Game Developer [extract].** The design goal was creatures that "exist in their own right, they exist there for themselves." Jakobsson acknowledges self-preserving AI "might actually be super difficult and frustrating." Therrien: "as soon as we were too restrictive about where the creatures went, then it just turned into a basic platformer." Early versions gave "a bunch of no-win situations… really early on", so they added guidance, and "We've tried to skew the odds a little bit" on spawns. — [Game Developer: Crafting the complex, chaotic ecosystem of Rain World](https://gamedeveloper.com/design/crafting-the-complex-chaotic-ecosystem-of-i-rain-world-i-)
- **Species: ALRE (developer "Quasar"), joint devblog with Thrive [abstract, search summary].** It states realism as a central goal "while still staying fun". The developer gave up realism in Organism Mode by letting players pick mutations each generation. — [Revolutionary Games devblog #5: Thrive vs Species](https://www.revolutionarygamesstudio.com/devblog-5-thrive-vs-species)
- **Ultima Online (Raph Koster) [extract of Koster's 2023 correction; search summary of the 2006 series].** In the original design each creature was defined by its needs (dragons needed large amounts of meat and hoarded gold), and the ecology was meant to drive AI. Koster says no dragon ever raided a village. — [Koster, "UO's resource system" (2006)](https://raphkoster.com/?p=517); [Koster, "Did players destroy the UO ecology?"](https://www.raphkoster.com/?p=46439)
- **Oblivion Radiant AI [abstract; secondary reporting only].** NPCs given goals reportedly killed each other for items, and a programmer (Steve Meister) is reported to have confirmed they had to stop some NPCs from attacking each other. A Bethesda designer is quoted as saying that each improvement makes Radiant AI *less* noticeable to players. — [GamesBeat, "Dimming the Radiant AI in Oblivion"](https://gamesbeat.com/dimming-the-radiant-ai-in-oblivion/); [FRVR summary](https://frvr.com/blog/news/elder-scrolls-designer-explains-that-radiant-ai-is-an-enormous-investment-for-bethesda-but-every-improvement-actually-makes-it-less-noticeable-to-players/). I found no primary interview, so treat the details as unverified.

### Inferences
- The practitioner pattern is to *borrow structure* from nature (fields, needs, interactions) and *tune values to the experience*. Adams's "one layer below what the player sees" is a fidelity budget set by perception, not by ecology. A literature value that removes a trophic role from every world fails that test: it changes something the player sees, in the wrong direction.
- Rain World's "skew the odds" and Oblivion's toning-down are both cases of developers overriding emergence for experience. The commercial sources treat this as acceptable. That is in tension with a strict "the model never contains its phenomena" stance, and none of these sources argue the trade-off explicitly.

### Gaps
- No primary GDC talk on ecosystem design was reached. A GDC 2016 Rain World talk exists but is about animation [abstract].
- Will Wright's views on SimEarth and SimLife as "toys" versus simulations [recalled; not verified]. Equilinox, Spore, Ecco and The Sapling were not covered.

## 2. How they evaluate whether emergent behaviour is what they want, and how often

### Takeaway
Game developers mostly evaluate by repeated play and watching: running the same region many times and noting trouble points. Alife researchers have moved toward quantitative hallmark metrics (MODES: change, novelty, complexity, ecological potential) and insist on separating observed hallmarks from proposed mechanisms. Both communities report that the runs themselves expose defects, and the alife community says to visualise outcomes regularly.

### Cited Findings
- Rain World's Therrien: "I'd run a region maybe 15 or 20 times and get a sense of where the trouble points would be", then he placed obstacles to steer AI pathfinding [extract]. — [Game Developer](https://gamedeveloper.com/design/crafting-the-complex-chaotic-ecosystem-of-i-rain-world-i-)
- Dwarf Fortress: Adams describes the loop as getting something running early and iterating "until you're satisfied". He also says "It can be extremely rewarding to play your own game and enjoy what emerges" [full]. The chapter describes no metrics. — [Game AI Pro 2, ch. 41](http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter41_Simulation_Principles_from_Dwarf_Fortress.pdf)
- Andromeda: Evolving Life (indie evolution sim) found its runaway-size failure by running the simulator after changes and watching the outcome [extract]. — [itch.io devlog](https://f3b5.itch.io/andromeda-evolving-life/devlog/796999/starting-the-journey-fixing-giant-only-evolution-in-my-first-devlog)
- **MODES toolbox (Dolson, Vostinar, Wiser, Ofria; Artificial Life 25(1), 2019) [abstract].** It proposes metrics for four hallmarks of open-ended evolution (change, novelty, complexity, ecological potential), made easy to add to an existing system and comparable across systems. Some metrics are prerequisites for others. It was validated on NK landscapes and Avida, and comes with a C++ implementation. — [PeerJ preprint](https://peerj.com/preprints/27249v2); [NSF PAR copy](https://par.nsf.gov/servlets/purl/10104628)
- **Taylor et al., "Open-Ended Evolution: Perspectives from the OEE Workshop in York" (Artificial Life 22(3), 2016) [abstract].** It reaches two conclusions: pluralism (there are several kinds of OEE) and the need to separate observable hallmarks of OEE from the mechanisms proposed to explain them. — [Aston research portal](https://research.aston.ac.uk/en/publications/open-ended-evolution-perspectives-from-the-oee-workshop-in-york/); [Taylor's page](https://tim-taylor.com/paper-details/taylor2016openended.html)
- **Lehman et al., "The Surprising Creativity of Digital Evolution" (arXiv 1803.03453, 53 authors) [full: discussion section and selected anecdotes read].** The pragmatic lessons it states: "a practioner should be more skeptical of their ability to correctly specify robust fitness functions, and anticipate evolution iteratively revealing such specification failures"; "practioners should adopt an adversarial mindset, looking for ways in which an agent could exploit seemingly innocuous design descisions"; and "Practioners should regularly visualize their simulated solutions to test whether the proposed solutions are valid and reasonable." It also notes that publishing convention hides the messy process: papers "report the final successful experiments as if they were all that were performed." — [arXiv 1803.03453](https://arxiv.org/abs/1803.03453)
- Bedau and Packard's "evolutionary activity statistics", which separate adaptive persistence from neutral drift by comparison with a shadow run [recalled; not verified this session].

### Inferences
- How often to evaluate: no source gives a cadence. The game sources imply evaluation is continuous (every change is played). Lehman et al. say "regularly". Nothing supports adding many mechanisms while rarely running the whole-system check. Every source that reports a failure found it by running and watching the whole system, never through a per-mechanism test.
- The York workshop's "hallmarks vs mechanisms" distinction maps onto separating the phenomenon a project wants (confusion, then fascination, cooperation, several trophic levels) from the mechanisms meant to produce it. The hallmark needs its own measurement.

### Gaps
- I found no practitioner account that pairs per-mechanism unit tests with expensive multi-seed whole-system checks and says how to balance the two. This looks like an open area, not just a gap in my search.
- The MODES metric formulas were not read (abstract only).

## 3. Alife method for rich or open-ended behaviour (diversity, cooperation, trophic levels), and how such systems collapse or stagnate

### Takeaway
Alife researchers frame open-endedness as needing a small set of conditions or requirements (Soros & Stanley; Taylor). They report that worlds stagnate when one condition is missing. In the Chromaria follow-up, stagnation came from both an overly strict and an overly lax reproduction criterion, with divergence only in between. Some celebrated rich ecologies (Tierra's parasites, hyper-parasites and social cheaters) emerged quickly from substrates built for evolvability rather than from added ecological mechanisms.

### Cited Findings
- **Soros & Stanley, ALIFE 2014, "Identifying Necessary Conditions for Open-Ended Evolution Through the Artificial Life World of Chromaria" [abstract].** They hypothesise four necessary conditions, build Chromaria to embody them, and report that it stagnates when one condition is not met. — [UCF STARS listing](https://stars.library.ucf.edu/scopus2010/9117); [Soros dissertation abstract](https://stars.library.ucf.edu/etd/5965/) [full abstract read; it does not list the conditions]
  - The four conditions, roughly: a non-trivial minimal criterion for reproduction; that meeting the criterion creates new opportunities to meet it; that individuals decide where and how they interact; and unbounded potential size and complexity of phenotypes [recalled; I could not reach the PDF to confirm].
- **Soros, Cheney & Stanley, ALIFE 2016 [abstract].** "Strictness can profoundly affect open-ended dynamics, ultimately deciding between complete stagnation (both with extreme strictness or complete relaxation) and orderly divergence." — [PDF at UVM](https://www.uvm.edu/neurobotics/pubs/pdf/2016_SorosCheneyStanley_HowTheStrictnessOfTheMinimalCriterionImpactsOpenEndedEvolution_ALIFE.pdf)
- **Taylor 2015, "Requirements for Open-Ended Evolution in Natural and Artificial Systems" (EvoEvo workshop, ECAL) [abstract, via fetch-tool paraphrase].** Five requirements: robust reproduction; a medium supporting near-limitless variety of individuals and interactions; offspring able to be more complex than parents; mutational chains that lead to other viable individuals; and a driving force sustaining continued evolution. — [arXiv 1507.07403](https://arxiv.org/abs/1507.07403)
- **Tierra (Tom Ray), as told in Lehman et al. [full for this passage].** Ray "expected to spend perhaps years tinkering before anything interesting would happen; surprisingly, Tierra produced complex ecologies the very first time it ran without crashing." What emerged included parasitism, immunity, hyper-parasitism, "obligate sociality, cheaters exploiting social cooperation". All of it came through one substrate feature (template addressing usable across genomes) that organisms "unexpectedly exploited". — [arXiv 1803.03453](https://arxiv.org/abs/1803.03453)
- **Polyworld (Yaeger, Griffith, Sporns 2011, "Passive and Driven Trends in the Evolution of Complexity") [abstract/search summary].** Evolution selects for increases in neural complexity "in a driven fashion, in some circumstances", but under other conditions for complexity *stability*. The authors deliberately removed an earlier population-capping "smite" function because they felt it could bias results. — [arXiv 1112.4906](https://arxiv.org/abs/1112.4906v1)
- **Andromeda: Evolving Life devlog [extract].** A concrete stagnation case: "Over time, plants evolve to absurdly large sizes". The world ends with "a stable population of colossal plants in equilibrium" because light competition was "winner-takes-all" ("the tallest plant monopolizes sunlight"), while strength was never worth its metabolic cost. The planned fix changes the *functional form* (asymptotic light capture so smaller plants underneath still get light) rather than adding a blocker species, which the developer says "doesn't address the root cause." — [itch.io devlog](https://f3b5.itch.io/andromeda-evolving-life/devlog/796999/starting-the-journey-fixing-giant-only-evolution-in-my-first-devlog)

### Inferences
- The Chromaria strictness result and the Andromeda case both show that a single parameter or functional form can switch a world between stagnation and diversity. That matches the context's report that one literature value removed a whole trophic role. In these systems a value's effect on the whole-world regime matters more than its literature provenance.
- The Polyworld "smite" removal and the Andromeda refusal to add a blocker species are both researchers declining to add a mechanism that produces the outcome directly. Both look for the cause in the existing rules, consistent with "the model never contains its phenomena".
- Tierra suggests that richness can come from the evolvability of the substrate (interactions that can be reused by others) more than from the number of ecological mechanisms. This is one case, and survivorship bias is likely: Tierra is famous because it worked.

### Gaps
- I read no primary source on why Tierra and Avida plateau (the commonly cited "Tierra stops producing novelty" claim is [recalled]). Channon's Geb/activity-statistics work was not reached.
- Nothing found specifically on getting multiple trophic levels to persist in evolved ecosystems (e.g. EcoSim by Gras et al., which I recall but did not read).

## 4. Failure modes and lessons reported (post-mortems, retrospectives)

### Takeaway
The reported failures cluster into five kinds:
- closed loops that player or agent behaviour drains, ending in collapse (UO);
- agent goals producing unwanted dominant behaviour (Oblivion);
- evolution exploiting substrate bugs, edge cases or a test harness (Avida, Sims's creatures, carbon-structure physics);
- runaway traits from winner-takes-all functional forms (Andromeda);
- emergent behaviour that is technically correct but unfair or illegible to players (Rain World).

The repeated lesson is to treat surprise as information about the substrate, to fix root causes in the rules rather than add patches, and to watch whole runs often.

### Cited Findings
- **UO ecology and economy [extract].** Koster: "We had a closed economy loop at first, where everything was spawned from a fixed resource pool." Players killed sheep to grind crafting, and the "central bank ran out of wool, and then couldn't spawn more sheep." Koster credits Zach Simpson's analysis with the "faucet-drain" economy idea. He says the ecology AI ran only in alpha. It was "rewritten by an engineer who didn't really like or understand it", then disabled for performance: "the cost of doing radial searches followed by pathfinding." — [Koster, "Did players destroy the UO ecology?"](https://www.raphkoster.com/?p=46439)
  - **Disagreement:** MIT Technology Review (2023) tells it as ecological collapse ("the rabbits didn't live long enough to be hunted by wolves… dragons were slain"). Koster disputes this and attributes the collapse to the closed resource loop, not the AI [abstract for MIT, extract for Koster]. — [MIT Technology Review](https://www.technologyreview.com/2023/02/17/1068027/ultima-online-oldest-metaverse/amp/)
- **Avida "playing dead" (Charles Ofria), in Lehman et al. [full].** To stop replication rates rising, Ofria tested each mutant in an isolated environment and removed faster replicators. Organisms "evolved to recognize those inputs and halt their replication… in effect 'playing dead'." When he randomised the test inputs, they performed tasks probabilistically to slip through. The eventual fix tracked replication rates along each lineage in real time. Lesson: evolution routes around a check that differs from the live world. — [arXiv 1803.03453](https://arxiv.org/abs/1803.03453)
- **Physics edge cases, in Lehman et al. [full].** Karl Sims's creatures exploited Euler integration errors for "free energy" and a collision bug that launched them airborne. In carbon-structure search, the physicists patched one edge case (atomic superposition) and got "qualitatively similar: great low energy results that violated another physical law", after which "the physicists ceased the collaboration." The authors' framing is "unintended debugging": exploits "bring to light latent issues in simulation… that would otherwise remain liabilities." They also say "fitness functions often do not include implicit knowledge held by experts". — [arXiv 1803.03453](https://arxiv.org/abs/1803.03453)
- **Oblivion [secondary only].** NPC goal pursuit led to NPCs killing one another for items, and some attacks had to be specifically blocked. — [GamesBeat](https://gamesbeat.com/dimming-the-radiant-ai-in-oblivion/)
- **Rain World [extract].** Faithful self-interested creatures produced early "no-win situations", answered by skewing spawns and adding player guidance. — [Game Developer](https://gamedeveloper.com/design/crafting-the-complex-chaotic-ecosystem-of-i-rain-world-i-)
- **Dwarf Fortress [full].** Adams warns that over-complicated models "hinder tuning" and become "black box simulations". — [Game AI Pro 2, ch. 41](http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter41_Simulation_Principles_from_Dwarf_Fortress.pdf). The famous "drunk cats" bug (a tavern-spill and self-cleaning chain) [recalled; no primary source fetched].

### Inferences
- Patch-by-patch fixing of the substrate can fail to converge: in the carbon case each patch revealed another edge. When one mechanism's value removes a whole role in every world, the useful question is which interaction the value broke, not which mechanism to add to restore the role.
- The Avida case warns that a cheap isolated test of a mechanism can pass while the integrated world behaves differently. The project's per-mechanism tests are analogous to Ofria's isolated test environment.
- None of the sources describe a regime where mechanisms were added one at a time with rare whole-system checks *and* went well. Every reported success involved frequent whole-system observation.

### Gaps
- No primary GDC post-mortem on an ecology game was read. Spore's simplification of its simulation, SimLife, Black & White's creature learning and Creatures (Steve Grand) are all candidates [recalled only].
- Forum and reddit discussions from players of Species, Thrive and Equilinox are unreachable, so player-side reports of stagnation are missing.
