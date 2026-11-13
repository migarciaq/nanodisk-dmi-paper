<!-- proposal-workspace:artifact:v1 -->
# Finite-temperature chiral crossovers in a five-layer DMI nanodisk

## Experimental protocol for the CPU cooling database and the GPU cost comparison

Finite-temperature chiral crossovers in a five-layer DMI nanodisk. Experimental protocol for the CPU cooling database and the GPU cost comparison.

This protocol tests the claims of the managed proposal `research-concept-finite-temperature-chiral-crossovers-in-exchange-coupled-mul-r09.md` against the operator's existing CPU cooling database, a targeted set of per-run CPU re-runs with the same code, and one new set of GPU runs for the equivalence and cost comparison. Throughout, k_DM denotes the DMI constant written D in the proposal; J = 1 meV, energies in meV, temperatures in kelvin. The Hamiltonian is the one the CPU Fortran code (Nanodisk14DM.f95, shipped in every point folder of the database) evaluates: exchange -J S_i . S_j over the six nearest neighbours within and between layers; bulk-type DMI -k_DM r_ij . (S_i x S_j) over the four in-plane nearest neighbours, with the DM vector along the bond r_ij in every layer; cubic anisotropy +K_an (a1^2 a2^2 + a2^2 a3^2 + a3^2 a1^2) on bulk sites only, so that K_an > 0 favours the cube axes; Zeeman term -H_ex (sin(gamma) S_z + cos(gamma) S_x), where gamma is the field angle in degrees measured from the layer plane; dipolar coupling k_D = 0 and no periodic boundary in z. The proposal states this form in its Eq. 2 and its exact equivalence with interfacial DMI, for a field along z or zero, in its Eq. 3. Unit of a sweep: one sweep of the Fortran code is 2205 single-site update attempts (21^2 x 5 random draws restricted to in-disk sites), that is 0.338 attempts per spin for the 6525 spins, with sites on the axes i = 0 and j = 0 drawn with double weight; every sweep count in this protocol names whether it counts Fortran sweeps or attempts per spin. Convention of C_v and chi: the stored values are the fluctuations of the sum of local site energies, in which every exchange and DMI pair is counted from both of its sites, and of abs(M), divided by the number of in-disk spins, with k_B = 0.086173404 meV/K; this protocol uses that convention everywhere, and any other implementation is converted to it before a comparison.

**Dataset:** CPU cooling database of the five-layer nanodisk (input radius 20.3 lattice units, written R = 20), slice A from https://www.kaggle.com/datasets/migarciaq/nanodiscoshexvskdm [verified: 2026-11-12] (k_DM x H_ex at K_an = 0.05, gamma = 90 so the field is along z) and slice B from https://www.kaggle.com/datasets/jdarioagudelog/nanodiskrandomstatestemp [verified: 2026-11-12] (k_DM x K_an at H_ex = 0), run-averaged curves of every retained grid point, plus the per-run re-run set defined below; no train/test split.

**Validation scheme:** paired bootstrap confidence intervals with B = 10000 resamples of whole runs of the per-run re-run set (bootstrap seed 2026), Kendall tau-b trend test for E2, TOST equivalence test for E4, Holm-Bonferroni correction at alpha = 0.05 over the confirmatory family E1, E2 and E4, Benjamini-Hochberg over the exploratory E3; seeds: 100 explicit random seeds per re-run point, one per run, recorded with the run; repetitions: 100 independent runs per re-run point and 10 repeated timings per configuration in E4.

Provenance of the stored data, measured on 2026-11-12 from the Input6.inp and result files of both datasets. Every point folder stores only run-averaged curves (ResultadosVsT.dat: T, E, M, C_v, chi; ResultEneVsT.dat: energy terms), one final configuration (EstFinal.dat) and sampled snapshots (evolucion.dat); no observable is stored per run. Slice A points use 10000 sweeps per temperature averaged from sweep 5001; the 123 retained slice-B points use one of three stored protocols, 10000 Fortran sweeps averaged from sweep 5001 (34 points), 12000 averaged from sweep 5001 (37 points) or 12000 averaged from sweep 6001 (52 points), as listed per point in a provenance table written before any analysis; ten slice-B points average 200 runs instead of 100. Points whose input file uses the older format (separate surface and contour DMI constants) all have both constants equal to zero, so they run the same Hamiltonian; those with H_ex = 0 are kept as the k_DM = 0 column of slice B. The K_an x H_ex sweeps at k_DM = 0 with gamma = 0 apply the field in the layer plane, which the proposal does not model, and are excluded. Curves are read directly from ResultadosVsT.dat; the dataset's processing script is not used, because it replaces C_v at the lowest temperature by the mean of the two previous values. Where a point has more than one folder or file variant, the variant used is declared in the provenance table before analysis and the others serve as a reproducibility check.

Claims and the experiments that test them: H1, the single susceptibility and specific-heat peak splits above a threshold D*(K, h) at R = 20 [tests:E1]; H1, each resolved peak is associated with a chiral texture [tests:E3]; H2, the threshold D* depends on the cubic anisotropy K_an and on the field H_ex [tests:E2]; H4, the GPU implementation reproduces the CPU observables within statistical error under the identical protocol [tests:E4]; H3, the simulated textures are qualitatively consistent with imaged confined nanodisks [tests:E5].

Shared definitions, fixed before any analysis. The analysis has two tiers. Tier 1 is descriptive and covers every retained grid point using the stored run-averaged curves: each curve is smoothed by a local quadratic fit over a window of plus or minus 0.5 K, and its residuals define the noise scale (their standard deviation) and an AR(1) noise model (their lag-one autocorrelation), because temperatures along one cooling are correlated; a tier-1 peak is a local maximum of the smoothed curve whose prominence is at least k_null noise units and that lies at least 0.5 K from any other accepted peak, where k_null is calibrated for each curve before it is read: 1000 null curves are drawn (seed 2026) as the curve's own smoothed form reduced to its single highest maximum plus AR(1) noise of the measured variance and autocorrelation, and k_null is the smallest value at which at most 5 percent of the null curves show two or more peaks. A fixed threshold is not used because the measured behaviour of a fixed threshold of 2 noise units is to report two or more peaks in about half of noise-only curves. Before tier 1 is read, the rule's false-positive rate is measured on 300 independent null curves and reported; D*_grid is the smallest k_DM grid value with two or more tier-1 peaks in the susceptibility, for each row of a slice (each K_an in slice B, each H_ex in slice A). Tier 2 is inferential and uses the per-run re-run set: for each row, the largest k_DM grid value with one tier-1 peak and the smallest with two or more (the two values bracketing D*_grid), plus the three E4 points, rerun with the same Fortran code changed only to set an explicit seed per run and to write, per run and temperature, E, E^2, abs(M), M^2, the topological charge and the chirality defined in E3, plus the final configuration of each run; one protocol is used for every re-run point, 12000 Fortran sweeps per temperature averaged from sweep 6001, that is 4055 attempts per spin with the first 2028 discarded. In tier 2, susceptibility and specific heat are computed per run from the fluctuations over the measurement sweeps and then averaged; a tier-2 peak uses the tier-1 rule with the bootstrap standard error as noise scale, and is resolved when it appears, within plus or minus 0.2 K, in at least 95 percent of the bootstrap resamples; this resolution rule is a criterion declared by this protocol, not a statistical test of the area. Bootstrap resampling always draws whole runs, never single temperatures, because temperatures within one cooling run are correlated. The integrated autocorrelation time of the energy is measured at each temperature on the re-run set to check the discarded sweeps near the peaks. Consistency check: at each re-run point, the re-run mean curves must lie within their bootstrap band of the stored curves away from the peaks; a failure is reported and the stored tier-1 result of that row is flagged.

| Parameter | Value | Source |
| --- | --- | --- |
| Radius R | 20.3 lattice units in the input, written R = 20 | Input6.inp |
| Layers N | 5 | Input6.inp |
| Temperature grid | 20 K to 0.1 K, step 0.1 K | Input6.inp |
| Stored sweeps per temperature, slice A | 10000, averaged from sweep 5001 | Input6.inp |
| Stored sweeps per temperature, slice B | 10000 averaged from sweep 5001 (34 points), 12000 averaged from sweep 5001 (37 points) or 12000 averaged from sweep 6001 (52 points) | Input6.inp |
| Attempts per spin in one Fortran sweep | 2205 / 6525 = 0.338 | Nanodisk14DM.f95 |
| Stored runs per point | 100, or 200 at ten slice-B points | Input6.inp |
| Field angle gamma, slice A | 90 degrees, field along z | Input6.inp |
| Re-run sweeps per temperature | 12000 Fortran sweeps averaged from sweep 6001 (4055 attempts per spin, first 2028 discarded) | this protocol |
| GPU sweeps per temperature in E4 | 4055 checkerboard sweeps, first 2028 discarded (equal attempts per spin) | this protocol |
| C_v and chi convention | fluctuation of the sum of local site energies and of abs(M), divided by the number of spins, k_B = 0.086173404 meV/K | Nanodisk14DM.f95 |
| Re-run runs per point | 100 | this protocol |
| Re-run seeds | one explicit seed per run, recorded with the run | this protocol |
| Tier-1 smoothing window | 0.5 K on each side | this protocol |
| Peak prominence | k_null noise units, calibrated per curve | this protocol |
| Null curves per calibration | 1000, AR(1) noise, seed 2026 | this protocol |
| Null rate of two or more peaks | at most 5 percent | this protocol |
| Null curves for the false-positive check | 300 | this protocol |
| Bootstrap resamples B | 10000 | this protocol |
| Bootstrap seed | 2026 | this protocol |
| Peak separation | 0.5 K | this protocol |
| Peak position tolerance | 0.2 K | this protocol |
| Peak resolution threshold | 95 percent of resamples | this protocol |
| Significance level alpha | 0.05 | this protocol |
| TOST margin, peak temperatures | 0.1 K | operator |
| TOST margin, peak heights, E and abs(M) | 0.5 CPU run-to-run standard deviations | operator |

## Experiments

### Experiment [exp:E1] — Peak splitting and the threshold D*

Claim sustained: H1, splitting of the single peak above D* at R = 20. Hypothesis: below D* the susceptibility and specific heat show one peak; above D* they show two or more. Independent variable: k_DM in both slices. Dependent variables: number, temperature and height of peaks in susceptibility and specific heat. Controlled: R, N, J, protocol, K_an and H_ex fixed within each row. Data: tier 1 on every retained grid point; tier 2 on the re-run set. Protocol: tier-1 peak detection on the stored curves to locate D*_grid in each row; tier-2 bootstrap resolution and confidence intervals of peak temperature and height at the two re-run points bracketing D*_grid. Priority: core. Estimated cost: tier 1 is analysis of stored curves, under one hour on a workstation; tier 2 needs at most two re-run points per row, at most 34 bracketing points plus the three E4 points, of 100 runs each, sized by a timing probe of one point and placed on a cloud host.

Performance measures: the number of resolved tier-2 susceptibility peaks at the bracketing points is primary, because H1 is a statement about peak count; the number of resolved specific-heat peaks is secondary, read beside it as an independent thermodynamic signature computed from the same configurations, so the two are correlated and never counted as two confirmations; the tier-1 peak count over the whole grid describes the pattern without uncertainty; peak temperatures and heights with bootstrap intervals describe the splitting.

- **Hypothesis:** below D* the susceptibility and specific heat show one peak; above D* they show two or more.
- **Priority:** core
- **Success criterion:** in each row, the lower bracketing re-run point shows exactly one resolved tier-2 susceptibility peak and the upper one shows two or more, with the same pattern in the specific heat, and the tier-1 count is one at every grid value below D*_grid and two or more from D*_grid upward.
- **Estimated cost:** tier 1 is analysis of stored curves, under one hour on a workstation; tier 2 needs at most two re-run points per row, at most 34 bracketing points plus the three E4 points, of 100 runs each, sized by a timing probe of one point and placed on a cloud host.

Hypothesis matrix. H1 is read on the resolved tier-2 peak count at the bracketing points, judged by the bootstrap resolution rule with Holm-adjusted confidence on peak positions. Supported: the success criterion holds in every row of both slices for susceptibility and specific heat. Partially supported: it holds only for the susceptibility, only in some rows, or the tier-2 bracket holds while the tier-1 pattern is not monotone in k_DM. Not supported: no re-run point shows two or more resolved peaks. Inconclusive: peaks do not resolve at the declared threshold, the consistency check between re-run and stored curves fails, or the count changes when the prominence rule is varied by a factor of two in a declared sensitivity check.

Novelty claim: the proposal's novelty is the splitting of the ordering peak into a sequence of texture-related peaks in a confined multilayer disk; the comparison that could contradict it is the single-peak reference k_DM = 0 within this database, since no confined-disk Monte Carlo baseline with public code reports peak counts against DMI.

Qualitative analysis: spin snapshots of the central layer, s_z maps, at the temperatures just above and below each resolved peak for representative k_DM values; they illustrate the peaks and never replace the resolution rule. Discussion type: comparative, sensitivity.

| Parameter point | Tier | Peaks in chi | Chi peak temperatures (CI) | Peaks in C_v | C_v peak temperatures (CI) | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| Slice A, each k_DM and H_ex | descriptive | | | | | |
| Slice B, each k_DM and K_an | descriptive | | | | | |
| Bracketing re-run points | inferential | | | | | |

![Susceptibility and specific heat versus temperature with bootstrap bands and resolved peaks marked](figures/e1-peaks.png)

### Experiment [exp:E2] — Dependence of D* on anisotropy and field

Claim sustained: H2. Hypothesis: D* changes monotonically with K_an at H_ex = 0 and with H_ex at K_an = 0.05. Independent variables: K_an in slice B; H_ex in slice A, with the slice-B row K_an = 0.05 serving as its H_ex = 0 value, because it shares every other setting; each parameter is analysed separately. Dependent variable: D* per row, taken as the interval between the two bracketing grid values once tier 2 confirms the bracket, and reported as unconfirmed otherwise. Controlled: everything else in each row. Protocol: report D*(K_an) and D*(H_ex) as phase boundaries with no fitted functional form; test monotone trend of the D* midpoints against the parameter with the Kendall tau-b test, which handles the ties that a discrete k_DM grid produces and needs one value per parameter level, unlike the Jonckheere-Terpstra test of the previous version; report the difference in D* between the lowest and highest value of each parameter with its grid interval. The k_DM grids of the two slices differ, which bounds how finely D* can move; this is reported, not corrected. Priority: core. Estimated cost: negligible beyond E1.

Performance measures: the Kendall tau-b statistic and its Holm-adjusted p-value per parameter are primary; the D* difference with its grid interval is secondary, giving the size of the shift.

- **Hypothesis:** D* changes monotonically with K_an at H_ex = 0 and with H_ex at K_an = 0.05.
- **Priority:** core
- **Success criterion:** for each parameter, the Holm-adjusted Kendall tau-b p-value is below alpha and the grid intervals of D* at the lowest and highest parameter values do not overlap.
- **Estimated cost:** negligible beyond E1.

Hypothesis matrix. H2 is read on D* per row, judged by the Kendall tau-b test. Supported: the criterion holds for both K_an and H_ex. Partially supported: it holds for one parameter only. Not supported: both tests are run on confirmed D* values and neither meets the criterion. Inconclusive: E1 finds no threshold, tier 2 does not confirm the brackets, or D* stays within one grid interval for every value so the grid cannot resolve a trend.

Novelty claim: a threshold mapped jointly against cubic anisotropy and field for a confined disk at finite temperature; contradicted if D* shows no trend in either slice.

Qualitative analysis: not applicable beyond the phase-boundary figures, because D* is already a summary of E1. Discussion type: sensitivity.

| Slice and parameter | D* per parameter value (interval) | Trend statistic | Adjusted p | D* difference (interval) | Verdict |
| --- | --- | --- | --- | --- | --- |
| Slice B, K_an | | | | | |
| Slice A, H_ex | | | | | |

![Phase boundaries D* versus K_an and D* versus H_ex with intervals](figures/e2-boundaries.png)

### Experiment [exp:E3] — Texture assignment of each peak

Claim sustained: H1, association of each resolved peak with a chiral texture. Hypothesis: each resolved peak lies within its own bootstrap interval of a jump in the topological charge Q(T) or of the onset of the chirality kappa(T). Measured on the re-run set, per run and temperature, inside the modified Fortran code: Q per layer with the Berg-Luscher triangulation, computed in an interior zone that excludes a ring of 2 lattice units at the lateral edge, reported per layer and averaged over the five layers, together with the fraction of undefined triangles; kappa as the mean over intralayer nearest-neighbour bonds of r_ij . (S_i x S_j), which is the bulk-type DMI term of the code divided by -k_DM; and abs(M). Texture classes at 0.1 K, one per run from its final configuration: ferromagnetic (abs(M) near one, Q near zero, kappa near zero), skyrmion (abs(Q) near a positive integer), stripe phase (Q near zero, large kappa, small abs(M)); helical and labyrinth states are grouped as the stripe phase because no structure-factor descriptor is used. The stored snapshots of the database are used only for the qualitative maps of the grid, because they are sampled and do not cover every run. Protocol: mean Q(T) and kappa(T) with bootstrap bands over whole runs; alignment of tier-2 peaks with Q jumps or kappa onsets; fraction of runs ending in each class with Wilson intervals, as evidence of selection by the cooling protocol. Priority: core, declared exploratory. Estimated cost: included in the re-runs of E1; the in-code computation is timed by the same probe.

Performance measures: the fraction of resolved peaks aligned with a Q jump or kappa onset is primary; texture-class fractions with Wilson intervals are secondary, measuring how often the cooling protocol selects each texture.

- **Hypothesis:** each resolved peak lies within its own bootstrap interval of a jump in the topological charge Q(T) or of the onset of the chirality kappa(T).
- **Priority:** core, declared exploratory
- **Success criterion:** every resolved peak from E1 aligns with a Q jump or a kappa onset within its bootstrap interval.
- **Estimated cost:** included in the re-runs of E1; the in-code computation is timed by the same probe.

Hypothesis matrix. The association is read on the aligned fraction, with Benjamini-Hochberg adjustment over the exploratory family. Supported: every resolved peak aligns. Partially supported: some resolved peaks align and others do not. Not supported: no resolved peak aligns. Inconclusive: undefined triangles exceed 5 percent of the interior zone, or E1 finds no resolved peaks.

Novelty claim: a numerical, not visual, link between thermodynamic peaks and topological textures in a confined disk; the alignment is correlational and the document states so.

Qualitative analysis: snapshots of each texture class with Q and kappa annotated. Discussion type: interpretability, failure-analysis.

| Parameter point | Resolved peak | Q jump at peak (interval) | Kappa onset at peak (interval) | Aligned | Texture class fractions at the lowest temperature (Wilson interval) |
| --- | --- | --- | --- | --- | --- |
| Each point with resolved peaks | | | | | |

![Topological charge and chirality versus temperature with resolved peaks overlaid](figures/e3-texture-alignment.png)

### Experiment [exp:E4] — GPU versus CPU equivalence and cost

Claim sustained: H4, then the cost comparison. Part A, equivalence: the GPU implementation in JAX (Méndez-Rondón et al., Materials & Design 270 (2026) 116816, https://doi.org/10.1016/j.matdes.2026.116816 [verified: 2026-11-04]) runs the identical Hamiltonian of the CPU code, bulk-type DMI along the bond, +K_an cubic anisotropy on bulk sites, surface anisotropy K_anS = 0 and the same surface definition, with equal attempts per spin: the CPU re-runs make 12000 Fortran sweeps per temperature (4055 attempts per spin, the first 2028 discarded) and the GPU makes 4055 checkerboard sweeps per temperature, discarding the first 2028; the two update schemes differ (random site with non-uniform weights against checkerboard sublattices) and both satisfy detailed balance site by site, so the comparison tests equivalence of thermodynamic observables at equal attempts per spin, not identical dynamics. GPU energies are recomputed in the CPU convention, with every pair counted from both of its sites, before C_v is formed, at three slice-B points chosen before any run: k_DM = 0, the k_DM grid value closest to D* from E1, and k_DM = 1.0, each at K_an = 0.05 and H_ex = 0. The CPU side of the comparison is the per-run re-run set at these three points. Compared quantities, with the run as the unit: temperature and height of each resolved peak, E and abs(M) at 0.1 K, texture-class fractions at 0.1 K, and, as a complement, the distribution of E at each peak temperature with a Kolmogorov-Smirnov test. Each quantity is judged by TOST with the margins in the parameters table. Part B, cost, only if part A is supported: wall-clock time of the full cooling protocol versus number of runs and versus number of spins; timing radii other than 20 are used for the cost benchmark only, never for physical claims. Each configuration is timed 10 times; JIT compilation is excluded and reported separately; speedup is the ratio of median CPU to median GPU time with a bootstrap interval; the GPU model, the CPU model with the number of cores used, the numerical precision of each implementation, the random number generators and whether spins are renormalized are reported; cost per run is time multiplied by the hourly price of each host, with the date of the price. Priority: core. Estimated cost: three points times 100 runs of the full protocol on one GPU plus matching CPU timings, to be sized by a timing probe; placed on a cloud host.

Performance measures: the TOST outcome per compared quantity is primary for part A; speedup and cost per run with intervals are the measures of part B, which is descriptive.

- **Hypothesis:** the GPU implementation reproduces the CPU observables within statistical error at equal attempts per spin (H4); part B, the cost comparison, runs only if part A is supported.
- **Priority:** core
- **Success criterion:** every compared quantity of part A passes TOST within its declared margin after Holm adjustment.
- **Estimated cost:** three points times 100 runs of the full protocol on one GPU plus matching CPU timings, to be sized by a timing probe; placed on a cloud host.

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

Claim sustained: H3. Optional. The lattice is mapped to physical length by matching the helical period: in lattice units the period is 2 pi / arctan(k_DM / J) for a one-dimensional helix, and the effective cell size is the experimental period divided by the simulated one. Only experiments whose disk-diameter-to-period ratio falls inside the range of the database, roughly 2 to 5, are compared. Primary reference: Zhao et al., FeGe nanodisks imaged by Lorentz microscopy, https://doi.org/10.1073/pnas.1600197113 [verified: 2026-11-04]; its DM vector lies along the bond, like the model's bulk-type DMI, so both the morphology and the sense of rotation are compared. Secondary reference: Juge et al., Pt/Co/MgO nanodots imaged by XMCD-PEEM, which images the out-of-plane component like s_z, https://arxiv.org/abs/1706.01726 [verified: 2026-11-04]; its DMI is interfacial, unlike the model, so only s_z morphology, not the sense of rotation, is compared. Labyrinth morphology only: Brock and Fullerton, continuous Pt/Co films, https://arxiv.org/abs/2108.10973 [verified: 2026-11-04], not a confined geometry. Compared features: number of skyrmions per disk, target or ring states, stripe orientation relative to the edge, edge tilt. Figures are reproduced only under an open license; otherwise they are cited and described. Priority: optional. Estimated cost: no computation beyond selecting snapshots.

Performance measures: presence or absence of each compared feature; no metric is primary because the comparison is qualitative.

- **Hypothesis:** after mapping k_DM/J to physical length scales, the simulated textures qualitatively reproduce morphologies observed in nanodisks (H3); the comparison illustrates and does not test.
- **Priority:** optional
- **Success criterion:** the compared features are present at matching diameter-to-period ratio in both simulation and the primary reference.
- **Estimated cost:** no computation beyond selecting snapshots.

Hypothesis matrix. H3 has no statistical test; the verdict is descriptive: consistent, partially consistent or inconsistent, and the document states that this comparison illustrates and does not test.

Novelty claim: none; E5 places the simulated textures next to imaged ones and carries no novelty.

Qualitative analysis: side-by-side panels of simulated s_z maps and the cited experimental textures at matching diameter-to-period ratio. Discussion type: generalization.

| Experimental reference | Diameter-to-period ratio | Skyrmions per disk | Target states | Stripe orientation | Consistency |
| --- | --- | --- | --- | --- | --- |
| Zhao et al. | | | | | |
| Juge et al. | | | | | |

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
- Two separate slices: no interaction between K_an and H_ex can be measured, and their k_DM grids differ.
- Sequential cooling: low-temperature states are selected by the protocol and may be metastable.
- No dipolar interaction and no surface anisotropy: quantitative comparison with thin-film experiments is limited.
- The peak resolution rule is a declared criterion; its sensitivity is checked by varying the prominence threshold.
- Susceptibility and specific heat come from the same configurations and are correlated.
- Single-precision GPU arithmetic may differ from the CPU implementation; E4 tests exactly this.
- Mixed stored protocols: slice-B points average sweeps 5001 to 10000, 5001 to 12000 or 6001 to 12000, and ten points average 200 runs; tier 1 therefore mixes protocols, which the provenance table lists and the consistency check against the uniform re-run protocol bounds only at re-run points.
- Tier 1 carries no uncertainty: its peak count is descriptive, and only the bracketing re-run points support inference.
- Unrecorded seeds: the stored code sets no explicit seed, so the stored runs cannot be reproduced run by run; the re-runs record theirs.
- Non-uniform site selection in the Fortran code: sites on the axes i = 0 and j = 0 are drawn with double weight; detailed balance holds site by site, but the relaxation per sweep is not uniform across the disk.
- The Fortran sweep loop sits inside an OpenMP region; if the code is compiled with OpenMP, concurrent updates of neighbouring sites can break the Metropolis rule. The re-runs record the compiler flags and use one thread.
- The null model of the tier-1 calibration assumes AR(1) residuals; residual structure beyond lag one can still produce spurious peaks, which the false-positive check measures.

### Deliberately left out

- Additional radii and finite-size scaling: the operator restricted the study to R = 20.
- Parallel tempering: the results come from the operator's sequential cooling database.
- Structure factor S(q): helical and labyrinth states are grouped as the stripe phase.
- Synthetic antiferromagnetic stacking: the interlayer exchange equals J.
- A hyperparameter search: nothing is trained or tuned; every analysis setting is fixed in the parameters table.
- The K_an x H_ex sweeps at k_DM = 0 with the field in the layer plane (gamma = 0): the proposal models the field along z.
- A per-run re-run of the whole grid: its cost is out of proportion to what H1 and H2 need, which is inference at the bracketing points.
- The dataset's own processing script: it alters the specific heat at the lowest temperature.

## Reference Sources

### guidance/data-paper/cpu-cooling-database/cpu-cooling-database.md

# CPU cooling database: five-layer nanodisk with DMI and cubic anisotropy

Synthetic dataset produced by the operator's CPU Monte Carlo code. It is the only quantitative data source of the study and bounds every claim the experiments may make.

## Model

Classical Heisenberg spins on a simple cubic lattice cut to a disk of input radius 20.3 lattice units, N = 5 layers, open boundaries. Nearest-neighbour exchange J = 1 meV within and between layers, bulk-type nearest-neighbour in-plane DMI k_DM (meV) with the DM vector along the bond, cubic magnetocrystalline anisotropy +K_an (meV/atom) on bulk sites only (inner layers 2-4, off the lateral edge; surface sites carry zero anisotropy), Zeeman field H_ex (meV/atom) at angle gamma from the layer plane, no dipolar interaction.

## Protocol

Metropolis sequential cooling from 20 K to 0.1 K in steps of 0.1 K (200 temperatures). Slice A: 10,000 sweeps per temperature, averaged from sweep 5001. Slice B: 10,000 sweeps averaged from sweep 5001, or 12,000 sweeps averaged from sweep 6001, depending on the point. 100 runs per parameter point (200 at ten slice-B points) from independent random initial states; the code sets no explicit seed.

## Parameter slices

- Slice A (Kaggle dataset migarciaq/nanodiscoshexvskdm): k_DM x H_ex at fixed K_an = 0.05, field along z (gamma = 90); k_DM in {0.05, 0.10, 0.15, 0.20, 0.33, 0.45, 0.60, 1.00}; H_ex in {0.05, 0.10, 0.15, 0.20, 0.30, 0.40, 0.50}.
- Slice B (Kaggle dataset jdarioagudelog/nanodiskrandomstatestemp): k_DM x K_an at fixed H_ex = 0; K_an in {0.00, 0.05, 0.10, 0.15, 0.20, 0.25, 0.30, 0.35, 0.40, 0.45}; k_DM in {0.00, 0.05, 0.10, 0.15, 0.20, 0.33, 0.45, 0.60, 0.80, 1.00}, with extra values at K_an = 0. The same dataset holds K_an x H_ex sweeps at k_DM = 0 with the field in the layer plane (gamma = 0), which the study excludes.

## Stored quantities

Per parameter point: run-averaged curves versus temperature of energy, magnetization, specific heat and susceptibility (ResultadosVsT.dat) and of each energy term (ResultEneVsT.dat), one final spin configuration (EstFinal.dat) and sampled spin snapshots (evolucion.dat). No observable is stored per run. Topological charge and chirality are not stored.

## Limits

A single radius, so finite-size effects are not separated from confinement. Two 2D slices, not a full 3D grid, so no interaction between K_an and H_ex can be measured. Low-temperature states are those selected by the cooling protocol, not equilibrium ground states. No dipolar interaction.

## Changes

**What:** Each experiment E1-E5 now lists its hypothesis, priority, success criterion and estimated cost as labelled bullets; the success-criterion line became one of those bullets. The prose of every experiment is unchanged.

**Why:** The dashboard experiments panel reads these fields only from labelled bullets, and v04 states them inside prose, so the panel showed them empty.

