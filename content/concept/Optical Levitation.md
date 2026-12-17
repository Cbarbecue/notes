---
type: concept
aliases:
  - Levitodynamics
  - Vacuum Trapping
  - Levitation
  - Vacuum
tags:
  - setup/levitation
  - setup/vacuum
  - physics/optomechanics
status: done
share: "true"
---
# Optical Levitation

## 1. Definition
Optical levitation is a specific sub-field of **optical trapping** where a particle is held in a gas or [[ultra-high vacuum|ultra-high vacuum]] (UHV) instead of a liquid medium. 

While the optical trapping physics ([[./Optical Tweezer|Optical Tweezer]]) remains identical, the thermodynamic and mechanical behavior of the particle changes drastically due to the lack of a surrounding fluid.

## 2. Overdamped vs. Underdamped Dynamics
The motion of a trapped particle is described by the [[./Langevin Model|Langevin Model]].

* **In Liquid (Standard Tweezers):** The motion is **overdamped**. Viscous drag ($\gamma$) dominates. The particle loses kinetic energy to the fluid instantly (relaxation time $\tau \approx$ microseconds).

* **In Vacuum (Levitation):** The motion is **[[./Underdamped System|Underdamped]]**. As pressure decreases, friction $\gamma \to 0$. The trapped particle behaves as a nearly perfect harmonic oscillator with an extremely high Quality factor ($Q > 10^8$). Inertia becomes a dominant factor in the particle's dynamics.

## 3. The Thermal Bottleneck (Heating in Vacuum)
Optical levitation presents a massive thermodynamic challenge. 
* **The Problem:** Even highly transparent dielectrics absorb a tiny fraction of the trapping laser energy. In a liquid trap, this heat is instantly dissipated through conduction/convection into the water. In ultra-high vacuum, the only cooling mechanism is blackbody radiation, which is highly inefficient.
* **The Consequence:** Particles like Nanodiamonds (NDs) or [[./UpConversion|UCNP]]s will rapidly heat up to hundreds or thousands of Kelvin, causing them to melt, burn, or sublimate inside the trap.
* **The Solution:** Most UHV levitation experiments use pure silica nanoparticles ($SiO_2$) because of their extremely low absorption in the near-infrared (1064 nm).

## 4. Applications
Because optical levitation isolates a particle from environmental noise and friction, it is the premier platform for:
1.  **[[./Stochastic Thermodynamics|Stochastic Thermodynamics]]:** Testing fundamental energy limits (e.g., [[./Landauer's Principle|Landauer's Bound]] in underdamped systems) with extreme precision (Review - Dago_2021_CoupledParticleInLiquid).
2.  **Macroscopic Quantum Mechanics:** Using active feedback cooling to slow the particle's motion until it reaches its quantum ground state (Review - Magrini_2021_FirstOptimalQuantumControl).
3.  **Ultra-sensitive Force Detection:** Detecting forces at the zeptonewton ($10^{-21} \text{ N}$) scale.

---
**Links & References:**
Source : *arXiv:2307.11858v2*