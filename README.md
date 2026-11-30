# 📡 Design & Simulation of a Dual-Band Microstrip Patch Antenna for Sub-6 GHz Applications

![CST Studio Suite](https://img.shields.io/badge/Simulation-CST%20Studio%20Suite-00599C?style=for-the-badge)
![Frequency](https://img.shields.io/badge/Resonance-3.76%20GHz%20%7C%205.65%20GHz-2EA44F?style=for-the-badge)
![Substrate](https://img.shields.io/badge/Substrate-FR--4%20(εr%20%3D%204.4)-D97706?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Simulation%20Verified-success?style=for-the-badge)

## 📖 Project Overview
This repository presents the electromagnetic modeling, parametric optimization, and full-wave 3D simulation of a compact **Dual-Band Inset-Fed Microstrip Patch Antenna** tailored for **Sub-6 GHz wireless communication systems** (5G NR & 5 GHz WLAN/Wi-Fi). Modeled and simulated in **CST Studio Suite** on a cost-effective **FR-4 dielectric substrate**, the antenna achieves dual-band resonance through a single $50\ \Omega$ microstrip feed line without requiring external matching networks.

---

## 🎯 Key Objectives
- Design a low-profile, planar microstrip patch antenna operating across two distinct Sub-6 GHz frequency bands.
- Utilize an **inset-fed transmission line** to achieve impedance matching close to $50\ \Omega$.
- Validate return loss ($S_{11} \le -10\text{ dB}$), VSWR, input impedance ($Z_{1,1}$), and broadside radiation characteristics.

---

## 🛠️ Design & Substrate Specifications
| Parameter | Value / Specification |
| :--- | :--- |
| **Simulation Environment** | CST Studio Suite (Time-Domain Solver) |
| **Dielectric Substrate** | FR-4 ($\varepsilon_r = 4.4$, $\tan\delta = 0.02$) |
| **Substrate Thickness ($h$)** | $1.6\text{ mm}$ |
| **Feeding Technique** | $50\ \Omega$ Inset-Fed Microstrip Line |
| **Lower Resonant Band ($f_1$)** | **$3.7622\text{ GHz}$** (5G Sub-6 GHz n77/n78) |
| **Upper Resonant Band ($f_2$)** | **$5.6495\text{ GHz}$** (Wi-Fi 5 / 5 GHz WLAN) |

---

## 📊 Simulation Results & Performance Analysis

### 1. Reflection Coefficient ($S_{11}$)
- **First Resonance ($3.7622\text{ GHz}$):** Achieves a return loss of **$-9.98\text{ dB}$** ($\approx -10\text{ dB}$).
- **Second Resonance ($5.6495\text{ GHz}$):** Achieves a deep return loss of **$-23.12\text{ dB}$**, demonstrating minimal signal reflection and strong power transfer.

### 2. Far-Field Radiation Pattern (at $3.76\text{ GHz}$)
- **Main Lobe Magnitude (Peak Gain):** **$3.12\text{ dBi}$**
- **Main Lobe Direction:** **$2.0^\circ$** (Broadside radiation normal to the patch)
- **3 dB Angular Beamwidth:** **$96.7^\circ$**
- **Side Lobe Level (SLL):** **$-10.5\text{ dB}$**

### 3. Impedance & VSWR Verification
- **Smith Chart & Z-Matrix ($Z_{1,1}$):** Confirmed input impedance alignment near the $50\ \Omega$ reference point at both operating bands.
- **VSWR:** Maintained well below $2$ in the upper band, ensuring efficient impedance matching.

---

## 🖼️ Simulation Snapshots

### 3D Antenna Geometry (CST Studio Suite)
![3D Antenna Model](3D_Antenna_Model.png)

### Reflection Coefficient ($S_{11}$ Magnitude in dB)
![S11 Return Loss](S11_Return_Loss.png)

### Far-Field Gain Polar Plot ($3.76\text{ GHz}$)
![Farfield Gain](Farfield_Gain.png)

### Smith Chart (Impedance View)
![Smith Chart](Smith_Chart.png)

---

## 📁 Repository Structure
```text
├── CST_Model/              # .cst simulation project files
├── Results_Plots/          # S11, VSWR, Smith Chart, Z-Matrix & Farfield Gain plots
├── Report/                 # Project-Based Learning (PBL) Technical Documentation
└── README.md               # Project overview and results
