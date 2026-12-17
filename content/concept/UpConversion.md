---
type: concept
aliases:
  - UpConversion
  - Upconversion
  - UCNP
  - UCNPs
tags:
  - material/ucnp
  - physics/photoluminescence
status: done
share: "true"
---
### Simple Definition

**Photon Upconversion (UC)** is a non-linear optical process where a material absorbs two or more low-energy photons (usually NIR) and sequentially combines their energy to emit a single higher-energy photon (V-UV).

Colloquially, it is "adding photons together".

NanoParticles engineered to perform this are called **Upconverting Nanoparticles (UCNPs)**.
### Mathematical/Physics Explanation

Unlike standard [[./Stokes & Anti-Stokes scattering|Anti-Stokes]] Scattering (which relies on destroying a single thermal phonon to gain a tiny energy boost) or Two-Photon Absorption (which requires ultra-powerful pulsed lasers to hit virtual states at the same time), UCNPs use real, long-lived intermediate energy states.

A standard UCNP consists of an inert crystal host matrix (_e.g., $NaYF_4$_) doped with two types of Lanthanides ions:

- **The Sensitizer (e.g., $Yb^{3+}$ - Ytterbium):** Acts as the antenna. It has a massive absorption cross-section for $980\text{ nm}$ continuous-wave (CW) lasers.

- **The Activator (e.g., $Er^{3+}$ - Erbium):** Acts as the emitter. It has a "ladder" of real energy states.

###### The Process (Energy Transfer Upconversion - ETU)
1. Two nearby Sensitizer ions each absorb a $980 nm$ photon.
2. Because the states are long-lived (milliseconds), they hold the energy and transfer it non-radiatively to a neighboring Activator ion.
3. The Activator ion gets "kicked" up two rungs of its energy ladder.
4. The  Activator decays back to the ground state, releasing a single high-energy visible photon (e.g., Green $500nm$).

![[../assets/Pasted image 20260709160352.png|589]]

_Scheme of the mechanisms for upconversion._
### Utility
**Background-Free Detection :** Because illumination is performed with invisible IR light while the particle emits brightly in the visible spectrum, there is absolutely zero background laser scattering . This allows a $50 nm$ particle to be tracked easily with a standard camera.

**UpConversion, Polarizability & Trapping** : The trapping of the particle is achieved through Elastic Scattering ([[./Light-Matter Interactions (Optomechanics)|Rayleigh Scattering]]) of the 980 nm CW laser. 
Despite the $\text{NaYF}_4$ host crystal having a low refractive index contrast with water, the lanthanide dopants create a strong ion-resonance effect. 
This resonance massively enhances the particle's polarizability, yielding a highly stiff trap of **0.086 pN/µm/mW for a 23.3 nm** radius particle (Trap Stiffness).
Because the particles are smaller than 50 nm, they sit firmly in the Rayleigh regime ($r \ll \lambda$), meaning the gradient force easily overpowers the scattering force. 


**Internal Thermometry :** The activator ion ($Er^{3+}$) emits lights in two distinct green bands (e.g., $525\text{ nm}$ and $545\text{ nm}$). The ratio of intensity between these two bands is strictly governed by a Boltzmann distribution. By measuring this ratio with a spectrometer, the UCNP acts an internal nano-thermometer.

### The Thermodynamic Trap
This is a critical consideration for experimental design and theoretical simulations.

- **The [[./Quantum Yield (QY)|Quantum Yield (QY)]] Problem:** The efficiency of upconversion in nanoparticles is notoriously low—typically around **$1\%$ to $5\%$**.
- **The Volume Scaling:** The total absorbed power scales with the volume of the particle ($r^3$). If a large micro-particle is used to obtain a better signal, the heat generated inside the core increases exponentially.
- **Exothermic Heat Dump**: To emit a single $2.30 eV$ visible photon, the particle must absorb two $980 nm$ photons ($2.53 eV$ total). The $+0.23 eV$ energy defect, combined with the **$99\%$** of photon pairs that fail to emit radiatively, means nearly all absorbed light is dumped into the lattice as **heat**.
- **The Vacuum Limit:** In a liquid environment, the surrounding medium conducts this massive heat away safely. In a high vacuum, thermal conduction is zero. The 99% of energy dumped as phonons causes the UCNP's internal temperature to skyrocket until it melts or escapes the trap.

### To read on the subject 
###### UCNPs Trapping 
[[Upconversion particle-based optical tweezers for sensing applications|Upconversion particle-based optical tweezers for sensing applications]]

###### UCNPs mechanism in detail
[[Quantum Yields, Surface Quenching, and Passivation Efficiency for Ultrasmall Core/Shell upconverting Nanoparticles|Quantum Yields, Surface Quenching, and Passivation Efficiency for Ultrasmall Core/Shell upconverting Nanoparticles]]

######  Internal heating VS Radiative Emission in UCNPs
[[Balancing power density based quantum yield characterization of upconverting nanoparticles for arbitrary excitation intensities|Balancing power density based quantum yield characterization of upconverting nanoparticles for arbitrary excitation intensities]]

**Links :**  https://en.wikipedia.org/wiki/Photon_upconversion
https://en.wikipedia.org/wiki/Upconverting_nanoparticles
https://pubs.acs.org/doi/10.1021/acsami.2c12370
https://pubs.rsc.org/bm/article/12/18/4650/837963/Lanthanide-doped-upconversion-nanoparticles-as?silentauthchecked=true