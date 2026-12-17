---
type: review
date_reviewed: 2026-08-17
source: "[[Gieseler_2026_HeatingCoolingLevitatedNP|@Gieseler2026]]"
status: draft
tags:
  - material/silica
  - setup/feedback-control
  - setup/levitation
  - setup/optical-tweezer
  - setup/vacuum
  - physics/stochastic-thermo
  - physics/optomechanics
aliases:
  - "@Gieseler2026Review"
doi: 10.1063/5.0324119
share: "true"
---
# Review - Feedback-induced heating and cooling of a levitated nanoparticle


> *Figures adapted from Gieseler et al., J. Chem. Phys. (2026), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*

> [!summary]+
> Foundational overview of [[../concept/Optical Levitation|Levitodynamics]].  By exploring [[../concept/Stochastic Thermodynamics|Stochastic Thermodynamics]], zero-point fluctuations, and nonlinear dynamics, this paper outlines the ultimate physical limits of controlling isolated nanoparticles with active/passive [[Feedback Loop|Feedback Loop]] and prove control of steady-state energy over nine orders of magitude.

> [!faq] Author's Intentions
> 1. Theoretical understanding of **zero-point fluctuation** and **limits of measurements/controls**.
> 2. Reviewing stability criteria for **feedback cooling** and discuss the [[Standard Quantum Limit|Standard Quantum Limit]] (SQL).
> 3. Influence of **nonlinearities** on the dynamics of levitated NPs (Frequency Pulling, Parametric Amplification, ...)
## Set-up / Physics (The Fluctuation-Dissipation Problem)
By definition, [[../concept/Optical Levitation|Levitodynamics]] is the operation of an [[../concept/Optical Tweezer|Optical Tweezer]] in a vacuum.

The primary challenge of operating laser tweezers in a vacuum is the **total absence of natural dissipation and frictional forces**. Without friction, the trapped object cannot be slowed down or stably trapped.

Optical forces are split into two categories :
- Conservative **Gradient Force**
- Non-Conservative **Scattering Force**
To actively do work and slow the particle down, the system relies on **modulating the particle movements via non-conservative forces.**

![[../assets/Pasted image 20260817224859.png|Pasted image 20260817224859.png]]
_Illustration of the optical trapping setup with feedback control_

The particle's motion is governed by the [[../concept/Langevin Model|Langevin Equation]], demonstrating that the **steady-state energy** is a strict ratio between the **heating rate** and the **cooling (damping) rate**.

Even if all thermal environmental noise is removed, **zero-point fluctuations** of the EM field define a fundamental, inescapable limit to which the particle's random motion can be reduced.

## Control Strategy
To lower the steady-state energy of the particle, the system relies on **Continuous Position Measurement** and **Active Feedback** to counteract the particle's motion.
Two primary methods were detailed :
- **Cold Damping:** A linear feedback mechanism ( $F(t) = −m \ δγ\  \dot{x}$ ) that applies a direct external force. (_Highly efficient and is standard to push particle to their quantum ground state Magrini_2021_FirstOptimalQuantumControl_)
- **Parametric Cooling:** A nonlinear feedback mechanism ( $F(t) = −η mΩ_0^2 x^2 \dot{x}$  ) that dynamically modulates the Trap Stiffness. (_Not as efficient but cool $x$, $y$ & $z$ axis simultaneously with a single laser modulator._)
![[../assets/Pasted image 20260818120215.png|Pasted image 20260818120215.png]]
_Position PSD of a levitated NP measured under Parametric feedback Cooling at different pressure._

_Note : By integrating the PSDs, we can easily find the corresponding energies and center-of-mass temperatures using : $E_\infty=k_BT_{cm}=\bar{n}\hbar\Omega_0$ ._
## Measurement Bottleneck (SQL - Measurement Backaction)
To apply these feedback forces, the particle's position must be continuously measured.
However measuring the object with a laser inevitably perturbs it (_what we call measurement backaction_).

The optimal compromise, where these two opposing noise sources (_Backaction & Imprecision_) contribute equally to the total displacement uncertainty is known as the **[[Standard Quantum Limit|Standard Quantum Limit]] (SQL)**.

Hitting this minimum brings the system to the **Heinsenberg limit**.
$$S^x_x S^F_x =̵\frac{\hbar ^2}{ 16π^2}$$
## Nonlinear Dynamics & Non-Equilibrium States
> AI GENERATED : By opening the feedback loop and manually driving the parametric modulator, the trap is pushed into a highly nonlinear regime. Modulating the laser near twice the natural frequency ($2\Omega_0$) causes resonant energy transfer, triggering parametric amplification, mode splitting, and revealing the trap's Duffing nonlinearity (which causes abrupt switching and bistability).
> 
> Because the parametric feedback force scales nonlinearly with position and momentum, the resulting steady-state energy is strictly a non-equilibrium state. To quantify this, the researchers used the Kullback–Leibler divergence to measure the exact thermodynamic relaxation of the levitated nanoparticle as it transitioned from a strongly driven non-equilibrium steady state back into a standard Gaussian thermal equilibrium











READING NOTES :
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=7,0,7,36&color=red|Feedback-induced heating and cooling]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=8,5,8,27&color=note|levitated nanoparticle]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=46,3,46,36&color=note|optically levitated nanoparticle]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=46,43,46,80&color=note|Environment of variable gas pressure]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=46,97,46,117&color=red|Stochastic processes]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=47,7,47,23&color=red|Feedback control]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=47,50,47,90&color=important|conservative and non-conservative force]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=47,128,48,10&color=red|parametric modulation]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=48,104,48,122&color=yellow|stability criteria]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=48,137,49,94&color=important|the nanoparticle’s steady-state energy can be controlled over a range of nine orders of magnitude.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=60,1,61,14&color=red|levitodynamics]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=70,21,80,13&color=note|In this article, we use optical forces to generate a trapping potential for a levitated object, and we use an active feedback loop based on continuous optical measurements.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=81,0,81,61&color=yellow|In essence, optical levitation is optical tweezers in vacuum.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=86,0,87,55&color=yellow|The challenge of operating laser tweezers in vacuum is the absence of dissipation and associated frictional forces]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=2&selection=103,14,104,1&color=red|Maxwell stress tensor.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=3&selection=37,0,39,1&color=red|gradient force]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=3&selection=42,0,43,1&color=red|scattering force]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=3&selection=106,16,107,44&color=yellow|Zero-point fluctuations define a fundamental limit to which random motion can be reduced.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=3&selection=165,13,165,31&color=red|Langevin equation,]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=3&selection=214,7,214,20&color=red|damping rate.]]

[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=4&selection=26,3,26,25&color=note|A polarizable particle]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=4&selection=355,6,355,67&color=yellow|In short, a nanoparticle levitated in a harmonic trap behaves]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=4&selection=378,0,378,31&color=yellow|similar to a suspended mirror.]]

[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=4&selection=357,0,376,35&color=note|FIG. 2. Illustration of an optical trapping setup with feedback control. MOD = modulator; DET = detector; and G(ω) = transfer function of feedback loop.]]


[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=4&selection=381,4,381,21&color=red|FEEDBACK CONTROL]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=4&selection=385,51,395,1&color=yellow|In most cases, feedback control is employed to lower the steady-state energy E∞ of the particle, a process referred to as feedback cooling.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=4&selection=407,4,420,23&color=yellow|In active feedback cooling, illustrated in Fig. 2, one measures the position x(t) and feeds this information back to counteract the particle’s motion.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=4&selection=420,23,420,41&color=red|Parametric cooling]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=4&selection=423,3,424,5&color=red|cold damping]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=4&selection=426,28,431,35&color=yellow|In passive feedback cooling, this counteraction is done autonomously]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=4&selection=431,55,431,61&color=red|cavity]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=4&selection=544,0,545,36&color=note|parametric modulation]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=5&selection=7,0,52,2&color=note|FIG. 3. Position power spectral densities of a levitated nanoparticle measured under parametric feedback cooling. The different spectra were recorded under different pressures (8.8, 6.6 × 10−4, 1.1 × 10−5, 2 × 10−8 mBar). The center-ofmass temperatures are derived from the integrated PSDs and yield the values Tcm = 295 K, 1.28 K, 14.2 mK, and 450 μK. The latter corresponds to a mean occupation of ¯n = 65]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=5&selection=96,2,107,29&color=yellow|Parametric feedback cooling has the benefit that the motions in x, y, and z can be cooled simultaneously.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=5&selection=118,2,124,22&color=important|However, this benefit comes at the price of less efficient cooling compared with cold damping. Furthermore, parametric feedback generates a non-thermal state,18 as discussed in Sec. V B.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=5&selection=125,0,126,23&color=note|In practice, parametric feedback and cold damping are often applied simultaneously.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=5&selection=137,60,144,1&color=important|The integrated areas under the Lorentzian curves in Fig. 3 correspond to the particle’s mean-square displacement and, hence, to its steady-state energy, which we express by a center-of-mass temperature, Tcm.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=6&selection=426,51,439,41&color=yellow|For ¯E(∞) <̵ hΩ0, the probability that the oscillator occupies the quantum ground state of motion is larger than 50%]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=6&selection=489,0,492,1&color=yellow|The accuracy with which the particle is being measured (and controlled) depends on laser power ¯P.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=6&selection=508,1,513,6&color=red|measurement backaction; that is, if we intend to measure the position of an object by a laser beam, then we inevitably generate a perturbation.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=6&selection=513,7,516,3&color=yellow|The higher the laser power ¯P, the larger the perturbation will be.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=6&selection=519,0,520,1&color=red|standard quantum limit.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=6&selection=781,18,786,1&color=yellow|Imprecision noise Sx x]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=6&selection=787,20,794,1&color=yellow|ackaction noise SF x ,]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=7&selection=25,2,30,1&color=yellow|The minimum is achieved when the two terms contribute equally, a condition called the standard quantum limit (SQL).]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=7&selection=57,26,57,44&color=red|Heisenberg limit.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=7&selection=88,0,90,5&color=red|nonlinear terms]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=7&selection=112,0,112,21&color=red|parametric modulation]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=7&selection=223,2,225,19&color=note|Referring to Fig. 2, this is accomplished by opening the feedback loop and driving the modulator directly with a function generator.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=7&selection=314,52,322,45&color=note|quality factor of Q = 107, limited by the damping of the residual gas]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=7&selection=326,8,339,1&color=yellow|he quality factor can be increased by lowering the gas pressure to a level where the friction becomes dominated by radiation damping (∼ Pscatt/mc2)]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=7&selection=343,4,353,1&color=important|Close-up of the boxed region near Ωmod ∼ 2Ω0.]] (TOP MID OF FIG 5.)
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=7&selection=394,0,413,15&color=important|Sx (Ω) for Ωmod = 2Ω0 overlaid with a Lorentzian fit.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=8&selection=9,4,18,24&color=important|Close-up of the boxed region near Ωmod ∼ Ω0]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=8&selection=48,0,88,9&color=important|Parametric amplification can be understood as resonant energy transfer from the lower modulation sideband Ωmod − Ω0 (diagonal dashed line) to the natural mode Ω0 (vertical dashed line), that is, when the condition Ωmod − Ω0 = Ω0 is satisfied. Under this condition, both the modulation sideband and the natural mode disappear, and a new mode at Ωmod/2 appears]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=8&selection=101,7,101,28&color=red|Duffing nonlinearity]]

![[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=8&rect=387,664,476,681&color=note|PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf > page=8&rect=387,664,476,681&color=note]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=9&selection=7,18,9,1&color=red|Kullback–Leibler divergence D]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=9&selection=26,59,28,13&color=note|levitated nanoparticle under the influence of zero-point and thermal fluctuations.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=9&selection=28,35,29,48&color=important|influence of feedback on the steady-state energy and phase-space distribution]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=9&selection=29,48,34,6&color=red|. Parametric modulation gives rise to amplification and, in combination with trap nonlinearities, to instabilities and switching. The phase of parametric modulation relative to the particle’s oscillation can be controlled via a feedback loop and exploited for cooling the motion of the particle.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=9&selection=34,7,36,37&color=yellow|We have discussed the tradeoff between measurement imprecision and backaction and shown that there is a best compromise, the so-called standard quantum limit.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=9&selection=38,31,40,11&color=note|The platform can be extended to multiple particles to study many-body interactions and synchronization mechanisms.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=9&selection=44,0,80,1&color=note|We use an experimental setup and parameters that are largely identical to Ref. 4. We use a strongly focused laser beam (wavelength λ = 1064 nm, power P0 = 70 mW, and numerical aperture NA = 0.9) at ambient temperature and gas pressure to trap a fused silica particle with radius on the order of R ≈ 50 nm. We then evacuate the vacuum chamber and stabilize the particle’s motion using parametric feedback. For small oscillation amplitudes, the motion along the three principal axes is decoupled and can be described by three independent harmonic oscillators with different oscillation frequencies, Ω0.]]
[[../assets/PDF_Gieseler_2026_HeatingCoolingLevitatedNP.pdf#page=10&selection=7,0,14,6&color=yellow|20L. Magrini, P. Rosenzweig, C. Bach, A. Deutschmann-Olek, S. G. Hofer, S. Hong, N. Kiesel, A. Kugi, and M. Aspelmeyer, “Real-time optimal quantum control of mechanical motion at room temperature,” Nature 595, 373–377 (2021)]]

