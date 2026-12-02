# Control Systems and GNC Foundations (MATLAB)

A structured implementation of modern state-space control theory, aircraft dynamical modeling, and feedback controller design in **MATLAB**, built as an engineering foundation for **Flight Control Systems** and **Guidance, Navigation, and Control (GNC)**.

**Primary Benchmark System:** Boeing 747 Longitudinal Dynamics (Cruise Trim at $40,000\text{ ft}$, Mach $0.8$).

## Repository Structure

| Directory | Core Concepts Covered | Key MATLAB Functions & Tests |
| :--- | :--- | :--- |
| **`01_State_Space_and_Linearization`** | Linearized longitudinal LTI state-space representation ($\dot{x} = Ax + Bu$, $y = Cx + Du$) around steady-state cruise trim conditions. | `ss`, State-Space Formulation |
| **`02_Stability_and_Eigenvalues`** | Stick-fixed open-loop stability analysis of system dynamics matrix $A$, natural flight modes (**Short-Period** & **Phugoid**), and complex $s$-plane mapping. | `eig`, `damp`, `plot` |
| **`03_Controllability_and_Gramians`** | Reachability, Cayley-Hamilton theorem, Kalman's rank condition, **PBH (Popov-Belevitch-Hautus)** modal test, Controllability Gramian, and SVD for elevator actuator authority analysis. | `ctrb`, `rank`, `svd`, `gram` |
| **`04_Pole_Placement_and_LQR`** | *(In Progress)* Full-state feedback design ($u = -Kx$), Stability Augmentation System (SAS) synthesis, pole placement, and Linear Quadratic Regulator (LQR). | `place`, `acker`, `lqr` |
| **`05_UAV_Benchmark_Comparison`** | *(Planned)* Cross-platform scaling analysis comparing commercial transport dynamics against a fixed-wing UAV model using identical GNC verification pipelines. | Comparative Modal & Energy Metrics |

## Technical Objectives
- Translate aircraft aerodynamic stability derivatives into clean, modular state-space models.
- Evaluate open-loop flight modes and physical elevator actuator limits before synthesizing feedback control laws.
- Validate closed-loop damping, handling qualities, and control effort ($\delta_e$) under atmospheric disturbances.

## Tools & References
- **Environment:** MATLAB (Control System Toolbox)
- **Theoretical Reference:** Modern Control Theory, Flight Dynamics & Prof. Steve Brunton’s *Control Bootcamp*
