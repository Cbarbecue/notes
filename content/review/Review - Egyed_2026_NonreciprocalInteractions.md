---
type: review
date_reviewed: 2026-07-05
source: "[[Egyed_2026_NonreciprocalInteractions|@Egyed2026]]"
status: done
tags:
  - setup/levitation
  - setup/optical-tweezer
  - physics/nonreciprocal
aliases:
  - "@Egyed2026Review"
doi: 10.48550/arXiv.2605.13694
share: "true"
---
# Review : Engineering of nonreciprocal interactions

> *Figures adapted from Egyed et al., arXiv (2026), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
## TakeAway

This paper presents the first experimental realization of programmable, Floquet-driven Nonreciprocal Forces interactions between two [[../concept/Optical Tweezer|Optically Levitated]] nanoparticles. By introducing a slight optical frequency detuning ($\Delta\omega$) between two [[../concept/Optical Tweezer|Optically Levitated]], the scattered light interference becomes time-modulated.

Depending on the interparticle distance and this detuning, the researchers can dynamically tune the system to act as a reciprocal beamsplitter, a two-mode squeezer, or uniquely, an **anti-reciprocal** system where one particle acts as a "negative-mass" oscillator. This physically realizes the non-Hermitian dynamics required for the thermodynamic nano-refrigerators described in theoretical models (like Loos_2022_NonReciprocalRefrigerators).
## Set-up & Physics
###### Optical Binding & Floquet Modulation
When two polarizable nanoparticles are trapped near each other, the light scattered by particle 1 travels a distance $d$ and interferes with the trapping field of particle 2, creating a coupling force (**Optical Binding**).

However, instead of using identical lasers, the authors drive the tweezers with slightly different optical frequencies ($\omega$ and $\omega+\Delta\omega$). This creates a time-dependent, phase-modulated (**Floquet**) optical force oscillating at $\Delta\omega$. 
![[../assets/Pasted image 20260706132048.png|516]]
_**Time-dependant light-induced dipolar interactions** (Fig. 1 in the paper)._

###### Reciprocal & Anti-Reciprocal (Distance Factor)
The nature of the interaction ($g_{12}$ and $g_{21}$) is strictly dictated by the traveling phase of the light $kd$  _(where $k$ is the wavenumber and $d$ the distance)_:

**Reciprocal interaction ($kd=n\pi$) :** The forces are equal ($g_{12}=g_{21}$). 
The system behaves normally.
**Anti-Reciprocal interaction ($kd=(2n+1)\frac{\pi}{2}$) :** The forces are opposite ($g_{12}=-g_{21}$). 
This breaks Newton's third law and effectively couples a standard positive-mass oscillator to a "negative-mass" oscillator. We created a Nonreciprocal Interaction.

_This is shown in the figure above b)._
###### Quantum optics Operations (Experimental Proof)
By tuning the optical detuning ($\Delta\omega$) to match specific combinations of the mechanical frequencies($\Omega_1 \approx 27 \text{ kHz}, \Omega_2 \approx 33 \text{ kHz}$), they selectively activate different quantum operations. The nature of these operations is proven both in the frequency domain (Figure 2) and the time/phase-space domain (Figure 3.)

![[../assets/Pasted image 20260706134907.png|497]]
_Figure 2 - Spectograms of single- and two-mode operations._

![[../assets/Pasted image 20260706140548.png|504]]
_Figure 3 - Programmable two-mode operations for reciprocal and anti-reciprocal interactions._

**Beamsplitter ($\Delta\omega \approx \Omega_2 - \Omega_1$) :** Induces a coherent energy exchange between the particles (like Rabi oscillations).
This operation links the two particles so they can coherently trade energy back and forth.

In the frequency domain (Fig. 2a & 2d), we can see that when the interaction is active, the spectogram shows an **Avoided Crossing**. As the optical detuning approaches resonance, the two mechanical frequencies "repel" each other rather than overlapping, which is the classic signature of strong coherent coupling.
In the Time Domain (Fig 3a), to prove the energy exchange, they cooled one particle (lowering its variance) and left the other "hot". When the interaction is switched on at $t=0$, we clearly see the variances oscillating out-of-phase: the hot particles cools down while the cold particle heats up, swapping energy like a pendulum.

**Two-Mode Squeezing ($\Delta\omega \approx \Omega_1 + \Omega_2$):** Creates correlated motion (squashing of thermal noise).
This operation parametrically amplifies the system, creating correlated motion and squashing thermal noise.
In the frequency domain (fig 2b & 2c), we can see that the spectrogram show **Mode Degeneracy**. The two distinct frequencies merge into a single unstable band where oscillation amplitudes increase drastically (bright colors).
In Phase-Space (fig 3b): By looking at the position ($\tilde{z}$) and momentum ($\tilde{p}$) correlations reveals the true nature of the coupling.For standard reciprocal interaction (top), positions are correlated but momenta are anti-correlated. However, for anti-reciprocal interaction (bottom), **both positions and momenta are correlated**—a unique signature proving that one particle is acting as a "negative-mass" oscillator.

## Limits / Constraints
**Thermal Noise Blurring :** The experiment was conducted at a relatively **high pressure** ($1.2 mbar$), leading to an high damping rate (). This intense thermal fluctuation blurs the transitions into the Parity-Time (PT) symettry-broken regime.

**Amplification Instability :** To observe squeezing & correlated motion without the system spiraling out of control, the coupling rate $g$ must be kept strictly lower than the damping rate $\gamma$. 

**Extreme Distance Sensitivity :** The entire physics of the system switches from reciprocal to anti-reciprocal by moving the traps by just $\lambda/4$. This requires extreme physical stability of the AODs of the tweezers generating the traps.
## Implementation Idea / Simulation

**The "Physical Demon" Simulation :** In the Loos (2022) paper, we thought we needed to code an external feedback loop to act as the thermodynamic "Demon". This paper proves the Demon can be _optical_. I can try to model a passive nonreciprocal heat pumping by using the ($S3$) and ($S4$) equations of the analytical Optical Binding that link with the coupling rate $g$ . It can be inserted into the [[../concept/Langevin Model|Langevin Equations]] of Loos_2022_NonReciprocalRefrigerators paper to do the simulation.

**Vacuum Cooling via Anti-Reciprocal Squeezing :** Since anti-reciprocal coupling acts as a negative-mass oscillator, I can simulate if setting the interparticle distance to $kd=(2n+1)\frac{\pi}{2}$ creates a strong enough thermodynamic sink to suck the laser-induced heat out of the primary particle when placed in high-vacuum.