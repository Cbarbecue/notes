---
type: concept
aliases:
  - Rayleigh Scattering
  - Raman Scattering
  - Brillouin Scattering
  - Scattering
  - Absorption
  - Emission
  - Photoluminescence
  - Photoluminescent
  - Elastic-Scattered
tags:
  - physics/optomechanics
  - physics/photoluminescence
status: done
share: "true"
---
# Light-Matter Interactions (Optomechanics)

## Simple Definition
In the context of [[./Optical Tweezer|Optical Tweezer]] and [[./Optical Levitation|Levitodynamics]], it is crucial to differentiate between the light that "pushes" the particle, the light that "heats" it, and the light that "provides information".

These interactions fall into three distinct physical categories.

### Elastic Scattering (Rayleigh Scattering (or Mie Scattering))
The photon interacts with the particle's electron cloud and bounces off **without losing or gaining energy**.

The wavelength of the photon remains the same.

_This is the process responsible for the optical trapping forces (Gradient and Scattering forces). It is also the light collected by standard interferometers or QPDs to track the particle's position ([[./Homodyne & Heterodyne Detection|Homodyne Detection]])._

### Inelastic Scattering (Raman / Brillouin Scattering)
The photon interacts with the mechanical vibrations of the crystal lattice (**phonons**).

The wavelength of the photon change :
- If the photon gives energy to the crystal (Stokes & Anti-Stokes scattering) => It is **Red-Shifted** (heats the particle).
- If the photon steals energy from the crystal (Stokes & Anti-Stokes scattering) => It is **Blue-Shifted** (Cools the particle).

_It is a vary rare event, but measuring the ratio between the Stokes and Anti-Stokes sidebands allows for absolute quantum thermometry (as seen in Magrini_2021_FirstOptimalQuantumControl)_.

### Photoluminescence (Absorption & Emission)
The incoming photon is completely absorbed, transferring its energy to an electron, which jumps to a real excited state. When the electron relaxes, it creates and emits a brand-new photon.

The energy balance is strictly dictated by the real energy levels of the atom/ion.

_It allows other internal/external parameters to be read and is an important characteristics of many NPs._


#### Links / References :

https://www.rp-photonics.com/scattering.html
