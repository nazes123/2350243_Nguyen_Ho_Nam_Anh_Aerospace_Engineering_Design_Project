# Cessna 172N Flight Simulation & Aerodynamic Validation (FlightGear / JSBSim)

**Aerospace Engineering Design Project (TR4079) — Ho Chi Minh City University of Technology (HCMUT), VNU-HCM (2026)**

* **Author:** Nguyễn Hồ Nam Anh (Student ID: `2352043`)
* **Project Collaborator:** Nguyễn Gia Minh (3D airframe segmentation, XFLR5 analysis, and Forbes dynamic stability post-processing)
* **Advisor:** Assoc. Prof. Dr. Ngô Khánh Hiếu — Department of Aerospace Engineering, Faculty of Transportation Engineering, HCMUT

---

## Overview

This repository hosts a custom, modular **FlightGear** aircraft package powered by the **JSBSim** 6-DOF Flight Dynamics Model (FDM) for the **Cessna 172N Skyhawk**. Visual rendering (`.ac` mesh and animations) is completely decoupled from flight physics (`C172N-fdm.xml`) and spatially synchronized via Visual Reference Point (VRP) mapping and a live, toggleable 3D Center-of-Gravity (CG) marker.

The package includes synchronized CSV data-logging channels and an automated Excel post-processing workflow used to validate the flight model against:
1. **Dynamic Stability Flight Tests:** Real-world Cessna 172N flight-test data from **Forbes (2023)** across Phugoid, Spiral, and Dutch Roll modes.
2. **Steady Cruise Aerodynamic & Stability Derivatives:** Benchmark Cessna 172 cruise data at **5,000 ft ISA, 130 kt** from **Roskam (1979)** and **Kouadri & Rezzagui (2011)**.

---

## Repository Structure

```text
C172N/
├── Engines/                                    # Engine & propeller XMLs (inherited from FlightGear c172p)
├── Models/
│   ├── C172N.ac                                # Reconstructed 3D Cessna 172N airframe & control surfaces (Blender)
│   ├── C172N.xml                               # Visual wrapper, VRP offset & control-surface animations
│   ├── cg_marker.ac                            # Custom red 3D orthogonal-axis CG marker mesh
│   └── cg_marker.xml                           # Live 3D CG marker translation driven by JSBSim inertia properties
├── Previews/                                   # FlightGear Launcher preview images
├── Systems/                                    # Electrical & vacuum system XMLs (inherited from c172p)
├── C172N-fdm.xml                               # Standalone JSBSim 6-DOF Flight Dynamics Model
├── C172N-logging.xml                           # Multi-channel synchronized CSV logging configuration (Logs 0–3)
├── C172N-set.xml                               # Master FlightGear aircraft descriptor
├── C172N_derivatives_extraction_5000ft.xlsx    # 118-sample 2 Hz raw cruise log at 5,000 ft ISA (49 channels)
├── Master_Validation_1.xlsx                    # Automated Excel workbook for cruise derivative validation
└── C172N_forbes_validation.csv                 # 10 Hz dynamic stability flight-test logs
```

---

## Key Technical Features

* **Decoupled 3D Visual & JSBSim Physics Architecture:** Separates CAD/Blender geometry (`Models/C172N.ac` & `Models/C172N.xml`) from 6-DOF flight physics (`C172N-fdm.xml`), allowing independent aerodynamic tuning without altering visual animations.
* **Live 3D CG Visualization:** `Models/cg_marker.xml` animates `cg_marker.ac` in real time using `/fdm/jsbsim/inertia/cg-x-in`, `cg-y-in`, and `cg-z-in` (converted to meters and offset by `-VRP`).
* **Synchronized Multi-Channel CSV Logging (`C172N-logging.xml`):**
  * **Log 2 (`500 ms` / 2 Hz):** Captures flight states, 24 dimensional JSBSim aerodynamic force/moment outputs, 4 side-force components, and mass-balance states for steady-cruise derivative extraction.
  * **Log 3 (`100 ms` / 10 Hz):** Captures high-rate airspeed, pressure altitude, Euler angles, sideslip, control deflections, normal load factor (`nz`), weight, and CG for Phugoid, Spiral, and Dutch Roll modal analysis.
* **Automated Excel Derivative Extraction (`Master_Validation_1.xlsx`):** Converts logged dimensional JSBSim outputs into non-dimensional longitudinal and lateral-directional stability/control derivatives and evaluates percentage errors against Roskam and Kouadri & Rezzagui.

---

## Getting Started in FlightGear

### Prerequisites
* **FlightGear** (tested on `2024.1.x`) with JSBSim enabled.
* *(Optional)* **Blender** (for inspecting/editing `.ac` meshes) and **Microsoft Excel** (for derivative post-processing).

### Installation & Launch
1. Clone this repository into your local FlightGear custom aircraft folder:
   ```bash
   git clone https://github.com/nazes123/2350243_Nguyen_Ho_Nam_Anh_Aerospace_Engineering_Design_Project.git
   ```
2. Open the **FlightGear Launcher** → **Add-ons** → **Additional aircraft folders**, and add the parent directory containing the cloned aircraft folder.
3. Under **Aircraft**, select **Cessna 172N Roskam** (`C172N-set.xml`) and click **Fly!**.

### Useful Controls & Logging Notes
* **Toggle Live 3D CG Marker:** Press **`k`** (bound in `C172N-set.xml` to toggle `/sim/model/show-cg-marker`).
* **Enable CSV Data Logging:** Update the `<filename>` export paths inside `C172N-logging.xml` to match your local FlightGear `Export/` directory, include `<logging include="C172N-logging.xml"/>` inside `C172N-set.xml`, and toggle `/logging/log[n]/enabled` via FlightGear's **Debug → Browse Internal Properties** menu.

---

## Validation Summary

### Test 1 — Dynamic Stability Modes vs. Forbes (2023)
*(Post-processed by Nguyễn Gia Minh from 10 Hz FlightGear logs)*

| Mode | Test Cases | FlightGear Result | Benchmark Reference | Key Finding |
| :--- | :--- | :--- | :--- | :--- |
| **Phugoid** | `PH02–PH05` (Heavy & Light) | $T = 29.99	ext{–}31.23	ext{ s}$, $\zeta = 0.0295	ext{–}0.0309$ | Forbes: $T = 29.69	ext{–}32.17	ext{ s}$, $\zeta = 0.0736	ext{–}0.1147$ | Period matches within **2.1%–5.9%**; lower damping due to simplified baseline drag |
| **Spiral** | `SP03` (Left), `SP04` (Right) | Right recovers to $0^\circ$ (~17 s); Left decays $11.1^\circ 	o 9.1^\circ$ (30 s) | Forbes: $5.0^\circ$ hold (30 s) | Convergent in both turns; L/R asymmetry driven by clockwise propeller torque |
| **Dutch Roll** | `DR01` (Light), `DR02` (Heavy) | $T = 3.65 / 3.46	ext{ s}$, $\zeta = 0.232 / 0.215$ | Analytical 4-DOF: $\zeta = 0.211 / 0.215$; Forbes: $\zeta = 0.18	ext{–}0.33$ | Cleanly damped (~6 s); $\zeta$ closely matches analytical 4-DOF model |

### Test 2 — Cruise Derivatives at 5,000 ft, 130 kt ISA vs. Roskam & Kouadri & Rezzagui
*(Extracted from 118-sample 2 Hz cruise log in `Master_Validation_1.xlsx`)*

* **Good ($\le 10\%$ error) — 11 / 18 derivatives:** $C_{L_{\dot{ lpha}}}$, $C_{L_q}$, $C_{L_{\delta_e}}$, $C_{m_q}$, $C_{l_ eta}$, $C_{l_p}$, $C_{l_{\delta_r}}$, $C_{n_ eta}$, and $C_{n_{\delta_r}}$ match within **0.0%–3.4%**, alongside $C_{n_r}$ (5.3%) and $C_{n_p}$ (7.3%).
* **Acceptable ($\le 20\%$ error) — 4 / 18 derivatives:** $C_{L_ lpha}$ (13.6%), $C_{m_ lpha}$ (12.4%), $C_{l_{\delta_a}}$ (12.4%), and $C_{l_r}$ (16.9%).
* **Review ($> 20\%$ error) — 3 / 18 derivatives:** $C_{m_{\dot{ lpha}}}$ (39.8%), $C_{m_{\delta_e}}$ (21.9%), and $C_{n_{\delta_a}}$ (`-0.0216`, 59.2% vs. Roskam `-0.0530`, physically negative adverse yaw and closer to Kouadri & Rezzagui's `-0.01672`).

---

## Limitations & Future Work

* **Limitations:** Simplified baseline JSBSim aerodynamic/control definitions account for remaining validation offsets, and manual flight-test inputs were recorded with a consumer-grade joystick (Logitech Extreme 3D Pro), introducing minor mechanical input disturbances.
* **Future Work:** Integrating the validated FlightGear/JSBSim package with **MATLAB/Simulink** flight-control laws and external radio-control transmitters to develop a **Hardware-in-the-Loop (HIL)** simulation testbed for UAV research.

---

## References

1. Cessna Aircraft Company, *Pilot’s Operating Handbook: Skyhawk Cessna Model 172N*, Wichita, KS, USA, 1978.
2. J. Roskam, *Airplane Flight Dynamics and Automatic Flight Controls, Part I*, DARcorporation, 1979.
3. A. Kouadri and M. Rezzagui, “Aerodynamic Parameters Identification and Flight Simulation of a Cessna 172 Aircraft,” Aeronautical Engineering Project Report, 2011.
4. T. D. Forbes, “Stability and Control Flight Testing of a Modified Cessna 172N,” M.S. Thesis, Florida Institute of Technology, Dec. 2023.
5. J. S. Berndt and the JSBSim Development Team, *JSBSim Open Source Flight Dynamics Model Reference Manual*, 2023.
6. FlightGear Development Team, *The FlightGear Manual and Property Tree Logging Documentation*, 2024.
