---
type: review
date_reviewed: 2026-08-05
source: "[[Guo_2026_OpticalLevitationUCNPCooling|@Guo2026]]"
status: done
tags:
  - material/ucnp
  - setup/vacuum
  - setup/optical-tweezer
  - physics/laser-cooling
aliases:
  - "@Guo2026Review"
doi: 10.1038/s42005-026-02541-7
share: "true"
---
# Review : Laser cooling of ytterbium-erbium Co-doped nanoparticle with optical tweezers in vacuum

> *Figures adapted from Guo et al., Commun. Phys. (2026), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
## The Takeaway
This paper demonstrates the effective cooling of levitated $Yb^{3+}-Er^{3+}$ co-doped rare-earth nanoparticle ($NaYF_4$) in vacuum (basically some [[../concept/UpConversion|UCNPs]] but used in a different regime/ratio).

It proves that by using a co-doped system, energy transfer between the two distinct ions creates new cooling channels and heavily enhances [[../concept/Anti-Stokes Fluorescence|Anti-Stokes Fluorescence]], vastly outperforming standard singly doped particles.

Crucially, this specific system acts as a natural thermostat that can drop internal temperatures from $500K$ down to room temperature without going further offering highly stable and safe trapping environment for sensitive bio-target..  
## Set-up / Physics

The experiments utilizes a dual-laser [[../concept/Optical Tweezer|Optical Tweezer]] setup situated inside a vacuum chamber.

A $1030nm$ laser tightly focused through a high numerical aperture objective ($NA=0.95$) serves as the primary optical trap. 
Simultaneously, a separate $1064nm$ laser is employed specifically to rigger the [[../concept/Anti-Stokes Fluorescence|Anti-Stokes Cooling]] cycle.

![[../assets/Pasted image 20260805140202.png|Pasted image 20260805140202.png]]
_Illustration of the levitated nanoparticles._

The physical mechanism relies on highly efficient energy transfer. 
1. The $1064nm$ laser excites the $Yb^{3+}$ ions, which then thermalize by absorbing lattice phonons. 
2. Because their energy level structure are closely matched, this absorbed thermal energy transfer efficiently to the higher energy levels of the neighboring $Er^{3+}$ ions. 
3. The $Er^{3+}$ ions subsequently decay back to their ground state, emitting blue-shifted anti-Stokes photons that carry the extracted thermal energy away from the crystal lattice.

![[../assets/Pasted image 20260811101808.png|Pasted image 20260811101808.png]]
_Energy levels of the co-doped system used for laser cooling._

## Methodology (Thermometry)
To continuously measure the absolute internal temperature of the nanoparticles, the research team utilized the **Ratiometric Thermometry** (LIR) method. 
They analyzed the thermally coupled ${}^2H_{11/2}$ and ${}^4S_{3/2}$ of the $Er^{3+}$ ions, which emit photons in the 515-535 nm and 535-545 nm spectral bands when transitioning back to the ground state.

Because these 2 coupled levels rapidly reach a Boltzmann distribution equilibrium via ultrafast thermalization, the ratio of their integrated emission intensities perfectly correlates with the particle's absolute internal temperature.
To ensure maximum accuracy, a crosss-verification using the $Yb^{3+}$ emission spectrum was performed, confirming the extreme precision of this non-invasive spectral measurement technique.

![[../assets/Pasted image 20260811102143.png|482]]
_Normalized luminescence spectra of the co-doped NPs with and without the cooling laser._

_Note : LIR method is quasi-equivalent to **Differential Luminescence Thermometry** (DLT) in Pant_2020_LaserRefrigerationMonoDopedCrystal and **Fluorescence Thermometry** in Rahman_2017_LevitatedMonoDopedCrystal._
## Key Results & Optimal Parameters
The cooling performance heavily depends on three factors:
- **Initial Temperature :**  
  ![[../assets/Pasted image 20260811102434.png|389]]
  _Laser cooling at different initial temperatures._

- **Surrounding gas pressure :**
  ![[../assets/Pasted image 20260811102446.png|437]]
  _Temperatures of the levitated NPs under different pressures measured with and without the cooling laser excitation._

- **Specific doping concentration of the co-doped NPs :**
  ![[../assets/Pasted image 20260811102459.png|451]]
  _Different cooling effect between different ratio of co-doping : $10\% \ Yb^{3+}$ and $\ X\% \ Er^{3+}$ (X = 0, 0.05, 2 and 5)_

The optimal particle architecture was found to be a $NaYF_4$ crystal co-doped with 10% $Yb^{3+}$ and exactly 2% $Er^{3+}$. Under these ideal conditions with the $1064nm$ cooling laser operating as its optimum $40mW$, the particle's temperature dropped by over $120K$. 

At ambient atmospheric pressure,  thermalization via gas collisions completely overwhelms the cooling effect, dictating the vacuum conditions are required to observe significant temperature drop (they got down to $7 mbar$).

## Limits / Constraints
The systems suffers from a strict power-balance limitation. Indeed, pumping the $1064 nm$ cooling laser beyond $40 mW$ drastically degrades the cooling effect (_cf. Initial Temperature Fig._). This occurs because excessive laser powers triggers [[../concept/UpConversion|UpConversion]] and amplifies background parasitic absorption from host matric impurities.

Additionally, the $Er^{3+}$ doping concentration must be perfectly balanced. Otherwise, it leads to a phenomenon called the **concentration quenching** (_An excess of $Er^{3+}$ ions promotes cross-relaxation, it converts the trapped excitation energy directly back into heat rather than emitting it as a cooling photon_).

