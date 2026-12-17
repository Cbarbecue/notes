---
type: review
date_reviewed: 2026-07-06
source: "[[Loos_2022_NonReciprocalRefrigerators|@Loos2022]]"
status: done
tags:
  - setup/simulation
  - setup/feedback-control
  - physics/nonreciprocal
  - physics/stochastic-thermo
aliases:
  - "@Loos2022Review"
doi: 10.1038/s41598-023-31583-y
share: "true"
---
# Review : Nonreciprocal forces enable cold-to-hot heat transfer between nanoparticles.

> *Figures adapted from Loos et al., Sci. Rep. (2022), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
## TakeAway

Theoretical study of the heat transfer between two particles coupled by Nonreciprocal Forces in the same environment at different temperatures. 

This paper demonstrates how to construct a nanoscale refrigerator using two nanoparticles interacting via nonreciprocal forces (forces violating Newton's third law).
By coupling Molecular Dynamics Method (**MD**) simulations with [[../concept/Stochastic Thermodynamics|Stochastic Thermodynamics]], the authors prove that tuning non-conservative feedback forces can reverse the natural heat flow. 
This allows heat to be pumped from a cold bath to a hot bath using only position measurements, drastically simplifying previous Maxwell-demon designs that required complex velocity measurements.
## Set-up / Physics
##### **The Demon & Nonreciprocal Setup**
The system consists of two Copper nanoparticles, each trapped in their own static harmonic potential and immersed in isolated Argon baths at different temperatures ($T_C = 100K$ and $T_H = 120K$).

An external controller (_the "demon"_) measures the positions ($X_C$ and $X_H$) of both nanoparticles. The controller applies a feedback force $\kappa_C X_H$ on the cold copper particle  and $\kappa_H X_C$ on the hot one.

The coupling becomes "nonreciprocal" when we tune to have $\kappa_C \neq \kappa_H$, which acts as a non-conservative force driving the system out of thermodynamic equilibrium.
![[../assets/Pasted image 20260706103016.png|394]]
_Sketch of the MD simulation setup._
##### **Underdamped Langevin Dynamics & Refrigeration**
The physical dynamics are modeled using two coupled [[../concept/Underdamped System|Underdamped]] [[../concept/Langevin Model|Langevin Equations]]] incorporating mass, effective friction ($\gamma$), Trap Stiffness ($\kappa$), and stochastic thermal noise ($\xi$).

When the coupling ratio satisfies the inequation $\kappa_H/\kappa_C < T_H/T_C$, the system acts as a **standard heater**, where heat flows from the hot bath to the cold bath.

When the coupling ratio satisfies the inverse inequation $\kappa_H/\kappa_C > T_H/T_C$, the system enters **"Refrigerator mode"**. In this regime, heat is actively extracted from the cold bath and released into the hot bath.
![[../assets/Pasted image 20260706104029.png|470]]
_Heat flows Q measured in the MD simulations of the setup of Fig. 1, for two different values of $\kappa_h$ (One for each regime mode)._
##### **Performance (COP) & Thermodynamic Uncertainty**
The average **Coefficient of Performance** (COP) of this nano-refrigerator depends strictly on the nonreciprocal coupling constants $\kappa_i$ : $COP = \kappa_C / (\kappa_H - \kappa_C)$.

Due to thermal noise, the short-time stochastic COP fluctuates wildly, following a power-law distribution ($P(\epsilon_r) \simeq |\epsilon_r|^{-2}$); and can transiently **exceed the Carnot efficiency limit**.

The power fluctuations are strictly bounded by the **Thermodynamic Uncertainty Relation (TUR)**. This means there is a fundamental physical trade-off: achieving high precision in the exerted power requires a minimum amount of entropy production (linked with dissipation).
![[../assets/Pasted image 20260706104703.png|382]]
_Average COP as a function of $\kappa_h$ in the refrigeration mode._

Note : The **Thermodynamic Uncertainty Relation** is  : $Var(\dot{W}) / \langle\dot{W}\rangle^2 \ge 2k_B / \langle\dot{S}_{tot}\rangle dt$ , where $W$ is a thermodynamic current (e.g. flux, heat, work), $k_B$ the Boltzmann constant and $\langle{\dot{S}_{tot}}\rangle$ the total entropy production rate.
## Limits / Constraints
**Active Feedback Requirements :** Physically these nonreciprocal forces requires experimental feedback traps (e.g. [[../concept/Optical Tweezer|Optical Tweezer]]) capable of real-time position measurement and instantaneous force exertion.

**Mathematical Stability Bound :** The dynamics of the coupled system remain stable only if the coupling constants and the optical Trap Stiffness satisfy the condition :  **$\kappa_H + \kappa_C > -\kappa$**. 

**The Pseudo-Equilibrium Divergence :** At the exact transition point between the 2 regimes ($\kappa_H/\kappa_C = T_H/T_C$), the net heat flow and the entropy production rate both drop to zero. It means that the relative uncertainty of the power fluctuations completely **diverges**.

**Instantaneous Feedback Assumption :** The model assumes the nonreciprocal force is applied instantly. In a real experimental setup, there are unavoidable hardware delays & memory effects in the feedback loop, which could alter the thermodynamic performance of the refrigerator.

## Implementation Idea / Simulation
**Vacuum Cooling via Nonreciprocal Coupling :** The ultimate goal is to use this kind of coupling to extract heat from a levitated nanoparticle (_as I understood it_). I may try to build a state-space model simulating two coupled particles in separate traps. I can try to reduce the damping/friction coefficient on the primary particle to simulate a vacuum environment. I can test if applying this nonreciprocal feedback can effectively "pump" the laser-induced heat away from it and into a secondary particle or bath. 
(e.g. Particle 1 = Silica in vacuum ; Particle 2 = UNCPs in liquid)
