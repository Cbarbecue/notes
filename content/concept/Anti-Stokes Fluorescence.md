---
type: concept
aliases:
  - Anti-Stokes Cooling
tags:
  - physics/laser-cooling
  - physics/photoluminescence
status: done
share: "true"
---
## Simple Definition
**Anti-Stokes Fluorescence** is a 1-photon [[./Light-Matter Interactions (Optomechanics)|Photoluminescence]] process where a material absorbs a low-energy photon, "steals" thermal energy (phonons) from its own crystal lattice to reach a higher energy state, and then emits a higher-energy photon.

Because the emitted photon carries away more energy than the laser put in, the material **loses heat**.

The particles acts as a **solid-state refrigerator**.
![[../assets/Pasted image 20260720113158.png|Pasted image 20260720113158.png]]
_Scheme of the Anti-Stokes Fluorescence Cooling_
## Physical Mechanism / Theoretical 
For this to work, the trapping/excitation laser must be **precisely tuned** to the "red tail" (long wavelength side) of the material's absorption band (for $Yb^{3+}$ : $1020nm$ or $1031nm$).

1. **Absorption:** The ion absorbs a low-energy laser photon ($E_{in}$).
   
2. **Thermalization (The Cooling Step):** The electron is now in the lower edge of the excited state manifold. To reach thermal equilibrium within this upper state, it rapidly absorbs a phonon (vibrational heat) from the crystal lattice ($E_{phonon} \approx k_B T$).
   
3. **Emission:** The electron decays back to the ground state, emitting a blue-shifted, higher-energy photon ($E_{out}$).

This process is strictly **Endothermic**.

This process does requires mono-doped crystals with very high purity and a near-perfect [[./Quantum Yield (QY)|Quantum Yield (QY)]] ($99\%$). A standard example is 10% $Yb^{3+}$:YLF (_Lithium Yttriym Fluorides ($LiYF_4$) doped with ytterbium trivalent ion ($Yb^{3+}$))_. 

If there are impurities, or if the QY drops, non-radiative relaxation (heating) will immediately overpower the cooling effect.
## Utility & Applications

In [[ultra-high vacuum|ultra-high vacuum]], standard nanoparticles (Silica, Nanodiamonds) overheat and melt because there is no gas to conduct away the laser heat from absoprtion. By levitating a mono-doped crystal (_made for Anti-Stokes Fluorescence_), the trapping laser itself acts as a cryostat, actively pumping heat out of the particle via fluorescence and allowing it to survive in ultra-high vacuum without external cryogenic cooling (Review - Rahman_2017_LevitatedMonoDopedCrystal).

## Links & References

- [Laser Cooling of Solids - USNA](https://www.usna.edu/Users/physics/mungan/Publications/Pub-Laser-Cooling.php)
- [Implementation of Laser-Induced Anti-Stokes Fluorescence Power Cooling of Ytterbium-Doped Silica Glass](https://pubs.acs.org/doi/10.1021/acsomega.1c00116#)
- [Laser cooling in solids: advances and prospects](https://iopscience.iop.org/article/10.1088/0034-4885/79/9/096401/meta)