---
type: concept
aliases:
  - Langevin
  - Langevin Model
  - Langevin Equation
  - Langevin Equations
tags:
  - physics/stochastic-thermo
status: draft
share: "true"
---
# Langevin Model

**Links :** https://en.wikipedia.org/wiki/Langevin_equation
https://www.sciencedirect.com/topics/chemistry/langevin-equation
### Simple Definition

The **Langevin Mode**l is a mathematical framework used in statistical physics & ML to describe the **time evolution** of a system subjected to both **deterministic forces** and **random fluctuations** (noise).
### Mathematical/Physics Explanation
###### General equation (Underdamped Regime)
The Langevin Equation (LE) in this regime used for nanoparticles levitated in a vacuum is in 1D : $$m \ddot{x} = -\gamma \dot{x} - \kappa x + F_{ext} + \xi(t)$$
- _$m \ddot{x}$ : The inertia of the particle
- _$-\gamma \dot{x}$ : Friction or damping (Energy dissipation due to the surrounding gas)
- _$-\kappa x$ : The deterministic restoring force (e.g. Harmonic potential of the optical trap)
- _$F_{ext}$ : Any other external force (e.g. nonreciprocal feedback force applied by a laser).
- _$\xi(t)$ : The stochastic force (thermal noise)._
