---
type: concept
aliases:
  - LQG
  - Linear Quadratic Gaussian
tags:
  - setup/feedback-control
status: done
share: "true"
---
# Linear Quadratic Gaussian Control

### Simple Definition

**Linear Quadratic Gaussian** (LQG) control is one of the most fundamental optimal control algorithms in engineering. It is designed to optimally control a dynamic system that is subjected to random disturbances (_Gaussian process noise_) and whose sensor provide incomplete, noisy data (_Gaussian measurement noise_).

It is simply simply the combination of two independent mathematical tools: a Kalman Filter to estimate what the system is doing, and a **Linear Quadratic Regulator (LQR)** to decide what to do about it.
### Core Concept: Separation Principle
The LQG heavily relies on a mathematical theorem known as the **Separation Principle**. This principle proves that for linear systems with Gaussian noise, you do not need to design a complex, tangled algorithm that handles both noise and control simultaneously. Instead, you can design the estimator and the controller completely independently of each other.
- The Kalman filter computes the optimal estimate of the system's state.
- The LQR calculates the optimal control feedback _assuming the Kalman filter's estimate is 100% true_.

#### The Two Components
###### The Estimator : The Kalman Filter (KF)
Since you cannot perfectly measure every state of the system, the KF fuses the noisy sensor data with the system's physical equations of motion to output a clean, optimal state estimate ($\hat{x}$).

###### The Controller : The Linear Quadratic Regulator (LQR)
The LQR takes the clean estimate ($\hat{x}$) and calculates a feedback control input ($u$) that minimizes a specific **Cost Function**. It balances two competing desires: keeping the system perfectly as its target (which requires huge energy) versus using a little energy as possible (which allows the system to drift).

### Mathematical Framework
For a system defined by the state-space equations :
$\dot{x} = Ax + Bu + w$
$z = Cx + v$
(_Where $w$ is process noise and $x$ is measurement noise._)

The LQR aims to minimize the infinite-horizon **Quadratic Cost Function ($J$)**:
$$ J = \lim_{T \to \infty} \mathbb{E} \left( \frac{1}{T} \int_{0}^{T} (\hat{x}^T Q \hat{x} + u^T R u) dt \right) $$
Where :
**$Q$ Matrix (State Cost):** Determines how much you penalize the system for wandering away from its target (e.g., how aggressively you want to cool a NPs motion).
**$R$ Matrix (Control Cost):** Determines how much you penalize the use of the actuator (e.g., to prevent the feedback voltage from maxing out your electronics).

The LQR then solves an **Algebraic _Riccati_ Equation** to find an optimal feedback gain matrix ($K$), resulting in the final control law: $u = -K \hat{x}$
### Strength & Limitations
**Strengths:** It is mathematically optimal for linear systems with white noise. It handles multi-input, multi-output (_MIMO_) systems elegantly. It is highly efficient and can run in real-time on standard FPGAs.

**Model Dependency :** LQG has no "robustness" guarantees. If your mathematical model ($A, B, C$ matrices) does not accurately match the real physics of the experiment, the LQG controller can easily become unstable.

**No Hard Constraints :** Unlike _Model Predictive Control (MPC)_, LQG cannot natively handle hard physical limits (like a max voltage limit). You must tune the $R$ matrix to "encourage" the controller to stay within the bounds.

### Utility & Applications
In the context of [[./Optical Levitation|Optical Levitation]], LQG is the gold standard for stabilizing and cooling [[NPs|NPs]]:
- **Overcoming the Standard Quantum Limit:** Because quantum measurement inherently disturbs the particle (measurement backaction) and sensors are imperfect (imprecision noise), an LQG controller is required to optimally filter this noise and apply feedback to reach the motional quantum ground state (Magrini_2021_FirstOptimalQuantumControl).

- **Stabilizing Unstable Potentials:** When trapping a particle at an intensity minimum (a "Dark Trap"), the equilibrium point is a local maximum (unstable). An LQG controller can track the drifting potential and dynamically calculate the exact electrostatic forces needed to hold the particle on the unstable ridge without losing it (Mlynar_2026_LevitatedNPIntensityMinimum).