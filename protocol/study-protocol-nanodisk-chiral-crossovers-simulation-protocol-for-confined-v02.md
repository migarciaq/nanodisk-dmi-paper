<!-- proposal-workspace:artifact:v1 -->
# Nanodisk chiral crossovers: simulation protocol for confined five-layer nanodisks with Dzyaloshinskii-Moriya interaction

## Study protocol: interior topological charge across the susceptibility maxima

Nanodisk chiral crossovers: simulation protocol for confined five-layer nanodisks with Dzyaloshinskii-Moriya interaction. Study protocol: interior topological charge across the susceptibility maxima.

**Research question:** In a confined five-layer cylindrical nanodisk (R = 20, DMI, interior-only cubic anisotropy, fixed J = 1 meV), does the interior topological charge Q change across the maxima of χ(T) during cooling from 20 K to 0.1 K, as a phase transition would require, or does it stay constant, as a texture rearrangement predicts?
**Primary outcome:** O1 -- interior Berg-Lüscher topological charge Q (sites at distance ≤ R−3 from the axis, averaged over layers), run-averaged; time point: every temperature step from 20 K to 0.1 K, evaluated across each χ(T) maximum
**Secondary outcome:** O2 -- number and temperatures of the maxima of χ(T); time point: full cooling curve 20 K to 0.1 K
**Secondary outcome:** O3 -- magnetization M0 = M(T = 0.1 K) normalized to saturation; time point: 0.1 K
**Design:** sequential-cooling Metropolis Monte Carlo of the Hamiltonian of proposal r14 (3,380 full lattice sweeps per temperature, averaged over the last 1,690; this equals in single-spin update attempts the 10,000 Monte Carlo steps of 2,205 attempts each, averaged from step 5,001, of the Fortran code that produced the reference curves), γ = 90°, independent random initial states per run, over two parameter series: series A (field × DMI), H_ex ∈ {0.05, 0.10, 0.15, 0.20, 0.30, 0.40, 0.50} × K_DM ∈ {0.05, 0.15, 0.20, 0.33, 0.45, 0.60, 1.00} with K_An1 = 0.05 meV and K_An2 = K_AnS = 0 (49 points, the subset of the 56 measured slice-A points shown in draft Figure 6); series B (anisotropy × DMI), K_An1 ∈ {0.0, 0.05, 0.10, 0.15, 0.20, 0.25, 0.30, 0.40, 0.45} × K_DM ∈ {0.0, 0.10, 0.33, 0.45, 0.60, 0.80, 1.00} with H_ex = 0 and K_An2 = K_AnS = 0 (63 points, the subset of the 100 measured slice-B points shown in draft Figure 4); every new run of both series uses the same sweep schedule
**Eligibility:** runs that complete the full cooling schedule; grid points whose χ(T) shows at least one maximum inside 0.1–20 K enter the O1 analysis
**Sample size:** 100 independent runs per grid point over 112 grid points (11,200 runs)
**Sample size justification:** 100 runs per point over the 112-point grid reproduces the run count and grid of the existing magnetization, energy and susceptibility curves of series A and B (draft Figures 6 and 4); series A is restricted to the 49-point subset shown in Figure 6 rather than the 56 measured points, and series B to the 63-point subset shown in Figure 4 rather than the 100 measured points, so that Q(T) is computed in the same runs as M(T) and χ(T) and is directly comparable with those figures at every grid point
**Primary model:** for each χ(T) maximum k at each grid point, ΔQ_k = ⟨Q⟩(T_k − 0.5 K) − ⟨Q⟩(T_k + 0.5 K) with a 95% bootstrap confidence interval over runs; a maximum is classified as a texture rearrangement when the interval contains 0 and |ΔQ_k| < 0.5, and as a topological change otherwise, for [outcome:O1]
**Covariates:** none
**Missing data:** not applicable (deterministic simulation; incomplete runs are rerun with a new seed)
**Multiplicity:** Holm correction across the χ maxima tested within each grid point

### Simulation engine (amendment v02)

New runs are produced on GPU with spin-colour-kernel 1.5.1 (commit 2b841b5, https://github.com/canamejoy/spin-colour-kernel [verified: 2026-12-09]) instead of the CPU Fortran code `Nanodisk14DM.f95`. The kernel evaluates the same Hamiltonian: exchange J over the six nearest neighbours, DMI -K_DM r_ij . (S_i x S_j) on in-plane nearest-neighbour bonds only, cubic anisotropy K_An1 on sites with all six neighbours inside the disk and zero on the surface, and the field along +z (gamma = 90 degrees); the disk input radius 20.3 over 5 layers gives the same 6,525 sites. Trials draw a new spin direction uniformly on the sphere, as in the Fortran code. Two differences are declared: sites are updated in a two-colour checkerboard order instead of random site selection, and every run of a grid point starts from its own random state with its own seed. The interior charge Q of O1 is computed from the spin configuration saved at the end of each temperature step, with the same Berg-Lüscher routine and zone (r ≤ R − 3) at every grid point, then averaged over runs. The run-averaged M(T), E(T) and χ(T) curves of the Fortran database (guidance/data-paper) are the reference against which the new runs are compared before any O1 analysis.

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

**What:** Design: the runs move from the CPU Fortran code to spin-colour-kernel 1.5.1 on GPU, with 3,380 full sweeps per temperature averaged over the last 1,690 (equal in update attempts to 10,000 Fortran steps of 2,205 attempts averaged from step 5,001); new section declares the engine, its two differences and how Q is computed.

**Why:** The CPU Fortran code needs months for the 11,200 runs; the GPU engine runs the same Hamiltonian in days. The sweep schedule is matched to the Fortran code so the new curves stay comparable with draft Figures 4 and 6.

