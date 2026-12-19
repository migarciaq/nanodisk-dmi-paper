<!-- proposal-workspace:artifact:v1 -->
# Finite-temperature chiral crossovers in exchange-coupled multilayer nanodisks with Dzyaloshinskii-Moriya interaction

## Research concept and central hypothesis

Finite-temperature stability of chiral textures in confined five-layer nanodisks with Dzyaloshinskii-Moriya interaction. We study a classical extended Heisenberg model on a confined cylindrical disk of radius R = 20 lattice units made of N = 5 ferromagnetic layers, including nearest-neighbour exchange J within and between layers, fixed at 1 meV per spin pair to set a reference transition and kept out of the joint variation, DMI $K_{DM}$ in the bulk form the code evaluates, which is exactly equivalent to the interfacial form for a field along the stacking axis (Ec. 3), cubic magnetocrystalline anisotropy $K_{An}$ acting on interior sites only, Zeeman field $H_{ex}$ at angle $\gamma$ from the layer plane and temperature T. The thermodynamic response is sampled with Metropolis updates along a sequential cooling protocol from 20 K to 0.1 K in steps of 0.1 K, with 10,000 Monte Carlo sweeps per temperature averaged from sweep 5,001, 12,000 averaged from sweep 5,001, or 12,000 averaged from sweep 6,001 depending on the parameter point, where one sweep of the code is 2,205 single-site update attempts, about 0.34 attempts per spin, averaged over 100 runs (200 at ten points) from independent random initial states; the low-temperature textures are therefore those selected by the cooling protocol, not equilibrium ground states.

The problem is the uncharacterized finite-temperature stability of chiral textures (isolated skyrmions, skyrmion clusters, helical, labyrinth and mixed edge states) in confined five-layer cylindrical nanodisks under joint variation of $K_{DM}$, $K_{An}$, $H_{ex}$ and T at fixed J. It has three direct causes. Monte Carlo studies of DMI chiral textures use extended periodic lattices, which remove the curved boundary, the edge symmetry breaking and the finite thickness of a confined nanodisk. Studies of confined chiral textures are micromagnetic at zero or fixed temperature and do not follow $M(T)$ and $\chi(T)$ along a cooling protocol. Temperature-resolved imaging of confined textures (LTEM, SP-STM, MFM, XPEEM) is costly and limited. As a result, structure in $\chi(T)$ is read as a phase transition without topological evidence that a texture changed, chiral states in nanodisks are classified only by visual inspection of spin snapshots, and the thermal survival windows of confined textures remain unknown.

The study rests on three pillars. C1, thermal observables: the magnetization $M(T)$ and the susceptibility $\chi(T)$ along the cooling protocol; specific heat and internal energy are not analysed. C2, topological diagnostics: the Berg-Lüscher topological charge $Q$ computed in the disk interior, the scalar chirality $\kappa$ and the layer-resolved charge $Q(z)$, which separate a texture rearrangement from a thermodynamic phase transition. C3, confinement and field geometry: the ratio $L_{DMI}/R$ with $L_{DMI} = 2\pi J/D$, the bare edge sites that carry no anisotropy, and the field angle $\gamma$.

We hypothesize that (H1, pillar C3) the disk boundary, where broken circular symmetry lets the DMI twist the edge spins, determines the texture adopted in the disk interior; (H2, pillar C1) above a DMI threshold $D^*(K_{An}, H_{ex})$ the second-order ferromagnetic ordering gives way to modulated chiral textures on cooling; (H3, pillars C1 and C2) the apparent double peak of $\chi(T)$ reflects a rearrangement of chiral textures, not a thermodynamic phase transition, so that it is not accompanied by a change of $Q$; and (H4, pillar C3) the cubic anisotropy, acting only on interior sites, attenuates edge effects without changing the texture class. The low-temperature states are grouped into six texture classes: ferromagnetic with an edge twist, isolated skyrmion, multi-core skyrmion or bimeron clusters, helical or stripe, labyrinth, and mixed stripe states with edge cores. A single disk radius is simulated, so finite-size effects are not separated from confinement.

## Model Hamiltonian

We consider $N = 5$ ferromagnetic layers indexed by $l = 1, \dots, N$. Each layer is a square lattice restricted to the disk $|\mathbf{r}_i| \le R$ with $R = 20$ lattice units (input radius 20.3 in the code) and open boundaries, and each site carries a classical unit spin $\mathbf{S}_i^{l}$ with $|\mathbf{S}_i^{l}| = 1$. The Hamiltonian is

$$
\mathcal{H} = -J \sum_{l=1}^{N} \sum_{\langle ij \rangle} \mathbf{S}_i^{l} \cdot \mathbf{S}_j^{l} - J \sum_{l=1}^{N-1} \sum_{i} \mathbf{S}_i^{l} \cdot \mathbf{S}_i^{l+1} + \sum_{l=1}^{N} \sum_{\langle ij \rangle} \mathbf{D}_{ij} \cdot \left( \mathbf{S}_i^{l} \times \mathbf{S}_j^{l} \right) + K \sum_{(i,l) \in \mathcal{V}_{\mathrm{bulk}}} \left[ \left( S_i^{l,x} S_i^{l,y} \right)^{2} + \left( S_i^{l,y} S_i^{l,z} \right)^{2} + \left( S_i^{l,z} S_i^{l,x} \right)^{2} \right] - h \sum_{l=1}^{N} \sum_{i} S_i^{l,z} \tag{1}
$$

where $\langle ij \rangle$ runs over intralayer nearest-neighbour pairs and the Dzyaloshinskii-Moriya vector is

$$
\mathbf{D}_{ij} = -D \, \hat{\mathbf{r}}_{ij} \tag{2}
$$

with $\hat{\mathbf{r}}_{ij}$ the unit vector from site $i$ to site $j$, so that $\mathbf{D}_{ij}$ lies in the layer plane, along the bond. This is the bulk form that the CPU code evaluates, in which the DMI energy of a pair is $-D \, \hat{\mathbf{r}}_{ij} \cdot ( \mathbf{S}_i^{l} \times \mathbf{S}_j^{l} )$. The interfacial form expected in multilayers with inversion symmetry broken along $\hat{\mathbf{z}}$ is instead $\mathbf{D}_{ij}^{\mathrm{int}} = D ( \hat{\mathbf{z}} \times \hat{\mathbf{r}}_{ij} )$, perpendicular to the bond. Write $\mathcal{H}_{\mathrm{bulk}}$ for the Hamiltonian (Ec. 1) with the vector (Ec. 2) and $\mathcal{H}_{\mathrm{int}}$ for the same Hamiltonian with $\mathbf{D}_{ij}^{\mathrm{int}}$, and let $\mathcal{R}$ rotate every spin by $\pi/2$ about $\hat{\mathbf{z}}$. Then

$$
\mathcal{H}_{\mathrm{bulk}}\left[ \mathcal{R} \mathbf{S} \right] = \mathcal{H}_{\mathrm{int}}\left[ \mathbf{S} \right] \tag{3}
$$

for every configuration $\mathbf{S}$, provided $h = 0$ or the field lies along $\hat{\mathbf{z}}$. The identity holds because $\mathcal{R}$ leaves the exchange invariant, maps $( S^{x}, S^{y}, S^{z} )$ to $( -S^{y}, S^{x}, S^{z} )$ and so only permutes the three cubic anisotropy terms, leaves $S^{z}$ and hence the Zeeman term invariant, and turns $-D \, \hat{\mathbf{r}}_{ij} \cdot ( \mathcal{R} \mathbf{S}_i^{l} \times \mathcal{R} \mathbf{S}_j^{l} )$ into $D ( \hat{\mathbf{z}} \times \hat{\mathbf{r}}_{ij} ) \cdot ( \mathbf{S}_i^{l} \times \mathbf{S}_j^{l} )$. A field with an in-plane component breaks it. The Metropolis proposal of the code draws a new spin direction uniformly on the sphere, a distribution $\mathcal{R}$ preserves, so the cooling dynamics maps one to one as well. Consequently the energy, the specific heat, the modulus of the magnetization, the susceptibility computed from it and the topological charge are identical for the two forms, and every thermodynamic result of this study applies to interfacial DMI; only the helicity of the textures differs, Bloch-type for the bulk form and Néel-type for the interfacial one.

The anisotropy term is cubic: $S_i^{l,x}$, $S_i^{l,y}$ and $S_i^{l,z}$ are the spin components along the cubic axes of the lattice, so that for $K > 0$ the anisotropy energy is minimal along the $\langle 100 \rangle$ axes and for $K < 0$ along the $\langle 111 \rangle$ diagonals. The anisotropy acts only on the bulk set $\mathcal{V}_{\mathrm{bulk}}$, the sites with all six nearest neighbours inside the nanodisk, that is the sites of the inner layers $l = 2, 3, 4$ that do not lie on the lateral edge of the disk.

Assumptions:

- Spins are classical unit vectors.
- Energies are in meV with $J = 1$ meV, and temperature is in kelvin.
- The field enters the code as $-h ( \sin\gamma \, S^{z} + \cos\gamma \, S^{x} )$ with $\gamma$ the angle from the layer plane; the study uses $\gamma = 90^{\circ}$, the field along $\hat{\mathbf{z}}$ as in (Ec. 1), or $h = 0$, where (Ec. 3) holds.
- Each layer is a square lattice cut to the disk $|\mathbf{r}_i| \le R$ with open boundaries. A single radius $R = 20$ is simulated, so finite-size effects are not separated from the effect of confinement.
- Interlayer exchange couples only vertical neighbours (the same site in adjacent layers) with the same constant $J$ as the intralayer exchange, so the stack is a simple cubic lattice of $N = 5$ layers.
- The same $D$ acts in every layer.
- Surface sites, those of the top and bottom layers and those on the lateral edge, carry no anisotropy, which is equivalent to a surface anisotropy constant equal to zero.
- The dipolar interaction is neglected. Its leading effect in a thin disk is a uniaxial shape anisotropy, which the cubic term $K$ cannot absorb, so the model also omits the non-uniform demagnetizing field near the disk edge.

## Position in the state of the art

The placement of this proposal within the state-of-the-art constellation (families, contributions and links to the reference pool) is drawn in [research-concept-finite-temperature-chiral-crossovers-in-exchange-coupled-mul-r11.graph.html](research-concept-finite-temperature-chiral-crossovers-in-exchange-coupled-mul-r11.graph.html).
