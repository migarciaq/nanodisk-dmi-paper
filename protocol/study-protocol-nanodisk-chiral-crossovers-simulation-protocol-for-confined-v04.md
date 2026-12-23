<!-- proposal-workspace:artifact:v1 -->
# Nanodisk chiral crossovers: simulation protocol for confined five-layer nanodisks with Dzyaloshinskii-Moriya interaction

## Study protocol: final textures and thermal response of the Fortran reference runs

Study protocol: final textures and thermal response of the Fortran reference runs. This revision replaces the GPU campaign of v02 with the Fortran cooling runs that produced the two Kaggle datasets of the reference database; it is the protocol the manuscript reports. It is retrospective: the runs were completed before this revision was written, and nothing in it was chosen after inspecting the classification of O1.

**Research question:** In a confined five-layer cylindrical nanodisk (R = 20, open boundaries, J = 1 meV, DMI along the bond, interior-only cubic anisotropy), which final spin texture does sequential cooling from 20 K to 0.1 K select at each point of the K_DM x K_An1 grid at zero field and of the K_DM x H_ex grid at K_An1 = 0.05, and how do M(T) and chi(T) change across these grids?

**Primary outcome:** O1 -- texture class of the final state at 0.1 K (ferromagnetic, skyrmion, multi-core, labyrinth or helical), assigned by visual classification of the out-of-plane component s_z of the first layer under the written criteria below; time point: 0.1 K, end of cooling

**Secondary outcome:** O2 -- number and temperatures of the prominent local maxima of the run-mean susceptibility chi(T), smoothed with a Savitzky-Golay filter (window 11 temperatures, order 3), a maximum counting when its prominence is at least 10 % of the largest value of chi(T) on the same curve; time point: full cooling curve, 20 K to 0.1 K

**Secondary outcome:** O3 -- run-mean magnetization M(T) and its value M0 at the end of cooling, normalized to saturation; time point: full cooling curve, 20 K to 0.1 K, and 0.1 K

**Design:** retrospective analysis of Metropolis sequential-cooling runs of the CPU Fortran code Nanodisk14DM.f95 on a simple cubic lattice cut to a disk of input radius 20.3 lattice units, five layers; exchange over the six nearest neighbours, DMI over the four in-plane nearest neighbours with the DM vector along the bond, cubic anisotropy on interior sites only, Zeeman field along +z (gamma = 90 degrees), no dipolar term; cooling from 20 K to 0.1 K in steps of 0.1 K, each run from its own random initial spin state, sites chosen at random for each trial; series B (zero field): K_An1 from 0 to 0.45 crossed with K_DM from 0 to 1.00; series A (field): K_An1 = 0.05, H_ex from 0.05 to 0.50 crossed with K_DM from 0.05 to 1.00; data: Kaggle datasets jdarioagudelog/nanodiskrandomstatestemp version 8 (https://www.kaggle.com/datasets/jdarioagudelog/nanodiskrandomstatestemp [verified: 2026-12-22]) and migarciaq/nanodiscoshexvskdm version 2 (https://www.kaggle.com/datasets/migarciaq/nanodiscoshexvskdm [verified: 2026-12-22]); temperature snapshots for the thermal-evolution panels from Kaggle dataset sgarizado/datasets-unidos version 3 (https://www.kaggle.com/datasets/sgarizado/datasets-unidos [pending-verification])

**Eligibility:** runs that complete the cooling schedule; runs with an in-plane field (gamma = 0) are excluded; where a grid point holds runs of two settings, the longer setting is used for O1

**Sample size:** 177 grid points (114 at zero field, 63 in the field series) with 100 runs each, 200 at K_DM = 0; 10,000 or 12,000 Monte Carlo steps per temperature averaged from step 5,001 or 6,001, point by point as listed in the run-settings table (19,400 runs over all settings)

**Sample size justification:** fixed population: the protocol analyses every run of the two datasets that meets the eligibility criteria; no run was generated for this revision, and the run counts and step settings are those the operator's Fortran campaign used

**Primary model:** descriptive classification for [outcome:O1]: two authors classify the final s_z map of the first layer at each grid point independently, without seeing each other's labels, into the five classes defined below; agreement is reported as the percentage of grid points with the same label and as Cohen's kappa, disagreements are resolved by consensus, and the consensus labels are reported as maps over K_DM x K_An1 and K_DM x H_ex

**Covariates:** none

**Missing data:** not applicable (fixed set of completed runs; grid points without an eligible run are reported as empty cells)

**Multiplicity:** not applicable (descriptive analysis, no hypothesis test)

### Texture classes for O1

The classification reads the interior of the disk; the chiral twist of the outermost ring of sites, present in every class, does not decide the class.

- Ferromagnetic: s_z of one sign over the interior, with no closed domain wall.
- Skyrmion: a single localized core with s_z opposite to its surroundings, enclosed by a closed domain wall.
- Multi-core: two or more separate localized cores with s_z opposite to their surroundings, each enclosed by its own closed wall.
- Labyrinth: elongated, curved or branched domains of both signs with no common direction.
- Helical: parallel stripes of alternating s_z sign with a common direction across the interior.

A state that mixes two patterns takes the class of the pattern that covers the larger part of the interior.

### Analysis of O2 and O3

O2 and O3 are read from the run-mean curves of each grid point, M(T) and chi(T) per run averaged over the runs of the point; the maxima of O2 are the local maxima of the smoothed chi(T) whose prominence, the height of the maximum above the higher of the two minima that separate it from a higher maximum or from the ends of the curve, is at least 10 % of the largest value of chi(T) on the same curve. A count of every local maximum is dominated by the residual noise of the run means, which leaves tens of maxima on most curves with K_DM >= 0.10, so the threshold keeps only the maxima a reader can see in the curves. Both are reported descriptively, per series, as curves against T for each K_DM.

## Reference Sources

### guidance/data-paper/cpu-cooling-database/cpu-cooling-database.md

\# CPU cooling database: five-layer nanodisk with DMI and cubic anisotropy

Synthetic dataset produced by the operator's CPU Monte Carlo code (Fortran, `Nanodisk14DM.f95`, shipped in every point folder). It is the only quantitative data source of the study and bounds every claim the experiments may make. Content measured on 2026-11-12 from the input and result files of both Kaggle datasets.

\## Sources

- Slice A: https://www.kaggle.com/datasets/migarciaq/nanodiscoshexvskdm [verified: 2026-11-12] (MIT license, version 1, 21.9 GB, 56 point folders).
- Slice B: https://www.kaggle.com/datasets/jdarioagudelog/nanodiskrandomstatestemp [verified: 2026-11-12] (shared with the operator's account, 91.8 GB, 195 point folders under `Medidas nanodiscos/S1` to `S9`, plus top-level snapshot files and the owner's processing scripts).

\## Model

Classical Heisenberg spins on a simple cubic lattice cut to a disk of input radius 20.3 lattice units (written R = 20), N = 5 layers, open boundaries, no periodic boundary in z. The energy the code evaluates:

- exchange -J S_i . S_j over the six nearest neighbours within and between layers, J = 1 meV;
- DMI -k_DM r_ij . (S_i x S_j) over the four in-plane nearest neighbours in every layer, with the DM vector along the bond r_ij;
- cubic magnetocrystalline anisotropy +K_an ((S_x S_y)^2 + (S_y S_z)^2 + (S_z S_x)^2) on bulk sites only (inner layers 2-4, off the lateral edge; surface anisotropy K_anS = 0), so K_an > 0 favours the cube axes;
- Zeeman term -H_ex (sin(gamma) S_z + cos(gamma) S_x), gamma being the field angle in degrees from the layer plane;
- no dipolar interaction (k_D = 0).

\## Protocol

Metropolis sequential cooling from 20 K to 0.1 K in steps of 0.1 K (200 temperatures); each trial draws a new spin direction uniformly on the sphere. Slice A: 10,000 sweeps per temperature, averaged from sweep 5001. Slice B: 10,000 sweeps averaged from sweep 5001 (106 points) or 12,000 sweeps averaged from sweep 6001 (89 points). 100 runs per parameter point (200 at ten slice-B points) from independent random initial states. The code sets no explicit seed. Specific heat and susceptibility are computed per run from the fluctuations of E and abs(M) over the measurement sweeps and then averaged over runs.

\## Parameter slices

- Slice A: k_DM x H_ex at fixed K_an = 0.05, field along z (gamma = 90); k_DM in {0.05, 0.10, 0.15, 0.20, 0.33, 0.45, 0.60, 1.00}; H_ex in {0.05, 0.10, 0.15, 0.20, 0.30, 0.40, 0.50}.
- Slice B: k_DM x K_an at fixed H_ex = 0; K_an in {0.00, 0.05, 0.10, 0.15, 0.20, 0.25, 0.30, 0.35, 0.40, 0.45}; k_DM in {0.00, 0.05, 0.10, 0.15, 0.20, 0.33, 0.45, 0.60, 0.80, 1.00}, with extra values at K_an = 0. Some points have duplicate folders (suffix `_2`) or file variants (`ok`, `01`, `2`, `(1)`).
- Excluded: the K_an x H_ex sweeps at k_DM = 0 of the slice-B dataset apply the field in the layer plane (gamma = 0), which the study does not model. Points in that dataset with the older input format (separate surface and contour DMI constants) all have both constants equal to zero, so they run the same Hamiltonian; those with H_ex = 0 form the k_DM = 0 column of slice B.

\## Stored quantities

Per parameter point: run-averaged curves versus temperature of energy, magnetization, specific heat and susceptibility (`ResultadosVsT.dat`) and of each energy term (`ResultEneVsT.dat`), one final spin configuration (`EstFinal.dat`), the disk geometry (`muestra.dat`, `Disco`) and sampled spin snapshots (`evolucion*.dat`, 0.4 to 0.8 GB each). No observable is stored per run, so uncertainties over runs cannot be computed from the database. Topological charge and chirality are not stored. The owner's `procesar_datos.py` replaces the specific heat at the lowest temperature by the mean of the two previous values; the study reads `ResultadosVsT.dat` directly instead.

\## Limits

A single radius, so finite-size effects are not separated from confinement. Two 2D slices, not a full 3D grid, so no interaction between K_an and H_ex can be measured, and their k_DM grids differ. Two stored sweep protocols in slice B. Run-averaged data only. Low-temperature states are those selected by the cooling protocol, not equilibrium ground states. No dipolar interaction.

## Changes

**What:** O2 counts only the prominent maxima of chi(T): prominence at least 10 % of chi_max of the same curve.

**Why:** A count of every local maximum of the smoothed run-mean chi(T) is dominated by residual noise (tens of maxima on most curves with K_DM >= 0.10); the operator chose a prominence threshold of 10 % of chi_max.

