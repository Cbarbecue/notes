---
type: concept
aliases:
  - ST
tags:
  - physics/stochastic-thermo
status: draft
share: "true"
---
### Simple Definition
Stochastic thermodynamics (ST) is a theoretical framework that extends classical thermodynamics to describe small systems driven far from equilibrium.
In classical thermodynamics (car engines, steam turbines),we deal with $10^{23}$ particles, so macroscopic averages (Temperature, Pressure, Work, Heat) are perfectly predictable.

At the nanoscale, a system might consist of just one particle bombarded by surrounding molecules. In ST, thermodynamic quantities like Work, Heat & Entropy are no longer fixed constants; they become **fluctuating random variables** evaluated along individual trajectories.

![[../assets/Pasted image 20260706120749.png|361]]
_Relation between the different scale-mechanics_
### Physical Principles (Why do we study it ?)
###### Breakdown of the Deterministic 2nd law
In macroscopic systems, the **Second Law of Thermodynamics** states that entropy in a system always increases: $\Delta S \ge 0$. 

However, in the microscopic world, thermal noise allows the system to absorb heat from the environment and convert it entirely into work for very short periods of time. This means that for a single trajectory, the **Second Law can be transiently "Violated" ($\Delta S < 0$)**. Stochastic Thermodynamics proves that the Second Law remains true, but only _on average_ ($\langle \Delta S \rangle \ge 0$).
###### Information is Physical (Maxwell's Demon)
ST provides the formal physical framework to understand feedback control and "Maxwell's Demons".
It proves that acquiring information about a system (e.g. measuring a nanoparticle's position) and using it to apply a feedback force has a strict thermodynamic cost. 

Information itself contributes to the entropy production.

![[../assets/Pasted image 20260706160404.png|Pasted image 20260706160404.png]]
_Maxwell's demon schematic_
### Mathematical Framework (Stochastic Energetics)
The mathematical foundation of ST was largely laid by K. Sekimoto in the late 1990s. He figured out how to define Heat & Work for a signe particle following a Langevin Equation ([[./Langevin Model|Langevin Model]]).

////

### Key Theorems & Models
###### Fluctuation Theorems (**Jarzynski Equality**)
One of the most famous results of ST. It relates the non-equilibrium work $W$ done on a system during an arbitrarily fast process to the equilibrium Free Energy difference $\Delta F$:$$ \langle e^{-W / k_B T} \rangle = e^{-\Delta F / k_B T} $$It proves that we can extract perfect equilibrium data from wildly out-of-equilibrium, fluctuating experiments.

###### Thermodynamic Uncertainty Relation (**TUR**)
A relatively recent and powerful theorem heavily featured in the [[../review/Review - Loos_2022_NonReciprocalRefrigerators|@Loos2022Review]] paper.
It states that there is a fundamental trade-off between the **precision** of a thermodynamic current and the **entropy** generated.
To make the fluctuations of a nano-machine smaller, you must dissipate more heat. You can't have a highly precise, highly efficient, and fast machine all at once.



**Links :**
https://en.wikipedia.org/wiki/Stochastic_thermodynamics
https://arxiv.org/abs/0710.1187
https://pup-assets.imgix.net/onix/images/9780691201771/9780691201771.pdf?fm=pdf