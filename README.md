<div align="center">

# ⚡ Piezoelectric Footstep Power Generation

### A floor tile concept that converts pressure from footsteps into electrical energy

[![Project](https://img.shields.io/badge/Project-Engineering%20Mini%20Project-2563eb?style=for-the-badge)](https://github.com/deep1kaaaaa/Piezoelectric-footstep-power-generation)
[![Theme](https://img.shields.io/badge/Theme-Energy%20Harvesting-059669?style=for-the-badge)](#-sustainable-development-goals-sdgs)
[![Submission](https://img.shields.io/badge/Submission-STRIDE-7c3aed?style=for-the-badge)](#-project-documentation-pdf)

**A student project exploring how piezoelectric discs can harvest a small amount of energy from everyday foot traffic for low-power uses.**

</div>

> 📌 **Project scope:** This is a low-power energy-harvesting demonstrator, not a source of mains-scale electricity. Voltage spikes alone do not demonstrate usable power; output should be assessed under load and with stored energy measurements.

## 📑 Contents

1. [Project Overview](#-project-title-and-overview)
2. [Problem Statement](#-problem-statement)
3. [Objectives](#-project-objectives)
4. [Abstract](#-abstract)
5. [Working Principle](#-working-principle)
6. [Hardware Components](#-hardware-components-used)
7. [System Architecture](#-system-architecture-and-block-diagram)
8. [Energy Conversion](#-energy-conversion-process)
9. [Applications](#-applications)
10. [Advantages and Limitations](#-advantages-and-limitations)
11. [Future Improvements](#-future-improvements)
12. [SDGs](#-sustainable-development-goals-sdgs)
13. [Team](#-project-team-members)
14. [Institution](#-institution-details)
15. [Project report](#-project-documentation-pdf)

## 🏙️ Project Title and Overview

**Piezoelectric Footstep Power Generation** investigates a floor tile that captures part of the mechanical energy applied by a footstep and converts it into electrical energy. An array of Lead Zirconate Titanate (PZT) discs generates brief electrical pulses when mechanically strained. A conditioning circuit rectifies and stores those pulses before supplying a low-power load.

The project combines a mechanically protected tile structure with a simple electrical energy path. Its intended role is to demonstrate energy harvesting and support ultra-low-power indicators or sensing—not to replace conventional electricity generation.

<!-- Project photograph placeholder: add a project image under docs/images/ and replace this comment with a Markdown image. -->

## ❗ Problem Statement

Footsteps in busy places such as campus corridors and station entrances repeatedly apply mechanical force to the floor. Most of this energy is dissipated as vibration, sound, and heat. Meanwhile, small sensors and indicators often rely on batteries that need periodic replacement.

The project addresses how to capture a fraction of this intermittent mechanical input using piezoelectric elements, condition it into a usable DC supply, and evaluate it without confusing open-circuit voltage or externally powered monitoring electronics with delivered harvested energy.

## 🎯 Project Objectives

- Convert footstep pressure into electrical charge using an array of PZT discs.
- Rectify, store, and regulate the harvested energy for an indicator LED or low-power sensor.
- Protect brittle ceramic discs using a load-spreading top plate, return springs, and mechanical over-travel stops.
- Evaluate the energy path using open-circuit voltage, loaded voltage, and capacitor charging measurements.
- Keep optional monitoring electronics, such as an Arduino Nano and LCD, on a separate supply.

## 📝 Abstract

The project presents the design of a low-cost piezoelectric floor tile that converts a portion of footstep pressure into electrical energy. A top plate distributes the applied force through a spring-supported mechanism to an array of PZT discs. The discs produce short, alternating voltage pulses through the direct piezoelectric effect. Because these pulses are intermittent and cannot directly power a DC load, the circuit uses a full-wave bridge rectifier, a storage capacitor, and a DC–DC regulator to provide a conditioned output for a low-power load.

The report describes the mechanical structure, electrical architecture, component choices, measurement approach, and energy-storage calculations. An optional Arduino Nano and LCD can monitor capacitor voltage, but must be powered independently so that monitoring power is not counted as harvested energy. The design is intended for demonstration and ultra-low-power applications; the report does not establish mains-scale output.

## ⚙️ Working Principle

PZT (Lead Zirconate Titanate) is a piezoelectric ceramic. When it experiences mechanical stress, electric charge is separated across its electrodes. This is called the **direct piezoelectric effect**.

1. A footstep presses the tile's top plate.
2. The plate spreads the load and moves a small, controlled distance against springs.
3. The resulting flexural strain on the protected PZT discs produces a brief voltage pulse.
4. A bridge rectifier turns the pulse into unidirectional current.
5. A capacitor accumulates charge from repeated steps.
6. A DC–DC regulator conditions the stored voltage for a suitable low-power load.

The mechanical stops limit travel to help prevent the brittle discs from being over-bent or crushed. The report describes a typical controlled travel of approximately 1–3 mm; this is a design reference, not a reported measurement of the built tile.

## 🧰 Hardware Components Used

| Component | Function in the system | Notes from the report |
|---|---|---|
| PZT piezoelectric discs / array | Convert mechanical strain into short electrical pulses | The report lists typical 27–35 mm discs and stresses that they must not carry body weight directly. |
| Load-spreading top plate | Distributes foot pressure across the tile | Helps avoid point-loading individual discs. |
| Return springs / flexure elements | Allow controlled movement and restore the tile after a step | Selected to provide limited, repeatable travel. |
| Mechanical over-travel stops and base frame | Limit deflection and provide a rigid support | Protect the ceramic elements from excessive strain. |
| Bridge rectifier (four diodes) | Converts alternating piezo pulses into unidirectional DC pulses | Low-forward-voltage Schottky diodes are suggested to reduce losses. |
| Storage capacitor | Accumulates charge and smooths the intermittent output | The report gives 470–2200 µF, rated 10 V or higher, as a typical design range. |
| DC–DC converter / regulator | Conditions the capacitor output for the load | Choose a low-input-voltage module with low quiescent current. |
| LED and series resistor | Provides a visible low-power demonstration load | The resistor limits LED current. |
| Digital multimeter | Measures voltages during testing | A high-input-impedance meter helps reduce measurement loading. |
| Arduino Nano and LCD (optional) | Displays capacitor voltage | The report specifies a separate external power supply for the monitor. |

## 🧱 System Architecture and Block Diagram

The main harvested-energy path is linear. The optional monitoring unit only observes the capacitor voltage and is kept electrically separate from the harvested-energy budget.

```mermaid
flowchart LR
    A[Footstep force] --> B[Load-spreading plate and springs]
    B --> C[PZT disc array]
    C -->|AC-like pulses| D[Full-wave bridge rectifier]
    D -->|DC pulses| E[Storage capacitor]
    E --> F[DC-DC regulator]
    F --> G[LED or low-power sensor]
    E -. Capacitor-voltage measurement .-> H[Optional Arduino Nano and LCD]
    I[Separate USB or battery supply] -. powers .-> H
```

<!-- Project photo / circuit diagram placeholders: add images under docs/images/ and replace this comment with Markdown image links when project assets are available. -->

## 🔋 Energy Conversion Process

The tile does not deliver a steady supply directly from each step. Each footstep creates a short pulse, so the circuit conditions and accumulates energy before it reaches a load.

| Stage | What happens |
|---|---|
| Mechanical input | A step deflects the top plate and transfers some force to the piezo array. |
| Piezoelectric conversion | PZT discs convert mechanical strain into electrical charge and voltage pulses. |
| Rectification | The bridge rectifier converts alternating-polarity pulses into unidirectional pulses. |
| Storage | A capacitor collects charge over successive footsteps and smooths the output. |
| Regulation and use | A DC–DC regulator supplies a more suitable voltage to an LED or ultra-low-power sensor. |

Two useful evaluation relationships from the report are:

- **Stored capacitor energy:** `E = 1/2 × C × V²`
- **Electrical load power:** `P = V × I`

A large open-circuit voltage reading by itself does not show how much energy can be delivered. Testing should also record loaded voltage and capacitor charging behavior. The report's measurement section says authentic prototype readings should be entered from testing; theoretical examples and assumed scaling values should not be presented as measured results.

## 💡 Applications

The report identifies potential low-power uses such as:

- Self-powered or intermittently powered pathway and emergency-corridor indicators.
- Footfall or pedestrian-occupancy counters in campuses, malls, and transit stations.
- Ultra-low-power environmental sensor nodes in smart buildings.
- Educational demonstrations of renewable energy conversion and power conditioning.

These are potential applications; practical use depends on measured output, duty cycle, durability, and the power needs of the selected device.

## ⚖️ Advantages and Limitations

| Advantages | Limitations |
|---|---|
| Demonstrates local energy harvesting without fuel combustion. | Output is intermittent and the average energy per step is low. |
| Uses a simple, modular path from transducer to load. | PZT ceramic discs are brittle and require mechanical protection. |
| Uses commonly available components for an educational prototype. | Rectifier, capacitor, and regulator losses reduce usable energy. |
| Can provide a basis for low-power sensing experiments. | Long-term fatigue of discs, wiring, and springs needs testing. |
| Makes energy conversion tangible for student learning and awareness. | Open-circuit voltage is not a measure of delivered power; measured load data is needed. |

## 🚀 Future Improvements

The report proposes the following directions for further work:

- Improve load distribution with compliant elastomer pads or multi-point lever linkages.
- Compare series, parallel, and hybrid PZT array configurations under standardized testing.
- Evaluate low-loss active rectification or dedicated energy-harvesting power-management ICs.
- Explore ultra-low-power wireless beacons for footfall analytics, after validating the available energy.
- Conduct long-term endurance testing and collect real walkway measurements.
- Before any public deployment, assess water and dust protection, slip resistance, flush edges, and structural load rating with qualified professionals.

## 🌍 Sustainable Development Goals (SDGs)

The report connects the project to these United Nations Sustainable Development Goals:

- **SDG 7 – Affordable and Clean Energy:** demonstrates a small-scale way to harvest energy locally from human motion.
- **SDG 9 – Industry, Innovation and Infrastructure:** explores an energy-aware concept for smart infrastructure.
- **SDG 11 – Sustainable Cities and Communities:** considers low-power indicators and sensing in shared public spaces.

The contribution is educational and exploratory; this prototype should not be interpreted as a replacement for grid electricity.

## 👥 Project Team Members

| Student | Register number |
|---|---|
| Vedasree S P | 26IT179 |
| Deepika B | 26CS061 |
| Deepikashree S | 26CS063 |
| Aswath S | 26IT189 |
| Sarwes G | 26IT279 |

## 🏫 Institution Details

- **Institution:** KPR Institute of Engineering and Technology (Autonomous)
- **Department:** Department of Engineering Mathematics
- **Programme:** Bachelor of Engineering in Information Technology
- **Location:** Arasur, Coimbatore – 641 407, Tamil Nadu, India
- **University:** Anna University, Chennai
- **Project supervisor:** Dr. Sangeetha G, Assistant Professor I
- **Head of Department:** Dr. Suryakumar P, Assistant Professor III
- **Submission:** Mini Project Report, December 2026; prepared for STRIDE activity submission

## 📄 Project Documentation PDF

The complete project report contains the literature review, design details, testing methodology, calculations, safety notes, and references.

📥 **[Download the Piezoelectric Footstep Power Generation – STRIDE Project Report (PDF)](Footstep%20Power%20Generation%20Report%20Elaborated%20for%20STRIDE%20Report.pdf)**

---

<div align="center">

**Learning from every step — one low-power energy-harvesting experiment at a time.**

</div>
