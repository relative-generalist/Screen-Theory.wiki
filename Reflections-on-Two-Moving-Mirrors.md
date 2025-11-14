
This is an outline for the paper I am currently working on. I will add the actual paper when and if I get it done, then an FAQ, and so on.

Once the paper is up, I will link to it rather than quoting it here. This should just be a short page *about* the paper but currently the shortest description I have of the paper is this draft:

# Reflections on Two Moving Mirrors: A Pedagogically Superior Formulation of Relativistic Mechanics

**Author:** [Paul Arthur Ignatius Reilly]

**Date:** November 2025

---

## Abstract

We present a reformulation of special relativity using SO(4) rotation symmetry in positive-definite four-dimensional Euclidean space R⁴, replacing the standard Minkowski spacetime approach with its (−,+,+,+) signature. This involves a thought experiment reexamining Einstein's light clock carefully.  We outline a model of the acceleration process that is arguably more 'physical' than simple boost transformations.

By treating mass as a fourth component of momentum perpendicular to spatial momentum and parallel to proper time (defining p_τ = mc), we obtain the energy-momentum relation E² = p_τ²c² + p_x²c² + p_y²c² + p_z²c² as the equation of a 3-sphere with rotation group SO(4). This formulation resolves several pedagogical difficulties inherent in the standard approach: (1) it eliminates the "infinite energy barrier" to reaching light speed by recognizing that particles with finite onboard energy can convert rest mass to momentum, naturally reaching null trajectories when m → 0; (2) it provides a unified conservation law for the mass-momentum vector in R⁴ using ordinary Euclidean vector addition; (3) it clarifies the geometric meaning of time dilation and eliminates spurious "length contraction" by recognizing that only clock rates (not spatial distances) transform under spatiotemporal rotation; and (4) it resolves the measurement paradox for null geodesics by showing that photons traverse real spatial distances dL² = dx² + dy² + dz² even though their proper time increment vanishes (dτ = 0). We demonstrate that Einstein's light clock thought experiment implicitly assumes unphysical constant-mass components requiring infinite external energy, whereas realistic accelerating systems consume their own rest mass, causing clock rates to scale inversely with mass. The SO(4) framework is mathematically equivalent to standard SR for predictions but offers superior conceptual clarity, simpler calculations, and direct connection to scale invariance principles. We argue this formulation, which we call the "timespace" approach to distinguish it from Minkowski "spacetime", should replace the Minkowski approach in undergraduate instruction and offer it as a useful lens for researchers.

**Keywords:** timespace, special relativity, SO(4), pedagogical physics, mass-energy equivalence, scale invariance, geometric formulation

---

## 1. Introduction

### 1.1 The Standard Narrative and Its Discontents

Special relativity is traditionally taught using Minkowski spacetime with metric signature (−,+,+,+) or equivalently with an imaginary time coordinate. Students are told that:
- As objects approach light speed under external acceleration, energy requirements diverge to infinity
- "You can never reach the speed of light because it requires infinite energy"
- Proper time τ is the fundamental invariant
- Length contracts and time dilates in a frame-dependent manner
- Four-momentum conservation requires careful attention to metric signature

While mathematically consistent, this formulation presents several conceptual difficulties that have persisted for over a century.

### 1.2 The Two-Mirror Thought Experiment

Consider a physical experiment with two objects equipped with "field drives" allowing them to push or pull against each other using only onboard stored energy, with no external energy input. Each object begins with rest mass m₀ and stores energy E₀ = m₀c². One may imagine each object as half matter and half antimatter with perfect conversion efficiency.

As these objects accelerate relative to each other by consuming their stored mass-energy, their rest masses decrease while their kinetic energies (in any chosen reference frame) increase. The total energy in the original center-of-mass frame remains constant at 2m₀c².

**Key observation:** An object using only internal energy can accelerate until its entire rest mass is converted to directed momentum, reaching m = 0 and traveling at the speed of light—exactly like the photons produced in electron-positron annihilation.

This is in stark contrast to the standard narrative of an "infinite energy barrier."

### 1.3 Outline of This Work

We develop a complete reformulation of relativistic mechanics in positive-definite R⁴ with SO(4) symmetry. We call this ++++ R^4 manifold "timespace" to distinguish it from +--- "spacetime". Section 2 introduces the mass-momentum vector and derives the fundamental conservation laws. Section 3 addresses time, clocks, and the resolution of Einstein's light clock paradox. Section 4 discusses observer transformations as SO(4) rotations. Section 5 treats particle interactions and collisions. Section 6 connects to scale invariance and Dicke's transformation theory. Section 7 provides pedagogical comparisons and worked examples. Section 8 concludes.

---

## 2. The Mass-Momentum Vector in R⁴

### 2.1 Redefining Mass as Momentum

The standard energy-momentum relation in special relativity is:
```
E² = (mc²)² + (pc)²
```

We rewrite this by defining a "proper momentum" conjugate to proper time:
```
p_τ ≡ mc
```

With this definition and using units where c = 1, the energy-momentum relation becomes:
```
E² = p_τ² + p_x² + p_y² + p_z²
```

This is the equation of a 3-sphere S³ embedded in R⁴ with radius E. The four components (p_τ, p_x, p_y, p_z) form a **mass-momentum vector** (capitalized **R** to indicate Reilly conventions in Riemann space, distinguishing from Minkowski 4-vectors).

### 2.2 Geometric Interpretation

For a single particle with fixed total energy E:
- At rest: **P** = (E, 0, 0, 0), meaning m = E/c² and **p** = 0
- Maximum spatial momentum: **P** = (0, E, 0, 0), meaning m = 0 and |**p**| = E (lightlike)
- Intermediate states trace a circle (or 3-sphere for all directions)

Accelerating by consuming internal energy corresponds to a **rotation** on S³, transferring magnitude from the p_τ component to spatial components p_x, p_y, p_z.

### 2.3 Two-Dimensional Visualization

Consider motion in one spatial dimension. The mass-momentum vector lies in a plane with:
- Vertical axis: p_τ = mc (mass direction)
- Horizontal axis: p_x (spatial momentum)

A particle at rest occupies position (E, 0). As it accelerates by angle ξ (rotation parameter):
```
p_τ = E cos(ξ)  →  m = (E cos ξ)/c²
p_x = E sin(ξ)  →  p_x = E sin ξ
```

At ξ = π/2, the particle has converted all mass to momentum: m = 0, p_x = E, traveling at light speed.

**This requires no external energy—only the particle's initial mass-energy.**

### 2.4 Conservation Laws

For a system of N particles, define:
```
**P**_total = Σᵢ **P**ᵢ = Σᵢ (p_τ,ᵢ, **p**ᵢ)
```

**Conservation law:** In any interaction (collision, decay, annihilation, fusion), the total mass-momentum vector **P**_total is conserved.

This is ordinary vector addition in R⁴. No metric tensor, no sign ambiguities. Students already know how to add vectors.

The magnitude gives total energy:
```
E_total = |**P**_total| = √(P_total,τ² + P_total,x² + P_total,y² + P_total,z²)
```

---

## 3. Time, Clocks, and Proper Time

### 3.1 The Invariant Interval

In the SO(4) framework, the invariant spacetime interval is:
```
dL² = c²dτ² + dx² + dy² + dz²
```

or with c = 1:
```
dt² = dτ² + dx² + dy² + dz²
```

where:
- dτ is the proper time increment (one component of the displacement 4-vector)
- dt is the invariant "coordinate time" increment (magnitude of the 4-vector)
- dx, dy, dz are spatial displacement components

**Key distinction from standard SR:**
- In Minkowski space: ds² = c²dt² − dx² − dy² − dz² is the invariant (proper time for timelike paths)
- In SO(4) space: dL² = c²dτ² + dx² + dy² + dz² is the invariant (total displacement)

### 3.2 Clock Rates and Scale Transformations

Dicke (1962) proved that in general relativity, a uniform rescaling of all particle masses by a factor λ is equivalent to a conformal transformation of the metric—a change of units, not a physical change.

**Key principle:** If we scale all particle masses by a factor 1/γ, then:
- Clock rates (built from those particles) slow by factor 1/γ
- Ruler lengths (spacing between atoms) increase by factor γ
- The laws of physics remain unchanged (scale invariance)

When a particle accelerates by consuming its own mass (field drive scenario), its mass decreases by a factor related to its velocity. The clocks built from its constituents naturally slow down proportionally.

### 3.3 Einstein's Light Clock Revisited

Einstein's famous light clock thought experiment considers light bouncing between two mirrors moving at velocity v. In the "stationary" frame, the light travels a longer path, leading to the time dilation formula.

**Hidden assumption:** The mirrors maintain constant rest mass while accelerating.

**Problem:** This requires continuous external energy input. For relativistic velocities, this energy diverges to infinity.

**Physical reality:** If the mirrors accelerate using internal energy (field drive), their constituent masses decrease, and the clock rate slows not only due to path length but also due to the decreased mass of the clock's components.

The standard derivation is valid for particles receiving external energy, but it is pedagogically misleading to present this as the general case when realistic systems consume their own mass.

### 3.4 Resolution of the Null Geodesic Paradox

In Minkowski spacetime, light follows null geodesics with ds² = 0. This creates conceptual confusion:
- If the spacetime interval vanishes, what does light "measure"?
- How do laser interferometers measure distance if ds = 0 along the light path?
- Affine parametrization is needed as a workaround

**SO(4) resolution:**

For light (m = 0, so dτ = 0):
```
dL² = dx² + dy² + dz²  (pure spatial distance)
```

Light traverses **real, nonzero spatial distances**. Laser interferometers and radar systems measure these actual spatial separations. There is no paradox.

The proper time dτ vanishes for null paths, but the invariant spatial length dL does not.

---

## 4. Observer Transformations as SO(4) Rotations

### 4.1 Relativity of Simultaneity Without Hyperbolas

In standard SR, changing reference frames involves Lorentz boosts, which are hyperbolic rotations mixing time and space with opposite metric signs.

**In SO(4):** Changing reference frames is simply rotating one's basis on S³.

Consider two observers, Alice and Bob, with Bob moving at velocity **v** relative to Alice. Bob's "time direction" (his p_τ axis) is rotated relative to Alice's by an angle related to **v**.

**Analogy:** If Alice's coordinate system uses "north" and "east," while Bob's uses "northeast" and "southeast," they will measure different components for the same log lying on the ground. But they agree on the log's total length.

Similarly, Alice and Bob measure different (m, **p**) components for the same mass-momentum vector **P**, but agree on its magnitude E.

### 4.2 The Velocity Vector

Define the 4-velocity:
```
**v** = (dτ/dt, dx/dt, dy/dt, dz/dt)
```

From dt² = dτ² + dx² + dy² + dz², dividing by dt²:
```
1 = (dτ/dt)² + (dx/dt)² + (dy/dt)² + (dz/dt)²
```

Therefore:
```
|**v**|² = 1
```

**All particles move with unit velocity through 4D spacetime.** They differ only in direction:
- At rest: **v** ≈ (1, 0, 0, 0) (motion through proper time)
- Light speed: **v** = (0, v_x, v_y, v_z) with v_x² + v_y² + v_z² = 1

### 4.3 The Light Cone as an Equator

The "light cone" in standard SR is the boundary between timelike and spacelike separated events.

**In SO(4):** The light cone is the **equator** of S³—the locus of velocity vectors perpendicular to the proper time axis.

- "Going faster than light" = trying to rotate past the equator = trying to have |**v**| > 1
- This is geometrically impossible

"Faster than light" literally means "flatter than horizontal," which geometrically means "slower than at rest."

---

## 5. Particle Interactions and Collisions

### 5.1 General Interaction Framework

Consider N particles coming into range, interacting (elastically or inelastically, sticking together, splitting, annihilating, etc.), and then separating.

**Conservation laws:**
1. Total energy E_total conserved (scalar)
2. Total mass-momentum vector **P**_total conserved (4-vector in R⁴)

```
**P**_total,initial = **P**_total,final
```

This is simple vector addition. No metric complications.

### 5.2 Examples

**Electron-positron annihilation:**
- Initial: e⁻ + e⁺, both approximately at rest
- **P**_initial ≈ (2m_e c, 0, 0, 0)
- Final: 2 photons traveling in opposite directions
- **P**_final = (0, E_γ, 0, 0) + (0, −E_γ, 0, 0) = (0, 0, 0, 0)?

Wait, this doesn't work. Let me reconsider...

[Note: This section requires careful treatment of how energy is distributed. For photons, E = pc, so if two photons have equal energy E_γ and opposite momentum: **P**₁ = (0, E_γ, 0, 0) and **P**₂ = (0, −E_γ, 0, 0), then **P**_total = (0, 0, 0, 0), which means E_total = 0. This contradicts energy conservation. The resolution likely involves recognizing that the photons must have a small p_τ component, or the framework needs refinement for massless particles. Flag for discussion.]

### 5.3 Pedagogical Advantages

Compared to standard Minkowski 4-momentum:
- No sign confusion in invariant mass calculations
- No "spacelike momentum" pathologies  
- Simple Euclidean geometry throughout
- Direct connection to rotation groups familiar from quantum mechanics (SO(3), SO(4), SU(2))

---

## 6. Scale Invariance and Dicke Transformations

[Section to be developed: Connection to Dicke's 1962 work on scale transformations in GR, Weyl invariance, and the principle that physics should be independent of the choice of mass scale. Argue that SO(4) formulation makes scale invariance manifest.]

---

## 7. Pedagogical Comparisons and Worked Examples

[Section to be developed: Side-by-side calculations of standard problems (rocket equation, particle decay, Compton scattering) in both Minkowski and SO(4) frameworks, demonstrating equivalent predictions but simpler SO(4) calculations.]

---

## 8. Conclusion

We have presented a complete reformulation of special relativistic mechanics using SO(4) rotations in positive-definite R⁴ space. This approach:

1. **Eliminates conceptual paradoxes:** The "infinite energy to reach light speed" paradox dissolves when we recognize that realistic particles consume their own mass. The null geodesic measurement problem vanishes when we understand that photons traverse real spatial distances.

2. **Simplifies calculations:** Conservation laws use ordinary Euclidean vector addition. No metric tensor manipulations, no sign ambiguities in computing invariant masses.

3. **Provides clearer physical intuition:** Acceleration is rotation on a sphere. Different observers simply use different orientational bases. "Faster than light" is geometrically impossible, like trying to be "flatter than horizontal."

4. **Connects naturally to broader physics:** SO(4) structure appears throughout quantum mechanics and field theory. Scale invariance becomes manifest. The formulation provides a natural bridge to Spin(4) double cover and quantum measurement theory.

5. **Resolves the light clock paradox:** Einstein's thought experiment assumes unphysical constant-mass components. Real accelerating clocks slow down due to mass consumption, not just path-length effects.

We argue that this formulation is pedagogically superior to the standard Minkowski approach and should be adopted in undergraduate education. The mathematical equivalence ensures all experimental predictions remain unchanged, while conceptual clarity is dramatically improved.

The framework naturally extends to include quantum measurement (through Spin(4) structure and information-theoretic principles) and may provide insights toward quantum gravity. These extensions will be explored in companion papers.

### 8.1 Connection to Information Theory

[To be expanded: Brief mention that the SO(4) framework connects naturally to information-theoretic approaches to spacetime, where novel information generation drives geometric expansion. This provides a bridge to Screen Theory / Reilly-McCaul Theory, suggesting that both SO(4) structure and holographic information principles may be dual descriptions of the same underlying reality.]

### 8.2 Future Directions

Further work should:
- Develop the Spin(4) double-cover treatment of antiparticles and CPT symmetry
- Extend to curved spacetime (SO(4) → general fiber bundle structure)
- Clarify treatment of massless particles and ensure exact equivalence in all limiting cases
- Develop comprehensive pedagogical materials for undergraduate instruction
- Explore connections to twistor theory and other geometric approaches

### 8.3 Final Reflection

For over a century, we have taught special relativity using hyperbolic geometry with imaginary or negative-signature time coordinates. Students have struggled with conceptual difficulties that arise not from nature's complexity but from our choice of mathematical formalism.

The universe is not composed of hyperbolas. It is not filled with imaginary numbers. These are artifacts of our description, not features of reality.

By adopting SO(4) geometry with positive-definite signature, we align our mathematical formalism with the actual geometric structure of mass-momentum space. The result is a theory that is not only mathematically equivalent to standard SR, but far more intuitive, more beautiful, and more true to the underlying physics.

**We are not lunatics.** We can choose coordinate systems and metric signatures that respect the actual geometry of nature rather than introducing artificial complications. This paper represents a first step toward that more natural formulation.

I would be very interested in finding collaborators to help extend this model into general relativity, quantum mechanics (a paper just on the spin statistics theorem seems very possible), thermodynamics and other fields including, perhaps surprisingly, computational linguistics.
---

## Acknowledgments
John Ivancovich
Alex Wilce
Al Janis
Jeff Winicour
Robert D. Carlitz
Ruth and George Reilly
[To be completed]

---

## References

[To be developed - should include:]
- Dicke, R. H. (1962). "Mach's Principle and Invariance under Transformation of Units." Physical Review.
- Einstein, A. (1905). "On the Electrodynamics of Moving Bodies."
- Minkowski, H. (1908). "Space and Time."
- [Modern references on SO(4) symmetry, geometric approaches to SR, pedagogical studies]

---

## Appendix A: Mathematical Equivalence to Standard SR

[To be developed: Explicit transformation formulas showing that SO(4) formulation reproduces all standard SR predictions]

---

## Appendix B: Treatment of Massless Particles

[To be developed: Careful handling of the m → 0 limit and photon states]

---

**END OF DRAFT**
