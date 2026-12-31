---
abstract: |
  Velit excepteur eiusmod officia in nisi in anim id excepteur do. Est dolore aliquip consequat eiusmod sed cupidatat sed mollit pariatur nisi quis enim occaecat exercitation et elit pariatur ut. Enim amet adipiscing labore exercitation ad ea id adipiscing laborum tempor dolor sit proident reprehenderit ipsum deserunt occaecat ut fugiat. Ea pariatur consequat sunt excepteur laborum deserunt voluptate nisi minim. Culpa magna elit voluptate nulla tempor adipiscing labore exercitation labore ea nisi nostrud occaecat eiusmod labore et sunt aliqua aliquip. In nostrud ut nisi pariatur dolore minim ea in elit anim ut consectetur dolor lorem proident lorem qui. Ad deserunt nostrud qui in aliqua anim incididunt exercitation eiusmod deserunt sunt occaecat esse do non anim. Lorem nostrud do deserunt cillum duis sit irure nostrud dolore. Consectetur aliquip esse culpa enim mollit lorem dolor duis sit consequat culpa. Dolor id magna cupidatat elit laboris consectetur incididunt ipsum ea velit sed. Fugiat sunt qui incididunt cillum nisi nostrud minim velit magna dolore esse velit et. Sit in id non in tempor veniam laboris reprehenderit nulla aute velit consequat. Mollit veniam aute ullamco duis incididunt pariatur deserunt duis laboris. Amet pariatur magna sint voluptate excepteur occaecat amet dolore tempor adipiscing do sit anim.
acknowledgments: |
  Lorem ipsum dolor sit amet. This work was supported by Neuromatch through the AI Sentience Scholars Program.
data_availability: |
  Code and data: https://github.com/your-name/your-project
---

% The same title as in myst.yml.
# The Geometry of Observation in Superpsychism: Physics, AI, and Conscious Agents

## Introduction

## 1. Introduction

Neuroscience is not the only discipline which debates the phenomena of observation.
Observation, including conscious observation, has long played a role in theoretical physics.
The measurement problem, sparked by the observation that fundamental particles appear to ``know'' when they are being measured, debates the mechanisms behind consolidated existence.
Standard interpretations include the Copenhagen and many-worlds interpretations; more fringe interpretations suggest that consciousness itself collapses the wavefunction.

Superpsychism is an interdiscpilinary study of the physical properties of observation.
The program asks whether the fundamental properties of observation scale up.
In this paper, we explore the framework's abstract mathematics within an intuitive $3+1$-dimensional geometric structure.
We identify geometric and dynamical princpiles of observation and approximation, before exploring their emergence in artificial intelligence.

To begin with, we produce working definitions for some terms:

| Term | Working Definition |
| :--- | :--- |
| **Sentience** | Sensing and responding to one's environment. |
| **Consciousness** | The felt quality of experience. |
| **Selfhood** | Awareness and experience of oneself as an entity distinct from one's environment. |
| **Intelligence** | The capacity of a system to represent and respond to an exterior environment. |
| **Life** | The capacity of a system to sustain its own organisation by extracting thermodynamic free energy from its environment. |

Further, we define several mathematical concepts that recur as unifying themes throughout this paper:

| Term | Working Definition |
| :--- | :--- |
| **Convexity** | A bowl-like geometric property: a straight line cannot be drawn drawn between two elements of a convex object without leaving the space. |
| **Projection** | Collapsing a richer or higher-dimensional object onto a lower-dimensional subspace; a form of compression which retains select features. |
| **Curvature** | A measure of how flat a space is, defined by the relationship between straight lines (e.g. on a flat surface parallel lines are defined precisely by an angle of $180^{\circ}$; on a sphere, two straight lines will always meet; on a pringle, lines might be parallel at more than one angle). |
| **Approximation** | Replacing a complex or infinite-dimensional object with a simpler, tractable substitute which can become infinitessimally close to the true value. |
| **Polynomial** | A function built from finite sums of non-negative whole-number powers of variables (e.g., $a_0 + a_1 x + a_2 x^2$); polynomials can arbitrarily approximate continuous functions, finite functions over any compact space. |
| **Smooth** | Can be infinitely differentiated. |
| **Compactness** | A self-contained space; formally, a finite-dimensional compact space has limited size (it is bounded) and contains all of its boundary points (is closed). |
| **Wick rotation** | A method in physics for representing an unbounded, hyperbolic (negatively curved) space as a compact, spherical (positively curved) space, by expressing distance as a rotation (e.g., an analogue clock represents the unbounded space of time through the periodic ticks of seconds, minutes, and hours; the moon's rotation around the earth, and then the earth's rotation around the sun, are then used to represent longer passages of time; the matehmatical mechanism is similar). |
| **Boolean lattice** | A logical structure which tracks concrete, falsifiable logical premises; for example, ``the sun rose at 8am in the UK today" is a statement which can be labelled conclusively true or false.|
| **Orthomodular** | A logical structure which assigns context-dependent truth values. Plans and decisions, in day to day life, follow an orthomodular logical structure up until the point they are consolidated as an action. |
| **Metric** | A mathematical method for measuring distance in space |
| **Isometry** | A continuous, reversible (invertible) map from one metric space to another which preserves distance. |
| **Hilbert space** | A complete vector space, potentially with infinitely many dimensions, that is equipped with an inner product (a mathematical tool to assign lengths and angles to objects). |
| **Hilbert Operator** | A linear map on a Hilbert space which preserves some subset of the space, while removing other dimensions. Its rank describes the number of distinct dimensions which it preserves (E.g. approximating certain spaces of functions with a cubic polynomials $a_0 + a_1 x + a_2 x^2 + ax^3$) can be an example of a rank-4 Hilbert Operator. |
| **Invariant** | A quantity or structural pattern that remains unchanged under coordinate shifts, rescalings, or symmetry transformations—separating intrinsic structure from artefacts of description. |

Over the course of this study, we find a method for modeling observation which occurs at the fundamental physical level, and plausibly scales to human brains.
Related to prior work which conceptualizes of intelligence as compression, or as Bayesian inference through a Markov blanket, ``observation'' can be understood physically as a means of representing an infinite state space of information in a finite, compact space, including through the use of Wick rotations.
The mechanism by which this is achieved shares key structural similarities with models of computation in the brain.
State of the art artificial intelligence completes the task of convex representation, however does not appear to leverage a compact, internal geometry.

There are multiple, analogous mathematical formalisms through which this process can be described: the use of polynomials to approximate a function; the tuning of a wave to match a reference frequency; the gradual construction (stellation) of nested pyramids on top of each other to approximate a non-convex shape.
These morphisms point toward a deeper, information geometry, formalised by an evolving state over an orthomodular lattice.

We begin by exploring the role of **coherent observers** in physics, defined formally as a continuous, smooth map of phase transitions, that couples an unbounded hyperbolic exterior to a compact spherical interior, before explaining its morphism with the Gudermannian–Fisher–Rao isometry and Laplace–Fourier Wick duality.
Drawing on the Hilbert Operator for Progressive Encoding (HOPE) framework (Mobahi & Bartlett, 2026), we then outline how deep networks perform compressed representations, without producing a compact representation of state space.
Compact representations, arguably, rely on filtering, while deep networks possess a more inductive flavor of reasoning.
This may explain their differences to human reasoning.

## 2. Pre-Geometric Foundation: Prototime and Boolean Sublattices

The orthomodular lattice is an object of study which can identify a mode of observation in both quantum mechanics and relativity without presupposing their specific dynamics or infromation geometries (spacetime or Hilbert-spaces) (Schneider, Bailey, & Kearney, 2026).
Further, we can conceptualize of their logical structures as ``two slices'' of an overarching set.

The primitive object identified by Schneider and Bailey is a tuple $(L, \mathrm{Ctx}(L), D, \mu, \Phi_s)$, consisting of an atemporal orthomodular lattice (OML) $L = (\mathcal{L}, {}^\perp, \wedge, \vee, 0, 1)$ of consistency relations, its small category $\mathrm{Ctx}(L)$ of Boolean sublattices (contexts which can embed into the broader logical structure) with inclusion homomorphisms, a decoherence update dynamics $D$ acting on contexts, a global valuation $\mu: L \to [0,1]$, and a spectral redundancy functional $\Phi_s: \mathrm{Ctx}(L) \to [0,1]$.
Globally, $L$ is non-distributive, capturing physical incompatibility prior to any geometric or subsystem split.
Classical logic can be recovered locally inside a Boolean sublattice, which amounts to ''a physical region of space at a fixed time'' or ''a timelike worldline''.
The update function shifts some region of $L$ toward a gradually refined, Boolean sublattice, inducing a local sense of time (prototime).
Local contexts interacting is equivalent to an overarching Boolean context consolidating.
Hence, time and objects emerge as interaction forces truth values to become jointly assigned.

A boundary, referred to as the **yellow-line threshold**, $\Phi_s(B) < \Phi_{\mathrm{crit}}$, marks a critical point at which non-distributivity becomes non-negligible; in practice, it may be thought of as the spatiotemporal scale at which information consolidates.
The mechanism for this is information redundancy across mutually entangled, communicating bodies.
Across the boundary, $$\chi(B) := \sup_{a,b,c \in B}\bigl|\mu(a \wedge (b \vee c)) - \mu((a \wedge b) \vee (a \wedge c))\bigr| < \epsilon_{\mathrm{tol}}$$, $D$ stabilizes forward-invariant basins $\mathcal{B} \subseteq \mathrm{Ctx}(L)$ (structures which remain stable over shared time), yielding a shared framework to conceptualise observation across physics:

* **Quantum kinematics within basins:** Under Piron–Solèr regularity conditions (completeness, atomicity, and infinite orthogonal richness), the orthomodular sublattice $L_{\mathcal{B}} \subseteq L$ generated by a stable basin $\mathcal{B}$ admits a lattice isomorphism $\iota_{\mathcal{B}}: L_{\mathcal{B}} \xrightarrow{\sim} \mathcal{P}(\mathcal{H}_{\mathcal{B}})$ onto the closed subspaces of a complex Hilbert space. Gleason's theorem represents $\mu|_{L_{\mathcal{B}}}$ via a density operator $\rho$, while Wigner's and Stone's theorems implement strongly continuous, redundancy-preserving one-parameter automorphisms as unitary evolution $U_{\mathcal{B}}(t) = e^{-iHt/\hbar}$.
* **Relativistic causality between basins:** Equivalence classes of propositions form events $E$, partially ordered by $[a] \prec [b]$ whenever a redundancy-preserving record chain connects $a$ to $b$ along strictly non-increasing coarse-grained redundancy $\Phi_s^{\mathrm{eff}}$ (guaranteeing acyclicity). Equipped with a record-counting volume measure $\nu$, $(E, \prec, \nu)$ embeds via Malament-type reconstruction into a four-dimensional Lorentzian manifold $(M, g)$ unique up to conformal rescaling.

Crucially, both emergent theories share the same logical structure and collapse interface.
Non-relativistic quantum mechanics observes this structure across space, i.e. Cauchy slices, while the causal structure of relativity arises from the constraints on invariance interacting with the selection process, as the causal structure of any globally hyperbolic Lorentzian spacetime $\mathcal{M}$ forms an atomic, complete OML of causally closed subsets $\mathcal{L}(\mathcal{M}) = \{S \subseteq \mathcal{M} : S^{\perp\perp} = S\}$, where $S^\perp$ denotes the spacelike complement (Cegła & Jadczyk, 1977; Cegła, Jancewicz, & Florek, 2017); its Boolean sublattices are precisely the regular-open algebras $\mathcal{RO}(\Sigma)$ of Cauchy surfaces $\Sigma$.
An observer is a timelike curve, accompanied with a quotient space of Cauchy slices.
As it moves forward in time, the horizon of objects it may interact with expands.

## 3. Coherent Observers: Compact Representations of Unboundedness

The Bloch sphere and Causal geometries provide a means to picture this geometrically.
As outlined by Fields, entanglement in quantum mechanics can be conceptualized as maximal information exchange across a boundary, and light can be understood as information which travels solely across this boundary.
We build on this work by conceptualizing of light as a causal chain which propagates linearly, and mass as one which possesses angular (interior) causal properties.
If ``degree of causation'' acts as a fundamental, conserved physical quantity, then its accounting at any particular instant entails exclusive properties.
Mass, at the classical limit, can be conceptualized as the rate at which internal causation accumulates, while proper time acts as its counter.

The geometries observed in physics can be derived from the principle that ``degree of causation'' remains conserved within a physical space.
A constant speed of light, from the perspective of a massive observer, can be derived from the principle that, fundamentally, inward-facing causation slows its propagation in linear space.
Further, it is possible that the existence of a boundary enforces consistency conditions, though this claim is subject to further study.

### 3.1 Null-Ray Geometry, Mass, and the 5D Null Cone

In the massless limit, causal structure admits a coordinate-free representation as a directed acyclic graph of null rays weighted by integer phase-oscillation counts $N_{AB} = E(t_B - t_A)/h$.
Consistency conditions enforce the condition that causation in light unfolds at a constant rate; this may arise from the fact that a spherical boundary (described below) ensures that all interacting rays of light hit the boundary at a right angle; the massive observer, therefore, ''sees'' a direction from which lightlike causation arrives and differing rates at which causation unfolds relative to the unfolding rate at its boundary.
However, the ``shape'' of causation in reference to its boundary is invariant across these, while unique to light's geometry.
The directional Gram matrix $K_{\alpha\beta} := 1 - \sqrt{R_{\alpha\beta}R_{\beta\alpha}} = \langle n_\alpha, n_\beta\rangle$ can be constructed from this, and its rank may bound the spatial dimension ($\operatorname{rank}(K) \le 3$) (subject to further analysis).

On a three-dimensional spatial manifold (Cauchy slice), the space of potential lightlike directions forms a five-dimensional contact manifold $\mathcal{N}_5 \cong \mathbb{R}^3 \times S^2$.
Any particular countable configuration induces a polyhedron which evolves over time, compressing an uncountable non-Boolean family of fibers into a countable collection of Boolean records.

Massive observers are known to break this scale-free conformal geometry, through the accumulation of proper time $\tau$.
One means of representing this, topologically, is to quotient the sphere $S^2$ by imposing a three dimensional vector field of tangential sum $0$ and Ambient Bower degree $0$.
In the general case, causation will circulate across the boundary, as well as within the exterior space $\mathbb{R}^3 \setminus \bar{B}(1)$ and interior sphere $B^{\circ}(1)$.
At the ''interaction limit'', and potentially always from its own perspective, causal power will be flat across its surface except at two points, which may rotate over time.
The outcome of this is that on top of individual causal vectors which interact at the boundary, there is an emergent causal structure built from their interactions.
Aggregated features can be derived in a principled fashion by integrating over the trangent space, which encounters singularities that break conformal geometry.
Orientation of these singularities with respect to the boundary can impact which regions of external space the object interacts with.

At the classical limit, quotienting the sphere to its mean values allows one to think of it as a point possessing non-conformal properties.
For a smooth phase field $\Theta$, rest mass quantifies the Lorentz-invariant discrepancy between temporal and spatial phase accumulation via the relativistic Hamilton–Jacobi invariant:
$$m = \frac{\hbar}{c^2}\sqrt{\left(\frac{\partial \Theta}{\partial t}\right)^2 - c^2\|\nabla_x \Theta\|_2^2}.$$
Lifting proper time into a five-dimensional null cone with a Wick-rotated proper-time coordinate,
$$\sigma^2 = (ct)^2 + (ic\tau)^2 - \|x\|_2^2 = 0,$$
realizes every massive timelike trajectory as a null curve whose internal rest-frame Compton phase rate $\omega_C = mc^2/\hbar$ obeys time dilation $d\Theta/dt = \gamma^{-1}\omega_C$ and $E^2/c^2 = m^2c^2 + \|p\|_2^2$. Parameterizing this cone by affine scale $\lambda = ct$, external hyperbolic rapidity $\nu \in [0,\infty)$, and spatial orientation $n(\alpha,\beta) \in S^2$ yields
$$ct = \lambda, \qquad c\tau = \lambda\operatorname{sech}\nu, \qquad x = \lambda\tanh\nu\, n(\alpha,\beta).$$

### 3.2 The Gudermannian–Fisher–Rao Isometry and Bayesian Boosting

This geometry of observation accounts only partially for fundamental models in physics, however it relies on a geometry commonly used in computational neuroscience and is isometric to Bayesian inference over exponential families.
In $1+1$ dimensions, enforcing sequential Boolean collapse along a chain of projections with probability $p \in (0,1)$ (Schneider, Bailey, & Kearney, 2026) generates the canonical binary exponential family $P_\nu(X=x) = \exp\bigl(\nu x - \psi(\nu)\bigr)$ on $\{-1,+1\}$, with natural parameter (rapidity / half log-odds) $\nu = \frac{1}{2}\ln\frac{p}{1-p}$ and convex log-partition function $\psi(\nu) = \ln(2\cosh\nu)$. Under this correspondence:

* **Bayesian updating is a Lorentz boost:** Conditioning on independent evidence translates the natural parameter linearly, $\nu \mapsto \nu + \Delta\nu$, which induces the exact Einstein velocity-addition law on the expectation parameter $\beta = \psi'(\nu) = \tanh\nu$.
* **Prototime free energy is KL divergence:** The convex Legendre dual $\mathcal{F}[\nu] = \nu\tanh\nu - \ln\cosh\nu$ is identically $D_{\mathrm{KL}}(P_\nu \,\|\, P_0)$ from the unbiased rest-frame prior $P_0$.
* **Proper time is Fisher–Rao length:** The Fisher–Rao metric $g_{\mathrm{FR}}(\nu) = \psi''(\nu) = \operatorname{sech}^2\nu = \gamma^{-2}$ equals $(d\tau/dt)^2$, giving $\tau^2 = t^2\operatorname{sech}^2\nu$ along constant-rapidity worldlines.

Applying the **Gudermannian map** $\theta = \mathrm{gd}(\nu)$ ($\sin\theta = \tanh\nu$, $\cos\theta = \operatorname{sech}\nu$, $d\theta = \operatorname{sech}\nu\,d\nu$) pulls the curved Fisher–Rao metric of unbounded natural parameters isometrically onto compact spherical arc length—and, under the square-root amplitude embedding $(\sqrt{p},\sqrt{1-p}) = (\cos\phi,\sin\phi) \in S^1_+$, onto the Fubini–Study metric:
$$ds_{\mathrm{FR}}^2 = \operatorname{sech}^2\nu\,d\nu^2 = d\theta^2 = 4\,d\phi^2.$$
Here $\theta = 0$ ($\nu = 0$) marks pure rest and selfhood (maximal proper-time accumulation, zero free energy), whereas $\theta = \pi/2$ ($\nu \to \infty$) marks the lightlike boundary ($\tau = 0$).

In $3+1$ dimensions, the bridge lifts directly to the minimal non-Boolean OML $\mathcal{P}(\mathbb{C}^2)$ reconstructed inside a Prototime basin. Identifying Minkowski $4$-vectors with Hermitian operators $X = x^0 I + \vec{x}\cdot\vec{\sigma}$ ($\det X = s^2$) maps null rays onto rank-$1$ projectors on the celestial sphere $S^2 \cong \mathbb{CP}^1$, and massive observers onto full-rank density matrices in the quantum exponential family $\rho(\vec{\nu}) = \frac{e^{\vec{\nu}\cdot\vec{\sigma}}}{2\cosh\|\vec{\nu}\|}$, whose proper-time factor is set by mixedness: $2\sqrt{\det\rho} = \operatorname{sech}\nu = \cos\theta$. Under the congruence action of $SO_0(3,1) \cong PSL(2,\mathbb{C})$, polar decomposition $A = UH$ splits every transformation into a compact unitary rotation ($U \in SU(2)$, preserving intra-basin $\Phi_s$) and a hyperbolic Bayesian boost ($H = e^{\frac{1}{2}\vec{\nu}\cdot\vec{\sigma}}$), conformally tying hyperbolic rapidity space $\mathbb{H}^3$ to the compact Bures (Quantum Fisher) hemisphere $S^3_+$:
$$4\,ds_{\mathrm{Bures}}^2 = d\theta^2 + \sin^2\theta\,d\Omega_{S^2}^2 = \operatorname{sech}^2\nu\Bigl(d\nu^2 + \sinh^2\nu\,d\Omega_{S^2}^2\Bigr) = \cos^2\theta\,ds_{\mathbb{H}^3}^2.$$

### 3.3 Wick Rotation, Fourier Duality, and Mass as Path Lifting

Real hyperbolic compression alone cannot sustain an observer across an unbounded dynamical history: as $|\nu| \to \infty$, $\tanh\nu$ saturates at the boundary and the Fisher metric $\operatorname{sech}^2\nu \to 0$, blinding the system to further change.
**Wick rotation** ($\nu \mapsto ik$, $\beta \mapsto it/\hbar$) resolves this obstruction by realizing Cartan duality on the complexified Lorentz algebra,
$$\mathfrak{sl}(2,\mathbb{C}) = \mathfrak{su}(2) \oplus i\,\mathfrak{su}(2),$$
exchanging the negative-curvature hyperbolic exterior ($\mathbb{H}^3$) for the positive-curvature compact spherical interior ($SU(2) \cong S^3$). Analytically, Wick rotation conjugates the Gudermannian into its own inverse ($\mathrm{gd}(i\theta) = i\,\mathrm{gd}^{-1}(\theta)$) and converts the real exponential-family **Laplace transform** $Z(\nu)$ into the lossless, unitary **Fourier transform** on $L^2$.

Wrapping unbounded evolution onto compact $U(1)$ phase rotations $z(t) = e^{i\Theta(t)}$ does not collapse global uniqueness modulo $2\pi$ once dynamics are factored in.
Pulling back the Maurer–Cartan $1$-form $-iz^{-1}dz = d\Theta$ extracts the unwrapped Compton phase rate $\dot{\Theta}$ (mass-energy) directly in the tangent fiber $\mathbb{R}$; by unique path lifting for the universal cover $\mathbb{R} \to U(1)$, integrating a smooth observer's continuous phase rate uniquely reconstructs the unwrapped oscillation counts $N_{AB} = \frac{1}{2\pi}\Delta\Theta$.
A coherent physical observer therefore will perform hyperbolic Bayesian updating to register external records, while self-sustaining with non-saturating compact phase continuity.




## Results

Nisi labore consequat esse ipsum exercitation fugiat irure proident ad cillum velit laboris sit sint enim sed laborum [@fleming2014]. Deserunt sit enim amet qui amet enim anim est enim sint eiusmod ullamco. Dolore sed lorem aute deserunt qui dolor in sunt ut laborum mollit irure aliquip eiusmod sunt officia officia cupidatat. Commodo dolor nostrud incididunt veniam adipiscing ut irure fugiat mollit laboris in incididunt ea adipiscing est cillum nostrud aliqua. Ea ipsum ad voluptate officia exercitation mollit aliqua ipsum eiusmod incididunt qui ad proident irure non sed minim. Ut magna fugiat adipiscing culpa nostrud id aute veniam anim deserunt culpa fugiat duis ea cupidatat. Et amet excepteur dolor consectetur sed eiusmod eiusmod anim duis ut magna occaecat minim reprehenderit commodo culpa dolore. Minim minim elit aliqua et officia est reprehenderit cupidatat laborum pariatur deserunt ea sed in. Cupidatat adipiscing ad dolor ullamco amet nostrud officia non do culpa sed minim elit voluptate in non id. Amet irure aute labore irure consectetur est magna quis. See [](#fig-main) and [](#tbl-main).

```{figure} thumbnails/thumbnail.png
:label: fig-main
:width: 80%
Sed irure qui proident occaecat amet dolore elit ea occaecat nisi ex esse nostrud non ut adipiscing ea.
```

```{table} Ipsum mollit culpa nostrud laboris reprehenderit occaecat cupidatat lorem nulla nisi magna.
:label: tbl-main
| Lorem | Ipsum | Dolor | Amet |
|---|---|---|---|
| Sit | 0.62 | 0.81 | 0.74 |
| Consectetur | 0.50 | 0.71 | 0.63 |
| Adipiscing | 0.50 | 0.66 | 0.50 |
```

Irure duis id elit aliquip mollit magna adipiscing non dolor sunt aliqua lorem voluptate. Lorem consectetur ullamco elit sunt deserunt non dolor incididunt et non in ullamco eiusmod elit nisi eiusmod fugiat et eiusmod. Laboris anim laborum nostrud proident duis anim sunt aliqua aute dolore. Ad adipiscing ut esse ad dolor ipsum lorem non id aliqua excepteur reprehenderit ad nisi exercitation ad. Amet amet anim ad reprehenderit aliquip elit dolore ut non voluptate cupidatat mollit duis officia nulla. Cillum veniam dolore tempor duis ut enim incididunt et quis consectetur sunt magna consectetur occaecat nisi consectetur. Irure esse minim est labore nostrud laborum enim dolor ad tempor ad non qui in mollit anim enim et minim. Duis voluptate in proident reprehenderit consectetur et labore ipsum proident et. Amet magna aute officia amet excepteur amet ipsum velit lorem aliqua occaecat non veniam ea ex. Adipiscing commodo cupidatat non ad amet commodo est cillum tempor tempor cupidatat. Do sunt officia ad enim adipiscing pariatur commodo culpa.

Aliqua sed mollit ut do duis anim excepteur dolor cupidatat ad sunt mollit voluptate proident fugiat anim aute culpa. Tempor enim laboris duis eiusmod sit pariatur officia cillum et dolore cupidatat amet. Laborum nisi proident laboris aute dolore duis nisi qui duis aliquip lorem exercitation culpa minim eiusmod dolore ea ipsum non. Id ullamco irure ipsum sit nulla veniam in sed in sed sed dolore culpa magna exercitation irure exercitation tempor voluptate. Labore ea lorem tempor consequat ad commodo mollit esse anim nisi. Velit excepteur labore et ad ea fugiat ex laborum labore pariatur ullamco minim aute voluptate anim excepteur anim esse magna. Labore sit anim amet occaecat commodo esse deserunt quis eiusmod commodo cupidatat non deserunt ut enim enim nulla enim qui. Quis eiusmod nulla nulla sint aliquip reprehenderit consectetur qui elit mollit reprehenderit laborum commodo irure nostrud tempor do. Laboris ut est irure excepteur occaecat non sit ea fugiat exercitation pariatur velit veniam. Commodo qui eiusmod duis excepteur dolor consequat consectetur proident.

## Methods in brief

Velit adipiscing magna sint anim consectetur laborum sed cupidatat voluptate culpa laborum cillum fugiat. Nisi qui id et qui nostrud est proident mollit laboris exercitation. Anim ad nisi sed voluptate anim ea laborum ut elit laboris reprehenderit. Ullamco anim elit cillum aliqua magna et nostrud sint aute lorem laborum incididunt consequat nisi in ipsum ipsum. Reprehenderit et culpa dolore ut tempor aliqua do duis incididunt magna enim in occaecat dolore culpa fugiat nisi non officia. Duis veniam ea ullamco qui elit cupidatat ut irure deserunt nostrud ut. Proident adipiscing mollit proident ipsum elit irure sint lorem duis aliqua laborum fugiat occaecat. Sed amet commodo quis irure proident enim laboris commodo fugiat veniam occaecat consequat ad lorem elit nisi pariatur nisi veniam enim duis exercitation minim.

Irure ea elit esse anim nostrud nostrud ut aute lorem magna velit reprehenderit excepteur deserunt sint culpa excepteur commodo incididunt. Reprehenderit culpa consequat ullamco id sint pariatur enim nulla eiusmod nisi voluptate cillum consequat incididunt quis consequat. Fugiat nostrud in laboris exercitation minim officia voluptate in excepteur. Ea sint et velit laborum esse aliqua velit ipsum ullamco excepteur. Do velit cupidatat id exercitation non magna qui tempor cupidatat amet sunt cupidatat reprehenderit lorem veniam anim dolore proident pariatur. Officia fugiat duis enim do aliquip culpa dolore ea eiusmod aliquip commodo dolor magna commodo adipiscing. Laboris amet veniam amet cillum nisi ipsum eiusmod commodo pariatur est eiusmod nulla consectetur exercitation velit nulla magna reprehenderit. Ut consequat ut et deserunt minim magna amet amet nulla culpa anim.

## Use of AI tools

Cillum quis aliquip commodo aute sint sit eiusmod enim esse sint pariatur sunt aute magna veniam voluptate sint. Exercitation aute exercitation tempor ex non dolore officia voluptate minim pariatur labore dolore. Pariatur et qui cillum ipsum qui mollit officia voluptate exercitation ad id laboris id occaecat et non magna incididunt.
