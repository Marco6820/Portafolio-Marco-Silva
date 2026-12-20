# Automated Weight-Based Part Sorting System (Siemens S7-1500 & WinCC HMI)

Automated quality-control conveyor system simulated in **Siemens TIA Portal V20**, **S7-PLCSIM V20**, and **WinCC (KTP700 Basic PN)**. The system weighs parts, evaluates tolerances in real time, and sorts them into three categories (`Reject`, `Approved`, `Rework`) with modular Ladder (LAD) logic, manual `JOG` control, and latched fault handling.

## Key Features
- **3-Category Sorting Logic:** Classifies metallic parts after a 2-second weighing stop using configurable HMI thresholds:
  - **Reject (Cylinder B):** `p < 0.450 kg`
  - **Approved (Main exit):** `0.450 kg <= p <= 0.550 kg`
  - **Rework (Cylinder C):** `p > 0.550 kg`
- **Analog Scaling (4–20 mA):** Scales a two-wire load cell transmitter (`0–1.0 kg` mapped to `0–27648` digital counts) using `NORM_X` / `SCALE_X` with range validation.
- **Operating Modes & Fault Handling:**
  - `AUTO` mode executing a GRAFCET-documented sequential cycle.
  - `MANUAL` mode with individual `JOG` commands and logical interlocks for safe actuator testing.
  - Controlled `STOP` (finishes active part in transit) and latched `E-STOP` (`RELEASE` + `RESET` required before restart).
- **Interactive WinCC HMI:** Real-time production counters (`TOTAL`, `APPROVED`, `REJECTED`, `REWORK`), live/target weight displays, editable `MIN`/`MAX` thresholds, and animated virtual conveyor feedback.

## Hardware Configuration (Simulated)
| Slot | Module | Function |
| :--- | :--- | :--- |
| 1 | CPU 1511-1 PN | Main LAD execution & PN/IE communication |
| 2 | DI 16x24 VDC BA | Digital inputs (buttons, mode selector, sensors) |
| 3 | DQ 16x24 VDC / 0.5 A BA | Digital outputs (conveyors, 5/2 valves, indicator lights) |
| 4 | AI 4xU/I/RTD/TC ST | Analog current input (4–20 mA load cell) |
| HMI | KTP700 Basic PN | Operator interface (WinCC Runtime) |

## PLC Software Architecture
- `OB1` — Main scan cycle orchestrating scaling, modes, sequence, outputs, and virtual plant.
- `OB100` — Startup initialization (resets system to idle Step 10, clears active part and outputs).
- `FC1` — Physical/virtual analog signal selection and scaling (`NORM_X` / `SCALE_X`).
- `FC2` — Manual mode `JOG` commands with logical interlocks.
- `FC3` — Output mapping combining automatic step requests and manual commands under `Safety_OK`.
- `FB1` (`DB4`) — Mode selection, fault latching, timeout supervision, and reset permissions.
- `FB2` (`DB6`) — Automatic sorting sequence (set/reset step logic) and part counters.
- `FB3` (`DB5`) — Internal virtual plant simulation (`NEW PART`, position pulses, virtual sensors, animations).

## Validation Summary
Tested in S7-PLCSIM V20 and WinCC Runtime across:
- Startup idle verification via Watch Table (`Step 10`, all outputs `FALSE`).
- Full sorting cycles at `0.300 kg` (Reject), `0.500 kg` (Approved), and `0.700 kg` (Rework).
- Dynamic threshold update from HMI (`MAX WEIGHT` raised to `0.750 kg` accepting `0.700 kg`).
- `JOG` actuator testing, controlled `STOP`, and `E-STOP` latch/recovery cycle.

## Scope & Limitations
- Validated entirely in virtual simulation (**S7-PLCSIM V20** + **WinCC**) without physical hardware.
- `E-STOP` and interlocks represent functional simulation logic and are **not** certified functional safety functions.
- Full technical documentation (Spanish) is available in [`docs/Weight_Sorting_Report.pdf`](docs/Weight_Sorting_Report.pdf).
```[cite: 4, 5, 6, 7, 8, 11, 12, 13, 14, 15, 16]

---

### Siguiente paso
1. Crea el repositorio **`weight-sorting-hmi-s71500`** en GitHub, sube el PDF a `docs/`, saca 3–5 capturas del mismo reporte a `images/` y pega ese `README.md`.
2. Cuando quieras seguir con el segundo proyecto (**FPGA máquina expendedora**, **orugas SolidWorks** o **SQL/POS**), pásame el reporte PDF correspondiente y te armo el siguiente `README.md` igual de limpio.
