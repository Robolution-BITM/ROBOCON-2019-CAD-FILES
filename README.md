# Rb_19 CAD Models (ABU Robocon 2019)

3D CAD models (in neutral `.STEP` / `.step` format) for our **MR1** and **MR2** robots designed for **ABU Robocon 2019 — "Sharing the Knowledge" (Great Urtuu)**.

## Problem Statement

Inspired by the traditional Mongolian *Urtuu* (relay messenger) system, ABU Robocon 2019 challenged teams to build two collaborative robots—**MR1 (Messenger Robot 1)** and **MR2 (Messenger Robot 2)**—to deliver a message pass (**Gerege**) across an obstacle course and reach the mountain summit:

* **MR1 (Wheeled Robot):** Starts from the home zone, navigates the initial arena, and hands over the **Gerege** to MR2 in the relay zone. MR1 must also collect and throw **Shagai** (tetrahedral ankle-bone pieces) into the Shagai Throwing Zone to score points and unlock MR2's ascent.
* **MR2 (Four-Legged Walking Robot):** Receives the **Gerege** from MR1, traverses uneven terrain (sand dune, tussock, and rope obstacles) strictly using legged locomotion, climbs the mountain (*Urtuu*), and raises the Gerege at the summit to achieve **Uukhai** (victory).

## Our Approach

### MR1 — Agile Wheeled Relay & Shagai-Throwing Robot
* **Holonomic Drivetrain:** Built an omnidirectional base (`drive_MR1_final.STEP`, `omni_final.STEP`) using structural aluminum channels (`drive_base_channel_*`, `L chanel2x2in.STEP`), coupled drive motors (`Drive Motor.STEP`, `couplor.STEP`, `shaft 8 mm.STEP`), and bearings (`Bearing 2.STEP`). This enables fast translation and precise alignment for both Gerege handover and Shagai aiming.
* **Pneumatic Gripping & Linear Lift:** Designed a dual-jaw gripper (`gripper_left.STEP`, `Right gripper.STEP`, `Gripper Base.STEP`) actuated by a pneumatic piston (`Gripper piston base.STEP`) to securely handle the Gerege and Shagai. A lead-screw, rack, and linear slider assembly (`lift_screw.STEP`, `rack.STEP`, `slider_part.STEP`, `sliding surface 600x400.STEP`) provides controlled elevation and positioning.
* **Pneumatic Throwing / Striking Mechanism:** Used multi-stroke pneumatic cylinders (150 mm, 200 mm, and 500 mm variants with Y-joints) coupled with a `striker_with_rod.STEP`, `striking plate.STEP`, and `inclined_base.STEP` to deliver repeatable launch force for throwing Shagai accurately into the scoring zone.

### MR2 — Compact Stepper-Driven Walking Robot
* **Controlled Belt-Drive Actuation:** Used **NEMA 17 stepper motors with T5 timing pulleys** (`NEMA 17 with T5 Pulley.step`) mounted between upper and lower drive plates (`drive above.step`, `drive below.step`, `motor upper clamp.step`) and supported by `instrument ball bearing_68_am.step` for repeatable, high-torque stepping over uneven obstacles.
* **Compact Pneumatic Actuation:** Integrated a lightweight pneumatic cylinder and piston (`pnematic cylinder.STEP`, `piston 25.step`) to handle Gerege clamping/raising without adding bulky electric actuators.
* **Rigid, Lightweight Frame:** Structured around a central `Base.step`, `base clamp mr2.step`, and modular housing/shaft components (`Cuerpo.step`, `Tapa.step`, `Eje.step`) to keep overall mass low while maintaining stability on inclines.

## Main Assemblies

Open these files first to view the complete robot assemblies:

| Robot | Main Assembly File | File Size | Notable Sub-Assemblies |
| :--- | :--- | :--- | :--- |
| **MR1** | `MR1/MR1.STEP` | 5.56 MB | `drive_MR1_final.STEP`, `omni_final.STEP`, `pnematic cylinder assm with y joint.STEP` |
| **MR2** | `MR2/MR2.step` | 4.34 MB | `NEMA 17 with T5 Pulley.step`, `pnematic cylinder.STEP` |

## Repository Structure

```text
Rb_19-CAD-Models-master/
├── MR1/        # 61 STEP files — Full MR1 assembly, drivetrain, gripper, lift, pneumatics, and frame parts
├── MR2/        # 20 STEP files — Full MR2 assembly, NEMA 17 drive components, pneumatics, and hardware
└── README.md
