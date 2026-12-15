<div align="center">

<img src="https://raw.githubusercontent.com/Hiwonder/wonderduck/main/docs/media/color-lineup.jpg" alt="幻尔科技 WonderDuck 四色开源硬件展示" width="100%" />

# WonderDuck Hardware

**幻尔科技 WonderDuck 开源双足机器鸭全套 3D 结构件（STL）与硬件原理图**

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-orange.svg)](LICENSE)
[![3D Parts](https://img.shields.io/badge/3D%20结构件-45%20个%20STL-blue.svg)](#3d-结构件目录)
[![PCB Schematics](https://img.shields.io/badge/硬件原理图-RK3566--EXP%20%2B%20PWR-green.svg)](#pcb-硬件原理图)
[![Main Repo](https://img.shields.io/badge/软件主仓-Hiwonder%2Fwonderduck-black.svg)](https://github.com/Hiwonder/wonderduck)

[**购买成品整机**](https://detail.tmall.com/item.htm?id=1098489279281) · [**国内产品官网**](https://hiwonder.com.cn/product-detail/WonderDuck.html) · [**软件主仓库**](https://github.com/Hiwonder/wonderduck) · [**RL 训练工程**](https://github.com/Hiwonder/wonderduck_rl) · [**体验在线仿真器**](https://wonderrl.hiwonder.com.cn/WonderDuck/Simulator/)

[English](README.md) | **简体中文**

</div>

---

## 简介

本仓库开放 **WonderDuck 开源双足机器鸭**的全部 **3D 打印结构文件（STL）** 与 **核心电路板硬件原理图（PDF）**。

无论是自行打印多色个性化外壳、检查双轴支撑关节装配尺寸、二次开发定制头部/外设扩展支架，还是研究 RK3566 主控与电源管理架构，本仓库均提供与出厂量产硬件一致的设计文件。

> [!TIP]
> 如果你希望直接上手强化学习训练与 Sim-to-Real 部署，WonderDuck **支持成品整机发货（出厂已完成组装与标定，无需自行拼装）**：[天猫官方店购买](https://detail.tmall.com/item.htm?id=1098489279281) · [海外官方商城](https://www.hiwonder.com/products/wonderduck?variant=44712030797911&utm_source=gi) · [Amazon US](https://www.amazon.com/dp/B0HT3L5KDB)。

---

## WonderDuck 开源生态联动

| 组件 | 仓库 / 入口 | 职责定位 |
| :--- | :--- | :--- |
| **开源硬件与结构** | **[Hiwonder/wonderduck_hardware](https://github.com/Hiwonder/wonderduck_hardware)** *（本仓库）* | 45 个 3D 结构零件（STL）与扩展板 / 电源板原理图（`CC BY-NC-SA 4.0`） |
| **板端主控运行时** | **[Hiwonder/wonderduck](https://github.com/Hiwonder/wonderduck)** | Rust 实时主控守护进程 `robotd`、ONNX 策略推理与传感器驱动 |
| **Web 控制台 (Studio)** | **[Hiwonder/wonderduck_studio](https://github.com/Hiwonder/wonderduck_studio)** | `:8090` 网页控制台、IMU 标定、舵机调试与 `.onnx` 部署 |
| **强化学习训练工程** | **[Hiwonder/wonderduck_rl](https://github.com/Hiwonder/wonderduck_rl)** | MuJoCo Warp PPO 训练栈（`mjlab` + `rsl_rl`）、MJCF 与 ONNX 导出 |
| **在线浏览器仿真器** | **[wonderrl.hiwonder.com.cn](https://wonderrl.hiwonder.com.cn/WonderDuck/Simulator/)** | 浏览器内快速体验内置动作策略（[海外英文版](https://wonderrl.hiwonder.com/WonderDuck/Simulator/)） |

---

## 核心硬件视觉一览

<table>
  <tr>
    <td align="center" width="34%">
      <img src="https://raw.githubusercontent.com/Hiwonder/wonderduck/main/docs/media/hw-rk3566.jpg" alt="自研 RK3566 主控核心板" width="100%" /><br />
      <sub><b>自研 RK3566 主控核心板</b></sub><br />
      <sub>四核 A55 · 1 TOPS NPU · 1 GB 内存</sub>
    </td>
    <td align="center" width="34%">
      <img src="https://raw.githubusercontent.com/Hiwonder/wonderduck/main/docs/media/hw-at32.jpg" alt="Wonderduck-PWR_V1.0 电源与 AT32 协处理器板" width="100%" /><br />
      <sub><b>AT32 协处理器与供电板</b></sub><br />
      <sub>实时舵机总线 · 双 IMU · 7–12V 供电</sub>
    </td>
    <td align="center" width="32%" rowspan="2">
      <img src="https://raw.githubusercontent.com/Hiwonder/wonderduck/main/docs/media/hw-head.jpg" alt="WonderDuck 多模态头部与颈部总成" width="100%" /><br />
      <sub><b>多模态头部与两轴颈部</b></sub><br />
      <sub>800W 摄像头 · TOF200C · 可动喙部</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="34%">
      <a href="https://www.hiwonder.com/products/hx-08lcm"><img src="https://raw.githubusercontent.com/Hiwonder/wonderduck/main/docs/media/hw-servos.jpg" alt="HX-08LCM 空心杯磁编码总线舵机" width="100%" /></a><br />
      <sub><b><a href="https://www.hiwonder.com/products/hx-08lcm">HX-08LCM 空心杯总线舵机</a></b></sub><br />
      <sub>磁编码 · 8 kg·cm · 0.06 s/60° 钢齿</sub>
    </td>
    <td align="center" width="34%">
      <img src="https://raw.githubusercontent.com/Hiwonder/wonderduck/main/docs/media/hw-frame.jpg" alt="双轴支撑铝合金承重框架" width="100%" /><br />
      <sub><b>双轴铝合金承重框架</b></sub><br />
      <sub>双轴承支撑 · 金属主副舵盘</sub>
    </td>
  </tr>
</table>

---

## 3D 结构件目录

`3D/` 目录共包含 **45 个 `.stl` 零件模型**，按整机五大装配部件归类：

| 目录 | 文件数 | 包含零件 |
| :--- | :--- | :--- |
| [`3D/01_trunk/`](3D/01_trunk/) | `8` 个 STL | `left_trunk_shell`、`right_trunk_shell`、`dual_servo_connector`、`neck_mount`、`battery_cover`、`pcb_cover`、`pcb_mount`、`pcb_spacer` |
| [`3D/02_head/`](3D/02_head/) | `10` 个 STL | `head_top_shell`、`head_lower_shell`、`face`、`beak`、`tof_housing`、`fan_mount`、`yaw_bearing_mount`、`yaw_servo_horn_mount`、`yaw_servo_bracket`、`beak_servo_horn` |
| [`3D/03_neck/`](3D/03_neck/) | `3` 个 STL | `neck_coupler`、`pitch_u_bracket`、`pitch_servo_horn` |
| [`3D/04_left_leg/`](3D/04_left_leg/) | `12` 个 STL | `hip_yaw_short_u`、`hip_yaw_servo_horn`、`hip_roll_cross_cover`、`hip_roll_u_bracket`、`hip_pitch_left/right_l_bracket`、`upper_leg_guard`、`knee_short/long_u_bracket`、`foot_plate`、`foot_connector`、`foot_pad` |
| [`3D/05_right_leg/`](3D/05_right_leg/) | `12` 个 STL | 右腿镜像支架、护板、舵盘、膝关节支架与足部组件 |

### 3D 打印建议
- **外观件与外壳**（躯干壳体、头部壳体、面部、喙部、腿部护板等）：推荐 PLA / PETG / ABS，`0.16–0.20 mm` 层高，`20–30%` 陀螺仪填充，悬垂部分加支撑。
- **受力连接件与舵盘**（颈部连接件、舵盘支架、PCB 固定座等）：推荐 PETG、ABS 或碳纤增强尼龙（`PA-CF`），`40–60%` 及以上填充，壁厚 ≥ 4 层（量产整机主体承重框采用硬质铝合金与金属舵盘）。

---

## PCB 硬件原理图

`PCB/` 目录提供两块核心板卡的完整原理图 PDF，便于查看供电架构与外设扩展接口：

| 文件 | 板卡 | 说明 |
| :--- | :--- | :--- |
| [`PCB/SCH_RK3566-EXP_V1.0.pdf`](PCB/SCH_RK3566-EXP_V1.0.pdf) | **RK3566 主控扩展板** | 核心板接口、MIPI CSI 摄像头、USB/UART、Wi-Fi、音频编解码与 microSD 等 |
| [`PCB/Wonderduck-PWR_V1.0.pdf`](PCB/Wonderduck-PWR_V1.0.pdf) | **电源管理与 AT32 协处理器板** | XT30（7–12 V）电源输入、电源开关与稳压电路、AT32 MCU、IMU 及总线舵机接口 |

---

## 整机核心参数

| 项目 | 规格 |
| :--- | :--- |
| **尺寸与重量** | `158.6 × 143.9 × 285.8 mm` · `815 g` |
| **自由度** | `15 自由度` |
| **关节舵机** | [`HX-08LCM`](https://www.hiwonder.com/products/hx-08lcm) 空心杯磁编码智能总线舵机（`8 kg·cm`、`0.06 s/60°`）+ [`HTS-01A`](https://www.hiwonder.com/products/hx-08lcm) 微型高速总线舵机 |
| **计算平台** | 四核 `RK3566` Cortex-A55（`1 TOPS NPU`、`1 GB` 内存、`32 GB` microSD）+ `AT32` 协处理器 |
| **传感器** | `800 万像素` IMX219 摄像头、双 `QMI8658` 六轴 IMU、`TOF200C` 测距（最远 `2 m`）、麦克风 & 扬声器 |
| **电池与电源** | `7.4 V 2200 mAh 10C` 锂电池，标配 `8.4 V 2 A` 充电器 |

---

## 相关仓库与资源

- **板端固件与控制程序**：[Hiwonder/wonderduck](https://github.com/Hiwonder/wonderduck)
- **Web 调试控制台**：[Hiwonder/wonderduck_studio](https://github.com/Hiwonder/wonderduck_studio)
- **强化学习训练与 ONNX 导出**：[Hiwonder/wonderduck_rl](https://github.com/Hiwonder/wonderduck_rl)
- **课程与交流社区**：[幻尔课程中心](https://hiwonder.com.cn/course.html) · [Hiwonder 中文社区](https://forum.hiwonder.com.cn/)

## 开源协议

本仓库中的所有 3D 结构文件与 PCB 原理图均采用 **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** 协议发布。详情见 [LICENSE](LICENSE)（及 [LICENSES](LICENSES)）。
