**Computational Study of Magnetic Phase transitions in Nanodisk with Dzyaloshinskii-Moriya interaction**

$`H = \sum_{i = 1}^{n}\sum_{j \in 1n,2n,3n}^{}J_{ij}{\ S}_{i} \cdot S_{j} + \sum_{i = 1}^{n}\ \sum_{j \in 1n,2n,3n}^{}K_{DMz_{ij}} \cdot \left( S_{i} \times S_{j} \right) + \sum_{i = 1}^{n}h_{Ex} \cdot S_{i} + \sum_{i = 1}^{n}K_{An}\left( \alpha_{1}^{2}\alpha_{1}^{2} + \alpha_{1}^{2}\alpha_{1}^{2} + \alpha_{1}^{2}\alpha_{1}^{2} \right)`$

**Abstract:** Precisely,.

**Keywords:** Keywords

1.  **Introduction**

The rational design of next-generation spintronic devices rests on the controlled stabilization of topologically non-trivial magnetic spin textures in confined ferromagnetic nanostructures<sup>1–4</sup>. Among these textures, magnetic skyrmions, helical phases, target skyrmions, conical states and labyrinthine domains have attracted intense attention because their nanoscale size, topological protection and low current-driven mobility make them strong candidates as information carriers in high-density racetrack memories, neuromorphic computing elements, chiral-texture sensors and high-frequency oscillators<sup>5–8</sup>. The emergence and stability of such textures result from the competition between four canonical interactions encoded in the extended Heisenberg Hamiltonian: exchange interaction, which favours collinear alignment; the Dzyaloshinskii–Moriya interaction (DMI), which favours chiral rotations of fixed handedness; magnetocrystalline anisotropy, which constrains spins along preferred axes; and the Zeeman coupling to an external magnetic field<sup>9–11</sup>. Recent experimental demonstrations of room-temperature, zero-field skyrmion bundles in chiral magnets<sup>12</sup> and of geometrically confined chiral textures in nanodots of FeGe, Permalloy and Co/Pt heterostructures<sup>13</sup> have made the confined nanodisk geometry one of the most active platforms for both fundamental research on chiral magnetism and the engineering of topological spintronic devices.

Experimental access to the magnetic phase diagram of confined nanodisks remains, however, severely constrained. Resolving the spatial structure of confined chiral textures requires high-end imaging techniques such as Lorentz transmission electron microscopy, spin-polarized scanning tunnelling microscopy, magnetic force microscopy or X-ray photoemission electron microscopy, all of which involve costly instrumentation, sample-preparation protocols incompatible with arbitrary substrates, and limited throughput for systematic parametric exploration<sup>12–14</sup>. Equally, mapping the thermal response of these textures through magnetometry and calorimetry is constrained by the small magnetic moment of isolated nanostructures and by the difficulty of disentangling intrinsic contributions from substrate and surface effects. Atomistic computational physics circumvents these constraints: classical Heisenberg spin models combined with Monte Carlo (MC) simulation under the Metropolis algorithm and simulated annealing provide direct access to the full thermodynamic response of the system (magnetization *M*(*T*), susceptibility χ(*T*), specific heat *C<sub>v</sub>*(*T*) and internal energy *E*(*T*)) together with the explicit spatial spin configuration underlying each thermodynamic state<sup>15–19</sup>. This computational approach is flexible enough to sweep the full multi-dimensional space of microscopic parameters at a fraction of the experimental cost, and to resolve regimes that are either inaccessible or prohibitively expensive in the laboratory, such as the destruction of the ferromagnetic transition by chiral fluctuations as the DMI strength grows<sup>18,20</sup> or the multilayered cooling trajectories that select the final magnetic texture during realistic annealing protocols<sup>21</sup>.

The physical problem addressed in this work is the lack of a systematic thermodynamic characterization of the stability of DMI-stabilized chiral textures in confined nanodisks under the joint variation of multi-shell exchange interaction, magnetocrystalline anisotropy, Zeeman coupling and temperature. Thermal robustness has consistently been identified as the critical bottleneck preventing the technological deployment of skyrmion-based spintronics: the lifetime of an isolated chiral texture follows an Arrhenius law τ = *f*<sub>0</sub><sup>−1</sup> exp(Δ*E*/*k*<sub>B</sub>*T*), in which the collapse barrier Δ*E* depends exponentially on the underlying interaction parameters, so that small variations in DMI or anisotropy translate into changes of several orders of magnitude in stability<sup>22–25</sup>. In a confined finite-size geometry such as a circular nanodisk, this thermal-stability problem acquires an additional layer of complexity: cylindrical confinement introduces an extra length scale that competes with the modulation length imposed by the DMI, and the curved boundary locally modifies the energetic balance between exchange, DMI and anisotropy, producing edge-mediated nucleation of chiral textures and confinement-specific phases such as target skyrmions and incomplete skyrmions<sup>27–29</sup>. The combined effect of multi-shell exchange, magnetocrystalline anisotropy and temperature on the formation, edge-mediated stabilization and thermal robustness of confined chiral textures remains insufficiently characterized in the literature.

The literature relevant to this problem can be organized into three thematic groups, each of which addresses fragments of the present question but leaves open issues that motivate the present study. *The first group* comprises Monte Carlo studies of chiral Heisenberg-type models on extended lattices with periodic boundary conditions. Silva et al.<sup>18</sup> provided a rigorous finite-size-scaling analysis of the three-dimensional Heisenberg model with DMI, extracting critical exponents and demonstrating weak universality across the entire DMI range; Mohylna and Žukovič<sup>19</sup> characterized the stability of the skyrmion crystal phase under DMI and single-ion anisotropy on the triangular antiferromagnetic lattice; Kawamura<sup>21</sup> constructed the temperature–field phase diagram of the frustrated triangular-lattice Heisenberg model with easy-axis anisotropy, identifying a rich variety of multi-*q* phases; and Belemuk and Stishov<sup>20</sup> established the crossover of transition order in bulk chiral magnets as the ratio *D*/*J* grows. These studies provide the methodological backbone of the field but do not address the role of geometric confinement, nor do they systematically explore the plane spanned by the DMI strength and the magnetocrystalline anisotropy jointly with the Zeeman coupling.

*The second group* comprises studies of geometrically confined chiral textures in nanodots and related nanostructures. Koibuchi and Diep<sup>29</sup> employed Monte Carlo simulation combined with Finsler geometry modeling to characterize target and incomplete skyrmions in cylindrical nanodots under radial stress, but their analysis was performed at fixed temperature and without an independent sweep of the magnetocrystalline anisotropy. Vidal et al.<sup>30</sup> combined micromagnetic simulations with artificial neural networks and generative adversarial models to predict zero-temperature skyrmion phase-stability maps in rectangular cobalt nanostructures, but their framework cannot access the thermal response of the system because the underlying simulation is deterministic at *T* = 0. Gruszecki and Kisielewski<sup>14</sup> investigated the competition between DMI and perpendicular anisotropy on spin spirals and stripe domains in extended films, demonstrating editorial interest in this class of problems while leaving the confined nanodisk geometry untouched.

*The third group* comprises studies of the thermal stability and lifetime of skyrmionic textures in confined or patterned geometries. Al Bahri et al.<sup>31</sup> employed micromagnetic simulation with stochastic thermal noise to demonstrate skyrmion stability above 800 K in Co/Pt nanowires, focusing on technological viability but reporting neither the complete thermodynamic response nor the underlying transition order. Silva-Junior et al.<sup>32</sup> quantified the energy barriers and Arrhenius lifetimes of skyrmions in Gaussian-shaped nanoshells, identifying three distinct annihilation processes but restricted to isolated skyrmions rather than to the full thermodynamic phase landscape. Chowdhury et al.<sup>33</sup> performed a Monte Carlo analysis of the specific-heat anomaly of an antiferromagnetic skyrmion crystal in the two-dimensional XY model with DMI, providing finite-size-scaling of *C<sub>v</sub>* but in an extended two-dimensional geometry without confinement. Yan et al.<sup>34</sup> combined density functional theory with Monte Carlo simulation to predict room-temperature skyrmions and bimerons in monolayer FeSnN<sub>3</sub> (*T<sub>C</sub>* = 510 K), but in a planar geometry without the boundary-mediated stabilization characteristic of confined nanodots. Across the three groups, the combination of confined cylindrical nanodisk geometry, multi-shell exchange interaction, systematic sweep of (*k<sub>DM</sub>*, *K<sub>an</sub>*), full thermodynamic characterization through *M*(*T*), χ(*T*), *C<sub>v</sub>*(*T*) and *E*(*T*), and explicit thermal-cooling trajectories of texture nucleation does not appear simultaneously in any single study. This gap is the entry point of the present work.

In this work we present a Monte Carlo computational study, based on the Metropolis algorithm and simulated annealing over an extended classical Heisenberg Hamiltonian, of the magnetic phase transitions in a confined nanodisk under the combined action of multi-shell exchange interaction, Dzyaloshinskii–Moriya interaction, magnetocrystalline anisotropy and Zeeman coupling. The system is modelled as a cylindrical nanodisk of radius 20 cubic magnetic cell units and five layers, a size chosen to preserve the second-order ferromagnetic transition that is lost in two-dimensional Heisenberg models, while remaining computationally tractable. The simulation systematically explores the four-dimensional parameter space (*k<sub>DM</sub>*, *K<sub>an</sub>*, *K<sub>ex,</sub> T*), sweeping the temperature from 20 K down to 0.1 K in steps of 0.1 K with 20,000 Monte Carlo sweeps per temperature point and statistical averaging over one hundred independent runs from random initial spin configurations. The thermodynamic response of the system is characterized through the temperature dependence of the magnetization, the magnetic susceptibility, the specific heat and the internal energy, complemented by the explicit visualization of the spatial spin configurations underlying each thermodynamic state. We identify and catalogue x distinct magnetic phases together with their parametric windows of stability and their thermal nucleation pathways during the cooling protocol. We further locate the threshold of DMI strength at which the second-order ferromagnetic transition collapses into a sequence of transitions towards modulated chiral phases, and we benchmark the simulated textures against recent experimental observations.

2.  **Methods**

The nanodisk shape was selected to extract additional information on edge effects. Five layers thick and with a radius of 20 cubic magnetic cell units were taken into account to ensure the second-order magnetic transition that occurs in magnetization as a function of temperature. The loss of the 2D transition under the Heisenberg model is well known. The Hamiltonian used is presented below:

$`H = \sum_{i = 1}^{n}\sum_{j \in nn}^{}JS_{i} \cdot S_{j} + \sum_{i = 1}^{n}\ \sum_{j \in 1n,2n,3n}^{}K_{DM} \cdot \left( S_{i} \times S_{j} \right)`$

$`+ \sum_{i = 1}^{n}h_{Ex} \cdot S_{i} + \sum_{i = 1}^{n}K_{An}\left( \alpha_{1}^{2}\alpha_{1}^{2} + \alpha_{1}^{2}\alpha_{1}^{2} + \alpha_{1}^{2}\alpha_{1}^{2} \right)`$ (1)

S represents the spin. To establish a reference, S was set to 1. $`J_{Nn}`$ is the exchange constant, where subindex N=1,2,3,4 represents first until fourth nearest neighbor, $`K_{DM}`$ the Dzyaloshinskii-Moriya (DM) constant with interaction up to third neighbors, $`h_{Ex}`$ is the external magnetic field, and $`K_{An}`$ is the magnetocrystalline anisotropy constant. Given the sample geometry, only the in-plane contribution of the DM interaction was considered, up to the second neighbors. Jex was set to 1 meV per spin pair, to establish a reference transition. The Curie temperature, which indicates the second-order transition from a paramagnetic to a ferromagnetic state, has been set at 15.3 K, in the absence of other parameters. This measurement was obtained from curves of susceptibility vs. temperature. The runs start from random states of spin directionality. The temperature starts at 20 K and ends at 0.1 K with steps of 0.1 K. The study is performed under Metropolis algorithm and Monte Carlo Method where the number of steps per temperature is set at 20,000 and the cutoff step for statistical averaging is set at 10,000. The curves presented are the average of 100 runs per simulation under different initial states.

<img src="media/image2.png" style="width:3.19792in;height:1.94444in" />

Figure 1. Description of…

Una gran variedad de estados se han podido visualizar en las simulaciones, la figura 1 es una representación vectorial de un nanopunto; Las configuraciones de los espines son similares en sus cinco capas. Los colores representan la proyección del espín en su eje z para una mejor visualización. Los estados del **a-f** representan la transición en función de las competencias de la interacción de intercambio, con la anisotropía y la interacción de Dzyaloshinskii-Moriya (DMI).

El estado **a)** corresponde a un estado predominantemente ferromagnético. Entre los tres ejes de igual probabilidad que pudo haber seleccionado la anisotropía para este caso se seleccionó el eje z (predominantemente azul). No obstante, se observa una competencia en los contornos de la anisotropía dado que la interacción DMI que tienden a favorecer la alineación en el plano, particularmente en una misma dirección en sentido antihorario. Esto evidencia que las formas circulares favorecen por pérdida de simetría en el contorno la DMI con tendencia de los espines a apuntar en una dirección contraria.

El estado **b)** corresponde a un estado de skyrmion [<u>\[https://iopscience.iop.org/article/10.1088/1361-648X/ab5488\]</u>](https://iopscience.iop.org/article/10.1088/1361-648X/ab5488). En el centro del nanopunto, los espines se alinean en el eje z apuntando hacia arriba. Sin embargo, hay una transición de los espines a medida de que están más alejados del centro, con paredes de dominio de tipo Bloch. En el contorno la DMI favorece la pérdida de simetría con tendencia de los espines a apuntar en una dirección contraria a su centro. Este estado se obtiene con anisotropías bajas.

El estado **c)** corresponde a una fase transitoria entre una fase helicoidal y un skyrmion en el contorno del nanopunto. Sus paredes de dominio son tipo Bloch. En la franja central, predomina la interacción de intercambio que favorece una fase helicoidal que se ha observado en películas delgadas [<u>\[https://doi.org/10.3390/magnetochemistry9040101 \]</u>](https://doi.org/10.3390/magnetochemistry9040101) [<u>\[https://www.nature.com/articles/s41467-020-15474-8\]</u>](https://www.nature.com/articles/s41467-020-15474-8). En su borde se evidencia una pérdida de simetría debido a la DMI.

El estado **d y e)** para este valor de Kdm se esperan texturas helical como se reportan en las investigaciones \[[<u>https://doi.org/10.3390/magnetochemistry9040101</u>](https://doi.org/10.3390/magnetochemistry9040101), [<u>https://doi.org/10.1038/s41467-020-15474-8</u>](https://doi.org/10.1038/s41467-020-15474-8)\]. Adicional, el ancho de la franja depende de la competencia entre la interacción de intercambio favorece la colinealidad de los espines y la DMI no la favorece. Lo cual deja clara la diferencia entre el número de franjas entre estos estados. No obstante, el efecto de borde de los nanopuntos corresponde a una formación de vórtices que pueden inducir a formas laberínticas.

hacer un mix con lógica entre lo anterior y lo siguiente…

configuración transitoria donde coexisten regiones de modulación helicoidal o de franjas en el interior, con estructuras tipo skyrmion o vórtice desplazadas hacia los bordes. La competencia entre la interacción de intercambio y la anisotropía permite franjas parcialmente ordenadas en el centro, mientras que la DMI y la pérdida de simetría circular en el contorno favorecen la curvatura de los espines y la formación de núcleos localizados cerca del borde, deformando el contorno del nanopunto.

El estado **f)** muestra una textura helical más definida, con una particularidad, con el incremento de la anisotropía impide la formación de vórtices en los bordes del nanopunto.

Los estados **g-l** incluyen un campo externo distinto de cero y su variación progresiva, lo cual introduce un nuevo término energético que compite directamente con la interacción de intercambio, la DMI y la anisotropía baja, favoreciendo la alineación preferencial de los espines a lo largo de la dirección del campo y :

El estado **g)** corresponde a un estado predominantemente ferromagnético polarizado por el campo externo aplicado, que logra imponerse sobre la DMI y la anisotropía baja en la mayor parte del volumen del nanopunto. Sin embargo, en el contorno persiste la competencia con la interacción DMI debido a la pérdida de simetría circular, induciendo un giro quiral de los espines en el borde, como se evidenció en el estado a.

El estado **h)** evidencia un estado de skyrmion centrado en el nanopunto. Desde el punto de vista topológico corresponde a la combinación (-1, -1, π) que corresponden a su carga topológica, número de vorticidad y número de helicidad respectivamente \[[<u>https://doi.org/10.1088/1361-648X/ab5488</u>](https://doi.org/10.1088/1361-648X/ab5488)\]. Además, sus espines en el centro van en dirección contraria al campo externo. Las curvaturas en el borde están condicionadas por la DMI, no obstante, la direccionalidad de los espines externos se ve influenciada por el skyrmion central. En particular, se evidencia que existe una correlación entre el skyrmion y efecto de contorno para este tamaño en particular. Otros tamaños podrían mantener esta correlación, pero se sugiere como trabajo futuro.

El estado **i)** presenta dos núcleos o texturas localizadas tipo skyrmion/bimerón dentro de la región circundante alineada por el campo externo, reflejando cómo la variación del campo en competencia con el intercambio, la anisotropía baja y la DMI puede estabilizar pares de estructuras en lugar de un único núcleo central, manteniendo giros quirales y pérdida de simetría en el borde.

El estado **j)** presenta un arreglo de cuatro núcleos dispuestas de forma simétrica en torno al centro del nanopunto, resultado del balance entre el campo externo aplicado, la anisotropía baja, la torsión quiral de la DMI y el confinamiento geométrico circular.

El estado **k)** muestra una distribución de múltiples núcleos y giros quirales repartidos por el nanopunto, donde la interacción entre el campo externo, la DMI y el intercambio da lugar a una mayor densidad de texturas localizadas y con variaciones visibles en la orientación de los espines a lo largo del contorno.

El estado **l)** corresponde a un estado densamente modulado con múltiples núcleos y dominios distribuidos por todo el nanopunto, donde la competencia simultánea entre el campo externo, el intercambio, la anisotropía baja y la DMI, junto con la pérdida de simetría en el borde, produce una textura altamente fragmentada y pequeñas variaciones locales en el contorno asociadas a los giros de los espines en la periferia.

<img src="media/image1.png" style="width:3.19792in;height:1.79167in" />

Figura 2. Estados finales en enfriamiento a 0.1 K en ausencia de campo externo.

Para explorar sistemáticamente la competencia entre la interacción de intercambio, la anisotropía y la DMI a campo externo nulo, la Figura 3 presenta el mapa de estados en función de ambos parámetros. En la región de baja DMI, el intercambio y la anisotropía estabilizan estados predominantemente ferromagnéticos orientados a lo largo del eje z, en sentido positivo o negativo debido a la elección aleatoria de orientación propiciada por campo cero, pero influenciada por la DMI en el plano. La anisotropía cúbica tiene preferencia por los tres ejes (x,y,z), esto permite mayor probabilidad de orientación del espín que marcan diferencia con respecto a otros trabajos donde la anisotropía uniaxial limita la texturas e induce simetría \[https://doi.org/10.1016/j.commatsci.2018.08.022 (Buscar otros trabajos en donde la anisotropía no sea cúbica)\]. A medida que incrementa Kdm se empieza a inducir la formación de franjas desde una sola hasta múltiples llegando al estado helical cuando Kdm se lleva al límite. En los estados transitorios se forman laberintos, donde la mayor parte de los espines tienen una preferencia en el eje z (rojo/azul intensos) y muy pocos en el plano (verde). La influencia de la anisotropía cúbica se limita solo a disminuir los efectos de borde en el nanodisto. Esto es, se evidencia en que las franjas pierden curvatura a medida que la anisotropía aumenta; este efecto se puede ver con mayor facilidad para los Kdm 0.33 y 0.45 a la más alta anisotropía. En el caso de Kan1=0 y Kdm bajas, la intensidad del color en la parte interna del nanopunto, se explica por la alta correlación de espines por interacción intercambio y no es un estado topológico particular \[[<u>https://doi.org/10.1016/j.commatsci.2018.08.022</u>](https://doi.org/10.1016/j.commatsci.2018.08.022)\].

<img src="media/image13.png" style="width:3.19792in;height:1.80556in" />

Figura 3.

Para analizar el efecto combinado del campo magnético externo y la DMI bajo anisotropía baja, la Figura 2 muestra el diagrama de estados obtenido al variar ambos parámetros. En la región de baja DMI y alto campo externo (sector superior izquierdo), la energía Zeeman y el intercambio predominan, alineando los espines hacia arriba en un estado ferromagnético uniforme con un leve giro quiral en el contorno debido a la pérdida de simetría circular. Al incrementar la DMI con un campo bajo, la competencia entre el intercambio y el efecto de torsión de la DMI estabiliza inicialmente skyrmions aislados mediante paredes de dominio tipo Neel, llegando a estados helicoidales (franjas) cuando Kdm se lleva al límite. Pasando por estados intermedios que van desde configuraciones multi núcleo y texturas tipo laberinto que son el resultado de la competencia entre interacción de intercambio y DMI.

Para el régimen de alta DMI y bajo incremento gradual de campo externo, las configuraciones transitan desde multinúcleo a skyrmiones bien definidos, desde laberintos a configuraciones multi núcleo y de franjas a formas tipo laberinto. Estructuras similares se obtuvieron en otros estudios \[[<u>X</u>](https://doi.org/10.1016/j.commatsci.2018.08.022)\]. Aunque se esperaba obtener biskyrmions\[[<u>https://doi.org/10.1038/s41598-019-45965-8</u>](https://doi.org/10.1038/s41598-019-45965-8), [<u>https://doi.org/10.1088/1361-648X/ab5488</u>](https://doi.org/10.1088/1361-648X/ab5488)\] durante esta investigación, no se evidenció estas configuraciones.

<img src="media/image23.png" style="width:3.19792in;height:4.13889in" />

Figura 4.

Curvas de Magnetización y susceptibilidad magnética en función de la temperatura, son presentadas en la figura 4, bajo diferentes valores de Anisotropía cristalina y Kdm. Para las curvas de magnetización: La anisotropía alta induce magnetización más estable y la pérdida de efecto de borde. Por ende, magnetizaciones más altas a temperatura fija. Alrededor de 11.5 K es donde empiezan a inducir los efectos de anisotropía en el enfriamiento. Las anisotropías altas pueden anular los efectos de Kdm porqu las lleva a un estado ferromagnético saturado (ver curva de magnetización cuando Kdm = 0.1). A partir de Kdm = 0.6 no existe orden de color en Kan (ya no están ordenadas de Kan alta a Kan baja) entonces domina la DMI sobre la anisotropia, anulandola.

Para las curvas de susceptibilidad: Cuando Kdm = 0 la susceptibilidad tiene un comportamiento clásico de un ferromagnético y la forma lambda es más angosta para anisotropías más altas y la temperatura de transición que es el pico de la curva está en aproximadamente 14 K, que es probable que cambie con el tamaño del nanopunto \[buscar referencias para saber si es así\].

Para Kdm = 0.1, la temperatura de transición también está alrededor de 14 K. En enfriamiento hasta la temperatura crítica es un paramagneto estándar. A medida que aumenta Kdm pasamos de una configuración tipo lambda ferromagnética a una configuración de doble transición en Kdm = 1 (un pico se da alrededor de la temperatura crítica y el segundo pico está entre 3 K y 5 K).

Cuando Kdm = 0.6, 0.8 y 1, la susceptibilidad presenta aparentemente una doble transición, aproximadamente en 14 K y entre 2.5 K y 5 K. A 14 K, al enfriar desde la fase paramagnética se forman clústeres correlacionados, por efecto de la interacción de intercambio, y por eso la magnetización sube por encima del piso aleatorio. Cuando la modulación quiral se establece (por debajo de ~12 K), los momentos se compensan y la magnetización vuelve a bajar. El máximo de χ entre 2.5 y 5 K y su caída cuando T → 0 apuntan a reacomodos de la textura que luego se congelan, no a una transición de estado. Esto se debe principalmente por los espines que están sobre el plano que son los que más libertad tienen de fluctuación cuando la temperatura incrementa.

La forma de M(T) cambia de manera cualitativa entre las dos intensidades cuando Kdm = 0.8 y Kdm = 1. Con Kdm = 1.0 la DMI simplemente la domina en su estado helicoidal. A Kdm = 0.8 o 0.6, que una Kan mayor reduzca la magnetización indica que la anisotropía favorece una textura más compensada, tipo laberinto, como se evidencia en la Figura 5.

<img src="media/image18.png" style="width:3.19792in;height:1.84722in" />Figura 5.

En la figura 6 se puede evidenciar la influencia del campo externo a diferentes valores de Kdm, durante el enfriamiento. El campo cambia el carácter de la transición de tres formas: a) El término Zeeman favorece que los espines se alineen con el campo, en contra de la agitación térmica. Por eso M(20 K) sube de ≈ 0.07 con H = 0.05 a ≈ 0.42 con H = 0.50. b) El pico de χ se corre a mayor T. Pasa de ≈ 16.5 K (H = 0.05) a ≈ 17.5 K (H = 0.10) y a ≈ 18–19 K (H = 0.15–0.20). Para H ≥ 0.30 ya cae fuera del rango simulado. c) El pico de χ baja y se ensancha. χ_max pasa de ≈ 2.5 a ≈ 1.5, ≈ 1.1 y ≈ 0.9. La competencia entre DMI y campo se evidencia en la recuperación del estado ferromagnético, a partir de K_DM ≈ 0.30, la DMI desestabiliza el ferromagneto a campo bajo y el campo pasa a cumplir un segundo papel: elegir el estado compensado estable. Según la figura 7, ese estado compensado mantiene su esencia de forma por debajo de la temperatura de transición.

<img src="media/image22.png" style="width:3.19792in;height:4.13889in" />

Figure 6.

Lo que realmente controla M₀ es la fracción de área invertida. Más skyrmiones no significa necesariamente menos magnetización. M₀ no depende solo del número de skyrmiones, el tamaño lo fija la competencia entre la DMI, que favorece el giro quiral, y el campo, que comprime el núcleo. Las texturas no topológicas reducen la magnetización mucho más. Las franjas del estado helicoidal tienen áreas casi iguales, así que M₀ ≈ 0.05–0.21 (K_DM = 0.60 y 1.0 con H ≤ 0.15). Por eso, al pasar de helicoidal a skyrmiones con el campo, M₀ da un salto, el cual es muy evidente a Kdm = 0.33 en donde solamente se favorece un skyrmion. A un valor fijo de Kdm, a superiores de 0.33, la magnetización presenta saltos descendentes que son causados por la densidad de skyrmiones en el nanopunto. Existirá un límite de estos el cual sirven para ubicar la frontera helicoidal/skyrmión desde las curvas M(T).

<img src="media/image16.png" style="width:3.19792in;height:1.98611in" />

Figura 7.

Conclusiones:

La pérdida de simetría en el contorno del nanodot disminuye el efecto de la interacción de intercambio y favorece que la DMI induzca rotaciones de spin para la formación de vórtices en los bordes que determinan el tipo de textura en el centro.

Se fortalecen las fases helicoidales con el aumento del Kdm esperadas por observaciones en películas delgadas.

No se evidenció cambios de fase consecuentes con cambios de textura en función de la temperatura, incluso cuando la susceptibilidad presenta aparentemente una doble transición, lo cual corresponde a reacomodos de la textura que luego se congelan y no a una transición de estado.

La formación de múltiples skyrmiones y estructuras transitorias hacia la fase helicoidad \[[<u>www.pnas.org/cgi/doi/10.1073/pnas.1118496109</u>](http://www.pnas.org/cgi/doi/10.1073/pnas.1118496109) \] con el campo externo corresponden con reportes experimentales y simulados a mesoescala.

A pesar de que el nanopunto se simuló con 5 capas, la textura que se forma en la capa superior, es la misma para todas las demás.

Trabajo futuro

Variación del tamaño del nanodisco

**References**

1\. Fert, A., Reyren, N. & Cros, V. Magnetic skyrmions: advances in physics and potential applications. Nat. Rev. Mater. 2, 17031 (2017). [<u>https://doi.org/10.1038/natrevmats.2017.31</u>](https://doi.org/10.1038/natrevmats.2017.31)

2\. Back, C. et al. The 2020 skyrmionics roadmap. J. Phys. D: Appl. Phys. 53, 363001 (2020). [<u>https://doi.org/10.1088/1361-6463/ab8418</u>](https://doi.org/10.1088/1361-6463/ab8418)

3\. Wang, K., Bheemarasetty, V., Duan, J., Zhou, S. & Xiao, G. Fundamental physics and applications of skyrmions: A review. J. Magn. Magn. Mater. 563, 169905 (2022). [<u>https://doi.org/10.1016/j.jmmm.2022.169905</u>](https://doi.org/10.1016/j.jmmm.2022.169905)

4\. Tokura, Y. & Kanazawa, N. Magnetic skyrmion materials. Chem. Rev. 121, 2857–2897 (2020). [<u>https://doi.org/10.1021/acs.chemrev.0c00297</u>](https://doi.org/10.1021/acs.chemrev.0c00297)

5\. Zhang, H. et al. Magnetic skyrmions: materials, manipulation, detection, and applications in spintronic devices. Mater. Futures 2, 032201 (2023). [<u>https://doi.org/10.1088/2752-5724/ace1df</u>](https://doi.org/10.1088/2752-5724/ace1df)

6\. Zelent, M., Moalic, M., Mruczkiewicz, M. et al. Stabilization and racetrack application of asymmetric Néel skyrmions in hybrid nanostructures. Sci Rep 13, 13572 (2023). [<u>https://doi.org/10.1038/s41598-023-40236-z</u>](https://doi.org/10.1038/s41598-023-40236-z)

7\. One, R.-A. et al. Micromagnetic design of skyrmionic materials and chiral magnetic configurations in patterned nanostructures for neuromorphic and qubit applications. Nanomaterials 12, 4411 (2022). [<u>https://doi.org/10.3390/nano12244411</u>](https://doi.org/10.3390/nano12244411)

8\. Sheng Yang, Yuelei Zhao, Xichao Zhang, Xiangjun Xing, Haifeng Du, Xiaoguang Li, Masahito Mochizuki, Xiaohong Xu, Johan Åkerman, Yan Zhou; Fundamentals and applications of the skyrmion Hall effect. Appl. Phys. Rev. 1 December 2024; 11 (4): 041335. [<u>https://doi.org/10.1063/5.0218280</u>](https://doi.org/10.1063/5.0218280)

9\. Evans, R. F. L. et al. Atomistic spin model simulations of magnetic nanomaterials. J. Phys.: Condens. Matter 26, 103202 (2014). [<u>https://doi.org/10.1088/0953-8984/26/10/103202</u>](https://doi.org/10.1088/0953-8984/26/10/103202)

10\. Eriksson, O., Bergman, A., Bergqvist, L. & Hellsvik, J. Atomistic Spin Dynamics: Foundations and Applications (Oxford University Press, 2017).

11\. Borisov, V. et al. Heisenberg and anisotropic exchange interactions in magnetic materials with correlated electronic structure and significant spin-orbit coupling. Phys. Rev. B 103, 174422 (2021). [<u>https://doi.org/10.1103/PhysRevB.103.174422</u>](https://doi.org/10.1103/PhysRevB.103.174422)

12\. Zhang, Y. et al. Stable skyrmion bundles at room temperature and zero magnetic field in a chiral magnet. Nat. Commun. 15, 3391 (2024). [<u>https://doi.org/10.1038/s41467-024-47730-6</u>](https://doi.org/10.1038/s41467-024-47730-6)

13\. J. A. Brock, E. E. Fullerton, Skyrmion Stabilization at the Domain Morphology Transition in Ferromagnet/Heavy Metal Heterostructures with Low Exchange Stiffness. Adv. Mater. Interfaces2022, 9, 2101708. [<u>https://doi.org/10.1002/admi.202101708</u>](https://doi.org/10.1002/admi.202101708)

14\. Gruszecki, P. & Kisielewski, J. Influence of Dzyaloshinskii–Moriya interaction and perpendicular anisotropy on spin waves propagation in stripe domain patterns and spin spirals. Sci. Rep. 13, 1170 (2023). [<u>https://doi.org/10.1038/s41598-023-28271-2</u>](https://doi.org/10.1038/s41598-023-28271-2)

15\. Landau, D. P. & Binder, K. A Guide to Monte Carlo Simulations in Statistical Physics (Cambridge University Press, 2021).

16\. Charilaou, M. GPU-accelerated Monte Carlo simulations of anisotropic Heisenberg ferromagnets. arXiv:2106.11286 (2021).

17\. Lepadatu, S., Mckenzie, G., Mercer, T., MacKinnon, C. R. & Bissell, P. R. Computation of magnetization, exchange stiffness, anisotropy, and susceptibilities in large-scale systems using GPU-accelerated atomistic parallel Monte Carlo algorithms. J. Magn. Magn. Mater. 540, 168460 (2021). [<u>https://doi.org/10.1016/j.jmmm.2021.168460</u>](https://doi.org/10.1016/j.jmmm.2021.168460)

18\. Silva, G. A., Bergeron, A. R., Plascak, J. A. & Landau, D. P. Three-dimensional Heisenberg model with Dzyaloshinskii–Moriya interaction: A Monte Carlo study. Phys. Rev. E 109, 064113 (2024). [<u>https://doi.org/10.1103/PhysRevE.109.064113</u>](https://doi.org/10.1103/PhysRevE.109.064113)

19\. Mohylna, M. & Žukovič, M. Stability of skyrmion crystal phase in antiferromagnetic triangular lattice with DMI and single-ion anisotropy. J. Magn. Magn. Mater. 546, 168840 (2022). [<u>https://doi.org/10.1016/j.jmmm.2021.168840</u>](https://doi.org/10.1016/j.jmmm.2021.168840)

20\. Belemuk, A. M. & Stishov, S. M. Phase transitions in chiral magnets from Monte Carlo simulations. Phys. Rev. B 95, 224433 (2017). [<u>https://doi.org/10.1103/PhysRevB.95.224433</u>](https://doi.org/10.1103/PhysRevB.95.224433)

21\. Kawamura, H. Skyrmion crystal formation and temperature–magnetic-field phase diagram of the frustrated triangular-lattice Heisenberg magnet with easy-axis magnetic anisotropy. Phys. Rev. B 110, 014424 (2024). [<u>https://doi.org/10.1103/PhysRevB.110.014424</u>](https://doi.org/10.1103/PhysRevB.110.014424)

22\. von Malottki, S., Dupé, B., Bessarab, P. F., Delin, A. & Heinze, S. Enhanced skyrmion stability due to exchange frustration. Sci. Rep. 7, 12299 (2017). [<u>https://doi.org/10.1038/s41598-017-12525-x</u>](https://doi.org/10.1038/s41598-017-12525-x)

23\. Desplat, L., Suess, D., Kim, J.-V. & Stamps, R. L. Thermal stability of metastable magnetic skyrmions: entropic narrowing and significance of internal eigenmodes. Phys. Rev. B 98, 134407 (2018). [<u>https://doi.org/10.1103/PhysRevB.98.134407</u>](https://doi.org/10.1103/PhysRevB.98.134407)

24\. Wild, J. et al. Entropy-limited topological protection of skyrmions. Sci. Adv. 3, e1701704 (2017). [<u>https://doi.org/10.1126/sciadv.1701704</u>](https://doi.org/10.1126/sciadv.1701704)

25\. Bessarab, P. F. et al. Lifetime of racetrack skyrmions. Sci. Rep. 8, 3433 (2018). [<u>https://doi.org/10.1038/s41598-018-21623-3</u>](https://doi.org/10.1038/s41598-018-21623-3)

26\. Heil, B., Rosch, A. & Masell, J. Universality of annihilation barriers of large magnetic skyrmions in chiral and frustrated magnets. Phys. Rev. B 100, 134424 (2019). [<u>https://doi.org/10.1103/PhysRevB.100.134424</u>](https://doi.org/10.1103/PhysRevB.100.134424)

27\. Rohart, S. & Thiaville, A. Skyrmion confinement in ultrathin film nanostructures in the presence of Dzyaloshinskii–Moriya interaction. Phys. Rev. B 88, 184422 (2013). [<u>https://doi.org/10.1103/PhysRevB.88.184422</u>](https://doi.org/10.1103/PhysRevB.88.184422)

28\. Du, H. et al. Edge-mediated skyrmion chain and its collective dynamics in a confined geometry. Nat. Commun. 6, 8504 (2015). [<u>https://doi.org/10.1038/ncomms9504</u>](https://doi.org/10.1038/ncomms9504)

29\. Diguet, G. et al. Monte Carlo studies on geometrically confined skyrmions in nanodots: Stability and morphology under radial stresses. Comput. Mater. Sci. 243, 113137 (2024). [<u>https://doi.org/10.1016/j.commatsci.2024.113137</u>](https://doi.org/10.1016/j.commatsci.2024.113137)

30\. Vidal, A. E. et al. Computational prediction of phase-stability skyrmion maps, internal magnetic configuration, and size of magnetic skyrmions in confined magnetic nanostructures. J. Magn. Magn. Mater. 622, 172960 (2025). [<u>https://doi.org/10.1016/j.jmmm.2025.172960</u>](https://doi.org/10.1016/j.jmmm.2025.172960)

31\. Al Bahri, M., Al Hinaai, M., Al Balushi, R. & Al-Kamiyani, S. Enhancing the thermal stability of skyrmion in magnetic nanowires for nanoscale data storage. Nanomaterials 14, 1763 (2024). [<u>https://doi.org/10.3390/nano14211763</u>](https://doi.org/10.3390/nano14211763)

32\. Silva-Junior, A. G., Fonseca, J. M., Costilla, J. I., Amaral, M. M., Riveros, A. & Carvalho-Santos, V. L. Curvature-induced enhancement of thermal stability of skyrmions. J. Appl. Phys. 136, 043902 (2024). [<u>https://doi.org/10.1063/5.0217300</u>](https://doi.org/10.1063/5.0217300)

33\. Chowdhury, S. et al. Reviewing current-driven dynamics and Monte Carlo based analysis of thermodynamic properties of a magnetic skyrmion crystal. arXiv:2506.23732 (2025).

34\. Yan, Q., Li, G., Zhang, B., Gao, B., Song, G. & Huang, X. Room-temperature topological spin textures and magnetic-field-induced skyrmion-bimeron switching in FeSnN3 monolayer. Appl. Phys. Lett. 126, 042401 (2025). [<u>https://doi.org/10.1063/5.0244952</u>](https://doi.org/10.1063/5.0244952)

Table 1.

|  |  |  |  |
|:---|:---|:---|:---|
| **Reference Image** | **Simulated Image** | **Texture Name** | **Reference** |
| <img src="media/image9.png" style="width:0.71875in;height:0.73611in" /> | <img src="media/image8.png" style="width:0.71875in;height:0.70833in" /> | ”r-stripe | [<u>https://doi.org/10.1016/j.commatsci.2024.113137</u>](https://doi.org/10.1016/j.commatsci.2024.113137) |
| <img src="media/image7.png" style="width:0.71875in;height:0.70833in" /> | <img src="media/image8.png" style="width:0.71875in;height:0.72222in" /> | symmetric incomplete skyrmion | [<u>https://doi.org/10.1016/j.commatsci.2024.113137</u>](https://doi.org/10.1016/j.commatsci.2024.113137) |
| <img src="media/image21.png" style="width:0.71875in;height:0.93056in" /> |  | Circular Skyrmion | [<u>https://doi.org/10.1021/acs.nanolett.1c04803</u>](https://doi.org/10.1021/acs.nanolett.1c04803) |

Table 2. Summary of identified magnetic spin textures in confined nanodots, describing their characteristic parameters and physical functionality.POR PA

<table>
<tbody>
<tr>
<td style="text-align: left;"><p><strong>Texture Name</strong></p></td>
<td style="text-align: left;"><p><strong>Simulated</strong></p>
<p><strong>Image</strong></p></td>
<td style="text-align: left;"><p><strong>Experimental</strong></p>
<p><strong>Image</strong></p></td>
<td style="text-align: left;"><p><strong>Parameter Description</strong></p></td>
<td style="text-align: left;"><p><strong>Functionality</strong></p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Ferromagnetic</p>
<p><a href="https://doi.org/10.1073/pnas.1118496109"><u>https://doi.org/10.1073/pnas.1118496109</u></a></p></td>
<td style="text-align: left;"><p><img src="media/image20.png" style="width:0.5625in;height:0.56944in" /></p></td>
<td style="text-align: left;"><p><img src="media/image3.png" style="width:0.5625in;height:0.56944in" /></p></td>
<td style="text-align: left;"><p>𝑇 = [0.200, 18.400]</p>
<p>𝐽𝑒𝑥2 = [−0.044, 0.659]</p>
<p>𝐾𝐷𝑀 = [0.000, 0.303]</p></td>
<td style="text-align: left;"><p>Fully saturated ferromagnetic state. All spins align uniformly with the external field, lacking any chiral twist or topological protection (Rajib et al.,2021).</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Skyrmion</p>
<p>(Nagaosa &amp;</p>
<p>Tokura, 2013)</p>
<p><a href="https://doi.org/10.1016/j.jmmm.2021.168332"><u>https://doi.org/10.1016/j.jmmm.2021.168332</u></a></p></td>
<td style="text-align: left;"><p><img src="media/image12.png" style="width:0.5625in;height:0.56944in" /></p></td>
<td style="text-align: left;"><p><img src="media/image6.png" style="width:0.5625in;height:0.56944in" /></p></td>
<td style="text-align: left;"><p><em>T</em> = [0.200, 4.600]</p>
<p>𝐽 𝑒𝑥2 = [−0.105, 0.043]</p>
<p>𝐾𝐷𝑀 = [0.000, 0.303]</p></td>
<td style="text-align: left;"><p>Topologically protected particle-like chiral texture. Features a core antiparallel to the field with a progressive chiral twist.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Helical Phase</p>
<p>(Birch et al.,</p>
<p>2020)</p>
<p><a href="https://doi.org/10.1038/s41467-020-15474-8"><u>https://doi.org/10.1038/s41467-020-15474-8</u></a></p></td>
<td style="text-align: left;"><p><img src="media/image14.png" style="width:0.5625in;height:0.56944in" /></p></td>
<td style="text-align: left;"><p><img src="media/image17.png" style="width:0.5625in;height:0.56944in" /></p></td>
<td style="text-align: left;"><p><em>T</em> = [0.200, 12.700]</p>
<p>𝐾𝐷𝑀 = [0.388, 1.200]</p></td>
<td style="text-align: left;"><p>Acts as the fundamental magnetic ground state in chiral magnets, maintaining structural rigidity against confinement (Yu et al., 2010).</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Labyrinth</p>
<p>(Moon et al.,</p>
<p>2021)</p>
<p><a href="https://doi.org/10.1073/pnas.1118496109"><u>https://doi.org/10.1073/pnas.1118496109</u></a></p></td>
<td style="text-align: left;"><p><img src="media/image4.png" style="width:0.5625in;height:0.56944in" /></p></td>
<td style="text-align: left;"><p><img src="media/image5.png" style="width:0.5625in;height:0.55556in" /></p></td>
<td style="text-align: left;"><p>𝑇 = [0.200, 2.700]</p>
<p>𝐾𝐷𝑀 = [0.423, 0.687]</p></td>
<td style="text-align: left;"><p>Critical precursor for the nucleation of isolated topological spin textures, minimizing magnetostatic energy at the edges (Moon et al., 2021).</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Conical Phase</p>
<p>(Birch et al.,</p>
<p>2020)</p>
<p><a href="https://doi.org/10.1038/s41467-020-15474-8"><u>https://doi.org/10.1038/s41467-020-15474-8</u></a></p></td>
<td style="text-align: left;"><p><img src="media/image15.png" style="width:0.5625in;height:0.56944in" /></p></td>
<td style="text-align: left;"><p><img src="media/image19.png" style="width:0.5625in;height:0.56944in" /></p></td>
<td style="text-align: left;"><p>𝑇 = [0.400, 5.000]</p>
<p>𝐾𝐷𝑀 = [0.297, 0.546]</p></td>
<td style="text-align: left;"><p>Field-aligned rotational</p>
<p>state. Minimizes the</p>
<p>system’s Zeeman</p>
<p>energy prior to</p>
<p>complete magnetic</p>
<p>saturation.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Others / Unidentified</p>
<p><a href="https://doi.org/10.2320/matertrans.44.2578"><u>https://doi.org/10.2320/matertrans.44.2578</u></a></p></td>
<td style="text-align: left;"><p><img src="media/image10.png" style="width:0.5625in;height:0.56944in" /></p></td>
<td style="text-align: left;"><p><img src="media/image11.png" style="width:0.5625in;height:0.56944in" /></p></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>Transitional, unstable, or collapsed states lacking defined topological protection.</p></td>
</tr>
</tbody>
</table>

The main limitation of the present study is its formulation in reduced units (*J* = 1 meV per spin pair, *S* = 1), which provides a material-independent map of the parameter space but requires explicit rescaling when applied to specific compounds; the implications of this rescaling for the experimental validation of our predictions are discussed at the end of the article.
