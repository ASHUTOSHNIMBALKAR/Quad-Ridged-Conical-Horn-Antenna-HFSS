# Dual-Polarized Quad-Ridged Conical Horn Antenna (Ansys HFSS)

![Ansys HFSS](https://img.shields.io/badge/Simulation-Ansys%20HFSS-orange?style=flat-square)
![Frequency](https://img.shields.io/badge/Bandwidth-0.49%20--%201.83%20GHz-blue?style=flat-square)
![Polarization](https://img.shields.io/badge/Polarization-Dual%20Linear-green?style=flat-square)
![Return Loss](https://img.shields.io/badge/S11%20%2F%20S22-%3C%20--10%20dB-success?style=flat-square)

A broadband, **dual-polarized quad-ridged conical horn antenna** designed and simulated in **Ansys HFSS**, operating across the **0.49 GHz – 1.83 GHz** frequency range (UHF to L-band, >3.7:1 bandwidth ratio).

---

## 📋 Overview

Quad-ridged horn antennas are widely used in broadband RF/microwave applications, EMC/EMI testing, satellite communications, and antenna measurement systems due to their wide impedance bandwidth, high gain, and dual-linear polarization capability.

This design features:
- **Conical Flared Horn Body** with a smooth exponential flare profile.
- **Four Orthogonal Tapered Ridges** (quad-ridged structure) to lower the cutoff frequency and maintain impedance matching over a wide band.
- **Dual-Port Orthogonal Excitation** (Port 1 & Port 2) for simultaneous horizontal and vertical linear polarizations.
- **Back-Plate / Cavity Section** (`Back_plate::382`) at the base to suppress back radiation and support the coaxial feed transitions.

---

## 📐 3D Geometry & CAD Views

| Side View (Y-Z Plane) | Top Aperture View (X-Y Plane) |
| :---: | :---: |
| ![Side View](./Screenshot%202026-12-14%20142834.png) | ![Top View](./Screenshot%202026-12-14%20142856.png) |

| Isometric View 1 | Isometric View 2 |
| :---: | :---: |
| ![Isometric View 1](./Screenshot%202026-12-14%20142915.png) | ![Isometric View 2](./Screenshot%202026-12-14%20142931.png) |

| Cross-Sectional Ridge Profile | Transparent Internal Feed & Ridges |
| :---: | :---: |
| ![Cross-Section](./Screenshot%202026-12-14%20142953.png) | ![Transparent View](./Screenshot%202026-12-14%20143012.png) |

---

## 📊 Simulation Results (S-Parameters)

The antenna was simulated in Ansys HFSS (`Setup1 : Sweep`) over **0.24429 GHz – 2.00 GHz** for both orthogonal ports (`S(1,1)` and `S(2,2)`).

![S-Parameter Plot](./Screenshot%202026-12-14%20143257.png)

### Key Performance Metrics

| Parameter | Port 1 (`S11`) | Port 2 (`S22`) |
| :--- | :---: | :---: |
| **Lower -10 dB Cutoff (`m1`)** | `0.4920 GHz` (`-10.0554 dB`) | `~0.49 GHz` |
| **Upper -10 dB Cutoff (`m2`)** | `1.8258 GHz` (`-9.9746 dB`) | `~1.82 GHz` |
| **-10 dB Impedance Bandwidth** | **~1.33 GHz** (`0.49 – 1.83 GHz`) | **~1.33 GHz** |
| **Peak Return Loss** | `~ -24.5 dB` (at ~1.35 GHz) | `~ -19.5 dB` (at ~1.60 GHz) |

---

## 🛠️ Software & Tools

- **Ansys HFSS** (3D Electromagnetic Simulation)

---

## 🚀 Applications

- Broadband RF & Microwave Measurements
- EMC / EMI Compliance Testing
- Radar & Electronic Warfare (EW) Systems
- Dual-Polarized Satellite & Telemetry Links

---

## 📁 Repository Contents

```text
.
├── README.md
├── Screenshot 2026-12-14 142834.png   # Side view of the conical horn & back plate
├── Screenshot 2026-12-14 142856.png   # Top aperture view showing quad ridges
├── Screenshot 2026-12-14 142915.png   # Isometric 3D view (angle 1)
├── Screenshot 2026-12-14 142931.png   # Isometric 3D view (angle 2)
├── Screenshot 2026-12-14 142953.png   # Cross-sectional view of tapered ridges
├── Screenshot 2026-12-14 143012.png   # Transparent view of internal feed & ridges
└── Screenshot 2026-12-14 143257.png   # HFSS S11 & S22 return loss plot
```
