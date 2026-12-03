# Judging progress and preventing drift in individual-/agent-based model development

Evidence-quality key, used on every finding:
- **[full]**: the source text was read (in whole or in its relevant sections).
- **[extract]**: a fetch tool's answer about a page, with the passages it quoted. The page was not read line by line.
- **[abstract]**: from an abstract, index page or search snippet only.
- **[recalled]**: from my own background knowledge and not re-read this session. Check before relying on it.

Most-read source: Railsback, Bliven, Grimm & Kelter (2026), "Testing NetLogo model code", *Ecological Modelling* 520:111669 (open access). I read its abstract, introduction, §3 (implementation cycle, steps 1–5) and §8 (documenting tests) in full, from the PDF via pdftotext. Its sections on error types and methods were read only in part.

## Q1. What do modellers test a changed model against, and how do they decide it is better or worse than before?

### Takeaway
The literature compares a model against three things: its own written description (verification), independent implementations or tractable special cases of its parts, and multiple observed patterns at different scales, each used as a filter (pattern-oriented modelling). It has almost nothing on comparing version N+1 with version N as a routine step. The nearest it comes is "update the tests with each release" and replication or docking studies, which compare two implementations statistically. Choosing "better" is framed as passing more independent patterns, not as improving one score.

### Cited Findings
- **The recommended cycle puts testing at every stage, not at the end.** Railsback et al. (2026) recommend drafting a written description, testing each submodel on its own, coding while keeping the description in step, then thorough code testing. "As the model is then used and revised, the written description, code, and code tests are all updated." [full] [Railsback et al. 2026, Ecol. Model.](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **Each non-trivial submodel is first built and explored alone,** in a spreadsheet, R or MatLab, "under all conditions that could occur in the full model". That separate build later serves as the independent reference the full code is tested against. "It is far easier to find and solve problems one submodel at a time than by analyzing the full model." [full] [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **Revisions come as releases.** Step 5 says revisions "can be made more efficient and less error-prone by producing new versions ('releases') with carefully updated written descriptions, documentation of where changes were made in the software, and updated tests of the revised code." This is the only explicit version-to-version guidance I found. It speaks of updated tests, not of re-reading emergent outcomes against the previous release. [full] [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **Galán et al. list what to compare against when looking for errors and artefacts:**
  - re-implementing the model in another language or paradigm;
  - analysing tractable cases ("Any disparity will be an indication of the presence of errors");
  - extreme cases that are "perfectly understood", such as no agents, few agents or extreme parameter values;
  - rerunning on other platforms and random-number generators;
  - trying alternative accessory assumptions.

  The fetch tool reported that the paper does not discuss incremental development or comparison with previous versions. [extract] [Galán et al. 2009, JASSS 12(1)1](https://www.jasss.org/12/1/1.html)
- **Errors and artefacts are different things.** An error is non-compliance with the developer's own specification. An artefact is a significant result caused by an "accessory assumption that is considered non-significant by the developer" when it is in fact significant. [extract] [Galán et al. 2009](https://www.jasss.org/12/1/1.html)
- **Pattern-oriented modelling (POM) treats each observed pattern as a filter.** Patterns at several scales and levels are used to choose model structure, test or select submodels, and calibrate. Each pattern rejects unacceptable models or parameter sets. One pattern is usually insufficient because of equifinality. Secondary predictions, meaning patterns not used in building the model, are taken as the strong evidence of structural realism. [abstract] [Grimm & Railsback 2012, Phil Trans B](https://www.bohrium.com/paper-details/pattern-oriented-modelling-a-multi-scope-for-predictive-systems-ecology/813350799018033152-5016); [Topping, Dalkvist & Grimm 2012, PLoS ONE](https://pmc.ncbi.nlm.nih.gov/articles/PMC3457952) (fetch blocked; only search snippets seen).
- **The POM filter applied to parameters (one plant-model study):** the model was run for 10,000 parameter sets and 22 survived the pattern filters. [abstract] (search snippet via [sciencegate, Ann. Bot. 2020](https://www.sciencegate.app/document/10.1093/aob/mcaa016))
- **"Evaludation" splits judging a model into six elements, tied to the modelling cycle:** data evaluation, conceptual model evaluation, implementation verification, model output verification, model analysis, and model output corroboration. The point is that quality is established "throughout all stages of model development, analysis, and application", not by one final validation. [abstract] [Augusiak, Van den Brink & Grimm 2014, Ecol. Model. 280](https://econpapers.repec.org/RePEc:eee:ecomod:v:280:y:2014:i:c:p:117-128); [Grimm et al. 2014 TRACE, Ecol. Model. 280:129](https://ideas.repec.org/a/eee/ecomod/v280y2014icp129-139.html)
- **When "validation" against data is out of reach, documented testing may be the only evidence.** "For many models, further 'validation,' such as by comparing results to empirical data, is beyond our capabilities; in such cases, documentation of software testing may be the only evidence we can provide that we take credibility seriously." [full] [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **Replication shows how two implementations are judged equivalent.** Wilensky & Rand (2007) used Axtell et al.'s standards (numerical identity, distributional equivalence, relational alignment) and aimed for distributional equivalence:
  - They ran each model 10 times and compared means and standard deviations by t-test. They noted that ten runs made equivalence hard to demonstrate.
  - The mismatches came from order of events (birth before interaction), an unshuffled agent list that gave some agents first access to scarce space, a misread output measure, and an unstated reset timing.
  - After alignment, one measure (cooperation) still differed at the 95% level. They set it aside because the original claims were about ethnocentrism.

  [extract] [Wilensky & Rand 2007, JASSS 10(4)2](https://www.jasss.org/10/4/2.html)

### Inferences
- The field's answer to "is the changed model better?" is structural: does it still pass, or now pass, more independent patterns, especially ones it was not tuned to? For a game-serving model, the declared end-state hypotheses play the role of POM's patterns. Ten mechanisms added without reading them means ten structural changes went unfiltered.
- No source describes a standard "re-read the emergent patterns after each change" gate. Practitioner guidance stops at "update the tests". That is a real gap in the literature, not only in this search.
- Wilensky & Rand's case shows that small accessory choices (update order, agent ordering) move emergent measures enough to be detected statistically. A mechanism's own unit test would not catch that.

### Gaps
- I could not read the full text of Augusiak et al. (2014) or Grimm et al. (2014, TRACE): one has no open copy, and the HAL copy of Ayllón et al. (2021) was bot-blocked. So I have no detail on how evaludation treats re-evaluation after a revision.
- The full text of Topping et al. (2012), a post-hoc POM retest of a large model (ALMaSS field vole) developed over years, was blocked. It is the most directly relevant case of testing a model late rather than throughout, and worth reading.
- [recalled] Grimm et al. (2005, *Science* 310:987) "Pattern-oriented modeling of agent-based complex systems" and Grimm & Railsback (2005, book) describe a "Medawar zone" of intermediate complexity, where a model reproduces multiple patterns, and adding structure only when a pattern is missed. Not re-read this session.

## Q2. How do they handle evaluations that are stochastic and expensive? Is there a cheap stand-in, and what goes wrong when it stops measuring what it should?

### Takeaway
The literature has methods for sizing replicate runs and for reducing comparison noise. Its cheap stand-ins are submodel-level tests, extreme cases and tractable special cases, with full multi-seed analysis done less often. I found no source that names the failure "a cheap check silently stops measuring". The nearest are two warnings. Calibration and macro-level robustness hide code errors. And code exercised only under rare conditions goes untested by ordinary runs.

### Cited Findings
- **Choosing the number of runs.** Lee et al. (2015) review four methods:
  - the coefficient-of-variation stabilisation of Lorscheid et al. (their ε=0.01 example reached n=1000; biased for outcomes near 0);
  - windowed variance of variances (a "semi-subjective" 0.20 criterion; about n=400 in a Gaussian example);
  - confidence-interval-bound variance;
  - power analysis from a target effect size (d=0.5 gave n≈64; d=1.0 for a Birth Rate ABM gave n≈18–19).

  Minimum sample size "partly relies on the analytical objective". [extract] [Lee et al. 2015, JASSS 18(4)4](https://jasss.soc.surrey.ac.uk/18/4/4.html)
- **Too many runs turn trivial differences into significant ones.** Lee et al. warn that "a large sample size can easily classify a minute difference as being significant". They recommend effect sizes (Cohen's d), BIC or Bayes factors, stricter critical values, or a ceiling on runs. [extract] [Lee et al. 2015](https://jasss.soc.surrey.ac.uk/18/4/4.html)
- **What practitioners actually do with run counts.** Lee et al. cite Angus & Hassani-Mahmooei's survey of over 100 JASSS papers: "sample sizes of 100 or less are common", and sizes are "too low, conveniently selected, or exorbitantly high". They also cite Hamill (2010) that stability approaches "remain either underused or unknown". [extract] [Lee et al. 2015](https://jasss.soc.surrey.ac.uk/18/4/4.html) (the underlying surveys were not read)
- **The cost of sensitivity analysis.** One-at-a-time variation with 10 parameters covers "only 0.25% of the input space". Variance-based sensitivity analysis needs "M(k+1) model runs where M>1000". Meta-models or emulators are offered as the cheap stand-in. [extract] [Lee et al. 2015](https://jasss.soc.surrey.ac.uk/18/4/4.html)
- **Common random numbers cut comparison noise.** Klein, Abeysuriya, Stuart & Kerr (2024, arXiv preprint) say that "small changes between simulations cannot be reliably differentiated from stochastic noise resulting from misaligned random number realizations". Aligning random-number streams between scenarios reduces the runs needed for a given standard error, "with levels exceeding 10-fold for some applications". The abstract frames this as comparing scenarios, not code versions. [abstract] [Klein et al. 2024](https://arxiv.org/abs/2409.02086)
- **Macro-level robustness hides bugs.** Galán et al. quote Axtell & Epstein (1994): the robustness "of macrostructures to perturbations in individual agent performance … is often a property of agent-based-models and exacerbates the problem of detecting 'bugs'". [extract] [Galán et al. 2009](https://www.jasss.org/12/1/1.html)
- **Calibration hides errors, and rarely exercised code goes untested.** In simple models fitted to data, "minor programming errors may be compensated for and hidden by the calibration process". In mechanistic models, "Many parts of the code may be important only under unusual or extreme conditions, so mistakes in them may not be readily noticed or compensated for by calibration to more common conditions". [full] [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **Plausible-looking output is not evidence.** ABM code "is not easily verified by simple methods such as spot-checking a few calculations or making sure results look reasonable". The tools NetLogo provides "can give inexperienced users the illusion that undetected errors are unlikely". [full] [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **Logic errors are the hardest to detect.** Finding them requires detailed test output from key submodels, analysed graphically, statistically, by tracing individual agents, or against an independent implementation. [full, abstract section] [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **The likelihood of a stochastic simulation model is usually not computable.** Inference proceeds by summary statistics, an approximated likelihood, and efficient sampling (ABC, POM). Choosing summary statistics is a necessary reduction. [abstract] [Hartig et al. 2011, Ecol. Lett. 14:816](https://www.pubmed.gov/21679289/)

### Inferences
- Galán's warning applies directly to the budget check that kept passing. A check of an aggregate is exactly what macro-level robustness lets pass while a component is wrong or missing. The literature's remedy is to check the component itself against an independent calculation, not to rely on the aggregate.
- Railsback's "code important only under unusual conditions" matches a calibrated parameter set that stops producing viable worlds. A mechanism can pass its own cheap test in typical conditions and still change behaviour at the viability boundary. Only a full-model reading shows that.
- Because the model is deterministic per seed, it gets common random numbers for free when comparing version N with N+1 on the same seeds. Klein et al. suggest this can make before/after readings much cheaper than independent replicates. But adding a mechanism that draws random numbers shifts the streams. Whether the model keeps them aligned across versions decides whether the benefit holds. That is my inference; the paper did not discuss model versions.
- Lee et al.'s warning cuts the other way too. Reading rules declared beforehand should state an effect size that matters, not only significance. Otherwise cheap many-seed runs will flag trivial changes.

### Gaps
- I found no source that explicitly discusses a test or metric that silently went stale (stopped covering a new cost) in an ABM. In software-engineering terms this is test-oracle decay or Goodhart's law [recalled], but I found no ABM-specific treatment.
- Explicit two-lane designs (fast checks in the loop, expensive readings at milestones) are not described in the ABM sources I read. Railsback et al.'s cycle implies them (submodel tests during coding, full analysis in step 4), but no cadence is given.

## Q3. How do they document the testing trail through development, and does it change what they do?

### Takeaway
The established answer is TRACE: a standard structure for documenting a model's development, testing and analysis, kept day by day as a "modelling notebook" since Ayllón et al. (2021). Its claimed benefits are better design, easier re-testing after revisions, and credibility. I found no empirical evidence that keeping it changes outcomes. A 2024–25 literature check found almost no published models that even mention how their code was tested.

### Cited Findings
- **TRACE documents the evaludation elements.** Grimm et al. (2014) redefined TRACE as "a tool for planning, performing, and documenting good modelling practice". It is organised around the evaludation elements, so the documentation follows the modelling cycle. [abstract] [Grimm et al. 2014](https://ideas.repec.org/a/eee/ecomod/v280y2014icp129-139.html)
- **Ayllón et al. (2021) propose modelling notebooks.** Modellers would keep a running record of their iterative work, like a laboratory notebook, with a standard structure and terminology taken from TRACE, and later compile TRACE documents from it. Claimed benefits: "improved and efficient model design, analysis, testing, and application", acceptance, reuse, replicability. [abstract] [Ayllón et al. 2021, Env. Model. Softw. 136:104932](https://agris.fao.org/search/en/records/65decb400f3e94b9e5d17a1a)
- **Railsback et al. on what to record and why:**
  - Record "what parts of a model's software have been tested, how they were tested, what problems and errors were found, and how they were fixed".
  - The record "helps modelers make sure the testing process is thorough yet efficient (e.g., by making it easier to re-test models after revisions)".
  - The notebook is "likely to be the only documentation of less-formal testing methods", such as watching the View, which "often find the most important problems".
  - It also records "what the modeler chose not to do or put into the model and why".
  - Final tests should be "annotated and archived".

  [full] [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **How rarely testing is reported.** Railsback et al. searched 69 JASSS papers (2024–25) and about 160 *Ecological Modelling* papers (2025). They "found only three papers that described how model code was tested or even explicitly mentioned code testing, and none of those used formal or documented tests". They conclude "many published studies are based on model software likely to contain undiscovered errors". [full] [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **Writing and testing code improves the written description.** It "almost always identifies parts of the written description that are incomplete or ambiguous". The guidance is to update the description as each ambiguity is resolved so it "exactly matches the software". [full] [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **Replication exposes what documentation leaves out.** Wilensky & Rand found that textual descriptions left gaps that surfaced only during re-implementation (the timing of a reset was "not clear"). They recommend publishing at least pseudo-code. [extract] [Wilensky & Rand 2007](https://www.jasss.org/10/4/2.html)
- **AI-written code raises the stakes.** "we cannot assume that AI will identify and ask the modeller to resolve the inevitable ambiguities and errors in the model description that the AI is trying to implement, instead of simply making something up." Documented code testing is called "essential for making sure AI-generated code is accurate and documented in sufficient detail". [full] [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)

### Inferences
- TRACE's notebook records what was tested and when. Applied here, it would have shown at a glance that none of the expensive readings were done across ten mechanisms. The project's hand-kept register serves the same purpose. Its value depends on recording "not read since change X", which is exactly what TRACE's per-element structure prompts for.
- Railsback et al.'s point about AI-generated code bears directly on agent-driven development. An agent filling gaps in a design description "by making something up" is a named risk, and documented tests are the proposed control.

### Gaps
- I found no study measuring whether TRACE or notebook use changes error rates, drift or outcomes. All claimed benefits come from the proponents (largely the same UFZ group), and the evidence offered is experience and worked examples. Uptake is also undocumented in what I read.
- I could not read the Ayllón et al. full text (HAL blocked), so I don't know whether it reports user experience or case studies.

## Q4. What do they say about drift (tuning to the last result, untested changes accumulating, tests going stale), what prevents it, and what evidence is there?

### Takeaway
Drift is described mostly by its symptoms: projects "extensively delayed, or even fail completely" through undetected errors, calibration masking errors, and artefacts from accessory assumptions. The remedies are testing throughout, independent references for each submodel, multiple-pattern filters against equifinality and overfitting, and documented test archives that are re-run on each release. The evidence that they work is practitioners' experience plus the replication studies that show what goes wrong without them. I found no controlled or survey evidence.

### Cited Findings
- **Projects fail when hidden errors go unsearched.** "in our extensive experience supervising graduate students and other beginning ABM developers, many projects are extensively delayed, or even fail completely, because developers did not adequately search for hidden code errors." [full] (practitioner experience, not a study) [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **The failure modes the cycle is meant to prevent:**
  - coding before the design is thought through;
  - over-designing before implementation reveals problems;
  - believing a model "appears not to work when the problems are due only to programming errors";
  - communicating results later found invalid;
  - "inefficient implementation and testing of later versions of the model".

  [full] [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **Test continuously.** The paper promotes "the understanding that all software contains errors until we look for them, and that modeling is much more efficient when we test code throughout its development". Tests are written alongside each procedure and run "as soon as possible, before the whole code is complete". [full] [Railsback et al. 2026](https://ccl.northwestern.edu/2026/testing_netlogo_kelter.pdf)
- **Multiple patterns guard against tuning to one result.** Using several patterns, including weak ones, guards against equifinality, where many structures or parameter sets fit one pattern. Predictions on patterns not used for fitting are the test of structural realism. [abstract] [Grimm & Railsback 2012](https://www.bohrium.com/paper-details/pattern-oriented-modelling-a-multi-scope-for-predictive-systems-ecology/813350799018033152-5016)
- **Accessory assumptions can become significant.** Galán et al. say artefacts arise when an assumption treated as accessory turns out to be significant. The defence is to vary those assumptions deliberately (grid topology, neighbourhood function, RNG) and to explore wider parameter ranges. They cite Ehrentreich's finding that the Artificial Stock Market's mutation operator introduced an upward bias, which did not refute the main conclusions. [extract] [Galán et al. 2009](https://www.jasss.org/12/1/1.html)
- **Small ordering choices move emergent results.** Wilensky & Rand found that "different simplifications regarding the order of events did have an effect on some of the measures", even though the headline result held. [extract] [Wilensky & Rand 2007](https://www.jasss.org/10/4/2.html)
- **Cheap evaluation is undersampled in practice.** Low, convenience-chosen run counts are common in published ABMs (Angus & Hassani-Mahmooei, cited in Lee et al.). [extract] [Lee et al. 2015](https://jasss.soc.surrey.ac.uk/18/4/4.html)

### Inferences
- The situation described (ten mechanisms each passing its own test, none of the expensive readings, a calibrated set no longer viable) is the "inefficient testing of later versions" failure. It also matches POM's equifinality warning in reverse: the calibration was a fit to one structure, and every added mechanism changed the structure it was fitted to. Practitioners would treat the earlier calibration as invalidated by any structural change, not as a baseline that should carry over.
- The prevention the sources converge on has three parts: a gate at each release that re-runs the archived tests, independent references for each submodel, and full-model pattern checks after structural change. The sources state the first two outright. The third is implied by POM and evaludation but given no cadence.
- None of the sources discusses "tuning to the last result" (local optimisation against the previous reading) as such. POM's emphasis on independent secondary predictions is the closest guard.

### Gaps
- I found no empirical study (survey, controlled comparison or retrospective) showing that testing-throughout, TRACE or POM reduce drift or failure. The evidence is expert experience, illustrative case studies and replication post-mortems.
- I found no ABM source on how often to re-run expensive emergent readings during development (a cadence, or a trigger such as "any change to the stepper"). This is the most decision-relevant gap.
- Not searched for lack of budget, and worth a follow-up:
  - Edmonds et al. (2019, JASSS 22(3)6) "Different modelling purposes" [recalled]: relevant because a game-serving model has a non-predictive purpose, which changes what counts as validation.
  - Sun et al. (2016, Env. Model. Softw.) on model complexity [recalled].
  - The Topping et al. (2012) post-hoc retest of ALMaSS.
  - The software-engineering literature on scientific-software testing and test oracles (e.g. Kanewala & Bieman 2014) [recalled].
