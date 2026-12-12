---
type: concept
aliases:
  - Optical Trap
  - Tweezers
  - Tweezer
  - Optical Tweezers
  - Trapping Laser
tags:
  - setup/optical-tweezer
  - physics/optomechanics
status: draft
share: "true"
---
# Optical Tweezer

**Links :** https://en.wikipedia.org/wiki/Optical_tweezers 
https://www.lumicks.com/documentation/optical-tweezers#
[Youtube - Trapping Particles In a Beam of Light—The Optical Tweezers Experiment](https://www.youtube.com/watch?v=y-Tp5oswnNA)

## Simple Definition

Scientific instruments that use a highly focused laser beam to hold/move microscopic objects. It creates an optical potential well where the particle is trapped in 3D space.

If the object is held in air or vacuum without any other support, it is called [[./Optical Levitation|Optical Levitation]].
## Mathematical/Physics Explanation
The physics of the trap depends entirely on the size of the particle ($r$) compared to the trapping laser wavelength ($\lambda$).

#### The Mie Regime ($r \gg \lambda$)
When the particle is much larger than the wavelength (e.g., standard micro-beads), the optics is explained using **Ray Optics**.

- Light carries momentum. As rays pass through a dielectric bead with a higher refraction index than the medium, they are refracted.
- According to Newton’s Third Law, the change in photon momentum imparts an equal and opposite force on the bead.
- Due to the Gaussian intensity profile of the laser, more photons are refracted from the center of the beam than the edges, resulting in a net restoring force pulling the bead towards the focal point.

![[../assets/Pasted image 20260704174309.png|401]]

Fig. 1: _Re-direction of a light path and change of momentum as it passes through a microsphere or “bead” with high index of refraction related to the medium (left). Momentum of equal and opposite force is transferred from the photons to the bead according to Newton’s Law of energy conservation (right)._

![[../assets/Pasted image 20260704174337.png|419]]
Fig. 2: _Two light paths passing through a dielectric micron sized bead. Due to the light gradient, the path originating from the center of the beam carries more photons than the light path commencing from the outlines of the beam, resulting to a larger force pulling the bead towards the focal point._

#### The Rayleigh Regime ($r \ll \lambda$)
When the particle is much smaller than the wavelength, ray optics fail. The particle must be treated as a point dipole in an electromagnetic field. The total optical force is the sum of two components:

1. **The Scattering Force:** Pushes the particle in the direction of Laser propagation. It is proportional to the light intensity.
2. **The Gradient Force:** Pulls the particle towards the region of highest light intensity (Focal Point). $F_{grad} = \frac{2\pi n_m \alpha}{c} \nabla I$ *(where $n_m$ is the medium refractive index, $c$ is the speed of light, and $\alpha$ is the polarizability of the particle).*

For a stable 3D trap, the axial gradient force pulling the particle back must overcome the scattering force pushing it away.

![[../assets/Pasted image 20260820155327.png|470]]
_Fig 3: Schematic diagram of a trapped nanoparticle in the Rayleigh Regime. Purple arrows represent the forces acting on the particle._
## Trap Stiffness ($k$)
For small displacements, the optical trap acts as a simple harmonic oscillator. The restoring force is linear $F = -k x$, where $k$ is the trap stiffness.
$$k = \frac{k_B T}{\sigma^2}$$
_Where $\sigma^2$ is the variance of the particle's position due to Brownian Motion. _

It is to note that $k$ scales linearly with the laser power $P$, and heavily depends on the refractive index contrast $m = n_p / n_m$.
