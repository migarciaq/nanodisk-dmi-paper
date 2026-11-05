<!-- proposal-workspace:artifact:v1 -->
# Finite-temperature chiral crossovers in exchange-coupled multilayer nanodisks with Dzyaloshinskii-Moriya interaction

## Research concept and central hypothesis

Finite-temperature chiral crossovers in exchange-coupled multilayer nanodisks with Dzyaloshinskii-Moriya interaction. Research concept and central hypothesis. We study a classical extended Heisenberg model on a confined disk of radius R made of N = 5 ferromagnetic layers, including nearest-neighbour exchange J within and between layers, interfacial DMI D, cubic magnetocrystalline anisotropy K, Zeeman field h and temperature T. The thermodynamic response is sampled with Metropolis updates along a sequential cooling protocol from 20 K to 0.1 K in steps of 0.1 K, with 20,000 Monte Carlo sweeps per temperature of which the first 10,000 are discarded, averaged over 100 runs from independent random initial states; the low-temperature textures are therefore those selected by the cooling protocol, not equilibrium ground states. These results are produced by a CPU implementation. A GPU implementation in JAX (Méndez-Rondón et al., Materials & Design 270 (2026) 116816, doi:10.1016/j.matdes.2026.116816), with checkerboard sublattice updates, replicas batched on one GPU and parameter sets distributed across GPUs, runs the same Hamiltonian and the same protocol; it is first checked to reproduce the CPU observables within statistical error, and only then compared with the CPU implementation in wall-clock time and computational cost as functions of the number of runs and of spins, with the numerical precision of each implementation reported. We measure energy, specific heat, susceptibility, topological charge and chirality for a single disk radius R = 20 lattice units. We hypothesize that above a threshold D*(K, h) at fixed radius R = 20 the single specific-heat and susceptibility peak of the ferromagnetic ordering crossover splits into a sequence of peaks associated with chiral textures (helical, skyrmion and labyrinth states). We further hypothesize that, after mapping D/J to physical length scales, the simulated textures reproduce qualitatively the morphologies observed in multilayer nanodisks.

## Model Hamiltonian

We consider $N = 5$ ferromagnetic layers indexed by $l = 1, \dots, N$. Each layer is a square lattice restricted to the disk $|\mathbf{r}_i| \le R$ with $R = 20$ lattice units and open boundaries, and each site carries a classical unit spin $\mathbf{S}_i^{l}$ with $|\mathbf{S}_i^{l}| = 1$. The Hamiltonian is

$$
\mathcal{H} = -J \sum_{l=1}^{N} \sum_{\langle ij \rangle} \mathbf{S}_i^{l} \cdot \mathbf{S}_j^{l} - J \sum_{l=1}^{N-1} \sum_{i} \mathbf{S}_i^{l} \cdot \mathbf{S}_i^{l+1} + \sum_{l=1}^{N} \sum_{\langle ij \rangle} \mathbf{D}_{ij} \cdot \left( \mathbf{S}_i^{l} \times \mathbf{S}_j^{l} \right) + K \sum_{(i,l) \in \mathcal{V}_{\mathrm{bulk}}} \left[ \left( S_i^{l,x} S_i^{l,y} \right)^{2} + \left( S_i^{l,y} S_i^{l,z} \right)^{2} + \left( S_i^{l,z} S_i^{l,x} \right)^{2} \right] - h \sum_{l=1}^{N} \sum_{i} S_i^{l,z} \tag{1}
$$

where $\langle ij \rangle$ runs over intralayer nearest-neighbour pairs and the Dzyaloshinskii-Moriya vector is

$$
\mathbf{D}_{ij} = D \left( \hat{\mathbf{z}} \times \hat{\mathbf{r}}_{ij} \right) \tag{2}
$$

with $\hat{\mathbf{r}}_{ij}$ the unit vector from site $i$ to site $j$, so that $\mathbf{D}_{ij}$ lies in the layer plane, perpendicular to the bond. This form follows from inversion symmetry broken along $\hat{\mathbf{z}}$ at the layer interfaces. The anisotropy term is cubic: $S_i^{l,x}$, $S_i^{l,y}$ and $S_i^{l,z}$ are the spin components along the cubic axes of the lattice, so that for $K > 0$ the anisotropy energy is minimal along the $\langle 100 \rangle$ axes and for $K < 0$ along the $\langle 111 \rangle$ diagonals. The anisotropy acts only on the bulk set $\mathcal{V}_{\mathrm{bulk}}$, the sites with all six nearest neighbours inside the nanodisk, that is the sites of the inner layers $l = 2, 3, 4$ that do not lie on the lateral edge of the disk.

Assumptions:

- Spins are classical unit vectors.
- Energies are in meV with $J = 1$ meV, and temperature is in kelvin.
- Each layer is a square lattice cut to the disk $|\mathbf{r}_i| \le R$ with open boundaries. A single radius $R = 20$ is simulated, so finite-size effects are not separated from the effect of confinement.
- Interlayer exchange couples only vertical neighbours (the same site in adjacent layers) with the same constant $J$ as the intralayer exchange, so the stack is a simple cubic lattice of $N = 5$ layers.
- The same $D$ acts in every layer.
- Surface sites, those of the top and bottom layers and those on the lateral edge, carry no anisotropy, which is equivalent to a surface anisotropy constant equal to zero.
- The dipolar interaction is neglected. Its leading effect in a thin disk is a uniaxial shape anisotropy, which the cubic term $K$ cannot absorb, so the model also omits the non-uniform demagnetizing field near the disk edge.

## Position in the state of the art

The placement of this proposal within the state-of-the-art constellation (families, contributions and links to the reference pool) is drawn in [research-concept-finite-temperature-chiral-crossovers-in-exchange-coupled-mul-r08.graph.html](research-concept-finite-temperature-chiral-crossovers-in-exchange-coupled-mul-r08.graph.html).
