# CPU cooling database: five-layer nanodisk with DMI and cubic anisotropy

Synthetic dataset produced by the operator's CPU Monte Carlo code (Fortran, `Nanodisk14DM.f95`, shipped in every point folder). It is the only quantitative data source of the study and bounds every claim the experiments may make. Content measured on 2026-11-12 from the input and result files of both Kaggle datasets.

## Sources

- Slice A: https://www.kaggle.com/datasets/migarciaq/nanodiscoshexvskdm (MIT license, version 1, 21.9 GB, 56 point folders).
- Slice B: https://www.kaggle.com/datasets/jdarioagudelog/nanodiskrandomstatestemp (shared with the operator's account, 91.8 GB, 195 point folders under `Medidas nanodiscos/S1` to `S9`, plus top-level snapshot files and the owner's processing scripts).

## Model

Classical Heisenberg spins on a simple cubic lattice cut to a disk of input radius 20.3 lattice units (written R = 20), N = 5 layers, open boundaries, no periodic boundary in z. The energy the code evaluates:

- exchange -J S_i . S_j over the six nearest neighbours within and between layers, J = 1 meV;
- bulk-type DMI -k_DM r_ij . (S_i x S_j) over the four in-plane nearest neighbours in every layer, with the DM vector along the bond r_ij;
- cubic magnetocrystalline anisotropy +K_an ((S_x S_y)^2 + (S_y S_z)^2 + (S_z S_x)^2) on bulk sites only (inner layers 2-4, off the lateral edge; surface anisotropy K_anS = 0), so K_an > 0 favours the cube axes;
- Zeeman term -H_ex (sin(gamma) S_z + cos(gamma) S_x), gamma being the field angle in degrees from the layer plane;
- no dipolar interaction (k_D = 0).

With the field along z or zero, a global rotation of every spin by pi/2 about z maps this Hamiltonian onto the interfacial-DMI one, D (z x r_ij); energy, specific heat, abs(M), the susceptibility of abs(M) and the topological charge are identical for both forms (proposal r09, Eq. 3).

## Protocol

Metropolis sequential cooling from 20 K to 0.1 K in steps of 0.1 K (200 temperatures); each trial draws a new spin direction uniformly on the sphere. Slice A: 10,000 sweeps per temperature, averaged from sweep 5001. Slice B: 10,000 sweeps averaged from sweep 5001 (106 points) or 12,000 sweeps averaged from sweep 6001 (89 points). 100 runs per parameter point (200 at ten slice-B points) from independent random initial states. The code sets no explicit seed. Specific heat and susceptibility are computed per run from the fluctuations of E and abs(M) over the measurement sweeps and then averaged over runs.

## Parameter slices

- Slice A: k_DM x H_ex at fixed K_an = 0.05, field along z (gamma = 90); k_DM in {0.05, 0.10, 0.15, 0.20, 0.33, 0.45, 0.60, 1.00}; H_ex in {0.05, 0.10, 0.15, 0.20, 0.30, 0.40, 0.50}.
- Slice B: k_DM x K_an at fixed H_ex = 0; K_an in {0.00, 0.05, 0.10, 0.15, 0.20, 0.25, 0.30, 0.35, 0.40, 0.45}; k_DM in {0.00, 0.05, 0.10, 0.15, 0.20, 0.33, 0.45, 0.60, 0.80, 1.00}, with extra values at K_an = 0. Some points have duplicate folders (suffix `_2`) or file variants (`ok`, `01`, `2`, `(1)`).
- Excluded: the K_an x H_ex sweeps at k_DM = 0 of the slice-B dataset apply the field in the layer plane (gamma = 0), which the study does not model. Points in that dataset with the older input format (separate surface and contour DMI constants) all have both constants equal to zero, so they run the same Hamiltonian; those with H_ex = 0 form the k_DM = 0 column of slice B.

## Stored quantities

Per parameter point: run-averaged curves versus temperature of energy, magnetization, specific heat and susceptibility (`ResultadosVsT.dat`) and of each energy term (`ResultEneVsT.dat`), one final spin configuration (`EstFinal.dat`), the disk geometry (`muestra.dat`, `Disco`) and sampled spin snapshots (`evolucion*.dat`, 0.4 to 0.8 GB each). No observable is stored per run, so uncertainties over runs cannot be computed from the database. Topological charge and chirality are not stored. The owner's `procesar_datos.py` replaces the specific heat at the lowest temperature by the mean of the two previous values; the study reads `ResultadosVsT.dat` directly instead.

## Limits

A single radius, so finite-size effects are not separated from confinement. Two 2D slices, not a full 3D grid, so no interaction between K_an and H_ex can be measured, and their k_DM grids differ. Two stored sweep protocols in slice B. Run-averaged data only. Low-temperature states are those selected by the cooling protocol, not equilibrium ground states. No dipolar interaction.
