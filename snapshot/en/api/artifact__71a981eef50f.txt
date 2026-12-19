<!-- proposal-workspace:artifact:v1 -->
# Finite-temperature chiral crossovers in exchange-coupled multilayer nanodisks with Dzyaloshinskii-Moriya interaction

## Research concept and central hypothesis

Finite-temperature chiral crossovers in exchange-coupled multilayer nanodisks with Dzyaloshinskii-Moriya interaction. Research concept and central hypothesis. We study a classical extended Heisenberg model on a confined disk of radius R made of N = 5 ferromagnetic layers, including nearest-neighbour exchange J within and between layers, interfacial DMI D, cubic magnetocrystalline anisotropy K, Zeeman field h and temperature T. Equilibrium thermodynamics is sampled with Metropolis updates combined with parallel tempering, accelerated on multicore CPUs and GPUs, while simulated annealing is used only to locate low-energy textures. We measure energy, specific heat, susceptibility, topological charge and chirality for a single disk radius R = 20 lattice units. We hypothesize that above a threshold D*(K, h) at fixed radius R = 20 the single specific-heat and susceptibility peak of the ferromagnetic ordering crossover splits into a sequence of peaks associated with chiral textures (helical, skyrmion and labyrinth states). We further hypothesize that, after mapping D/J to physical length scales, the simulated textures reproduce qualitatively the morphologies observed in multilayer nanodisks.

## Model Hamiltonian

We consider $N = 5$ ferromagnetic layers indexed by $l = 1, \dots, N$. Each layer is a square lattice restricted to the disk $|\mathbf{r}_i| \le R$ with $R = 20$ lattice units and open boundaries, and each site carries a classical unit spin $\mathbf{S}_i^{l}$ with $|\mathbf{S}_i^{l}| = 1$. The Hamiltonian is

$$
\mathcal{H} = -J \sum_{l=1}^{N} \sum_{\langle ij \rangle} \mathbf{S}_i^{l} \cdot \mathbf{S}_j^{l} - J \sum_{l=1}^{N-1} \sum_{i} \mathbf{S}_i^{l} \cdot \mathbf{S}_i^{l+1} + \sum_{l=1}^{N} \sum_{\langle ij \rangle} \mathbf{D}_{ij} \cdot \left( \mathbf{S}_i^{l} \times \mathbf{S}_j^{l} \right) + K \sum_{l=1}^{N} \sum_{i} \left[ \left( S_i^{l,x} S_i^{l,y} \right)^{2} + \left( S_i^{l,y} S_i^{l,z} \right)^{2} + \left( S_i^{l,z} S_i^{l,x} \right)^{2} \right] - h \sum_{l=1}^{N} \sum_{i} S_i^{l,z} \tag{1}
$$

where $\langle ij \rangle$ runs over intralayer nearest-neighbour pairs and the Dzyaloshinskii-Moriya vector is

$$
\mathbf{D}_{ij} = D \left( \hat{\mathbf{z}} \times \hat{\mathbf{r}}_{ij} \right) \tag{2}
$$

with $\hat{\mathbf{r}}_{ij}$ the unit vector from site $i$ to site $j$, so that $\mathbf{D}_{ij}$ lies in the layer plane, perpendicular to the bond. This form follows from inversion symmetry broken along $\hat{\mathbf{z}}$ at the layer interfaces. The anisotropy term is cubic: $S_i^{l,x}$, $S_i^{l,y}$ and $S_i^{l,z}$ are the spin components along the cubic axes of the lattice, so that for $K > 0$ the anisotropy energy is minimal along the $\langle 100 \rangle$ axes and for $K < 0$ along the $\langle 111 \rangle$ diagonals.

Assumptions:

- Spins are classical unit vectors.
- Each layer is a square lattice cut to the disk $|\mathbf{r}_i| \le R$ with open boundaries. A single radius $R = 20$ is simulated, so finite-size effects are not separated from the effect of confinement.
- Interlayer exchange couples only vertical neighbours (the same site in adjacent layers) with the same constant $J$ as the intralayer exchange, so the stack is a simple cubic lattice of $N = 5$ layers.
- The same $D$ acts in every layer.
- The dipolar interaction is neglected. Its leading effect in a thin disk is a uniaxial shape anisotropy, which the cubic term $K$ cannot absorb, so the model also omits the non-uniform demagnetizing field near the disk edge.

## Position in the state of the art

The placement of this proposal within the state-of-the-art constellation (families, contributions and links to the reference pool) is drawn in [research-concept-finite-temperature-chiral-crossovers-in-exchange-coupled-mul-r06.graph.html](research-concept-finite-temperature-chiral-crossovers-in-exchange-coupled-mul-r06.graph.html).
