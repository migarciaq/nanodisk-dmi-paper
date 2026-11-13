<!-- proposal-workspace:artifact:v1 -->
# Finite-temperature chiral crossovers in a five-layer DMI nanodisk

## Experimental protocol for the CPU cooling database and the GPU cost comparison

Finite-temperature chiral crossovers in a five-layer DMI nanodisk. Experimental protocol for the CPU cooling database and the GPU cost comparison.

This protocol tests the claims of the managed proposal `research-concept-finite-temperature-chiral-crossovers-in-exchange-coupled-mul-r08.md` against the operator's existing CPU cooling database, and adds one new set of GPU runs for the equivalence and cost comparison. Throughout, k_DM denotes the DMI constant written D in the proposal; J = 1 meV, energies in meV, temperatures in kelvin.

**Dataset:** CPU cooling database of the five-layer R = 20 nanodisk (slice A: k_DM x H_ex at K_an = 0.05; slice B: k_DM x K_an at H_ex = 0), every stored run, no train/test split.

**Validation scheme:** paired bootstrap confidence intervals with B = 10000 resamples of whole runs (bootstrap seed 2026), Jonckheere-Terpstra trend test for E2, TOST equivalence test for E4, Holm-Bonferroni correction at alpha = 0.05 over the confirmatory family E1, E2 and E4, Benjamini-Hochberg over the exploratory E3; seeds: 100 independent random seeds per parameter point; repetitions: 100 independent runs per parameter point and 10 repeated timings per configuration in E4.

Claims and the experiments that test them: H1, the single susceptibility and specific-heat peak splits above a threshold D*(K, h) at R = 20 [tests:E1]; H1, each resolved peak is associated with a chiral texture [tests:E3]; H2, the threshold D* depends on the cubic anisotropy K_an and on the field H_ex [tests:E2]; H4, the GPU implementation reproduces the CPU observables within statistical error under the identical protocol [tests:E4]; H3, the simulated textures are qualitatively consistent with imaged confined nanodisks [tests:E5].

Shared definitions, fixed before any analysis. Susceptibility and specific heat are computed per run from the fluctuations of magnetization and energy over the 10,000 measurement sweeps at each temperature, then averaged over runs. A peak of a curve is a local maximum whose prominence is at least twice the bootstrap standard error of the curve at that temperature and that lies at least 0.5 K from any other accepted peak. A peak is resolved when it appears, within plus or minus 0.2 K, in at least 95 percent of the bootstrap resamples; this resolution rule is a criterion declared by this protocol, not a statistical test of the area. D* is the smallest grid value of k_DM with two or more resolved peaks in the susceptibility. Bootstrap resampling always draws whole runs, never single temperatures, because temperatures within one cooling run are correlated. The integrated autocorrelation time of the energy is measured at each temperature on a subset of runs to justify the 10,000 discarded sweeps near the peaks.

| Parameter | Value | Source |
| --- | --- | --- |
| Radius R | 20 lattice units | data card |
| Layers N | 5 | data card |
| Temperature grid | 20 K to 0.1 K, step 0.1 K | data card |
| Sweeps per temperature | 20000, first 10000 discarded | data card |
| Runs per parameter point | 100 | data card |
| Bootstrap resamples B | 10000 | this protocol |
| Bootstrap seed | 2026 | this protocol |
| Peak prominence | 2 bootstrap standard errors | this protocol |
| Peak separation | 0.5 K | this protocol |
| Peak position tolerance | 0.2 K | this protocol |
| Peak resolution threshold | 95 percent of resamples | this protocol |
| Significance level alpha | 0.05 | this protocol |
| TOST margin, peak temperatures | 0.1 K | operator |
| TOST margin, peak heights, E and abs(M) | 0.5 CPU run-to-run standard deviations | operator |

## Experiments

### Experiment [exp:E1] — Peak splitting and the threshold D*

Claim sustained: H1, splitting of the single peak above D* at R = 20. Hypothesis: below D* the susceptibility and specific heat show one resolved peak; above D* they show two or more. Independent variable: k_DM in both slices. Dependent variables: number, temperature and height of resolved peaks in susceptibility and specific heat. Controlled: R, N, J, protocol, K_an and H_ex fixed within each slice. Data: every point of slices A and B, all runs. Protocol: mean curves over runs, peak detection with the shared rule, bootstrap resolution and confidence intervals of peak temperature and height. Priority: core. Estimated cost: analysis only on stored curves, under one hour on a workstation, measured by a timing probe before the full analysis.

Performance measures: the number of resolved susceptibility peaks is primary, because H1 is a statement about peak count; the number of resolved specific-heat peaks is secondary, read beside it as an independent thermodynamic signature computed from the same configurations, so the two are correlated and never counted as two confirmations; peak temperatures and heights with bootstrap intervals describe the splitting.

**Success criterion:** in each slice, every k_DM grid value below D* shows exactly one resolved susceptibility peak and every value from D* upward shows two or more, with the same pattern in the specific heat.

Hypothesis matrix. H1 is read on the resolved peak count, judged by the bootstrap resolution rule with Holm-adjusted confidence on peak positions. Supported: the success criterion holds in both slices for susceptibility and specific heat. Partially supported: it holds only for the susceptibility, or only in one slice. Not supported: no grid value shows two or more resolved peaks. Inconclusive: peaks do not resolve at the declared threshold, or the count changes when the prominence rule is varied by a factor of two in a declared sensitivity check.

Novelty claim: the proposal's novelty is the splitting of the ordering peak into a sequence of texture-related peaks in a confined multilayer disk; the comparison that could contradict it is the single-peak reference k_DM = 0 within this database, since no confined-disk Monte Carlo baseline with public code reports peak counts against DMI.

Qualitative analysis: spin snapshots of the central layer, s_z maps, at the temperatures just above and below each resolved peak for representative k_DM values; they illustrate the peaks and never replace the resolution rule. Discussion type: comparative, sensitivity.

| Parameter point | Resolved chi peaks | Chi peak temperatures (CI) | Resolved C_v peaks | C_v peak temperatures (CI) | Verdict |
| --- | --- | --- | --- | --- | --- |
| Slice A, each k_DM and H_ex | | | | | |
| Slice B, each k_DM and K_an | | | | | |

![Susceptibility and specific heat versus temperature with bootstrap bands and resolved peaks marked](figures/e1-peaks.png)

### Experiment [exp:E2] — Dependence of D* on anisotropy and field

Claim sustained: H2. Hypothesis: D* changes monotonically with K_an at H_ex = 0 and with H_ex at K_an = 0.05. Independent variables: K_an in slice B, H_ex in slice A, each analysed separately; the two slices are never compared with each other, because they vary different interactions. Dependent variable: D* from E1, with an interval that combines its bootstrap distribution and the k_DM grid spacing. Controlled: everything else in each slice. Protocol: report D*(K_an) and D*(H_ex) as phase boundaries with no fitted functional form; test monotone trend with the Jonckheere-Terpstra test; report the bootstrap interval of the difference in D* between the lowest and highest value of each parameter. Consistency check: where both slices contain K_an = 0.05 and H_ex = 0, the two D* values must agree within their intervals. Priority: core. Estimated cost: negligible beyond E1.

Performance measures: the Jonckheere-Terpstra statistic and its Holm-adjusted p-value per slice are primary; the interval of the D* difference is secondary, giving the size of the shift.

**Success criterion:** for each slice, the Holm-adjusted Jonckheere-Terpstra p-value is below alpha and the interval of the D* difference excludes zero.

Hypothesis matrix. H2 is read on D* per slice, judged by the Jonckheere-Terpstra test. Supported: the criterion holds for both K_an and H_ex. Partially supported: it holds for one parameter only. Not supported: both tests are run on resolved D* values and neither meets the criterion. Inconclusive: E1 finds no threshold, or D* stays within one grid interval for every value so the grid cannot resolve a trend.

Novelty claim: a threshold mapped jointly against cubic anisotropy and field for a confined disk at finite temperature; contradicted if D* shows no trend in either slice.

Qualitative analysis: not applicable beyond the phase-boundary figures, because D* is already a summary of E1. Discussion type: sensitivity.

| Slice and parameter | D* per parameter value (interval) | Trend statistic | Adjusted p | D* difference (interval) | Verdict |
| --- | --- | --- | --- | --- | --- |
| Slice B, K_an | | | | | |
| Slice A, H_ex | | | | | |

![Phase boundaries D* versus K_an and D* versus H_ex with intervals](figures/e2-boundaries.png)

### Experiment [exp:E3] — Texture assignment of each peak

Claim sustained: H1, association of each resolved peak with a chiral texture. Hypothesis: each resolved peak lies within its own bootstrap interval of a jump in the topological charge Q(T) or of the onset of the chirality kappa(T). Measured from the stored spin configurations: Q per layer with the Berg-Luscher triangulation, computed in an interior zone that excludes a ring of 2 lattice units at the lateral edge, reported per layer and averaged over the five layers, together with the fraction of undefined triangles; kappa as the mean over intralayer nearest-neighbour bonds of (z x r_ij) . (S_i x S_j), which is the DMI term divided by k_DM; and abs(M). Texture classes at 0.1 K, one per run: ferromagnetic (abs(M) near one, Q near zero, kappa near zero), skyrmion (Q near a positive integer), stripe phase (Q near zero, large kappa, small abs(M)); helical and labyrinth states are grouped as the stripe phase because no structure-factor descriptor is used. Protocol: mean Q(T) and kappa(T) with bootstrap bands over whole runs; alignment of E1 peaks with Q jumps or kappa onsets; fraction of runs ending in each class with Wilson intervals, as evidence of selection by the cooling protocol. Priority: core, declared exploratory. Estimated cost: Q and kappa over every stored configuration, several hours on CPU; placed on a cloud host if the timing probe exceeds 20 minutes locally.

Performance measures: the fraction of resolved peaks aligned with a Q jump or kappa onset is primary; texture-class fractions with Wilson intervals are secondary, measuring how often the cooling protocol selects each texture.

**Success criterion:** every resolved peak from E1 aligns with a Q jump or a kappa onset within its bootstrap interval.

Hypothesis matrix. The association is read on the aligned fraction, with Benjamini-Hochberg adjustment over the exploratory family. Supported: every resolved peak aligns. Partially supported: some resolved peaks align and others do not. Not supported: no resolved peak aligns. Inconclusive: undefined triangles exceed 5 percent of the interior zone, or E1 finds no resolved peaks.

Novelty claim: a numerical, not visual, link between thermodynamic peaks and topological textures in a confined disk; the alignment is correlational and the document states so.

Qualitative analysis: snapshots of each texture class with Q and kappa annotated. Discussion type: interpretability, failure-analysis.

| Parameter point | Resolved peak | Q jump at peak (interval) | Kappa onset at peak (interval) | Aligned | Texture class fractions at the lowest temperature (Wilson interval) |
| --- | --- | --- | --- | --- | --- |
| Each point with resolved peaks | | | | | |

![Topological charge and chirality versus temperature with resolved peaks overlaid](figures/e3-texture-alignment.png)

### Experiment [exp:E4] — GPU versus CPU equivalence and cost

Claim sustained: H4, then the cost comparison. Part A, equivalence: the GPU implementation in JAX (Méndez-Rondón et al., Materials & Design 270 (2026) 116816, https://doi.org/10.1016/j.matdes.2026.116816 [verified: 2026-11-04]) runs the identical Hamiltonian and protocol of the CPU database, with surface anisotropy K_anS = 0 and the same surface definition, at three slice-B points chosen before any run: k_DM = 0, the k_DM grid value closest to D* from E1, and k_DM = 1.0, each at K_an = 0.05 and H_ex = 0. Compared quantities, with the run as the unit: temperature and height of each resolved peak, E and abs(M) at 0.1 K, texture-class fractions at 0.1 K, and, as a complement, the distribution of E at each peak temperature with a Kolmogorov-Smirnov test. Each quantity is judged by TOST with the margins in the parameters table. Part B, cost, only if part A is supported: wall-clock time of the full cooling protocol versus number of runs and versus number of spins; timing radii other than 20 are used for the cost benchmark only, never for physical claims. Each configuration is timed 10 times; JIT compilation is excluded and reported separately; speedup is the ratio of median CPU to median GPU time with a bootstrap interval; the GPU model, the CPU model with the number of cores used, the numerical precision of each implementation, the random number generators and whether spins are renormalized are reported; cost per run is time multiplied by the hourly price of each host, with the date of the price. Priority: core. Estimated cost: three points times 100 runs of the full protocol on one GPU plus matching CPU timings, to be sized by a timing probe; placed on a cloud host.

Performance measures: the TOST outcome per compared quantity is primary for part A; speedup and cost per run with intervals are the measures of part B, which is descriptive.

**Success criterion:** every compared quantity of part A passes TOST within its declared margin after Holm adjustment.

Hypothesis matrix. H4 is read on TOST per quantity. Supported: every quantity passes. Partially supported: high-temperature quantities pass and at least one low-temperature texture quantity fails. Not supported: at least one quantity lies outside its margin with its interval excluding the margin, and part B is not run. Inconclusive: intervals are too wide to fall inside or outside the margins.

Novelty claim: a quantified speedup and cost per run for this thermodynamic cooling protocol, under a verified equivalence of observables, beyond the order-of-magnitude statement of the earlier article.

Qualitative analysis: not applicable; equivalence and cost are quantitative. Discussion type: cost, comparative.

| Compared quantity | CPU mean (CI) | GPU mean (CI) | Difference (CI) | Margin | TOST adjusted p | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| Peak temperatures | | | | | | |
| Peak heights | | | | | | |
| E at the lowest temperature | | | | | | |
| abs(M) at the lowest temperature | | | | | | |
| Texture class fractions | | | | | | |

| Timing configuration | CPU median time | GPU median time | Speedup (CI) | JIT time | Cost per run CPU | Cost per run GPU |
| --- | --- | --- | --- | --- | --- | --- |
| Varying number of runs | | | | | | |
| Varying number of spins | | | | | | |

![Wall-clock time and speedup versus number of runs and number of spins](figures/e4-cost.png)

| Baseline | Repository | Venue and year | Relevance |
| --- | --- | --- | --- |
| Boris2 (Lepadatu) | https://github.com/SerbanL/Boris2 [verified: 2026-11-04] | J. Appl. Phys. 128, 243902 (2020) | GPU micromagnetic and atomistic solver; cost reference only, not a physics baseline |

### Experiment [exp:E5] — Qualitative comparison with imaged nanodisks

Claim sustained: H3. Optional. The lattice is mapped to physical length by matching the helical period: in lattice units the period is 2 pi / arctan(k_DM / J) for a one-dimensional helix, and the effective cell size is the experimental period divided by the simulated one. Only experiments whose disk-diameter-to-period ratio falls inside the range of the database, roughly 2 to 5, are compared. Primary reference: Juge et al., Pt/Co/MgO nanodots imaged by XMCD-PEEM, which images the out-of-plane component like s_z, https://arxiv.org/abs/1706.01726 [verified: 2026-11-04]. Secondary reference: Zhao et al., FeGe nanodisks imaged by Lorentz microscopy, https://doi.org/10.1073/pnas.1600197113 [verified: 2026-11-04]; its DM vector lies along the bond, unlike the model, so only s_z morphology, not the sense of rotation, is compared. Labyrinth morphology only: Brock and Fullerton, continuous Pt/Co films, https://arxiv.org/abs/2108.10973 [verified: 2026-11-04], not a confined geometry. Compared features: number of skyrmions per disk, target or ring states, stripe orientation relative to the edge, edge tilt. Figures are reproduced only under an open license; otherwise they are cited and described. Priority: optional. Estimated cost: no computation beyond selecting snapshots.

Performance measures: presence or absence of each compared feature; no metric is primary because the comparison is qualitative.

**Success criterion:** the compared features are present at matching diameter-to-period ratio in both simulation and the primary reference.

Hypothesis matrix. H3 has no statistical test; the verdict is descriptive: consistent, partially consistent or inconsistent, and the document states that this comparison illustrates and does not test.

Novelty claim: none; E5 places the simulated textures next to imaged ones and carries no novelty.

Qualitative analysis: side-by-side panels of simulated s_z maps and the cited experimental textures at matching diameter-to-period ratio. Discussion type: generalization.

| Experimental reference | Diameter-to-period ratio | Skyrmions per disk | Target states | Stripe orientation | Consistency |
| --- | --- | --- | --- | --- | --- |
| Juge et al. | | | | | |
| Zhao et al. | | | | | |

![Simulated s_z maps beside described experimental textures at matching diameter-to-period ratio](figures/e5-comparison.png)

### Related work without public code

The closest physics comparisons are the Monte Carlo studies of confined skyrmions in nanodots by the Koibuchi and Diguet group, https://arxiv.org/abs/2208.07527 [verified: 2026-11-04] and https://arxiv.org/abs/2404.14711 [verified: 2026-11-04]. No public code was found in the search of 2026-11-04, so they enter the discussion as qualitative comparisons, not as baselines.

### Web evidence

- Error analysis with jackknife and autocorrelation in Monte Carlo: https://arxiv.org/pdf/2312.17739 [verified: 2026-11-04]; rounded peaks in finite systems: https://arxiv.org/pdf/cond-mat/0104167 [verified: 2026-11-04]; lecture notes on Monte Carlo error analysis: https://www.physik.uni-leipzig.de/~janke/Paper/pre81_066701_2010.pdf [pending-verification].
- Lattice topological charge: https://arxiv.org/pdf/1601.08212 [verified: 2026-11-04]; non-integer charge with open boundaries: https://arxiv.org/pdf/1601.02875 [verified: 2026-11-04]; charge jumps at skyrmion creation and collapse: https://arxiv.org/pdf/1611.07079 [verified: 2026-11-04].
- GPU checkerboard Monte Carlo speedups and fair-baseline practice: https://arxiv.org/pdf/1107.5463 [verified: 2026-11-04].
- Search findings: no standard number of runs or sweeps exists for DMI nanodisk Monte Carlo, so the database's choices are declared as the operator's; no statistical test for counting peaks was found, so the resolution rule is this protocol's own; no 2021-2026 Monte Carlo study reports peak counts against DMI in a confined disk; no 2021-2026 experimental imaging of confined DMI nanodisks was found.

### Threats to validity

- A single radius: finite-size effects are not separated from confinement, so the splitting is reported as a crossover, not a transition.
- Two separate slices: no interaction between K_an and H_ex can be measured.
- Sequential cooling: low-temperature states are selected by the protocol and may be metastable.
- No dipolar interaction and no surface anisotropy: quantitative comparison with thin-film experiments is limited.
- The peak resolution rule is a declared criterion; its sensitivity is checked by varying the prominence threshold.
- Susceptibility and specific heat come from the same configurations and are correlated.
- Single-precision GPU arithmetic may differ from the CPU implementation; E4 tests exactly this.

### Deliberately left out

- Additional radii and finite-size scaling: the operator restricted the study to R = 20.
- Parallel tempering: the results come from the operator's sequential cooling database.
- Structure factor S(q): helical and labyrinth states are grouped as the stripe phase.
- Synthetic antiferromagnetic stacking: the interlayer exchange equals J.
- A hyperparameter search: nothing is trained or tuned; every analysis setting is fixed in the parameters table.

## Reference Sources

### guidance/data-paper/cpu-cooling-database/cpu-cooling-database.md

# CPU cooling database: five-layer nanodisk with DMI and cubic anisotropy

Synthetic dataset produced by the operator's CPU Monte Carlo code. It is the only quantitative data source of the study and bounds every claim the experiments may make.

## Model

Classical Heisenberg spins on a simple cubic lattice cut to a disk of radius R = 20 lattice units, N = 5 layers, open boundaries. Nearest-neighbour exchange J = 1 meV within and between layers (further shells set to 0), nearest-neighbour in-plane DMI k_DM (meV), cubic magnetocrystalline anisotropy K_an (meV/atom) on bulk sites only (inner layers 2-4, off the lateral edge; surface sites carry zero anisotropy), Zeeman field H_ex (meV/atom).

## Protocol

Metropolis sequential cooling from 20 K to 0.1 K in steps of 0.1 K (200 temperatures), 20,000 sweeps per temperature with the first 10,000 discarded, 100 runs per parameter point from independent random initial states.

## Parameter slices

- Slice A: k_DM x H_ex at fixed K_an = 0.05. Values seen in the draft figures: k_DM in {0.05, 0.15, 0.20, 0.30, 0.33, 0.40, 0.45, 0.60, 0.75, 0.80, 0.90, 1.00}; H_ex in {0.05, 0.10, 0.15, 0.20, 0.30, 0.40, 0.50}.
- Slice B: k_DM x K_an at fixed H_ex = 0. Values seen in the draft figures: k_DM in {0.00, 0.05, 0.10, 0.15, 0.20, 0.33, 0.45, 0.60, 0.80, 1.00}; K_an in {0.00, 0.05, 0.10, 0.15, 0.20, 0.25, 0.30, 0.35, 0.40, 0.45}.

Ranges stated by the operator: k_DM in [0, 1], H_ex in [0, 0.5], K_an in [0, 0.45]. The exact grid points per slice are to be confirmed against the database itself.

## Stored quantities

Per parameter point, temperature and run: magnetization, susceptibility, specific heat, internal energy, and the full spin configuration of every site. Topological charge and chirality are not stored; they are computed afterwards from the spin configurations.

## Limits

A single radius, so finite-size effects are not separated from confinement. Two 2D slices, not a full 3D grid, so no interaction between K_an and H_ex can be measured. Low-temperature states are those selected by the cooling protocol, not equilibrium ground states. No dipolar interaction.

## Changes

**What:** Added the heading Experiments before E1, grouping the experiments and closing sections; no content changed.

**Why:** The engine caps one replacement at 20000 characters, and the protocol section with all its experiments exceeds it, so the preamble could not be revised.

