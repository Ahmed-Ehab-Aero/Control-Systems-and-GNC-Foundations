# Control Systems and GNC Foundations (MATLAB)

A structured implementation of modern state-space control theory, dynamical systems modeling, and feedback controller design in **MATLAB**, built as a technical foundation for **Flight Control Systems** and **Guidance, Navigation, and Control (GNC)**.

## Repository Structure

| Directory | Core Concepts Covered | Key MATLAB Functions |
| :--- | :--- | :--- |
| **`01_State_Space_and_Linearization`** | Continuous/discrete LTI state-space representation ($\dot{x} = Ax + Bu$), transfer function conversion, and Jacobian linearization around equilibrium points. | `ss`, `tf`, `ss2tf`, `jacobian` |
| **`02_Stability_and_Eigenvalues`** | Eigenvalue/eigenvector analysis of system dynamics matrix $A$, phase portraits, damping characteristics, and time-domain response simulation. | `eig`, `ode45`, `lsim`, `step`, `initial` |
| **`03_Controllability_and_Gramians`** | Reachability, Cayley-Hamilton theorem, Kalman's rank condition, Controllability Gramian, and Singular Value Decomposition (SVD) for actuator authority analysis. | `ctrb`, `rank`, `svd`, `gram` |
| **`04_Pole_Placement_and_LQR`** | Full-state feedback design ($u = -Kx$), stabilizing unstable open-loop dynamics (Inverted Pendulum on a Cart), pole placement, and Linear Quadratic Regulator (LQR). | `place`, `acker`, `lqr` |

## Technical Objectives
* Translate physical differential equations of mechanical and aerospace systems into clean, modular state-space models.
* Evaluate open-loop stability and physical actuator limits before synthesizing feedback control laws.
* Validate closed-loop performance, settling time, and control effort ($u$) under initial disturbances.

## Tools & References
* **Environment:** MATLAB (Control System Toolbox)
* **Theoretical Reference:** Modern Control Theory & Prof. Steve Brunton’s *Control Bootcamp*
