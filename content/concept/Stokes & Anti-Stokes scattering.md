---
type: concept
aliases:
  - Stokes
  - Anti-Stokes
  - Stokes Shift
tags:
  - physics/photoluminescence
  - physics/laser-cooling
status: done
share: "true"
---
## Simple Definition

Stokes and Anti-Stokes scattering (specifically in the context of Raman scattering or photoluminescence) are inelastic optical processes where a photon interacts with a material and changes its energy.
![[../assets/Pasted image 20260704171213.png|385]]

**Stokes Shift :** The emitted photon has _less_ energy (_longer wavelength, red-shifted_) than the absorbed photon. The material absorbs the energy difference as heat.

**Anti-Stokes Shift :** The emitted photon has _more_ energy (_shorter wavelength, blue-shifted_) than the absorbed photon. The material provides the energy difference, thereby cooling down.
![[../assets/Pasted image 20260704171132.png|531]]
### The Physical Mechanism

When monochromatic light (e.g., a laser at frequency $\nu_L$) strikes a molecule or a crystal lattice, the vast majority of the photons scatter elastically (**Rayleigh Scattering**), meaning they bounce off with the exact same energy ($\nu_{scatterd}=\nu_L$).

However, a tiny fraction of photons scatter _inelastically_, exchanging energy with the vibrational states (phonons) of the material.

**Stokes Scattering => Heating**

**Anti-Stokes Scattering => Cooling**

### Sideband Asymmetry & Quantum Thermometry
A crucial application of these processes in levitodynamics is measuring the absolute temperature of a levitated NP.
The occurrence of these two scattering events is governed by statistical thermodynamics:
- The rate of **Stokes scattering** is proportional to $\langle n \rangle + 1$ 
- The rate of **Anti-Stokes scattering** is proportional strictly to $\langle n \rangle$ (because a phonon must exist to be absorbed).

(where $\langle n \rangle$ is the average number of phonons, or the thermal occupation).

At high temperatures (classical regime), there is abundant thermal energy, so $\langle n \rangle$ is very large. Therefore, the probability of both events is roughly equal ($\langle n \rangle \approx \langle n \rangle + 1$)). The optical spectrum shows symmetric Stokes and Anti-Stokes peaks.

However, as the system approaches the **Quantum ground state** ($T \rightarrow 0 K$ ), the phonon occupation number $\langle n \rangle$ approaches 0.
- The anti-Stokes peak systematically disappears because there are no more phonons left to absorb.
- Measuring the ratio of the Anti-Stokes intensity to the Stokes intensity provides an absolute, calibration-free measurement of the particle's quantum temperature. (Method used in Review - Magrini_2021_FirstOptimalQuantumControl).

### Relevance to [[./Optical Levitation|Levitodynamics]]
Understanding the balance between Stokes & Anti-Stokes processes is fundamental when engineering optical traps in a vacuum:

**Heating Problem (Stokes dominance) :** In standard silica NPs or NDs, continuous laser illumination causes multi-phonon absorption and Stokes shifts. In a vacuum, where gas collisions cannot carry this heat away, this inelastic scattering leads to catastrophic internal heating.

**Optical Cooling (Anti-Stokes applications) :** In specific materials (like Yb:YLF crystals), it is theoretically possible to tune a laser such that it exclusively triggers Anti-Stokes emissions. By constantly annihilating phonons to emit blue-shifted light, the particle acts as a solid-state refrigerator.


**[WARNING]** Do not confuse this specific 1-photon cooling mechanism with multi-photon Upconverting Nanoparticles ([[./UpConversion|UCNPs]]) used for visible imaging, which are strictly exothermic and heat the trap.