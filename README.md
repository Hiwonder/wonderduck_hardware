<div align="center">

<img src="https://raw.githubusercontent.com/Hiwonder/wonderduck/main/docs/media/color-lineup.jpg" alt="Hiwonder WonderDuck Hardware Lineup" width="100%" />

# WonderDuck Hardware

**Open-Source 3D Mechanical STL Parts & PCB Schematics for the Hiwonder WonderDuck Bipedal Robot**

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-orange.svg)](LICENSE)
[![3D Parts](https://img.shields.io/badge/3D%20Models-45%20STL%20Files-blue.svg)](#3d-mechanical-files)
[![PCB Schematics](https://img.shields.io/badge/PCB-RK3566--EXP%20%2B%20PWR-green.svg)](#pcb-schematics)
[![Main Repo](https://img.shields.io/badge/Software-Hiwonder%2Fwonderduck-black.svg)](https://github.com/Hiwonder/wonderduck)

[**Buy Fully Assembled Kit**](https://www.hiwonder.com/products/wonderduck?variant=44712030797911&utm_source=gi) · [**Main Software Repo**](https://github.com/Hiwonder/wonderduck) · [**RL Training Repo**](https://github.com/Hiwonder/wonderduck_rl) · [**Online Simulator**](https://wonderrl.hiwonder.com/WonderDuck/Simulator/) · [**Official Wiki**](https://wiki.hiwonder.com/projects/WonderDuck/en/latest/)

**English** | [简体中文](README_zh.md)

</div>

---

## Overview

This repository provides the open-source **3D mechanical structural files** and **PCB schematics** for **Hiwonder WonderDuck** — a 15-DOF bipedal robot engineered for reinforcement learning, AI vision, and embodied AI research.

Whether you want to print custom-colored outer shells, inspect internal dual-axis bearing clearances, design custom head/sensor mounts, or build peripheral expansions onto the RK3566 and power distribution boards, every file here matches the production hardware.

> [!TIP]
> Prefer to jump straight into training and Sim2Real without assembling hardware? WonderDuck also ships **100% pre-assembled and factory-calibrated** from the [Hiwonder Official Store](https://www.hiwonder.com/products/wonderduck?variant=44712030797911&utm_source=gi) and [Amazon US](https://www.amazon.com/dp/B0HT3L5KDB).

---

## WonderDuck Open-Source Ecosystem

| Component | Repository / Link | Role |
| :--- | :--- | :--- |
| **Hardware CAD & PCB** | **[Hiwonder/wonderduck_hardware](https://github.com/Hiwonder/wonderduck_hardware)** *(this repo)* | Printable 3D shell/bracket STL parts and PCB schematics (`CC BY-NC-SA 4.0`) |
| **Onboard Control Runtime** | **[Hiwonder/wonderduck](https://github.com/Hiwonder/wonderduck)** | Rust real-time control daemon (`robotd`), ONNX policy runner, servo bus & sensors |
| **Web Console (Studio)** | **[Hiwonder/wonderduck_studio](https://github.com/Hiwonder/wonderduck_studio)** | Web UI (`:8090`) for calibration, action editing & ONNX deployment |
| **RL Training Stack** | **[Hiwonder/wonderduck_rl](https://github.com/Hiwonder/wonderduck_rl)** | MuJoCo Warp PPO training (`mjlab` + `rsl_rl`), MJCF model & ONNX export |
| **Online Simulator** | **[wonderrl.hiwonder.com](https://wonderrl.hiwonder.com/WonderDuck/Simulator/)** | Quick browser try-out of built-in policies |

---

## Hardware Architecture Showcase

<table>
  <tr>
    <td align="center" width="34%">
      <img src="https://raw.githubusercontent.com/Hiwonder/wonderduck/main/docs/media/hw-rk3566.jpg" alt="RK3566 Core Board" width="100%" /><br />
      <sub><b>RK3566 Core Controller</b></sub><br />
      <sub>Quad-core A55 · 1 TOPS NPU · 1 GB RAM</sub>
    </td>
    <td align="center" width="34%">
      <img src="https://raw.githubusercontent.com/Hiwonder/wonderduck/main/docs/media/hw-at32.jpg" alt="Wonderduck-PWR_V1.0 AT32 Board" width="100%" /><br />
      <sub><b>AT32 Co-Processor &amp; Power</b></sub><br />
      <sub>Real-time bus · dual IMU · 7–12 V DC</sub>
    </td>
    <td align="center" width="32%" rowspan="2">
      <img src="https://raw.githubusercontent.com/Hiwonder/wonderduck/main/docs/media/hw-head.jpg" alt="WonderDuck Head & Neck Assembly" width="100%" /><br />
      <sub><b>Head &amp; 2-Axis Neck Assembly</b></sub><br />
      <sub>8 MP IMX219 · TOF200C · motorized beak</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="34%">
      <a href="https://www.hiwonder.com/products/hx-08lcm"><img src="https://raw.githubusercontent.com/Hiwonder/wonderduck/main/docs/media/hw-servos.jpg" alt="HX-08LCM Coreless Magnetic Encoder Bus Servo" width="100%" /></a><br />
      <sub><b><a href="https://www.hiwonder.com/products/hx-08lcm">HX-08LCM Coreless Servos</a></b></sub><br />
      <sub>Magnetic encoder · 8 kg·cm · 0.06 s/60°</sub>
    </td>
    <td align="center" width="34%">
      <img src="https://raw.githubusercontent.com/Hiwonder/wonderduck/main/docs/media/hw-frame.jpg" alt="Dual-Axis Aluminum Alloy Frame" width="100%" /><br />
      <sub><b>Dual-Axis Alloy Frame</b></sub><br />
      <sub>Dual bearings · metal servo horns</sub>
    </td>
  </tr>
</table>

---

## 3D Mechanical Files

The `3D/` directory contains **45 `.stl` parts** organized into five sub-assemblies:

| Directory | Parts (`count`) | Included Components |
| :--- | :--- | :--- |
| [`3D/01_trunk/`](3D/01_trunk/) | `8` STL files | `left_trunk_shell`, `right_trunk_shell`, `dual_servo_connector`, `neck_mount`, `battery_cover`, `pcb_cover`, `pcb_mount`, `pcb_spacer` |
| [`3D/02_head/`](3D/02_head/) | `10` STL files | `head_top_shell`, `head_lower_shell`, `face`, `beak`, `tof_housing`, `fan_mount`, `yaw_bearing_mount`, `yaw_servo_horn_mount`, `yaw_servo_bracket`, `beak_servo_horn` |
| [`3D/03_neck/`](3D/03_neck/) | `3` STL files | `neck_coupler`, `pitch_u_bracket`, `pitch_servo_horn` |
| [`3D/04_left_leg/`](3D/04_left_leg/) | `12` STL files | `hip_yaw_short_u`, `hip_yaw_servo_horn`, `hip_roll_cross_cover`, `hip_roll_u_bracket`, `hip_pitch_left/right_l_bracket`, `upper_leg_guard`, `knee_short/long_u_bracket`, `foot_plate`, `foot_connector`, `foot_pad` |
| [`3D/05_right_leg/`](3D/05_right_leg/) | `12` STL files | Mirrored right-leg brackets, guards, servo horns, knee joints &amp; foot assembly |

### Recommended 3D Printing Guidelines
- **Outer Shells & Beak** (`trunk_shell`, `head_*`, `face`, `beak`, `upper_leg_guard`, `foot_pad`): PLA / PETG / ABS at `0.16–0.20 mm` layer height, `20–30%` gyroid infill, supports on overhangs.
- **Load-Bearing Mounts & Horns** (`neck_coupler`, `*_servo_horn`, `*_bracket`, `pcb_mount`): PETG, ABS, or Carbon-Fiber Nylon (`PA-CF`) at `40–60%+` infill with `4+` perimeters; production structural frames use hard aluminum alloy and metal servo horns.

---

## PCB Schematics

The `PCB/` directory includes full electrical schematics for hardware inspection and custom peripheral expansion:

| File | Board | Key Coverage |
| :--- | :--- | :--- |
| [`PCB/SCH_RK3566-EXP_V1.0.pdf`](PCB/SCH_RK3566-EXP_V1.0.pdf) | **RK3566 Carrier / Expansion Board** | RK3566 module interfaces, MIPI CSI camera, USB/UART, Wi-Fi, audio codec, microSD &amp; expansion headers |
| [`PCB/Wonderduck-PWR_V1.0.pdf`](PCB/Wonderduck-PWR_V1.0.pdf) | **Power Distribution & AT32 Co-Processor Board** | 7–12 V DC XT30 input, power switching/regulation, AT32 MCU, IMU &amp; serial servo bus channels |

---

## Key Electrical & Mechanical Specifications

| Item | Specification |
| :--- | :--- |
| **Dimensions & Weight** | `158.6 × 143.9 × 285.8 mm` · `815 g` |
| **Degrees of Freedom** | `15 DOF` |
| **Servos** | [`HX-08LCM`](https://www.hiwonder.com/products/hx-08lcm) coreless magnetic-encoder serial bus servos (`8 kg·cm`, `0.06 s/60°`) + [`HTS-01A`](https://www.hiwonder.com/products/hx-08lcm) micro bus servo |
| **Compute** | Quad-core `RK3566` Cortex-A55 (`1 TOPS NPU`, `1 GB RAM`, `32 GB microSD`) + `AT32` co-processor |
| **Sensors** | `8 MP` IMX219 camera, dual `QMI8658` 6-axis IMUs, `TOF200C` (`VL53L0X`, up to `2 m`), mic &amp; speaker |
| **Battery** | `7.4 V 2200 mAh 10C` LiPo + `8.4 V 2 A` charger |

---

## Next Steps

- **Flash & Run Robot Software**: See [Hiwonder/wonderduck](https://github.com/Hiwonder/wonderduck)
- **Calibrate & Test in Web Console**: See [Hiwonder/wonderduck_studio](https://github.com/Hiwonder/wonderduck_studio)
- **Train Custom PPO Policies in MuJoCo Warp**: See [Hiwonder/wonderduck_rl](https://github.com/Hiwonder/wonderduck_rl)
- **Wiki & Community**: [Official Wiki](https://wiki.hiwonder.com/projects/WonderDuck/en/latest/) · [Global Forum](https://forum.hiwonder.com/)

## License

All 3D models and PCB schematics in this repository are licensed under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**. See [LICENSE](LICENSE) (and [LICENSES](LICENSES)).
