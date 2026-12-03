# Framing target patterns: what a pattern is, and how it is stated, chosen and used

Builds on `../notes-pass1/` (especially `model_structure.md`, which already covers Grimm et al. 2005 in detail: the Medawar zone, the beech forest, fish schooling, stream trout, brown bear 557 → 10 sets, structural realism). This file does not repeat those findings; it adds the pattern-framing detail they lacked.

Evidence-quality key, used on every claim:
- **[full]**: I read the passage in the primary source (PDF extracted with pdftotext, or the JASSS HTML converted to text and read).
- **[extract]**: read only through a fetch tool's answer about a page. Quoted words are the tool's quotes, not my line-by-line reading.
- **[abstract]**: abstract or catalogue record only.
- **[recalled]**: my own memory, not read this session. Treat these as leads to check.

Sources read in full this session:
- Kramer-Schadt, Revilla, Wiegand & Grimm 2007, "Patterns for parameters in simulation models" (Ecol. Model. 204:553), the whole 4-page note;
- Fagiolo, Moneta & Windrum 2006, LEM working paper 2006/14 (the preprint of the 2007 Computational Economics "critical guide"), sections on stylised facts, indirect calibration and unconditional objects;
- Heine, Meyer & Strangfeld 2005, "Stylised facts and the contribution of simulation to the economic analysis of budgeting" (JASSS 8(4)4), section 2 (the stylised-facts concept);
- Dolson, Vostinar, Wiser & Ofria 2019, "The MODES toolbox" (Artificial Life 25(1)), introduction and background;
- Smith & Whitehead 2010, "Analyzing the expressive range of a level generator" (PCG workshop), section 4;
- Rinehart et al. 2023, "Revisiting Cont's stylized facts for modern stock markets" (arXiv 2311.07738), background section quoting Cont 2001 verbatim.

Extract only: Grimm & Railsback 2012, "Pattern-oriented modelling: a 'multi-scope' for predictive systems ecology" (Phil. Trans. R. Soc. B 367:298), via a fetch of PMC3223804.

Abstract only, despite trying:
- Gallagher et al. 2021, the POM review in *Biological Reviews*. Its PDF is open access (CC BY), but Wiley, the St Andrews repository and Napier all returned 403 or a bot-check page.
- Wiegand et al. 2003 (Oikos).
- Cont 2001 itself (paywalled; its facts are quoted through Rinehart et al.).

Not reached: the Railsback & Grimm textbook. Chapter 18 of the 2nd edition, "Patterns for Model Structure", is confirmed only by a table of contents.

## 1. What counts as a pattern, and how is one stated (qualitative or quantitative, level, measure, window, acceptance criterion)?

### Takeaway
In POM a pattern is any regularity in observations beyond random variation that characterises the system. It is stated at a named level of organisation, as a measured quantity or a qualitative shape, with an explicit acceptance criterion. Good published examples state four things for each pattern:
- what is measured;
- at what aggregation (per step, per day, per season, per population);
- what the reference value or shape is;
- a categorical pass rule, usually "the observation lies inside the simulated envelope" or "the error is below a threshold set by resampling the observations".

Stylised facts in economics are the same kind of object, stated as "broad tendencies". They are often qualitative (a sign, a shape, a power law with a loose exponent range), and their weakness as tests is a known problem.

### Cited Findings
- **Definition.** Grimm & Railsback 2012 call a pattern "anything beyond random variation". Random output carries no information about the generating mechanism. [extract] — [Grimm & Railsback 2012, Phil Trans B (PMC3223804)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804)
- **Strong and weak patterns.** "A strong pattern, such as cycles or spatial structure, is striking", and typically needs equations, parameters or a dataset to describe. "Weak patterns are often qualitative and can be described with a few words or numbers." Weak patterns are "less striking and therefore often easier to reproduce", including by conflicting models. [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804)
- **Acceptance criteria are usually categorical.** Grimm & Railsback 2012 say they check "whether an output falls within a range". They warn that "it is decisive not to be overly quantitative by using too restrictive criteria". [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804)
- **A fully stated worked example: the lynx dispersal IBM (Kramer-Schadt et al. 2004, as summarised in 2007).** Four patterns came from telemetry, each with its own measure and criterion. Verbatim from the Table 1 notes:
  - Pattern 1, "Habitat Use": "the frequency of dispersal habitat use during the observation period. We used replacement techniques to define the range of the observed habitat use and designated the pattern as satisfied when the mean of the simulated pattern was above 81%."
  - Pattern 2, "Average Maximum Distance": "the maximum net distance from the starting point of dispersal. We defined the pattern as replicated when the observed value of 41.7 km was inside the envelope (mean ± S.D.) of the simulation."
  - Pattern 3, "Study Area": "fulfilled when simulated lynx stayed within the area known to host lynx." This is a qualitative, presence-type pattern.
  - Pattern 4, "Step Distribution": "The distribution of distances at 1-km intervals follows a power function. We calculated the root of the mean squared deviation between simulated and observed distributions and, after having used resampling techniques, defined the pattern as satisfied when the squared error was below 0.037."

  Each parameter set was run 100 times, and "the mean of the 100 repetitions was compared with the observed patterns". [full] — [Kramer-Schadt et al. 2007](https://bio.uib.no/te/papers/Kramer-Schadt_2007_Patterns_for_parameters.pdf)
- **The patterns sit at a different level from the parameters.** The unknown parameters are per-step: steps per day, direction per step, the probability of leaving habitat per step. The patterns are measured "at a higher hierarchical level, e.g., after each dispersal season", and "act as multiple filters on the seasonal level". [full] — [Kramer-Schadt et al. 2007](https://bio.uib.no/te/papers/Kramer-Schadt_2007_Patterns_for_parameters.pdf)
- **Pattern statements from other models**, as reported in the 2012 review [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804):
  - Forest fire: three patterns, a power-law fire-size distribution, the shape of unburned "forest islands", and a hump-shaped disturbance–diversity relationship. A fourth pattern was quantitative: the fire-size slope varies from −1.9 to −1.3.
  - Snowshoe hare: "cycle length was constant in all regions, whereas amplitude varied chaotically".
- **Stylised facts as Kaldor framed them.** Kaldor coined the term "for stable patterns that emerge from many different sources of empirical data". A stylised view "concentrates on broad tendencies and ignores individual details so as to identify robust patterns across different observations". Kaldor's own facts, verbatim: "(1) The continued growth in the aggregate volume of production and in the productivity of labour at a steady trend rate; no recorded tendency for a falling rate of growth of productivity. (2) A continued increase in the amount of capital per worker, whatever statistical measure of 'capital' is chosen". [full] — [Heine, Meyer & Strangfeld 2005, JASSS 8(4)4](https://www.jasss.org/8/4/4.html)
- **Cont's 2001 stylised facts of asset returns.** These are the canonical finance targets, and they mix qualitative shape with loose numeric ranges. Three examples, verbatim as quoted:
  - "Heavy tails: The (unconditional) distribution of returns seems to display a power-law or Pareto-like tail, with a tail index which is finite, higher than two and less than five for most data sets studied... However the precise form of the tails is difficult to determine."
  - "Volatility clustering: Different measures of volatility display a positive autocorrelation over several days".
  - "Slow decay of autocorrelation in absolute returns: ... roughly as a power law with an exponent β ∈ [0.2, 0.4]".

  Cont argued these be used "as constraints a model should be able to reproduce". [full, of Rinehart et al.'s quotation of Cont; Cont itself not read] — [Rinehart et al. 2023, arXiv 2311.07738](https://arxiv.org/pdf/2311.07738v2)
- **The measurement window and time base change whether a fact holds.** Rinehart et al. tested all 11 of Cont's facts on one consistent set of US stocks, using intraday clock-time and event-time returns over Oct 2018 to Mar 2019. They found "clear evidence for eight of the 11", and no support for gain/loss asymmetry, the leverage effect or timescale asymmetry. They note that no single asset had ever been shown to exhibit all 11 facts, so a model that must hit all 11 at once may be held to a target no real series meets. They suggest comparing expected values across assets instead. [full] — [Rinehart et al. 2023](https://arxiv.org/pdf/2311.07738v2)
- **Stylised facts in economics, as stated in practice.** They "typically concern the macro-level (e.g. the relationship between unemployment rates and GDP growth) but can also relate to cross-sectional regularities (e.g. the shape of the distributions on firm size)". The Beveridge curve is turned into a test: for each parameter point, generate by Monte Carlo the distribution of the slope statistic, and "test the null hypothesis that the empirically observed valued can be generated by our model under that particular parameter combination". [full] — [Fagiolo, Moneta & Windrum 2006, LEM WP 2006/14](https://www.lem.sssup.it/WPLem/files/2006-14.pdf)
- **Open-endedness hallmarks are stated as measurable dynamics.** They are not values to match. MODES names change, novelty, complexity and ecology (plus major transitions). Its predecessor, evolutionary activity statistics, classifies systems by whether quantities are "zero", "bounded" or "unbounded" over a run, compared with a "shadow run in which any outcome of selection is replaced with a random choice". [full] — [Dolson et al. 2019, Artificial Life 25(1)](https://par.nsf.gov/servlets/purl/10104628)
- [recalled] Railsback & Grimm's textbook (ch. 17–18 of the 2nd edition) defines patterns as characteristic, clearly identifiable structures in observations. It advises writing each pattern down explicitly, with the model's purpose as the filter on which patterns matter. Not verified this session.

### Inferences
- A complete pattern statement in the published practice has five parts:
  1. the observable, defined in terms the model can compute;
  2. the level and aggregation window;
  3. the reference (a value, a range, a shape, or a sign);
  4. the replicate rule (how many seeds, and whether the mean or the envelope is compared);
  5. the pass rule, preferably with a threshold justified by the observed variability (the lynx example used resampling of the observations).

  The lynx note is the clearest template I found.
- For a game world with no field data, the "reference" part must come from the design. The lynx threshold was justified by resampling observations; a design target has no observations to resample. The tolerance has to be argued from what the player could perceive, or from what separates rival structures. That is my extrapolation.

### Gaps
- I could not read Gallagher et al. 2021, which per its abstract answers exactly "what kinds of patterns are useful" and "how should simulations and observations be compared". Its statistics on practice (patterns per model, how often comparisons are quantitative) remain unknown here.
- No verbatim pattern list from the textbook's chapter 18.

## 2. How are patterns chosen: how many, at how many scales, how independent, and how is "filtering power" judged? Which kinds are weak?

### Takeaway
The consensus advice has four parts:
- use several patterns, at different levels and scales, describing different features of the system;
- weak qualitative patterns are fine in combination;
- the purpose of the model decides which patterns matter;
- a pattern's worth is its power to reject structures or parameter sets.

Nobody gives a number of patterns. Filtering power is judged empirically, by how many candidate structures or parameter sets each pattern rejects, and by whether the patterns jointly reject more than each does alone. General patterns (a power-law size distribution, positive growth, GDP paths) are the weak ones the economists warn about. Many mechanisms produce them.

### Cited Findings
- **Each pattern is a filter.** "Each pattern used in POM can be considered a filter that helps reject unacceptable models or parametrizations." The authors also argue that "multiple weak patterns, observed at different hierarchical levels and scales, can often achieve higher structural realism, with less effort" than one strong pattern. [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804)
- **Joint filtering beats single patterns, shown numerically (lynx, Table 1).** Single patterns were met often, but never jointly by the simple structures:

  | Structure | Runs | Habitat use | Max distance | Study area | Step distribution | All four jointly |
  |---|---|---|---|---|---|---|
  | Random walk (RW) | 70 | 0% | 59% | 3% | 26% | 0% |
  | Correlated random walk (CRW) | 700 | 0% | 60% | 4% | 25% | 0% |
  | Habitat-dependent walk (HDW) | 840 | 76% | 45% | 58% | 26% | 11% (n = 90) |
  | Correlated habitat-dependent walk (CHDW) | 8400 | 86% | 56% | 46% | 37% | 18% (n = 1535) |

  "single patterns could be reproduced many times in the different movement models, but not simultaneously (Table 1), indicating that interactions among parameters are important. Thus, the random walk could be effectively rejected." The habitat-use pattern carries the structural filtering power: it alone rejects RW and CRW. Max distance and step distribution are weak: about half or a quarter of every structure passes them. [full] — [Kramer-Schadt et al. 2007](https://bio.uib.no/te/papers/Kramer-Schadt_2007_Patterns_for_parameters.pdf)
- **Patterns should describe different features.** "The more different features of the system are successfully tested, the less likely it is that the model structure or parameterization is wrong." "While it might be relatively simple to reproduce one feature of a system, the simultaneous fulfilment of several patterns describing different features is by far non-trivial." The cost: using multiple patterns "can also be fairly data intensive". [full] — [Kramer-Schadt et al. 2007](https://bio.uib.no/te/papers/Kramer-Schadt_2007_Patterns_for_parameters.pdf)
- **Purpose is the criterion for choosing patterns.** "The selection and assessment of patterns in POM can seem itself to be ad hoc." The authors' answer is that the model's purpose is the decisive criterion. [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804)
- **General stylised facts are weak tests.** "With many degrees of freedom, almost any simulation output can be generated by an AB model. The problem is further compounded when the empirical phenomena that are specified as stylised facts are themselves rather general in nature. Under these conditions, comparisons with stylised facts not only represent a weak test for the validity of individual models, they fail to provide a strong methodological basis for comparing competing models." [full] — [Fagiolo, Moneta & Windrum 2006](https://www.lem.sssup.it/WPLem/files/2006-14.pdf)
- **Facts must not be "very general".** For indirect calibration to work, "the empirical phenomena of interest should not be very general. Otherwise, they might not necessarily represent a difficult test for the model. If this is the case, the model might pass the validation procedure without providing any effective explanation of the phenomena of interest (e.g. no restrictions on the parameter space would be made)." [full] — [Fagiolo, Moneta & Windrum 2006](https://www.lem.sssup.it/WPLem/files/2006-14.pdf)
- **Named weak patterns.** The authors give three examples [full] — [Fagiolo, Moneta & Windrum 2006](https://www.lem.sssup.it/WPLem/files/2006-14.pdf):
  - "there might be many different stochastic processes ... that are able to generate, as a stationary state, a power-law distribution for the cross-section firm size distribution";
  - Nelson–Winter's aggregate GDP, capital, labour and wage paths "can also be replicated by conventional neoclassical growth models";
  - many evolutionary growth models reproduce catch-up and leadership patterns "even though they differ significantly ... in their causal mechanisms".
- **The escape from weak facts is a large joint set.** Following Brock (1999): "as long as the set of stylised facts to be jointly replicated is sufficiently large, any 'indirect' validation could be sufficiently informative, because it can effectively help in restricting the set of all stochastic processes that could have generated the data". The other escape is also validating the micro rules directly. [full] — [Fagiolo, Moneta & Windrum 2006](https://www.lem.sssup.it/WPLem/files/2006-14.pdf)
- **Joint reproduction is rare and valued.** Cont (2001): "most currently existing models fail to reproduce all these statistical features at once". [full, as quoted] — [Rinehart et al. 2023](https://arxiv.org/pdf/2311.07738v2). Fagiolo et al. note "the lack of micro-macro models that jointly replicate micro stylised facts such as firm size, growth and productivity distributions ... together with macro stylised facts". [full] — [Fagiolo, Moneta & Windrum 2006](https://www.lem.sssup.it/WPLem/files/2006-14.pdf)
- **How to judge the quality of a stylised fact itself.** "Before such a consensus has been reached, the transparency of derivation, the amount and consistency of empirical results and the independence from specific models or streams of literature may serve as supporting indicators of stylised fact quality." Ideally, good stylised facts "are the result of a critical discussion within the expert community". [full] — [Heine, Meyer & Strangfeld 2005](https://www.jasss.org/8/4/4.html)
- **Hallmarks are ordered by prerequisite, so they are not independent.** "For novelty to exist, there must be some degree of change"; "complexity and diversity can only increase indefinitely if novel members of the population continue to be generated". The hallmarks are proposed as "all necessary (but perhaps not sufficient)". [full] — [Dolson et al. 2019](https://par.nsf.gov/servlets/purl/10104628)
- **A hallmark can be met trivially.** "It is relatively easy to create a system that falls into the most open-ended class while still failing to further our goals ... or to match our subjective understanding of what we would expect". An example: one component under stabilising selection "will trivially cause the mean evolutionary activity to increase indefinitely". Channon's remedy was to switch from the mean to the median. Even then, if "at least 51% of the components ... are under stabilizing selection—as would be expected in an ecological system", the class can mislead. [full] — [Dolson et al. 2019](https://par.nsf.gov/servlets/purl/10104628)

### Inferences
- **Filtering power is measurable from a tabulation like the lynx Table 1.** For each pattern, record the fraction of candidate structures or parameter sets that pass. Compare the joint pass rate with the product of the single rates. A pattern that nearly everything passes (or nearly nothing) has little filtering power alone. A joint pass rate far below the product of the single rates means the patterns interact, which the lynx authors read as evidence about parameter interactions.
- **Pattern independence is never measured in these sources.** It is argued from "different features" and "different levels". Correlated patterns (two summaries of the same population time series) would inflate apparent filtering power. This is my inference; no source quantifies it.
- **Applied to an ecology game.** "Several trophic levels persist" is a general pattern of the power-law kind: many structures produce it. It would need pairing with patterns that discriminate (which roles, at what turnover, with what response to a perturbation). My extrapolation.

### Gaps
- No source gives a recommended number of patterns. Examples range from two (hares) to four (lynx, rangeland) to five or six (goose foraging; the collusion facts).
- No formal measure of a pattern's filtering power was found beyond pass-rate tabulations. Gallagher et al. 2021 may give one; I could not read it.

## 3. How are patterns used in sequence or combination: structure, parameters, secondary predictions? How does a qualitative pattern become pass/fail or a distance?

### Takeaway
The published sequence runs in four steps:
1. Patterns first decide which structure must be present for them to be *able* to emerge.
2. Alternative submodels, including a deliberately too-simple null, are tested in the full model against all patterns jointly, and those failing any pattern are rejected.
3. The same filters, applied over a sampled parameter space, leave a "cloud" of acceptable parameter sets.
4. Patterns never used in building or filtering are kept back as secondary predictions, the strongest evidence.

Economics' "indirect calibration" has the same four steps. Qualitative patterns become pass/fail through categorical rules (inside an envelope, above a threshold, sign of a slope). Quantitative patterns become a distance with a threshold (an RMS deviation below a resampling-derived cut-off), or a hypothesis test against a Monte-Carlo distribution.

### Cited Findings
- **The structure step.** Start from a purpose-based model, then revise it so that it "allows, but does not force, the patterns identified in step 2 to emerge from the model". [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804). "Observed patterns are used to hypothesize a model structure by asking what parameters and processes must be included in the model so that these patterns could, in principle, emerge." [full] — [Kramer-Schadt et al. 2007](https://bio.uib.no/te/papers/Kramer-Schadt_2007_Patterns_for_parameters.pdf)
- **Submodel selection with a null model.** Alternative submodels are treated "as hypotheses that we then try to falsify", tested in the full model. The protocol includes a "null model" that "seems unrealistically simple", and rejects "submodels that cannot reproduce one or more patterns". [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804). In the lynx case the four movement models are nested (RW ⊂ CRW, HDW ⊂ CHDW), so the null is the simplest member of the family. [full] — [Kramer-Schadt et al. 2007](https://bio.uib.no/te/papers/Kramer-Schadt_2007_Patterns_for_parameters.pdf)
- **Calibration uses the same filters.** "Pattern-oriented calibration works the same way as pattern-oriented model selection." [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804). "All unknown parameters are varied systematically over the entire parameter space", and "an accepted parameterization must simultaneously produce simulation results with small departures in all patterns". The result "will not be one 'optimum' parameterization but an entire 'cloud' in parameter space", which is to be accepted "as remaining uncertainty not reducible with the current data". [full] — [Kramer-Schadt et al. 2007](https://bio.uib.no/te/papers/Kramer-Schadt_2007_Patterns_for_parameters.pdf)
- **Rangeland example.** Four general patterns filtered parameter sets. The fetched text reads "Out of 109 parameter sets tested, 11 316 reproduced all four patterns". This is almost certainly 10^9 with the superscript lost in extraction, not a typo in the paper. [extract; the exponent is my reading] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804)
- **Calibration choices are many and unstandardised.** Calibration involves "many experimental decisions" about pattern sequence, criteria and importance, and "computational feasibility can also be a limitation". [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804)
- **Secondary predictions are the strongest test.** The strongest test is that "the model predicts patterns that were not considered at all during model formulation". Such "secondary, or independent, predictions" are the strongest indicator of structural realism, and are "rare in the ecological literature". [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804). Beech forest and *Daphnia* examples are in `model_structure.md`.
- **Economics' four-step indirect calibration** [full] — [Fagiolo, Moneta & Windrum 2006](https://www.lem.sssup.it/WPLem/files/2006-14.pdf):
  1. "identifies a set of stylised facts that (s)he is interested in reproducing";
  2. builds the micro level "as close as possible to empirical and experimental evidence";
  3. uses the facts "to restrict the space of parameters, and the initial conditions if the model turns out to be non-ergodic";
  4. explores the surviving subspace for causal mechanisms and "the emergence of fresh stylised facts ... which the model can validate ex post".

  The example of a fresh fact: whether business-cycle volatility changes with the Beveridge slope, a "fresh implication ... taken to the data".
- **From qualitative pattern to test.** The Beveridge curve's qualitative claim ("unemployment rates decrease with vacancy rates") becomes the slope of the relation. For each parameter point, Monte Carlo runs give its distribution, and the model is kept where it "does not reject that hypothesis (at some confidence level)". [full] — [Fagiolo, Moneta & Windrum 2006](https://www.lem.sssup.it/WPLem/files/2006-14.pdf)
- **The lynx study used three rule types** (listed verbatim in section 1) [full] — [Kramer-Schadt et al. 2007](https://bio.uib.no/te/papers/Kramer-Schadt_2007_Patterns_for_parameters.pdf):
  - threshold on a mean (habitat use above 81%);
  - observation inside the simulated mean ± SD envelope (41.7 km);
  - distance below a resampled threshold (RMS below 0.037).
- **Reverse POM: patterns used to judge published models.** Four collusion models were assessed against six stylised facts. Only one, Krapp's, was judged to leave "little room for arbitrary model design or questionable parameter calibration". [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804); [full] — [Heine, Meyer & Strangfeld 2005](https://www.jasss.org/8/4/4.html)
- **Scoring models against a fact set.** "The contribution of a model increases with its ability to cover more stylised facts and the absence of contradictions relating to the other stylised facts." [full] — [Heine, Meyer & Strangfeld 2005](https://www.jasss.org/8/4/4.html)
- **Interpreting the surviving region is itself a problem.** Each surviving parameter combination "represents a different economy or world". Comparative exercises within the surviving sub-region are informative about the model, but "the interpretation of the results is unclear as far as policy prediction is concerned". [full] — [Fagiolo, Moneta & Windrum 2006](https://www.lem.sssup.it/WPLem/files/2006-14.pdf)
- [recalled] Approximate Bayesian computation and rejection sampling formalise the pass/fail step as an acceptance tolerance on a distance between summary statistics (Hartig et al. 2011, already cited in `judging_progress.md`; Thiele, Kurth & Grimm 2014 JASSS cookbook). Not re-read this session.

### Inferences
- **The sequence maps onto three roles a project could assign to each target.** These are my inference:
  - structural targets, which decide whether a mechanism must be present: the null model and nested alternatives are judged on them;
  - filter targets, which bound the acceptable parameter cloud;
  - held-back targets, never used in either step, read only as secondary predictions.

  Assigning roles before running, and recording them, is what keeps a held-back target honest.
- **A "cloud, not a point" result fits a judgement of whether a change keeps settings that satisfy all targets.** The test of a change is whether the cloud is non-empty and how it moved, not whether one tuned point still passes.

### Gaps
- No source prescribes an order among patterns within calibration. Grimm & Railsback list "pattern sequence" as an open experimental decision.
- How to weight patterns when none of the candidates passes all of them is not addressed in what I read.

## 4. Fields without empirical data: stylised facts, alife hallmarks, game design targets, and the risk that targets are wishes or are met by mechanisms that produce them directly

### Takeaway
Fields without data handle targets in three ways:
- **Economics** keeps an empirical anchor (stylised facts derived from many data sources). It names the risks of a target set chosen by the modeller: "ad hocery" (fitting the facts to the model) and "immunisation" (dismissing contrary data as noise). Its remedies are expert consensus on the facts, transparent derivation, and independence from particular models.
- **Purely qualitative ABMs**, such as the emergence of cooperation, are acknowledged as not validated "in any meaningful sense", and risk being "auto-referential".
- **Artificial life** states hallmarks as measured dynamics with null controls (shadow runs, persistence filters). It is explicit that hallmarks can be met trivially, and that hallmarks must be kept apart from mechanisms.

Game PCG work gives a direct rule against targets met by construction: metrics must measure emergent properties, "rather than simply using the same parameters that were used to guide the generator".

### Cited Findings
- **The two dangers of choosing one's own targets.** The researcher "states the stylised facts he wishes to explain and then constructs a model ... which potentially fit the stylised facts". This allows two unproductive moves. The first is to claim contrary data are "noise" vis-à-vis the broad tendencies ("immunisation strategy"). The second is to "make his stylised facts fit the results of his model. One could call this 'ad hocery' relating to the derivation of stylised facts." They quote Solow on Kaldor's facts: "[t]here is no doubt that they are stylized, though it is possible to question whether they are facts." [full] — [Heine, Meyer & Strangfeld 2005](https://www.jasss.org/8/4/4.html)
- **The remedy: state the targets openly and in advance.** "The explicit statement of a specific set of stylised facts by an individual researcher should not be the end, but the beginning of a critical discussion among the experts". The facts make explicit "what is otherwise only used implicitly by individual researchers ('their view of the phenomenon')". Stylised facts "help ex ante to decide on the direction of research and to make this choice transparent to peers". [full] — [Heine, Meyer & Strangfeld 2005](https://www.jasss.org/8/4/4.html)
- **Reproducing a fact is not enough; ask how it is produced.** "A mere reproduction of stylised facts ... would not distinguish models that introduce productive abstractions from ones that produce almost any result after some 'tweaking'." The prescribed check has two steps. "First, for each stylised fact the mechanism producing it has to be identified. Second, for each mechanism its implementation with regard to (a) model design and (b) calibration has to be checked." It flags "unfalsifiable assumptions" as an unproductive way of generating a fact. [full] — [Heine, Meyer & Strangfeld 2005](https://www.jasss.org/8/4/4.html)
- **Qualitative ABMs and the auto-referential risk.** Many AB models "engage in purely qualitative theorising, and ... are not validated in any meaningful sense", for example the emergence of coordination and cooperation, or Polya urns. Using the computer as an artificial laboratory risks "auto-referential formalisations that have no link to reality (Edmonds and Moss, 2005)". Those who accept they are building "synthetic artificial worlds" open themselves to being judged by mathematical criteria, "precision, importance, soundness and generality". [full] — [Fagiolo, Moneta & Windrum 2006](https://www.lem.sssup.it/WPLem/files/2006-14.pdf)
- **Alife: hallmarks need null controls.** Evolutionary activity requires choosing in advance "a definition for components" and "a way of filtering noise out of the system (typically by contrasting with a shadow population that evolves with selective pressures turned off)". MODES proposes a persistence filter as a cheaper alternative, and notes it "does not" filter neutral processes "entirely". [full] — [Dolson et al. 2019](https://par.nsf.gov/servlets/purl/10104628)
- **Alife: whether open-endedness can be quantified is contested.** "There is debate over whether open-endedness is even quantifiable"; "most efforts to define systems as either open-ended or not have largely been unproductive; open-endedness is likely better thought of as a continuum than as a binary". MODES therefore aims to "compare systems and identify progress" rather than certify a pass. [full] — [Dolson et al. 2019](https://par.nsf.gov/servlets/purl/10104628)
- **Alife: hallmarks used to test hypothesised necessary conditions.** Soros measured MODES-style hallmarks in Chromaria "under various controls that removed these conditions". She found "strong evidence that all of the conditions are indeed necessary for change and novelty". Here the hallmark is the target, and the conditions are the hypothesised mechanisms switched off one at a time. [full, as reported by Dolson et al.] — [Dolson et al. 2019](https://par.nsf.gov/servlets/purl/10104628)
- **Alife: separate hallmarks from mechanisms.** Taylor et al. 2016 conclude that observable hallmarks of open-ended evolution must be distinguished from the mechanisms proposed to explain them. [abstract; already in `games_and_alife.md`] — [Taylor et al. 2016](https://research.aston.ac.uk/en/publications/open-ended-evolution-perspectives-from-the-oee-workshop-in-york/)
- **Games: design-target metrics must be emergent, not the generator's own inputs.** "It is important that the metrics used for comparing levels are measuring emergent properties of levels, rather than simply using the same parameters that were used to guide the generator, so that we can see how input parameters impact the resulting levels." The worked distinction: "linearity" (an emergent profile measure) versus the "line distance" critic (fit to the designer-specified control line). A level can be "highly linear" yet have "a poor line distance". [full] — [Smith & Whitehead 2010](https://www.pcgworkshop.com/archive/smith2010analyzing.pdf)
- **Games: map the whole output space, not one output.** Expressive range is visualised as 2D histograms over metric scores across many generated outputs. This exposed "unexpected biases": the range "is clearly biased towards more linear levels". The authors trace the bias to the algorithm. [full] — [Smith & Whitehead 2010](https://www.pcgworkshop.com/archive/smith2010analyzing.pdf)
- **Games: metrics are human judgements.** "Humans assign meaning to" the produced content, "solely aesthetic measures do not" suffice, and choosing better metrics is open work. [full, fragments of section 5] — [Smith & Whitehead 2010](https://www.pcgworkshop.com/archive/smith2010analyzing.pdf)

### Inferences
- **The game project is in the economists' "qualitative" or "synthetic world" position.** Its targets are the designers' wishes, so the economists' two named risks apply in full. Ad hocery here would mean redefining a target after a run so that it passes. Immunisation would mean dismissing a failed seed as noise. The defences the sources give carry over:
  - state targets before the run, in writing, with their pass rules;
  - justify each target's provenance (here, the game's purpose rather than empirical triangulation);
  - for each target, identify the mechanism producing it and check that the mechanism is not the target restated (Heine et al.'s "look under the hood"; Smith & Whitehead's emergent-versus-input metric rule).

  My extrapolation.
- **A design target needs a counterfactual.** The alife practice of reading a hallmark against a null (a shadow run, or a control with a condition removed) is the closest published analogue: does the target fail when the hypothesised mechanism is switched off? A target that still passes with the mechanism removed has no filtering power over that mechanism.
- **Smith & Whitehead's linearity versus line-distance split is the PCG form of "the model never contains its phenomena".** If a target's metric is the same quantity a mechanism directly sets, passing it is guaranteed by construction.

### Gaps
- No primary game-industry source was found that states design targets for an emergent ecology in measurable form. Rain World and Dwarf Fortress, in the earlier notes, evaluate by play and watching.
- Stanley & Soros' talk on "the role of subjectivity in the evaluation of open-endedness" (OEE2, 2016) is cited in MODES but no text was found.
- Edmonds & Moss 2005 on auto-referential models was not read; abstract-level only in the earlier notes.

## 5. Reported failure modes in pattern framing

### Takeaway
The sources name five failure modes:
- **Patterns too weak or too general.** Many mechanisms produce them (power laws, aggregate growth paths, school cohesion), so they restrict nothing.
- **Too few patterns.** One pattern can be met "for the wrong reasons".
- **Facts chosen or reshaped after seeing results** ("ad hocery"), and contrary evidence dismissed as noise ("immunisation").
- **Met by tweaking or by construction.** A fact reproduced by tuning, by unfalsifiable assumptions, or by a metric that restates a generator input.
- **Hallmarks met trivially.** Stabilising selection inflating activity statistics.

Two further failures are about targets that are themselves unreliable: a fact set that no single real series exhibits, and patterns that are "unconditional objects" (stationary distributions that say nothing about dynamics). On correlated patterns I found argument, not evidence.

### Cited Findings
- **Too few patterns.** "Models can easily be calibrated to reproduce a single pattern of interest, but potentially for the wrong reasons." [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804). One-pattern falsification failure in fish schooling: see `model_structure.md` (Grimm et al. 2005) [full there].
- **Calibrated mechanisms don't extrapolate.** Asked whether a calibrated model can be used beyond its conditions, "the answer is clearly no if the model's key mechanisms are determined mainly by parameters estimated by calibration to observations". [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804)
- **A failed pattern is information.** The forest-fire model reproduced three patterns but not the fourth (the slope range): "This failure indicated that the true generative mechanisms underlying wildfire regimes were not yet fully captured." [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804)
- **Weak or general patterns.** These are the "very general" facts that lead to "no restrictions on the parameter space", and the unconditional-objects critique: "we only have information on the properties of stationary distributions ... Therefore, replication does not necessary imply explanation." [full] — [Fagiolo, Moneta & Windrum 2006](https://www.lem.sssup.it/WPLem/files/2006-14.pdf)
- **Thin testing of early models.** Nelson–Winter-tradition models "were evaluated on the basis of whether they were capable of generating outputs that resembled very general, macro observations". It was common that authors "had not engaged in any form of sensitivity analysis but rather provided illustrative outputs from just a handful of simulation runs". [full] — [Fagiolo, Moneta & Windrum 2006](https://www.lem.sssup.it/WPLem/files/2006-14.pdf)
- **Facts chosen after the results.** These are ad hocery and immunisation (quoted in section 4). [full] — [Heine, Meyer & Strangfeld 2005](https://www.jasss.org/8/4/4.html)
- **Met by tweaking.** "Produce almost any result after some 'tweaking'". In the collusion comparison, Deliano's model "exhibits considerable arbitrariness in model design and lacks information on its robustness". [full] — [Heine, Meyer & Strangfeld 2005](https://www.jasss.org/8/4/4.html)
- **Met trivially or for the wrong reason (alife).** A single stabilised component makes mean activity unbounded. A class can be reached "while still failing to further our goals ... or to match our subjective understanding". [full] — [Dolson et al. 2019](https://par.nsf.gov/servlets/purl/10104628)
- **Targets that no real instance meets.** No single asset has been shown to exhibit all 11 of Cont's facts. In a consistent modern dataset, three facts found no support. A fact set assembled from many sources may describe no single system. [full] — [Rinehart et al. 2023](https://arxiv.org/pdf/2311.07738v2)
- **The window or time base flips results.** Clock-time and event-time returns differ in which facts hold. Rinehart et al. call the difference "crucial to understand when benchmarking these models". [full] — [Rinehart et al. 2023](https://arxiv.org/pdf/2311.07738v2)
- **Too-strict criteria.** It is "decisive not to be overly quantitative by using too restrictive criteria". [extract] — [Grimm & Railsback 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3223804)
- **POM is underused, and patterns are hard to identify.** "While the production of ABMs has been rising rapidly, the explicit use of POM has not increased. Challenges with identifying patterns and an absence of specific guidelines on how to implement empirical observations may limit the accessibility of POM and lead to the production of models which lack a systematic consideration of reality." [abstract] — [Gallagher et al. 2021, Biol. Rev. 96:1868](https://doi.org/10.1111/brv.12729)

### Inferences
- **Correlated patterns.** No source I read reports correlated patterns as an observed failure. The defence is only implicit ("different features", "different hierarchical levels"). Before trusting a joint pass, a project could check that its targets are not two summaries of one quantity, for example by checking that some candidate passes one and fails the other. My inference.
- **The sources disagree on strictness.** The POM authors warn against criteria that are too strict. The economists warn against facts so loose they restrict nothing. Both are about the same dial, and neither gives a rule for setting it. The lynx practice, deriving the threshold from the variability of the reference, is the only principled setting I found, and it needs reference data a game world lacks.

### Gaps
- No empirical study measures how often published POM studies chose patterns after seeing results. Gallagher et al. 2021 may report how patterns were selected in the reviewed models; full text unread.
- No study quantifies how correlated patterns inflate apparent filtering power.
