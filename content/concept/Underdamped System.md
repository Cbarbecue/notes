---
type: concept
aliases:
  - Underdamp
  - Underdamped
tags:
  - physics/stochastic-thermo
  - physics/optomechanics
status: draft
share: "true"
---
## Simple Definition
An **underdamped system** is a dynamical mechanical or elecrtical system in which the dissipative forces (friction, air resistance, damping) are small compared to the restoring forces.
When displaced from equilibrium, an underdamped system does not simply return directly to its rest position. Instead it oscillates back and forth past the equilibrium point with an amplitude that exponentially decays over time.
![[../assets/Pasted image 20260710151123.png|371]]
## Physical Mechanism / Theoretical 
The motion of an unforced damped harmonic oscillator is governed by the second-order linear differential equation :
$$\ddot{x} + \gamma \dot{x} + \omega_0^2 x = 0$$
_Where $\gamma$ is the damping coefficient (Rate of energy loss) and $\omega_0$ is the natural angular frequency (the frequency of oscillation if there were zero damping)._

The **condition for underdamping** occurs when the damping is strictly less than the critical damping threshold: **$\gamma < 2\omega_0$**. 

Because of the weak damping, the system possesses inertia. Its position over time is described by an exponentially decaying sine wave, oscillating at a slightly shifted frequency $\omega_d = \sqrt{\omega_0^2 - (\gamma / 2)^2}$. 

A crucial metric for underdamped systems is the **Quality Factor ($Q$)**, defined as $Q = \omega_0 / \gamma$. An underdamped system always has $Q > 0.5$. In [[./Optical Tweezer|Levitodynamics]] or high-vacuum micro-mechanics, systems are highly underdamped, often reaching $Q$ factors between $10^3$ and $10^8$.

## Utility & Applications
In the context of [[./Stochastic Thermodynamics|Stochastic Thermodynamics]] and [[./Optical Levitation|Levitodynamics]], underdamped systems are highly desirable for several reasons :

**Fast Dynamics:** Unlike overdamped systems (where particles slowly drift through viscous fluids like honey), underdamped systems have very short natural relaxation times ($\tau_r = 2/\gamma$).

**High-Speed Thermodynamics:** As demonstrated in the Landauer bound experiments (Review - Dago_2021_CoupledParticleInLiquid), using an underdamped micro-oscillator allows for erasure protocols to be completed in fractions of a second (e.g., 100 ms) while accumulating massive amounts of statistical data.

**Thermal Decoupling:** In a high vacuum, the low damping rate means the oscillator is highly isolated from the thermal environment. This isolation is strictly necessary to achieve coherent quantum control or ground-state cooling.

## Limits & Constraints

It can be highly instables to control and may need Kalman Filter.
