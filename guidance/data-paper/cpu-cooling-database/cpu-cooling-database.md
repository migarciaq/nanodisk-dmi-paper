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
