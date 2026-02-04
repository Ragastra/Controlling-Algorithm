# Controlling Algorithm for Maglev Train

This repository contains documentation and research summaries regarding the control algorithms used in the Maglev Train system. The control system is critical for Levitation, Guidance, and Propulsion.

## System Overview

The control architecture is divided into three main domains:

### 1. Levitation Control
**Objective**: Maintain a stable air gap of **8–10 mm** between the train and the guideway.
- **Mechanism**: A PID controller regulates the current in the electromagnets based on real-time feedback from gap sensors.
- **Goal**: Ensure the train remains suspended without physical contact.

### 2. Guidance (Lateral) Control
**Objective**: Keep the train centered on the track.
- **Mechanism**:
  - **LQR / H∞ Control**: Computes the optimal correction required for path stability.
  - **Fast PID**: Applies differential currents to the magnets to correct lateral deviations immediately.

### 3. Propulsion Control
**Objective**: Manage the speed and motion of the train.
- **Mechanism**: Uses stator coils embedded in the guideway.
- **MPC (Model Predictive Control)**: Optimizes stator currents to achieve smooth speed control and efficient acceleration/deceleration.

### 4. Safety & Stability
- **Hierarchical Control**: Combines an optimal outer loop (for trajectory planning) with fast inner PID loops (for immediate stability).
- **Benefits**: Ensures stability, passenger comfort, and energy efficiency.

---

## Research Papers & references

This repository includes summaries of key research papers guiding the control system design:

### [PID Control to Maglev Train System](PID_Control_Maglev.md)
*By Hengkun Liu et al.*
- **Problem**: Linear PID struggles to balance stiffness (resistance to impact) and dynamic performance. High stiffness usually requires high gains, leading to instability.
- **Solution**: **Nonlinear PID**. Uses nonlinear gain functions (exponents > 1).
- **Result**: Drastic improvement in stiffness. Under 1.5T impact, air gap deviation reduced from **8mm** (Linear) to **1mm** (Nonlinear).

### [Intelligent Traction Control Method (WM-F-PID)](Intelligent_Traction_Control.md)
*By Yahui Liu et al.*
- **Problem**: Traditional PID has high tracking errors and energy consumption for suspended permanent magnetic maglev trains.
- **Solution**: **WM-F-PID** (Weighted Model Predictive Fuzzy PID). A cascaded controller with an inner Fuzzy PID loop and an outer Predictive loop, using online optimization for weights.
- **Result**:
  - **Energy**: -18.6%
  - **Comfort**: +69%
  - **Parking Accuracy**: < 5cm error.
