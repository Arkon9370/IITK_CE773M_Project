# Investigation of GNSS Technologies for Military Applications

> **Enhancing Precision, Security, and Resilience in Defense Systems**

[![Institute](https://img.shields.io/badge/Institute-IIT%20Kanpur-blue)](https://www.iitk.ac.in/)
[![Department](https://img.shields.io/badge/Department-Geo%20Informatics-green)]()
[![Degree](https://img.shields.io/badge/Degree-M.Tech-orange)]()
[![Year](https://img.shields.io/badge/Year-2025-lightgrey)]()

---

## 📄 Overview

This repository contains the term paper submitted in partial fulfillment of the requirements for the **M.Tech degree in Geo Informatics** at the **Indian Institute of Technology Kanpur (IIT Kanpur)**.

The paper investigates the role of Global Navigation Satellite System (GNSS) technologies in modern military applications, with a focus on precision targeting, operational security, and system resilience against adversarial threats.

---

## 👨‍💻 Authors

| Name | Roll No |
|---|---|
| Arka Dipta Sarkar | 241030021 |
| Harsh Chandrakar | 241030039 |

**Supervisor:** Dr. Nagarajan Balasubramanian
**Submission:** February 2025

---

## 🛰️ Abstract

GNSS is a constellation of satellite systems used for determining the position of users anywhere on Earth. It comprises:

- **GPS** — Global Positioning System (US Space Force, USA)
- **GLONASS** — Globalnaya Navigazionnaya Sputnikovaya Sistema (Roscosmos, Russia)
- **Galileo** — European Space Agency (EU)
- **BeiDou** — China National Space Administration (China)
- **QZSS** — Quasi-Zenith Satellite System (JAXA, Japan)
- **NavIC / IRNSS** — Navigation with Indian Constellation (ISRO, India)

This paper examines the history of military GNSS usage, its distinction from civilian use, and its application in defense strategies including navigation, targeting, and reconnaissance. It also evaluates precision improvement techniques, security threats (jamming, spoofing, cyberattacks, ASAT weapons), countermeasures, and future prospects such as AI-driven GNSS, quantum navigation, and LEO-based PNT systems.

---

## 📑 Table of Contents

1. [Introduction](#introduction)
2. [Literature Review](#literature-review)
3. [Methodology](#methodology)
4. [Analysis and Findings](#analysis-and-findings)
5. [Conclusion and Recommendations](#conclusion-and-recommendations)
6. [Repository Structure](#repository-structure)
7. [Key Findings at a Glance](#key-findings-at-a-glance)
8. [References](#references)

---

## Introduction

GNSS provides PNT (Positioning, Navigation, and Timing) services globally. Originally developed for military use in the 1970s by the US Department of Defense, GNSS was made available for civilian use following the Korean Airlines Flight 007 incident in 1983. Today, it is indispensable for:

- Precision missile guidance (e.g., JDAM)
- UAV/drone autonomous navigation (e.g., MQ-9 Reaper)
- Blue Force Tracking (BFT) for allied troop coordination
- Reconnaissance and ISR missions
- Encrypted time synchronization for military networks

---

## Literature Review

### GNSS Systems Comparison

| System | Operator | Satellites | Accuracy (Military) | Coverage | Encryption |
|---|---|---|---|---|---|
| GPS | USA | 31 MEO | 1–3 m | Global | M-Code |
| GLONASS | Russia | 24 MEO | 3–7 m | Global | P-Code |
| Galileo | EU | 30 MEO | ~1 m | Global | PRS |
| BeiDou | China | 35 (MEO/GEO/IGSO) | 1–2 m | Global | B3 Encrypted |
| NavIC | India | 8 (GEO/IGSO) | 1–5 m | Regional | Encrypted |
| QZSS | Japan | 4 (HEO/GEO) | Sub-meter | Asia-Oceania | L1S Authorized |

### Key Defense Applications

- **Navigation** — Troops, aircraft, naval vessels, UAVs in contested terrain
- **Precision Targeting** — Missiles, artillery, airstrikes (e.g., Tomahawk, JDAM, Excalibur)
- **Reconnaissance** — ISR missions, UAV surveillance, satellite imagery fusion
- **Missile Guidance** — Ballistic, cruise, and hypersonic missile trajectory correction

### Threats to GNSS

| Threat | Description | Notable Example |
|---|---|---|
| Jamming | High-power RF interference | North Korea disrupting South Korean aircraft (2016) |
| Spoofing | Fake signal transmission | US RQ-170 drone hijacked by Iran (2011) |
| Cyberattacks | Hacking / malware on ground stations | NotPetya attack on Ukrainian systems (2017) |
| ASAT Weapons | Physical/non-kinetic satellite destruction | India's Mission Shakti (2019) |
| Signal Interference | Multipath, ionospheric/tropospheric distortion | Urban canyon and mountainous terrain |

---

## Methodology

The research employs two complementary approaches:

1. **Simulation-Based Studies** — Modeling GNSS performance under jamming, spoofing, and contested environments using RTK and PPP techniques.
2. **Empirical Data Collection** — Analysis of real-world incidents and published military test results.

### Precision Techniques

- **PPP (Precise Point Positioning)** — Centimeter-level accuracy; used in long-range missile guidance and UAV reconnaissance. Requires SBAS augmentation.
- **RTK (Real-Time Kinematic)** — Millimeter-level accuracy; used in battlefield navigation and precision airstrikes. Requires ground reference stations.

### Security Countermeasures Analyzed

- Beamforming antennas with phased array for anti-jamming
- Frequency diversity across multiple GNSS bands
- Adaptive signal filtering algorithms
- M-Code / PRS / B3 military-grade encryption
- INS (Inertial Navigation Systems) as GNSS-denied backup
- Pseudolite-Based Navigation Systems (PBNS) for localized coverage

---

## Analysis and Findings

### Precision Improvements

- Dual-frequency (L1/L2/L5) receivers significantly reduce ionospheric errors.
- WAAS augmentation improves GPS accuracy from ~10 m to ~1 m.
- AI/ML-based GNSS corrections showed a **35% error reduction** in jamming environments (IEEE Transactions on Aerospace and Electronic Systems, 2021).
- US Army's Excalibur GPS-guided artillery leverages RTK for sub-meter precision targeting.

### Security Threats & Response

| Incident | Threat | Countermeasure Adopted |
|---|---|---|
| Iran hijacks US RQ-170 (2011) | GPS Spoofing | Multi-sensor fusion (GNSS + INS) on future drones |
| North Korea jams South Korea (2016) | GPS Jamming | eLoran deployed as GNSS backup |
| Russia-Ukraine War (2022) | GPS Jamming (Krasukha-4) | Starlink backup + multi-GNSS receivers |
| Novorossiysk maritime spoofing | GPS Spoofing | Galileo PRS encrypted signals |

### Future Technologies

| Technology | Status | Potential |
|---|---|---|
| AI-Driven GNSS | Active (e.g., DoD Project Maven) | Real-time jamming/spoofing detection |
| Quantum Navigation | Research phase (UK Quantum Nav Program) | Sub-millimeter accuracy, GNSS-independent |
| LEO PNT (e.g., Starlink) | Operational | Backup PNT, low latency, jamming-resistant |
| Pulsar-Based Navigation | Research (NASA XNAV) | Deep-space and autonomous satellite navigation |

---

## Conclusion and Recommendations

### Key Takeaways

- GNSS is deeply embedded in modern military operations but faces critical vulnerabilities.
- Over-reliance on GNSS creates single points of failure susceptible to jamming, spoofing, and ASAT attacks.
- Hybrid navigation systems integrating GNSS with INS, quantum sensors, and LEO satellites are the path forward.

### Policy Recommendations

- Invest in hybrid navigation: GNSS + INS + celestial + PBNS integration
- Expand military-grade encrypted signal deployment
- Develop AI-driven real-time threat detection algorithms
- Deploy backup GNSS satellites in higher orbits (MEO/GEO) to reduce ASAT vulnerability
- Integrate LEO PNT constellations (e.g., Starlink-based systems) for redundancy

---

## Repository Structure

```
📦 gnss-military-applications
├── 📄 README.md
└── 📄 Term_Paper_241030021_39_Arka_Harsh_GNSS_tech_for_military_app.pdf
```

---

## Key Findings at a Glance

```
Precision Improvement    ████████████████████  AI/ML reduces errors by 35% in jamming environments
Jamming Resistance       ██████████████░░░░░░  Beamforming + frequency diversity effective
Spoofing Countermeasures ████████████░░░░░░░░  Encryption + INS fusion adopted post-2011
ASAT Threat Level        ████████████████░░░░  US, Russia, China, India all have capability
Quantum Navigation       ████░░░░░░░░░░░░░░░░  Early research; China achieved sub-mm in 2021
```

---

## References

Key references used in this paper (see full bibliography in the PDF):

- Parkinson & Spilker — *Global Positioning System: Theory and Applications*, AIAA, 1996
- Psiaki & Humphreys — *GNSS Jamming and Spoofing: Threats and Countermeasures*, GPS World, 2016
- Borio & Gioia — *Anti-Jamming Techniques for GNSS Receivers*, IEEE Transactions on Aerospace and Electronic Systems, 2016
- Zhang & Li — *AI-Driven GNSS: Enhancing Resilience and Security*, IEEE Transactions on Intelligent Transportation Systems, 2021
- Bongs & Singh — *Quantum Navigation: A New Era in Positioning and Timing*, Nature Physics, 2019
- Groves — *Alternative Navigation Systems for GPS-Denied Environments*, Journal of Navigation, 2018

---

## 🏛️ Institution

**Department of Geo Informatics**
**Indian Institute of Technology Kanpur (IIT Kanpur)**
Kanpur, Uttar Pradesh, India

---

*This repository is for academic purposes only. All content is submitted as a term paper under the M.Tech program in Geo Informatics at IIT Kanpur.*
