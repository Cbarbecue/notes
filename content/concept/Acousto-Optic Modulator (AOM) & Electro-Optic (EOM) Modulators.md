---
type: concept
aliases:
  - AOM
  - EOM
  - Acousto-Optic Modulator
  - Electro-Optic Modulator
tags:
  - physics/optomechanics
  - setup/feedback-control
status: done
share: "true"
---
## Simple Definition
**AOM**s and **EOM**s are the two primary hardware devices used in optics to **actively manipulate a laser beam**.
While both can be used to modulate the intensity of light, they rely on entirely different physical mechanisms (_sound waves vs. electric fields_) and are chosen for different specific tasks, such as frequency shifting or ultra-fast phase modulation.
## AOM
![[../assets/Pasted image 20260817135010.png|386]]
_AOM deflecting a laser beam into a first-order diffracted mode._
##### Physical Mechanism
An AOM controls the power, frequency, or spatial direction of a laser beam using **sound waves**.
A piezoelectric transducer attached to a crystal (like quartz or Tellurium Dioxide) generates a radio-frequency (RF) acoustic wave.
As this sound wave travels through the crystal, it creates alternating regions of compression and expansion. This periodically alters the refractive index of the crystal, creating a moving physical diffraction grating (**the photoelastic effect**).

###### Math (Frequency shift)
When the laser beam passes through this moving acoustic grating, the diffracted light undergoes a Doppler shift. The output optical frequency ($\omega_{out}$) is strictly shifted by the exact frequency of the applied acoustic wave ($\Omega_{RF}$).
$$\omega_{out} = \omega_{in} \pm \Omega_{RF}$$
###### Use case
Because an AOM physically shifts the frequency of the light (typically by tens of MHz), it is the standard device used to generate the frequency-shifted Local Oscillator in **[[./Homodyne & Heterodyne Detection|Heterodyne Detection]]** setups. It is also widely used as a fast "on/off" switch for [[./Optical Tweezer|Optical Tweezers]].
## EOM
![[../assets/Pasted image 20260817134723.png|Pasted image 20260817134723.png]]
_EOM inducing a phase shift via an applied transverse voltage._
##### Physical Mechanism
An EOM alters the phase, polarization, or amplitude of a light beam using a strong electric field. It relies on the **Pockels effect**, where applying a voltage across a **nonlinear crystal** (_like Lithium Niobate_) instantaneously changes its refractive index. Unlike the AOM, there are no moving acoustic waves; the modification is **purely electrical**, meaning the light passes straight through without being spatially deflected.

###### Math (Phase shift)
The phase shift ($\Delta \phi$) imparted on the laser beam is directly and linearly proportional to the applied voltage ($V$). The critical metric of an EOM is its half-wave voltage ($V_\pi$), which is the exact voltage required to induce a full $\pi$ phase shift (a complete half-wavelength delay).
$$\Delta \phi = \pi \frac{V}{V_\pi}$$
###### Use case
Because the **Pockels effect** is practically instantaneous, EOMs are vastly faster than AOMs. They are the absolute standard for **fast active feedback loops** (like ground-state cooling Review - Magrini_2021_FirstOptimalQuantumControl). By placing an EOM between two crossed polarizers, the phase shift can be converted into an ultra-fast intensity modulation to continuously tweak the trapping laser power.

