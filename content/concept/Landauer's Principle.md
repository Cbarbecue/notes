---
type: concept
aliases:
  - Landauer
  - Landauer's Bound
tags:
  - physics/stochastic-thermo
status: done
share: "true"
---
# Landauer's Principle

## Simple Definition
**Landauer's Principle** establishes the fundamental thermodynamic lower bound for the **energy cost of information processing**. It states that the logical erasure of a single bit of information from a memory device is inherently an irreversible physical process that must dissipate a minimum amount of heat into the environment.

This minimum energy threshold is known as the **Landauer bound**.
## Physical Mechanism / Theoretical 

It is a mix of **Shannon's information theory** and **physical thermodynamics**.

When a symmetric one-bit memory (initially possessing two equiprobable state, $0$ and $1$) is erased, it is forced into a single, definite state (e.g., state $0$). This reduction in the number of accessible microstates corresponds to a fundamental decrease in the system's entropy by $\Delta S = k_B \ln 2$.

To comply with the **Second Law of Thermodynamics**, the total entropy of the universe cannot decrease. Therefore, the entropy of the surrounding thermal bath (at an absolute temperature $T$) must increase by at least this amount. 
Consequently, the minimum work $W$ required to perform the erasure, and the minimum heat $Q$ dissipated into the environment, are strictly governed by the following relation:
$$W \ge Q \ge k_B T \ln 2$$
At room temperature ($300 K$), this energy limit is extremely small, approximately $3 \times 10^{-21}$ J. While this is orders of magnitude below the energy consumption of modern transistors, it represents a strict, universal physical wall for any future computing architecture.
## Utility & Applications
In [[./Stochastic Thermodynamics|Stochastic Thermodynamics]] and the study of [[./Optical Tweezer|Levitodynamics]] or micro-mechanical systems, Landauer's principle serves as the absolute benchmark for evaluating energetic efficiency.

Experiments typically use particles trapped in [[./Optical Tweezer|Optical Tweezers]] or [[./Underdamped System|Underdamped System]] mechanical oscillators confined in double-well potentials to create virtual, physical one-bit memories. By applying precise driving forces to merge the wells and force the particle into a known state, researchers can measure the stochastic work and heat along individual trajectories to verify the bound experimentally.

## Limits & Constraints
**Asymptotic Limit :** The strict _Landauer bound_ can only be reached asymptotically in quasi-static erasure protocols, meaning the process must be infinitely slow relative to the system's relaxation time.

Review - Dago_2021_CoupledParticleInLiquid
