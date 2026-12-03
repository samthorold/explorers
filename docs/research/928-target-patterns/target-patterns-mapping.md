# Target patterns: how the literature frames them, and what explorers has

Draft for the owner's review before the open session (#928). Sources and evidence notes: `notes-pass2/framing_patterns.md` and `pass1-developing-emergent-models.md` in this folder. Tags: [full] read in full, [extract] a fetch tool's account, [abstract], [recalled]. Everything under *Mapping* and *What follows* is my inference, not the sources'.

## 1. What a target pattern is, in the literature

**A pattern is a system-level regularity "beyond random variation"** that the model must be able to produce, chosen *before* the model's structure (Grimm et al. 2005 [full]; Grimm & Railsback 2012 [extract]). Its job is to decide structure and filter settings, not to describe the model after the fact.

**A well-framed pattern states four things** (the lynx dispersal model, Kramer-Schadt et al. 2007 [full], is the best template found):
- *what is measured*, at *what level of organisation* (individual path, population, landscape);
- *over what window*;
- *a reference*: a value, a sign, or a shape;
- *a pass rule*, with its threshold set from the reference's own spread (there, by resampling the field data), not chosen by taste.

**Patterns differ in filtering power.** Strong patterns (cycles, spatial structure, a striking shape) are hard to meet; weak ones ("often qualitative", aggregate growth, power laws) are met by many rival mechanisms (Grimm et al. 2005 [full]). In the lynx study the simple movement models passed single patterns often but **passed all four jointly 0 % of the time**, against 11–18 % for the habitat-dependent ones, and one pattern did most of the rejecting (Kramer-Schadt et al. 2007 [full]). Power is measured empirically, by pass-rate tables; no source gives a formal measure or a required number of patterns.

**Patterns are used together, on one model, in a fixed sequence:**
1. They decide which structure must be present for them to "allow, but not force" emergence.
2. Alternative submodels, including a deliberately too-simple null, are each run against **all** the patterns; one that fails any is rejected (strong inference).
3. The same filters over parameter space leave a **cloud** of acceptable settings, not a point.
4. Some patterns are **held back** from steps 1–3 as secondary predictions. Meeting those is the strongest evidence, and the rarest in practice.
(Grimm et al. 2005 [full]; Kramer-Schadt et al. 2007 [full]; economics' "indirect calibration" mirrors it, Fagiolo, Moneta & Windrum 2006 [full].)

**A qualitative pattern is turned into a test** by a statistic and its sampling distribution over seeds: the Beveridge curve's negative slope becomes a slope statistic compared against its Monte Carlo distribution (Fagiolo et al. 2006 [full]).

**Fields with no field data (the explorers case) name two risks** and their remedies (Heine, Meyer & Strangfeld 2005 [full]; Fagiolo et al. 2006 [full]):
- *ad hocery*: facts chosen or bent to fit the model; *immunisation*: contrary results waved off as noise.
- Remedies: state the facts in advance, openly, with how they were derived; for each, identify the mechanism that produces it and check it is not produced by tuning or by an unfalsifiable assumption.
- Purely qualitative models validated against their designers' own targets risk being "auto-referential".
- Artificial life reads hallmarks against **null controls** (a shadow run with selection randomised), because hallmarks can be met trivially (Dolson et al. 2019 [full]).
- Game generators: metrics must measure "emergent properties ... rather than simply using the same parameters that were used to guide the generator" (Smith & Whitehead 2010 [full]).

**Reported failure modes of framing:** patterns too general; one pattern met for the wrong reasons; patterns chosen after seeing results; a pattern met by tuning; a hallmark met trivially; a fact set no real system shows all at once (no single asset shows all 11 of Cont's stylised facts); results that depend on the window or time base.

**Open in the sources:** how strict a pass rule should be (the ecologists warn against too strict, the economists against too loose); how many patterns; how to measure their correlation.

## 2. Mapping: what explorers has

The end state (`docs/system-design/end-state.md`) has three parts. Only part 2 and part 3 are system-level patterns in the literature's sense; part 1 is submodel verification.

| Family | Literature's role | Level | Strong or weak | Stated as a pattern (measure, window, reference, rule)? | Has a test | How it is used |
|---|---|---|---|---|---|---|
| S1–S28 (physics) | Submodel verification (Railsback's "each submodel tested alone"), not patterns | One rule, few agents | n/a | Exact rules, yes | 9 rungs pass (S20–S28); S1, S2 have proptests not under their rule; the rest none | Admission is by domain grounding (one physics), not by any pattern |
| G (decomposer guild) | A pattern: a functional group persists on a resource | Mesocosm community | Moderate: a persistence-with-births criterion | Yes, fully: window (second half of 3,000 ticks), measure (≥ 5 members, a birth), stopping rule over seeds 1–5 | Rung 0 only; rung 3 never read | Read on its own mesocosm, with its own recalibrated parameters; gates M1, M2, M4 |
| Sp (specialists hold energy) | A pattern (a community-composition fact) | Scenario community | Moderate | Yes: measure (mixotroph share of living energy), horizon, rule over 8 seeds | Written, ignored as a long run, never read | Read on its own scenario file; closed off by ρ = 1 |
| P1, P2–P5, P8 | Patterns, of the weak kind: each is "a failure mode is not the modal outcome" | World (atlas) | **Weak**: directional, refuted only by a modal failure; sensitivity never measured | Partly: measure named (the evaluator's indicator), window implicit, no reference value | None | Read on the atlas, whose worlds genesis **selected on these same criteria** (below) |
| P6, P7 | Patterns without a measure | World | Undefined | No: "refuted line not yet declared", no detector | None | — |
| M1 (colonisation overshoot) | A strong pattern: a shape over time after a perturbation, against a control | Patch | **Strong** (peak and decline against a paired control) | Yes, fully, though the margin is "not yet declared" and the sign alone passes | None | Own mesocosm; blocked by G |
| M2–M5 | Strong patterns in intent | Patch | Strong in intent | No: "rule not yet declared" | None | Own setups; M2, M4 blocked by G; M5 needs network redistribution |

## 3. What follows

1. **No system-level pattern has ever been read under its rule, and none runs in the loop.** The only checks the loop runs are submodel verifications. So for the whole run of ten mechanisms there was no pattern against which "progress" could mean anything; the literature's sense of progress (some settings still satisfy every pattern) had nothing to apply to.

2. **The part 2 patterns are met by construction on the panel they are read on.** Genesis's seed fitness is the mean of oscillation, clustering, coexistence duration and demographic turnover (P2–P5), and a cell's score is `L² · F`, `L` the share of its seeds that pass the gates extinction, energy death, lockup, monoculture and generalist dominance, the failure modes that refute P1–P5 and P8 (`genesis-search.md`, *A seed's fitness*; *A cell's fitness*). The search climbs toward worlds that pass them, and the recipe is picked from the top of that order. Reading P1–P8 on the atlas then tests the search, not the world: this is Smith & Whitehead's warning exactly, and the literature's step 4 (held-back patterns) is missing. The design does say instruments are not parts; it does not yet say which patterns are held back from the search.

3. **Our patterns are read one per setup, never jointly on one model.** G and M1 read the decomposer mesocosm with its own recalibrated parameters (#766), Sp its own scenario file, part 2 the atlas. The design says requiring every phenomenon in one reference setup is the wrong test, and that is compatible with the literature, which takes patterns from different conditions. What the literature requires and we lack is **one structure and one parameter set** behind all of them. Each setup tuned on its own is per-pattern fitting, and the lynx result says single patterns pass rival structures easily: joint passing is where the filtering is.

4. **The patterns are chained, not pooled.** M1, M2 and M4 are blocked by G; G has never held above rung 0; P1 and Sp were closed by ρ = 1. The literature runs all patterns against every candidate and counts joint passes. A chain means one stuck pattern hides every other, which is why the run had no readable signal at all.

5. **Structure is admitted by grounding, and the patterns never vote on it.** One physics admits a mechanism because the domain says it holds, and forbids admitting one because a reading passed. The literature admits structure because patterns require it, and protects against fitting with null submodels and held-back predictions. Both aim at "the model never contains its phenomena". Ours protects against fitting by never letting patterns choose; theirs by letting patterns choose among rivals and then testing on patterns not used to choose. Ours leaves no route by which a pattern can reject a grounded mechanism (ρ = 1 removing a role had nowhere to register except an owner's stop rule).

6. **Our targets come from real ecology, but the world predicts no real ecosystem.** That puts us between the ecologists (patterns from field data) and the economists (stylised facts): our hypotheses are, in effect, stylised facts of ecology. The economists' risks apply: are they stated in advance (yes, the rules are declared first); could a fact set be one no real ecosystem shows all at once (unexamined; Cont's case shows it can happen); is each produced by a mechanism and not by tuning (the one-physics rule's purpose, but see 2).

7. **Weak and strong are unbalanced.** The patterns that run on the cheap end (part 2) are the weak ones; the strong ones (M1–M4) are the most expensive and the most blocked. The lynx result suggests one strong pattern does most of the rejecting, so the strong patterns are the ones whose absence from the loop costs most.

8. **What is missing from how a pattern is stated:** a reference value or shape for part 2 (only "not the modal failure"), thresholds set from a measured spread (every directional rule says sensitivity is not measured), null controls in the artificial-life sense (a shadow run), and for P6, P7, M2–M5 a measure at all.

## 4. Questions this puts to the open session

- Which patterns are the end state's *joint* filter, read together on one structure and one parameter set, and which are held back as secondary predictions? Which may genesis select on, and which never?
- Are mesocosms with their own parameters acceptable setups, or must every setup share the world's parameters and differ only in starting state and trigger?
- Should a pattern be able to reject a grounded mechanism, and if so how, without letting a reading admit one?
- Which strong pattern can be made cheap enough to sit in the loop?
- Does the set of ecological stylised facts we target co-occur in any real ecosystem, or is it a set no one system shows?
- The game's targets (confusion, wonder, symbiosis) are outside the end state by design. Is that still right, given the literature's view that targets are what decide structure?
