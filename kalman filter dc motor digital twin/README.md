# Kalman Filter for DC Motor State & Load Torque Estimation (Digital Twin)

Discrete-time **4-state Kalman Filter** implemented in **MATLAB** as the estimation core of a DC motor Digital Twin. From a single noisy angular velocity measurement ($\omega$) and applied voltage ($u$), the estimator reconstructs angular position ($\theta$), armature current ($i$), and an unknown external load torque ($\tau_L$) in real time.

## System & Mathematical Model
- **Measured output:** Angular velocity ($\omega$) corrupted by sensor noise.
- **Estimated state vector:** $x_a = [\theta,\ \omega,\ i,\ \tau_L]^T$ (load torque modeled as a random walk, $\dot{\tau}_L = 0 + w_\tau$).
- **Discretization:** Zero-Order Hold (ZOH) applied to the continuous electro-mechanical state-space model.
- **Observability:** While position ($\theta$) is not directly observable and relies on velocity integration, the subsystem $(\omega, i, \tau_L)$ is mathematically proven observable ($\det(\mathcal{O}_s) = -\frac{K_t R_a}{J^2 L} = -200 \neq 0$).

## Reference Parameters
| Parameter | Description | Value | Unit |
| :--- | :--- | :--- | :--- |
| $J$ | Rotor moment of inertia | `0.01` | kg·m² |
| $b$ | Viscous friction coefficient | `0.1` | N·m·s |
| $K_e$ | Back-EMF constant | `0.01` | V/(rad/s) |
| $K_t$ | Torque constant | `0.01` | N·m/A |
| $R_a$ | Armature resistance | `1.0` | Ω |
| $L$ | Armature inductance | `0.5` | H |

## Key Implementation Details (MATLAB)
- Recursive 5-step loop: **Prediction**, **Innovation**, **Kalman Gain**, **State Update**, and **Covariance Update**.
- **Numerical stability:** Uses the **Joseph Form** for covariance update plus explicit symmetrization `P = (P + P') / 2` to keep $P$ positive definite and mitigate floating-point drift.

## Tuning & Validation Results
Evaluated against a step load disturbance of $\tau_L = 0.005\text{ N}\cdot\text{m}$ applied at $t = 5\text{ s}$:
- **High uncertainty ($\sigma_\tau \ge 0.05$):** Over-relies on noisy velocity measurements, causing unstable torque estimates.
- **Low uncertainty ($\sigma_\tau \le 1\times 10^{-6}$):** Filter gain collapses and reacts too slowly to load changes.
- **Optimal tuning ($\sigma_\tau = 0.0005$):** Fast convergence to the `0.005 N·m` step while effectively rejecting sensor noise.

## Digital Twin Applications
- **Virtual sensing:** Estimates armature current and load torque without costly or invasive torque sensors.
- **Predictive maintenance:** Tracks sustained torque drift (bearing wear, friction) or sudden spikes (jams/obstructions).
- **Advanced control readiness:** Provides clean, filtered state vectors for LQR or MPC controllers.

## Documentation
- Full technical report (Spanish) available in [`docs/Proyecto_Filtro_Kalman_Motor_CD.pdf`](docs/Proyecto_Filtro_Kalman_Motor_CD.pdf).
```[cite: 18, 19, 20, 21, 22, 23, 25]
