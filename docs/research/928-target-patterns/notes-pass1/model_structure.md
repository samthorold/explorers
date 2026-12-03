# How individual- and agent-based modellers decide model structure

Evidence-quality key, used on every claim:
- **[full]**: the passage was read in the primary source (PDF extracted with pdftotext and read).
- **[extract]**: read only through a fetch tool's answer about a page, or the search engine's summary of it, with any quoted words coming from that answer.
- **[abstract]**: read only in the abstract or a catalogue record.
- **[recalled]**: from my own memory of the literature, not read in this session. Treat these as leads to check, not as findings.

Sources read in full or in substantial part: Grimm et al. 2005 (Science, POM); Grimm & Railsback 2005, *Individual-based Modeling and Ecology*, chapter 1; Rand & Wilensky, "Full Spectrum Modeling" (a circulated draft, c. 2007); Martin et al. 2013 (Am. Nat., DEB-IBM cross-level test); Sibly et al. 2013 (Methods Ecol. Evol., energy budgets in ABMs).

Sources I could not get past their abstracts: Sun et al. 2016 (every copy was HTML or paywalled), Edmonds & Moss 2005 (KISS to KIDS), Grimm & Berger 2016 (robustness analysis, and the structural-realism synthesis), Evans et al. 2013 (TREE), Abrams 2000, Wood & Thomas 1999 (the PDF is a scan with no text layer), and Adamson & Morozov 2020 (blocked by a bot check).

## How do modellers decide which processes to include and at what level of detail, and what tells them a model is too simple or too complex?

### Takeaway
In ecology the dominant stated method is pattern-oriented modelling (POM). The question and a conceptual model give a first cut. Then several patterns that the real system shows, at different scales and levels, decide which state variables and processes must be present for those patterns to be able to emerge. The test for "too simple" is that the model cannot reproduce the characteristic patterns, or fails to separate rival mechanisms. The test for "too complex" is mainly practical: the model gets bogged down in analysis, needs too much data, and spreads parameter uncertainty. Nobody gives a crisp stopping rule. Several authors argue that the "simple means general" heuristic is wrong, or at least overused.

### Cited Findings
- **The Medawar zone.** A model that is too simple "neglects essential mechanisms of the real system", while one that is too complex makes "its analysis ... cumbersome and likely to get bogged down in detail". Payoff peaks at intermediate complexity, which they call the "Medawar zone". [full] — [Grimm et al. 2005, Science 310:987](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **Problem-driven design is too simple, data-driven design too complex.** Fig. 1 caption: "If model design is guided only by the problem to be addressed (which often is the explanation of a single pattern), the model will be too simple. If model design is driven by all the data available, the model will be too complex." Multiple patterns at different scales are the proposed guide to the zone. [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **The procedure.** "Modeling has to start with specific questions." A conceptual model then decides "which elements and processes ... to include or ignore". For complex systems the question alone is not enough to locate the zone, because there are "too many degrees of freedom", and the conceptual model "may too much reflect our perspective as external observers". The key question is: "What observed patterns seem to characterize the system ... and what variables and processes must be in the model so that these patterns could, in principle, emerge?" [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **Patterns can force in structure the purpose doesn't need.** Using patterns "might force us to include state variables and processes that are only indirectly linked to the ultimate purpose of the model and are not part of our initial conceptual model." [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **Worked example: beech forest.** A cellular automaton aimed at the mosaic pattern alone was "too poor in structure to reveal the forest's internal organization". Adding the vertical-structure pattern forced four height classes. The canopy-gap pattern forced large trees to be represented individually, because windthrow is an individual-level process. The richer model then made independent predictions (canopy age structure, where giant trees stand) that matched observations it had not been fitted to. [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf); also told in [Grimm & Railsback 2005 ch. 1](https://www.ciimar.up.pt/Arcopol3_2016/media/Grimm_and_Railsback_2005_chapter_1.pdf) [full]
- **"Structural realism" is the success criterion.** The criterion is that the model produces secondary predictions, which it was not designed or calibrated to produce, and those predictions match observations. Robustness of a result to alternative assumptions is offered as further evidence that "we captured the most important mechanisms". [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **The costs of IBM complexity, as listed by Grimm & Railsback:**
  - development (structure and resolution are harder to design);
  - analysis and understanding;
  - communication;
  - data requirements ("data hungry");
  - uncertainty and error propagation ("many uncertain parameters might combine to produce extremely high uncertainty in system-level results");
  - generality;
  - a lack of standard building blocks ("most IBMs have been built from scratch, using ad hoc assumptions not guided by general concepts").

  They report an earlier review's finding that most IBMs were "rather complex, but lacking specific techniques to deal with this complexity". [full] — [Grimm & Railsback 2005 ch. 1](https://www.ciimar.up.pt/Arcopol3_2016/media/Grimm_and_Railsback_2005_chapter_1.pdf)
- **"Simple means general" is challenged.** Evans et al. challenge the heuristic that simple models are inevitably more general. They argue that complex models are usually more general, especially when tested against data, and they trace the heuristic to Holling's split between strategic and tactical models. [abstract] — [Evans et al. 2013, TREE 28:578](https://www.pubmed.gov/23827437/)
- **Structure versus behaviour.** Sun et al. separate *complicatedness* (model structure) from *complexity* (model behaviour), and say the relationship between the two is non-linear. Their recommended aim is a model "as simple as possible but as complicated as needed" for the question. Their tools are POM, stepwise approaches and modular design. [abstract/extract] — [Sun et al. 2016, Env. Modelling & Software 86:56](https://www.sesync.org/research/simple-or-complicated-agent-based-models-complicated-issue)
- **Simple by design is not simple in behaviour.** Rand & Wilensky propose a practical test of simplicity: how long the model takes to describe at the procedural level. A simple design can still have elaborate behaviour (the Ising model). An elaborate model can have simple output, for example if it "returns the same results no matter what the inputs". [full] — [Rand & Wilensky, Full Spectrum Modeling (draft)](https://ccl.northwestern.edu/2007/FullSpectrum.pdf)
- **Social simulation: KIDS, the opposite default to KISS.** Edmonds & Moss propose "Keep it Descriptive Stupid" (KIDS). It starts from a model as directly descriptive of the target as the evidence allows, including anecdotal evidence and expert opinion, and simplifies only where the model and the evidence justify it. [extract] — [Edmonds & Moss 2005, MABS, LNAI 3415](https://link.springer.com/doi/10.1007/978-3-540-32243-6_11)
- **Energy budgets: aim for a minimal model.** For energy budgets in ABMs, "unnecessary complexity should be avoided, but this raises the question as to how much complexity is necessary". The authors aim for a specification "both sufficiently complex and as simple as possible". A minimal model is "the basic structure on which greater complexity ... can be built", and "additional realism ... always comes at a cost". [full] — [Sibly et al. 2013, MEE 4:151](https://tethys.pnnl.gov/sites/default/files/publications/Sibly-et-al-2013.pdf)

### Inferences
- **POM's criterion fits a game world.** The criterion is the patterns the model must be able to produce, not literature fidelity of each mechanism, and a game world has no real system to match. A project like this one would therefore need to name its own target patterns (for example, the trophic roles that must persist across worlds) and use those to judge structure. That is my extrapolation: the POM authors write about real systems.
- **Agreement and disagreement among sources.** All the sources agree there is an optimum that depends on purpose. They disagree on the default direction. POM, Sibly and the stepwise strand favour building up from a minimal model, while KIDS and Evans et al. favour starting rich and simplifying. Rand & Wilensky reject choosing just one model.

### Gaps
- No source gives an operational stopping rule ("stop adding when X"). The Medawar zone is a diagram, not a test.
- I could not read Sun et al. 2016 in full, so its detailed warnings (overfitting, "mid-level" models) are known only from abstract-level summaries.

## Do they add mechanisms one at a time, build a full candidate and prune, or compare alternative versions of a submodel? What about order and interdependent mechanisms?

### Takeaway
All three are practised and recommended, often together:
- incremental refinement, one pattern at a time;
- *contrasting alternative submodels* by "strong inference", which is the most emphasised in ecology;
- building models across a spectrum and deliberately switching mechanisms on and off.

The most direct statement on order and interdependence is Grimm & Berger's: model design is *path-dependent*, because each choice narrows the later ones. Their remedy is "robustness analysis", which tries to break the model by altering its structure and process representations.

### Cited Findings
- **Stepwise design guided by patterns.** In the rabies-in-foxes model, multiple patterns "guided the stepwise design and calibration". The resulting fit came "not by simply applying a preconceived model structure and then fitting it to the patterns; instead, one pattern after another was used to gradually refine model structure". [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **Strong inference between alternative submodels.** Grimm et al. criticise trying "only one model of decision-making" and showing it is compatible with limited data. That practice suggests "bottom-up models include so many parameters that they can be fitted to data whether or not their structure and processes are valid." The prescribed method has four steps:
  1. formulate alternative theories;
  2. identify patterns at the individual and higher levels;
  3. reject those that fail;
  4. use "additional patterns with more falsifying power" to separate the survivors.

  [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **One pattern is not enough to falsify.** In Huth & Wissel's fish-schooling work, 11 alternative behaviour models were compared. Nearest-neighbour distance alone could not tell them apart. Polarization eliminated the two "priority" models. The other nine "differ widely in assumptions" but gave robust school properties. "Looking at one pattern may not be sufficient to falsify weak theory." [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **Stream trout.** Railsback & Harvey contrasted three habitat-selection theories. Only one reproduced a set of individually weak, qualitative patterns, but "together they were able to falsify all but one". [full, as reported in] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **Full spectrum modelling.** Rand & Wilensky argue that "by restricting the process to building one model at the 'sweet spot' of complexity" POM loses something. They recommend sequences of models, "either by starting with caricature-like simple models and elaborating on them, or by simplifying more elaborated realistic models". They also say it is important "to allow different mechanisms to be turned on and off ... make it easy to add mechanisms and empirical data to simple models, and to make it easy to remove mechanisms ... in ER models". In their cities project, showing that simple models reproduced results of mechanisms in the elaborate model allowed them "to remove some of the elaboration". [full] — [Rand & Wilensky draft](https://ccl.northwestern.edu/2007/FullSpectrum.pdf)
- **Path dependence and robustness analysis.** Grimm & Berger say computational model design is path-dependent: each choice constrains later ones, and different paths (shaped by question, data, expertise, preference) make results hard to integrate. They propose robustness analysis: deliberately altering parameters, *structure*, and process representations to find where the explanatory mechanisms fail, "detective work" focused on unusual behaviour, aimed at "robust theories" that don't depend on a particular model's quirks. [abstract, via extract] — [Grimm & Berger 2016, Ecol. Model. 326:162](https://ideas.repec.org/a/eee/ecomod/v326y2016icp162-167.html)
- **Alternative versions of submodels in practice.** When the DEB-IBM failed after the population peak, the authors "tested several new alternative size-selective submodels of food-dependent mortality and also formulated and tested a new recovery model". These were compared against data from the growth and decline phases separately. [full] — [Martin et al. 2013, Am. Nat. 181:506](https://ccl.northwestern.edu/papers/2013/martin2013.pdf)
- **Sibly et al.** hope ABM builders "will consider alternative versions of their models to see which best fit" the data. [full] — [Sibly et al. 2013](https://tethys.pnnl.gov/sites/default/files/publications/Sibly-et-al-2013.pdf)
- **Teaching material builds up incrementally.** Railsback, Lytinen & Grimm's StupidModel series starts from an "extremely simple" Version 1, and each later version "incrementally add[s] features". [extract] — [StupidModel formulation](https://www.inf.ed.ac.uk/teaching/courses/cmgcr/StupidModelFormulation.pdf)
- **Interacting parameters.** In structurally realistic models, parameters "interact in ways similar to interactions of real mechanisms". That makes it possible to fit all calibration parameters jointly against multiple patterns ("inverse modeling"). Where parameters had "relatively independent effects" on separate outputs (the trout model), they could be calibrated one at a time. [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- [recalled] Railsback & Grimm's textbook (*Agent-Based and Individual-Based Modeling*, 2012/2019) teaches the "modelling cycle": question, then assumptions, then a model kept deliberately simple first, then implementation, analysis, and iteration. It also recommends a "null model" as the starting point of theory development. Not verified this session.

### Inferences
- **Order-dependence.** The two problems in the brief (an early mechanism removing a pathway a later mechanism's evidence relied on) are what Grimm & Berger call path dependence. The remedies the literature offers are:
  - keep mechanisms switchable, so earlier choices can be revisited (Rand & Wilensky);
  - judge each mechanism against the whole set of patterns, not alone (POM);
  - periodically try to break the model by altering earlier structure (robustness analysis).

  None of these sources describes a formal procedure for ordering mechanisms.
- **Cheap tests are not system tests.** One cheap test per mechanism is close to the "single pattern" practice that Grimm et al. say cannot falsify weak theory. The literature's alternative is to test each structural change against several system-level patterns at once.

### Gaps
- I found no source that explicitly treats a mechanism whose evidence pathway was removed by an earlier one, beyond the general path-dependence argument. Grimm & Berger's full text might have examples, but I read only the abstract.
- No empirical study was found that compares the outcomes of incremental building with build-and-prune.

## How do they carry parameter values or functional forms from field or lab data into a model at a different scale, and what about taking one side of a coupled interaction (a defence without the counter-adaptation)?

### Takeaway
The practitioners' consistent message is that literature or lab values for individual-level processes do not guarantee correct system-level behaviour. They have to be checked at the higher level ("cross-level tests"), and where they fail, the missing or mis-specified process is looked for and alternatives are contrasted. When direct values are lacking, the sources describe four fallbacks:
- borrowing values from related species;
- allometric scaling;
- Monte Carlo or pattern filtering;
- artificial evolution, which lets the model's own selection set values.

Functional forms are a hazard of their own: forms that fit the same data can give different dynamics (structural sensitivity). On one-sided coupled interactions I found theory (Abrams) but no methodological guidance from modellers.

### Cited Findings
- **Cross-level failure (Martin et al. 2013).** An IBM parameterized from individual-level *Daphnia* lab data under DEB theory "successfully predicted population growth rates and peak densities but failed to capture the decline phase". "Further assumptions on food-dependent mortality of juveniles were needed". The revised model then reproduced, "without further calibration", the switches between small- and large-amplitude cycles seen in *Daphnia*. Their conclusion: "cross-level tests help detect gaps in current individual-level theories". [full] — [Martin et al. 2013](https://ccl.northwestern.edu/papers/2013/martin2013.pdf)
- **Martin et al.: the individual-level data were thin.** "Due to the lack of data on starvation" they used population-level patterns to infer the individual-level starvation process. They contrasted three phenomenological starvation models. They argue that no generic theory will capture population dynamics from a generic individual model "without accurately" representing starvation and recovery. [full, from fragments of the extracted discussion] — [Martin et al. 2013](https://ccl.northwestern.edu/papers/2013/martin2013.pdf)
- **Standard submodels make differences attributable.** With standard submodels, differences in output can be traced to traits. "Without standard submodels they could be ascribed to virtually any detail of the models' structure." [full] — [Martin et al. 2013](https://ccl.northwestern.edu/papers/2013/martin2013.pdf)
- **When values can't be measured directly.** "If parameter values cannot be obtained directly, then values may provisionally be obtained by parameter borrowing, pattern-oriented modelling, artificial evolution or from allometric equations." Borrowing means picking from published sets by taxonomy, behaviour and habitat, with acknowledged "problems associated with borrowing parameter values" (they cite Chipps & Wahl 2008). Under artificial evolution, unknown behaviours or allocations are made evolving variables and "the species will be optimally suited for the conditions". [full] — [Sibly et al. 2013](https://tethys.pnnl.gov/sites/default/files/publications/Sibly-et-al-2013.pdf)
- **The literature is weakest where food is short.** "One of the main weaknesses in the literature is that there is very little information on what happens when food supplies are suboptimal." Meanwhile "modellers must rely on phenomenological descriptions". [full] — [Sibly et al. 2013](https://tethys.pnnl.gov/sites/default/files/publications/Sibly-et-al-2013.pdf)
- **Literature values can work without tuning when structure is realistic.** An individual-based coyote model "reproduced an array of observed patterns with no fine-tuning of parameter values taken from the literature". The authors attribute this to structural realism making models "less sensitive to parameter uncertainty". In a brown-bear dispersal model, using five patterns as filters on 557 random parameter sets left 10, and cut global sensitivity by a factor of 4. [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **Pattern filtering yields a cloud, not a point.** It typically yields a "cloud" of acceptable parameter sets rather than one optimum, because of uncertainty in the data and the model structure. [extract] — [Kramer-Schadt et al. 2007, "Patterns for parameters"](https://bio.uib.no/te/papers/Kramer-Schadt_2007_Patterns_for_parameters.pdf)
- **Structural sensitivity.** Small changes in how a model's functions are written, such as alternative saturating transmission functions, can produce large changes in predicted dynamics (Wood & Thomas 1999, Proc R Soc B 266:565). [abstract/extract only; the PDF is a scan] — [Wood & Thomas 1999](https://pure.psu.edu/en/publications/super-sensitivity-to-structure-in-biological-models/). Adamson & Morozov treat uncertain component functions ("partially specified models") as the source of structural sensitivity, and propose iterating experiments and analysis to reduce it. [extract] — [Adamson & Morozov 2020, Sci. Rep.](https://www.nature.com/articles/s41598-020-73710-z)
- **Abrams on predator–prey coevolution.** Evolution can stabilise or destabilise predator–prey interactions. "An increase in the defensive ability of prey is less likely to produce evolutionary counter-measures in its partner than is a comparable increase in attack ability of the predator." The predominance of prey responses seen in the evidence broadly fits equilibrium theory. [abstract/extract] — [Abrams 2000, Annu. Rev. Ecol. Syst. 31:79](https://www.annualreviews.org/doi/10.1146/annurev.ecolsys.31.1.79)
- [recalled] Eco-evolutionary chemostat work (Yoshida et al. 2003, Nature) showed that rotifer–algae cycles change period and phase when prey can evolve defence trading off against competitive ability. Removing the evolving trait, or fixing it at one value, changes the dynamics qualitatively. Not read this session.

### Inferences
- **The "fully resistant living tissue" problem.** It looks like a value that may be right at the individual or lab scale (one organism's tissue against one consumer) but was never tested at the population or community level. The cross-level test in Martin et al. is the practice that would have caught it: does the trophic role persist? The literature's response would be to:
  - treat that value as one alternative among several submodels, contrasted against community-level patterns;
  - or make resistance (and consumers' counter-traits) evolvable, following the artificial-evolution route in Sibly et al. 2013, rather than fixing it at the literature value.
- **One side of a coupled interaction.** Fixing one side (the defence) while the other side (counter-adaptation) is absent removes the coevolutionary feedback that Abrams' theory says sets the outcome. That is my inference. I found no modelling-methods source that names this as a failure mode.

### Gaps
- No methodological source found on super-individuals, or on rescaling rates when a model has far fewer individuals, less space or a coarser time step than the measured system. [recalled] Scheffer et al. 1995 ("Super-individuals", Ecol. Model.) is the usual reference, and DEB/MTE allometry (Sibly et al. 2013) is the usual route for rescaling rates with body size. I did not verify either this session.
- No source found that explicitly warns against importing a defence without its counter-adaptation. This is the biggest gap against the brief.

## What failure modes in model structure do they report?

### Takeaway
The failure modes they report are:
- structure chosen ad hoc and validated against one pattern, so wrong mechanisms survive because enough parameters can fit anything;
- models too poor in structure to show the internal organisation;
- models so detailed they cannot be analysed or communicated, and spread parameter uncertainty;
- individual-level submodels that are right at their own level and wrong at the population level;
- path-dependent design that makes results artefacts of the build order;
- structural sensitivity to functional forms.

### Cited Findings
- **Ad hoc structure that is not tested against real problems.** "Model structure often is chosen ad hoc, and the focus is often on how to represent agents without sufficient emphasis on analyzing and validating the applicability of models to real problems." [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **One theory, one data set.** Trying a single theory against a limited data set "may lead to the impression that bottom-up models include so many parameters that they can be fitted to data whether or not their structure and processes are valid". [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **Emergence does not prove mechanism.** Boids produce school-like aggregations, but that "does not prove that boids explains schooling in real fish". [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **Missing individual variation.** In the artificial stock market, the assumption that all investors use 25-year memories "failed to reproduce the most basic pattern: price volatility". The lesson drawn was that individual variation is crucial. [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **Single-pattern design is too poor in structure.** The beech-forest cellular automaton is the example. [full] — [Grimm et al. 2005](https://fenix.ciencias.ulisboa.pt/downloadFile/844562369089361/Pattern-oriented%20science.pdf)
- **Problems underestimated by early IBM work.** Grimm & Railsback name two: the complexity of IBMs, and "the lack of a theoretical and conceptual framework ..., leading to the widespread use of ad hoc assumptions". They add that lacking standard submodels makes differing results hard to explain, and that error propagation from many uncertain parameters "appears capable of rendering IBMs totally useless for solving applied problems". [full] — [Grimm & Railsback 2005 ch. 1](https://www.ciimar.up.pt/Arcopol3_2016/media/Grimm_and_Railsback_2005_chapter_1.pdf)
- **Individual-level theory right at its level, wrong at the population level.** DEB theory parameterized from lab data matched growth but not decline, because starvation and recovery were mis-specified. [full] — [Martin et al. 2013](https://ccl.northwestern.edu/papers/2013/martin2013.pdf)
- **Path-dependent design.** Each choice constrains later ones, and results reflect the path taken. [abstract] — [Grimm & Berger 2016](https://ideas.repec.org/a/eee/ecomod/v326y2016icp162-167.html)
- **Mid-level models.** Mixing stylised and empirical components in one model is flagged as a pitfall. Complicated models risk overfitting, and simple ones may be insufficient. [abstract/extract] — [Sun et al. 2016](https://www.sesync.org/research/simple-or-complicated-agent-based-models-complicated-issue)
- **Elaborate models that are hard to judge.** As models become more elaborate and realistic, it gets hard to tell whether a model is the explanation or "simply one of many possible models". A sufficiently elaborate model may be no easier to understand than observing the world. Simple models can "oversimplify", and their measures can lack real-world correspondents. [full] — [Rand & Wilensky draft](https://ccl.northwestern.edu/2007/FullSpectrum.pdf)
- **Structural sensitivity to functional forms.** [abstract/extract] — [Wood & Thomas 1999](https://pure.psu.edu/en/publications/super-sensitivity-to-structure-in-biological-models/)

### Inferences
- **Fit to this project.** The "mid-level" warning (Sun et al.) may apply to a game-serving model that mixes stylised mechanisms with literature-exact values. One literature-exact value dropped into an otherwise stylised world can dominate, because the stylised parts lack the compensating processes that exist in the real system. This is my extrapolation from the abstract, not something the paper says.

### Gaps
- No source found that reports the specific failure "a literature value removed a whole functional role". The closest are Martin et al. (an individual-level process mis-specified, so population dynamics were wrong) and the general single-pattern critique.
- Not consulted, and worth fetching if the report needs them:
  - O'Sullivan et al. 2016, "Strategic directions for agent-based modeling: avoiding the YAAWN syndrome" (J. Land Use Science);
  - Grimm & Berger 2016 full texts;
  - Railsback & Grimm's textbook chapters on theory development;
  - Augusiak et al. 2014 ("evaludation");
  - the TRACE documentation framework (Grimm et al. 2014).
