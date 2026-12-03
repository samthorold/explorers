# Developing and calibrating expensive, stochastic simulators: what the statistics/UQ literature does, applied to agent- and individual-based models

Evidence-quality key used on every claim:
- **[full]**: the relevant section of the primary source was read as extracted text (pdftotext or a full-page fetch).
- **[extract]**: a fetch tool's summary of the page, with any quoted passages, not read line by line.
- **[abstract]**: only an abstract, a repository record or a search-result summary.
- **[recalled]**: from my background knowledge, not read in this session. Treat these as leads to verify.

Overall: I read three primary sources in substance. Vernon et al. 2022 (JUNE COVID ABM, history matching), the methods and case sections, was read in full. van der Vaart et al. 2015 (earthworm IBM, ABC), the abstract and discussion, was read in full. ten Broeke et al. 2016 (sensitivity analysis on an ABM) and Andrianakis et al. 2015 (HIV IBM history matching) were read as extracts. Everything else is from abstracts or recall.

## 1. How do practitioners find which parameter (and structural) choices are consistent with several targets at once, when runs are expensive and stochastic?

### Takeaway
The dominant applied approach for expensive ABMs is **history matching with emulators**. It does not search for a best fit. It works in waves and **rules out** the parts of parameter space where any one target is implausibly missed, allowing for emulator error, run-to-run stochastic variance, observation error and model discrepancy. It refocuses the design on what survives, and adds targets that only become emulatable once the wild regions are gone. The ecological IBM tradition (pattern-oriented modelling, POM) does the same thing informally: each pattern is a filter. ABC is the formal Bayesian version of the filter, and it is far more run-hungry. The question HM asks first is "is there *any* region that satisfies every target?". If the answer is "no", HM reports that, and it is read as evidence of a structural problem.

### Cited Findings
- **History matching asks two questions in order.** First, "are there any input parameter settings that lead to acceptable matches?". Then, "if so, what is the full set X that contains all such input parameter settings?". "Optimizing to find a single good fit is not adequate for assessing the impact of parametric uncertainty, nor for making predictions." [full] — [Vernon et al. 2022, Phil. Trans. R. Soc. A 380:20220039](https://eprints.whiterose.ac.uk/220115/1/vernon-et-al-2022-bayesian-emulation-and-history-matching-of-june%20%282%29.pdf)
- **Implausibility** for output i is I_i²(x) = (E[f_i(x)] − z_i)² / (emulator variance + discrepancy variance + observation variance). A point is discarded if I_i(x) > c, usually c = 3 by Pukelsheim's 3-sigma rule, which holds for any continuous unimodal distribution. Several targets are combined by taking the **maximum** implausibility over outputs, so **one badly missed target is enough to rule a point out**. That is how "several targets at once" is enforced. [full] — [Vernon et al. 2022](https://eprints.whiterose.ac.uk/220115/1/vernon-et-al-2022-bayesian-emulation-and-history-matching-of-june%20%282%29.pdf)
- **The wave procedure:**
  1. Design runs over the current non-implausible space, using a maximin Latin hypercube with rejection.
  2. Add outputs that "were difficult to emulate in previous waves" but now can be.
  3. Refit emulators only over the current region.
  4. Recompute implausibility and cut.
  5. Stop when emulator variance is small relative to discrepancy and observation error, **or the entire space is deemed implausible**.

  The stated reasons it works: the function gets smoother as the region shrinks; the density of runs rises; inputs that dominated early are "curtailed", so secondary active inputs become visible; and erratic outputs become emulatable once "uninteresting parts of the input space" are removed. [full] — [Vernon et al. 2022](https://eprints.whiterose.ac.uk/220115/1/vernon-et-al-2022-bayesian-emulation-and-history-matching-of-june%20%282%29.pdf)
- **JUNE case: cost and staging.**
  - One full-England run took ~10 h on 64 cores and 128 GB. There were 20 inputs.
  - Wave 1 was 150 runs (maximin LHS), with quadratic-regression-plus-GP emulators.
  - Waves 1–2 used only England-level hospital and total deaths up to the end of May, "to rule out the more exotic regions of parameter space". Waves 3–5 added the seven regions and extended the window to August.
  - By wave 5 most emulators met the stopping accuracy.
  - The targets were introduced in stages, the coarse ones first. [full] — [Vernon et al. 2022](https://eprints.whiterose.ac.uk/220115/1/vernon-et-al-2022-bayesian-emulation-and-history-matching-of-june%20%282%29.pdf)
- **HIV IBM case (Andrianakis et al. 2015).**
  - The simulator was stochastic and event-driven, with 22 inputs and 18 outputs fitted simultaneously. Runs took 10 min to 3 h on a 240-node cluster.
  - Wave 1 was a 220-point maximin LHS with repeats at each point. The emulators were trained on the sample mean, and ensemble variance was set from the sample variances; a conservative percentile was used.
  - After 9 waves the non-implausible region was ~10^11 times smaller than the original. Runs from it had a 65% probability of fitting all 18 outputs. The procedure stopped when 50% of wave-9 runs were non-implausible.
  - The authors estimate that brute force at 100 runs per scenario "would have taken around 1000 years". [extract; the per-wave counts were images and not legible] — [Andrianakis et al. 2015, PLOS Comput Biol 11:e1003968](https://pmc.ncbi.nlm.nih.gov/articles/PMC4288726)
- **Stochasticity is still the weak point in standard HM.** The Andrianakis abstract: "Further research is required to explicitly address the stochastic nature of the simulator as well as to account for correlations between outputs." Later Durham work emulates the run-to-run variance itself, not just the mean (the hmer package; an HPV model). [extract/abstract] — [Andrianakis et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4288726); [hmer paper, arXiv 2209.05265](https://arxiv.org/pdf/2209.05265); [HPV HM, arXiv 2408.15805](https://arxiv.org/pdf/2408.15805)
- **The review of stochastic-simulator methods** (GP surrogates with heteroscedastic noise, design and calibration for stochastic simulators) is Baker et al. 2022, *Statistical Science* 37(1):64–89. [abstract] — [Baker et al. 2022](https://projecteuclid.org/journals/statistical-science/volume-37/issue-1/Analyzing-Stochastic-Computer-Models-A-Review-with-Opportunities/10.1214/21-STS822.full); [arXiv](https://arxiv.org/abs/2002.01321)
- **Rejection-ABC on an IBM is costly.** van der Vaart et al. ran a 14-parameter earthworm IBM **one million times** (two million with the model comparison) on the UK national supercomputer ARCHER. They accepted the best 100 runs (acceptance rate 0.0001) against 160 data points. The posteriors of 7 of the 14 parameters narrowed. [full] — [van der Vaart et al. 2015, Ecol. Model. 312:182–190](https://research-information.bris.ac.uk/ws/files/69265806/vanderVaartecolmod15.pdf)
- **POM is the ecological-IBM baseline**, and ABC is proposed to formalise it. Under POM, each observed pattern acts as a "filter" that rejects unsuitable model versions *or* parameterisations. ABC "has the potential to complement POM by making its rejections ... more transparent and statistically rigorous". [full, abstract and intro] — [van der Vaart et al. 2015](https://research-information.bris.ac.uk/ws/files/69265806/vanderVaartecolmod15.pdf)
- **ABC, synthetic likelihood and POM** share three principles, per Hartig et al.: summary statistics to aggregate the data, a likelihood approximated from them, and efficient sampling. [abstract] — [Hartig et al. 2011, Ecology Letters 14:816–827](https://www.pubmed.gov/21679289/)
- **Qualitative or pattern targets.** The HM machinery needs only a target value with a stated tolerance (observation and discrepancy variances) and an emulatable output. The implausibility cutoff is a declared rule set before the runs. [inference from Vernon et al.'s formulation; I found no HM application whose targets were purely qualitative, with no data] — see Gaps.
- [recalled] McKinley et al. 2018 (*Statistical Science* 33:4–18) compare history matching and ABC on epidemic models and argue HM is more efficient for ruling out space, with ABC run inside the HM-reduced region. Vernon et al. cite a "direct comparison with ABC" (their ref. 26), which is consistent with this. Not verified.

### Inferences
- The project's "a parameter set found by search stopped producing viable worlds after mechanisms were added" is what HM is built to avoid. A *single point* found by optimisation says nothing about the shape or size of the viable region, so it has no robustness to change. HM's output is a *region*, plus a statement of which target cuts it. When a mechanism is added, you re-run waves starting from the old region widened, and you can see which target now fails.
- Staging targets coarse-to-fine (JUNE waves 1–2 versus 3–5) maps onto reading rules. Start with cheap viability-type rules (no collapse, populations persist) to cut the wild regions. Add the expensive long multi-seed readings in later waves, when emulators are trained only on plausible worlds.
- A deterministic-per-seed simulator is, for this literature, a stochastic simulator: the seed is the noise. Repeats per design point (Andrianakis) or a variance emulator (hmer) are how the multi-seed readings enter.

### Gaps
- I did not obtain per-wave run counts or total runs for the HIV study (they were images).
- I found no applied HM or ABC study whose targets were all qualitative hypotheses with no field data. The nearest analogues are POM patterns and HM targets with wide tolerance. Whether binary or ordinal targets ("oscillates", "recovers") can be emulated well is not addressed in the sources I read. They would need to be turned into continuous summaries, or emulated with classifiers.

## 2. How does this literature treat uncertainty about which mechanisms belong in the model (structural uncertainty, model discrepancy, comparing variants)?

### Takeaway
There are three strands.
1. **Model discrepancy**: a term ε with y = f(x*) + ε, representing what *no* parameter setting can fix. It is standard in UQ, and leaving it out gives biased, overconfident parameters. It is confounded with the parameters unless its prior is informative.
2. **Discrepancy placed inside the model** at sub-functions (Strong, Oakley and Chilcott). This handles structural doubt when there is no data and only one model, and sensitivity analysis on those internal discrepancies shows which structural doubts matter.
3. **Comparing explicit variants**: ABC model selection, or POM's filter applied to model versions.

HM adds a diagnostic: if every region is implausible, or the fit holds only with an implausibly large discrepancy, the *structure* is inadequate.

### Cited Findings
- **The standard formulation.** Even at its best input x*, f(x*) ≠ y "due to the many simplifications and approximations inherent to the model". ε is "the structural model discrepancy". It is usually taken as independent of f(x*), x* and the observation error, with mean 0 and a covariance Σε that can be structured to "capture the heavily correlated deficiencies of the model outputs". It is "unfamiliar to most modellers" but "now of standard practice in the UQ literature". It "can prevent over-fitting when calibrating and also reduces both bias and overconfidence when predicting. It is also vital when combining the results of several models." [full] — [Vernon et al. 2022](https://eprints.whiterose.ac.uk/220115/1/vernon-et-al-2022-bayesian-emulation-and-history-matching-of-june%20%282%29.pdf)
- **Leaving out discrepancy gives biased, over-confident parameters and predictions.** Discrepancy is confounded with the calibration parameters, and only realistic, informative priors on it recover the true values. [abstract] — [Brynjarsdóttir & O'Hagan 2014, Inverse Problems 30:114007](https://tonyohagan.co.uk/academic/abs/simmach.html)
- **Discrepancy as a structural-adequacy test.**
  - If the input space becomes empty, "History matching can identify this condition by characterising all the input parameter space as implausible".
  - If a fit is only possible with a large discrepancy, "a very large model discrepancy would suggest that the simulator is inadequate" and further model development is needed.
  - Andrianakis et al. themselves used a crude discrepancy (10% of the output variance in the training data), "for illustrative purposes", and recommend checking sensitivity to it, including setting it to 0. [extract] — [Andrianakis et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4288726)
- **Structural uncertainty with no data and no rival model** (Strong, Oakley & Chilcott 2012, JRSS C 61:25–45):
  - Decompose the model into sub-functions and put a discrepancy term at each place structural error is suspected, with beliefs about its size and direction elicited from experts.
  - Use variance-based sensitivity analysis on those discrepancies to "locate important sources of discrepancy within the model in order to guide model refinement".
  - They argue model averaging is usually infeasible because "typically more than one model is not available for averaging, and observations on model outputs are not available for calibration". [abstract and author preprint record] — [Strong et al. 2012, WRRO preprint](https://eprints.whiterose.ac.uk/id/eprint/43703/1/WRRO_43703.pdf); [RePEc](https://ideas.repec.org/a/bla/jorssc/v61y2012i1p25-45.html)
- **Comparing variants with ABC on an IBM.**
  - van der Vaart et al. built a simplified earthworm model because one parameter (energy value of food) mattered in only ~2% of time steps. ABC model selection "robustly rejected this simplified model" (198 of 200 accepted runs were the full model).
  - Bayes factors penalise complexity automatically: with equal run budgets, the bigger parameter space is sampled more thinly.
  - Caveats: ABC model selection "can be vulnerable to biases" and must be checked by cross-validation. Coverage checks for model selection need "all models ... at least somewhat represented in the accepted runs", which was not the case here. [full] — [van der Vaart et al. 2015](https://research-information.bris.ac.uk/ws/files/69265806/vanderVaartecolmod15.pdf)
- **The model changed during calibration in the JUNE study.** Two contact parameters (household visits, care-home visits) "were only implemented prior to the second iteration of runs". The structure changed mid-history-match, and the space was extended. Later, for the second COVID wave, they held the first-wave region and varied "only five additional parameters" relevant to that period. [full] — [Vernon et al. 2022](https://eprints.whiterose.ac.uk/220115/1/vernon-et-al-2022-bayesian-emulation-and-history-matching-of-june%20%282%29.pdf)
- **Climate-model tuning, the closest analogue to adding mechanisms one at a time.** Hourdin et al. 2017 (BAMS) describe tuning as partly offsetting model errors: some biases are tunable, others resist. Hourdin et al. 2023 (Sci. Adv.) say HM-based tuning helps "identify and even quantify specific structural errors". Tuning to one set of metrics can induce errors in components the tuning doesn't use. A WGNE paper warns that over-tuning to end-user metrics makes it hard to show that a new model development is an improvement. [abstract/search summary only] — [Hourdin et al. 2017](https://ore.exeter.ac.uk/repository/handle/10871/26010); [Hourdin et al. 2023 PDF](https://horizon.documentation.ird.fr/exl-doc/pleins_textes/2023-09/010090064.pdf); [WGNE 2017 paper](https://collaboration.cmc.ec.gc.ca/science/rpn/wgne_wse/pdfs/WGNE-WSE-2017_paper_178.pdf)
- [recalled] Kennedy & O'Hagan 2001 (JRSS B 63:425–464) is the origin of the calibration-with-discrepancy formulation. Goldstein & Rougier 2009 ("Reified Bayesian modelling and inference for physical systems", JSPI) treat structural error by reasoning about a hypothetical improved ("reified") model, which links models of different structure. Not verified this session.
- [recalled] Ratmann et al. 2009 (PNAS) use ABC with summary-statistic-wise error terms to diagnose *which* summaries a model structure cannot reproduce (model criticism). van der Vaart cites Ratmann et al. 2009 in this context, which is consistent with this.

### Inferences
- With no field data, the discrepancy term is not about distance to reality. It is the tolerance written into each reading rule. Strong et al.'s approach (discrepancy at the sub-function where structural doubt sits, then SA on it) is the closest published method to the project's question of which mechanism to doubt.
- Sources disagree in emphasis on structural doubt. Bayesian model selection (van der Vaart) treats it as a choice among discrete variants. The UQ discrepancy school (Vernon, Brynjarsdóttir & O'Hagan, Strong) treats it as a continuous error term about one model. HM uses "everything ruled out" as the signal to change structure.
- The JUNE practice of changing the model between waves suggests that a structural change does not force a restart. The previously non-implausible region (widened for the new parameters) can seed the next wave. That only holds if the new mechanism leaves the old outputs nearly unchanged, and the project's experience (a viable set stopped being viable) shows it may not.

### Gaps
- I did not read the full texts of Brynjarsdóttir & O'Hagan, Strong et al., or Hourdin et al. The claims above are from abstracts and summaries.
- I found no source giving a procedure for adding mechanisms one at a time *while* keeping a calibrated region valid, beyond JUNE's ad hoc mid-calibration extension and the climate-tuning warnings.

## 3. How do practitioners find which mechanisms or parameters drive the outputs, and how is that used to direct effort?

### Takeaway
Practitioners use three routes.
1. **Emulator coefficients and active inputs**, which come free with HM.
2. **Global variance-based sensitivity analysis** (Sobol), often run on an emulator.
3. **One-factor-at-a-time sweeps** across wide ranges.

For ABMs the applied evidence is that variance-based indices are **unreliable and uninformative about mechanism**: output distributions are skewed, have heavy tails and collapse to zero. Wide OFAT sweeps reveal the tipping points and collapses that matter most, but miss interactions. Non-identifiable parameters found during calibration are a signal of where effort or data should, or should not, go.

### Cited Findings
- **ten Broeke, van Voorn & Ligtenberg 2016** (JASSS 19(1):5), on a 15-parameter resource-harvesting ABM:
  - **OFAT** showed that 11 of 15 parameters have a point where agent numbers collapse to zero, plus multiple equilibria, and gave mechanistic explanations. It cost 1,650 runs (11 values × 10 replicates × 15 parameters). It is "not suitable for further quantification of sensitivity indices" and misses interactions.
  - **Regression** explained only 44–70% of variance, and outliers distorted it.
  - **Sobol** cost 17,000 runs. First-order indices summed to 0.46, so interactions carry more than half the variance. The confidence intervals were wide and some indices were negative ("no valid interpretation"). It cannot say whether a parameter "causes collapse of the population" or just affects outliers.
  - 14 of 1,000 samples produced 25% of the variance.
  - Stochastic variance was negligible next to parameter variance.
  - Recommendation: start with OFAT, and use global methods only when the output is near-normal and the CIs have positive bounds. [extract] — [ten Broeke et al. 2016](https://www.jasss.org/19/1/5.html)
- A JASSS follow-up (2021) on surrogate models: "variance-based sensitivity analysis methods give little insight into what types of behaviour the model produces". [search summary] — [JASSS 24(2):3](https://jasss.soc.surrey.ac.uk/24/2/3/3.pdf)
- **Emulators expose drivers per output and per time.** In JUNE, the linear-term coefficients from the wave-1 emulators showed which inputs drove deaths at each time point. Sensitivities changed sign over time: in uncalibrated runs that reached herd immunity, raising school transmission *decreased* later deaths. So driver rankings computed over the unreasonable parts of space can mislead, and they change once that space is ruled out. [full] — [Vernon et al. 2022](https://eprints.whiterose.ac.uk/220115/1/vernon-et-al-2022-bayesian-emulation-and-history-matching-of-june%20%282%29.pdf)
- **Non-identifiability as a development signal.**
  - Of the 7 earthworm IBM parameters ABC did not narrow, 3 were correlated with others and 4 were "not estimable given the data". One could not be recovered "even when using pseudo-data generated by the model itself".
  - That led to a simplification hypothesis, which model selection then rejected.
  - Correlations suggested measuring easy quantities (cocoon mass) to constrain hard derived ones. [full] — [van der Vaart et al. 2015](https://research-information.bris.ac.uk/ws/files/69265806/vanderVaartecolmod15.pdf)
- **Sensitivity on structural discrepancies** says which structural doubt to resolve first (Strong et al. 2012). [abstract] — [Strong et al. 2012](https://eprints.whiterose.ac.uk/id/eprint/43703/1/WRRO_43703.pdf)
- [recalled] Oakley & O'Hagan 2004 (JRSS B) compute variance-based sensitivity indices from a GP emulator, the standard way to afford Sobol on expensive models. [recalled] Thiele, Kurth & Grimm 2014 (JASSS 17(3):11) give a NetLogo/R "cookbook" for SA and calibration of ABMs. Not verified.

### Inferences
- The project's experience that "combined effects surfaced late" fits ten Broeke's finding: interactions carried more than half the variance, and adding mechanisms one at a time is effectively OFAT over structure, which by construction cannot see interactions.
- A cheap, useful step is wide OFAT sweeps with collapse and viability recorded per parameter. These locate tipping points. Then HM on the viability targets bounds the space before any expensive reading is run.
- Do sensitivity analysis inside the non-implausible region, not over the prior box (JUNE's sign flips).

### Gaps
- I found no applied study that uses sensitivity analysis to decide *which mechanism to build next*, as opposed to which parameter to measure. Strong et al. is the closest, and I read it only at abstract level.

## 4. What do applied ABM case studies report about cost, what worked, and what didn't?

### Takeaway
History matching with emulators has worked on expensive epidemic ABMs: tens of inputs, 18 or more joint targets, hundreds of runs per wave over 5–9 waves. ABC worked on a cheaper IBM but needed a million or more runs, and still left half the parameters unconstrained. The reported failures are:
- run-to-run stochasticity handled crudely
- correlated outputs ignored
- discrepancy set by convention
- outputs that cannot be emulated over the full space
- models that cannot reach the data at any setting, which breaks ABC's assumptions
- variance-based sensitivity analysis giving uninterpretable indices on ABMs with collapse dynamics

### Cited Findings
- **JUNE**: ~10 h per run on 64 cores. The first wave was 150 runs, and most emulators were accurate by wave 5. The targets were deaths by region and time, with observation errors and discrepancies set to be "conservative". It "matches several regions simultaneously ... without resorting to" region-specific tuning (the line truncates in the extract). [full] — [Vernon et al. 2022](https://eprints.whiterose.ac.uk/220115/1/vernon-et-al-2022-bayesian-emulation-and-history-matching-of-june%20%282%29.pdf)
- **HIV in Uganda**: 10 min to 3 h per run, 22 inputs, 18 outputs, 9 waves, a 10^11-fold reduction of the space, 65% of final runs fitting all outputs. **Two outputs failed emulator validation in wave 1 and were added later.** The discrepancy was a crude 10% of variance. Stochasticity and output correlations are flagged as unresolved. [extract] — [Andrianakis et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4288726)
- **Earthworm IBM with ABC**:
  - 1–2 million runs on a national supercomputer.
  - What worked: 7 of 14 parameters narrowed, and fits were slightly better than with literature values.
  - What didn't:
    - possibly insufficient prior sampling ("the odds of obtaining a run where each parameter was sampled in the top quartile of its range are very small")
    - **the model could not reproduce the data at any setting**, which undermines ABC theory, since that assumes tolerance → 0
    - regression adjustment is unreliable when observations fall outside the model's range
    - with 160 data points, fitting all at once is improbable, and rejection-ABC may work only because the points are correlated
    - MCMC- and SMC-ABC are sequential and hard to parallelise, and may struggle with strongly dependent parameters
    - model-selection coverage could not be computed because the simplified model was barely represented among accepted runs [full] — [van der Vaart et al. 2015](https://research-information.bris.ac.uk/ws/files/69265806/vanderVaartecolmod15.pdf)
- **Bumble-bee foraging ABM calibrated by ABC**: high-dimensional data are noted as a problem for ABC. [search summary] — [arXiv 2204.03287](https://ar5iv.labs.arxiv.org/html/2204.03287)
- **Sensitivity analysis on an ABM**: OFAT cost 1,650 runs and Sobol 17,000. The Sobol indices had wide CIs and negative values. The coefficient of variation stabilised "after a few hundred model runs" at the nominal point. [extract] — [ten Broeke et al. 2016](https://www.jasss.org/19/1/5.html)
- [recalled] Fadikar et al. 2018 (SIAM/ASA JUQ) calibrate a stochastic epidemic ABM with a quantile-based emulator, to deal with non-Gaussian run-to-run spread. Lamperti, Roventini & Sani 2018 (J. Econ. Dyn. Control) use machine-learning surrogates to calibrate macro ABMs, filtering the parameter space by whether runs reproduce stylised facts: a pattern-type target with no single dataset. Salle & Yildizoğlu 2014 use kriging metamodels on ABMs. None verified this session.

### Inferences
- Order-of-magnitude budget: HM on a 20-dimensional ABM used hundreds of runs per wave over 5–9 waves, roughly 10^3 runs in total (inferred from 150–220 per wave; the totals were not legible). Rejection-ABC used 10^6. With multi-seed readings, multiply by the number of seeds per design point.
- The economics literature on stylised facts (recalled) is the most direct precedent for qualitative targets without data, and should be verified before it is relied on.

### Gaps
- Total run counts for the HIV and JUNE history matches were not obtained.
- No case study I found reports a calibrated region surviving a later structural addition, or failing to. JUNE's mid-calibration addition is the only example, and its effect on the region is not reported.
- I did not read the McKinley et al. HM-versus-ABC comparison, the Baker et al. review, or Fadikar et al. in full.
