# Axial Flux Permanent Magnet Motor Design

**Design and Electromagnetic Analysis of a Dual-Rotor, Single-Stator Axial Flux Permanent Magnet Motor**

## 1. Project Overview

This project focuses on the design and development of a custom Axial Flux Permanent Magnet (AFPM) motor intended for robotic actuator applications.

The motor uses a dual-rotor, single-stator configuration, with permanent magnets mounted on opposing rotor discs and an annular stator positioned between them.

The objective is to develop a compact, high-torque-density motor that can potentially serve as an actuator for a 6-DOF robotic arm.

The project involves:

- 3D electromagnetic geometry development.
- Permanent magnet configuration and magnetic field analysis.
- Stator slot and winding design.
- Electromagnetic simulation using ANSYS Maxwell.
- Evaluation of torque production, magnetic flux distribution, and motor performance.

## 2. Motor Architecture

**Topology:** Dual-Rotor, Single-Stator (DRSS)

The motor consists of three primary assemblies:

1. Upper Rotor: Permanent magnets arranged around the rotor circumference.
2. Central Stator: Annular stator with slots on both axial faces.
3. Lower Rotor: Permanent magnets arranged with alternating magnetic polarity.

The two rotor assemblies face each other, with the stator positioned in the middle.

## 3. Preliminary Design Specifications

| Parameter                            | Current design            |
| ------------------------------------ | ------------------------- |
| Motor type                           | Axial Flux PM Motor       |
| Configuration                        | Dual Rotor, Single Stator |
| Rotor pole count                     | 14 poles                  |
| Stator slots                         | 12 per face               |
| Total stator slot positions          | 24 across both faces      |
| Magnet arrangement                   | Alternating N-S polarity  |
| Magnet geometry                      | Cuboidal                  |
| Magnet dimensions                    | 16 × 8 × 2 mm             |
| Rotor inner radius                   | 20 mm                     |
| Rotor outer radius                   | 40 mm                     |
| Rotor back-iron thickness            | 5 mm                      |
| Air gap                              | 0.6 mm                    |
| Supply voltage target                | 48 V                      |
| Cooling approach                     | Natural cooling           |
| Control approach under consideration | Six-step BLDC             |

*These are working design parameters. They are not yet validated motor performance specifications.*

## 4. CAD Development

The electromagnetic geometry is being developed in ANSYS Electronics Desktop using Maxwell 3D.

### Current CAD progress

- [x] Lower rotor geometry.
- [x] Upper rotor geometry.
- [x] Permanent magnet placement.
- [x] Alternating magnet polarity arrangement.
- [x] Central annular stator geometry.
- [x] Stator slot geometry on both axial faces.
- [x] Rotor and stator assembly.
- [x] Initial air-gap configuration.
- [ ] Stator winding development.
- [ ] Winding assignment and phase configuration.
- [ ] Material verification.
- [ ] Electromagnetic simulation.
- [ ] Torque and back-EMF analysis.
- [ ] Loss and thermal analysis.

## 5. Software and Engineering Tools

| Software         | Application                                   |
| ---------------- | --------------------------------------------- |
| ANSYS Maxwell 3D | Electromagnetic modelling and simulation      |
| MATLAB           | Numerical analysis and performance evaluation |
| FreeCAD          | CAD development and mechanical design         |
| KiCad            | Future controller PCB development             |

## 6. Electromagnetic Analysis

The next development stage involves establishing the electromagnetic characteristics of the motor.

The planned investigations include:

**Magnetic Field Analysis**

- Magnetic flux density distribution.
- Air-gap flux density.
- Magnetic flux linkage.
- Magnetic field interaction between the rotor magnets and stator.

**Motor Performance**

- Electromagnetic torque.
- Back electromotive force (Back-EMF).
- Torque ripple.
- Phase current characteristics.
- Electromagnetic losses.

**Thermal and Mechanical Analysis**

- Copper losses.
- Core losses.
- Temperature distribution.
- Rotor mechanical integrity.
- Structural considerations at operating speed.

## 7. Intended Application

The primary motivation behind this project is the development of a compact actuator for a robotic arm.

Axial flux motors offer an interesting design opportunity because of their short axial length and potential for high torque density.

The long-term objective is to integrate the developed motor with a suitable reduction mechanism and motor controller for robotic joint actuation.

## 8. Current Development Status

\<PRIVATE_STATUS>

**Stage: Electromagnetic Geometry Development**

The initial dual-rotor and central stator assemblies have been constructed in ANSYS Maxwell 3D.

The project is currently progressing toward stator winding development and electromagnetic simulation.

No validated torque, efficiency, or thermal performance results are available yet.

\</PRIVATE_STATUS>

## 9. Future Work

1. Finalize the stator winding configuration.
2. Assign winding phases and electrical excitation.
3. Verify permanent magnet and core material properties.
4. Configure the electromagnetic simulation.
5. Analyze air-gap flux density and magnetic flux distribution.
6. Evaluate torque production and torque ripple.
7. Calculate back-EMF and electrical characteristics.
8. Investigate electromagnetic losses and thermal behaviour.
9. Optimize the motor geometry for robotic actuator integration.
10. Develop a compatible motor drive and control system.

## 10. Project Objective

The ultimate goal is to develop a custom axial flux motor from its electromagnetic geometry to a validated actuator design, gaining practical experience in electric machine design, electromagnetic simulation, and robotic actuator development.

---

**Project Category:** Electrical Machine Design | Robotics | Electromagnetic Simulation

**Primary Software:** ANSYS Maxwell 3D

**Development Status:** Ongoing
