# Hi, I'm Jeason.Liu (刘峻丞)

**Embedded Software & AIoT Systems Engineer** · `STM32 / ESP32 / MSPM0` · `FreeRTOS` · `4-Layer Industrial PCB` · `AI-Native Engineering`

专注 **MCU/RTOS 工业控制与 AIoT 智能硬件**，具备从 **原理图/四层工业 PCB 硬件设计 → 裸机/FreeRTOS 固件 → 4G/MQTT 云端 → Android 跨端 App** 的全链路独立闭环交付能力；同时自研开源 **`agent-*` 软硬件与跨端自动化工程底座**，把芯片手册约束、EMC 降额、寄存器真值与自动化测试固化成确定性工程门禁。

- 📍 **Location**: Guangzhou, China
- 🎓 **Education**: B.Eng. in Internet of Things Engineering, Guangzhou College of Commerce (Class of 2027)
- 🏆 **Awards**: 全国大学生嵌入式芯片与系统设计竞赛 **全国二等奖**（队长）、传智杯 AIoT **全国三等奖**（队长）等 **7 项国/省奖**
- 📫 **Contact**: `3081795804@qq.com`

---

## 🔧 Core Engineering Stack

| Domain | Technologies & Engineering Practices |
| :--- | :--- |
| **MCU & RTOS** | `C / C++` · `STM32F407 / F103 / G431 / H743` · `ESP32-P4 / S3 / C6` · `MSPM0` · `CH32V (RISC-V)` · `FreeRTOS` · `BSP-APP-TASK` 三层解耦架构 · 状态机 · `ELF32` 栈水位门禁 |
| **Hardware, Schematic & EMC** | `EasyEDA Pro (嘉立创 EDA)` · **四层工业控制板 PCB（450+ 器件 / 0-DRC）** · `24V` 三级防浪涌与 TVS 残压级差配合 · 光耦 / P-MOS 高边电磁阀 / 220VAC 继电器爬电隔离 · `50Ω` 射频匹配 |
| **Bus, Protocol & GUI** | `UART+DMA+RingBuffer` · `RS485 / CAN / RMII Ethernet / NFC` · `SPI / I2C / I2S` · `MQTT` · `4G Cat.1/GNSS` · 自定义 CRC16 二进制帧 · `LVGL 9` · `MIPI-DSI` |
| **AI-Native Engineering** | **开源 `agent-*` 五件套（EDA → MCU/HIL → Browser → Mobile → Desktop）** · **Obsidian 人机共读工程知识库** · 垂直领域可执行 `SKILL.md` 与 `MCP Server` |

---

## 🛠️ `agent-*` AI-Native Hardware & Cross-Surface Suite（自研开源自动化底座）

> 从 **硬件原理图/EMC 审查 → 单片机寄存器/HIL 闭环 → Web / 桌面 / 移动真机** 的全栈确定性 Agent 执行引擎（零运行时冗余依赖，均原生支持 CLI 与 MCP）：

| Repository | Layer | Highlights |
| :--- | :--- | :--- |
| **[agent-eda-flow](https://github.com/linxi27667/agent-eda-flow)** | `Hardware EDA & EMC` | **嘉立创 EDA 原理图与四层工业板工程引擎**｜开画前五表硬件冻结门禁、**13 个国标 EMC 验证工业电路积木块**、网表隐形短路/浪涌降额审计，一键导出 `hardware_spec.json` + C11 `board_pins.h` + PCB 约束单（8 工具 MCP） |
| **[agent-mcu-flow](https://github.com/linxi27667/agent-mcu-flow)** | `MCU Firmware & HIL` | **跨芯片单片机全流程与硬件在环（HIL）平台**｜支持 `STM32 / ESP32 / MSPM0 / CH32V`；黄金时钟基底 + CubeMX CLI、零依赖 `CMSIS-SVD` 寄存器与 `HardFault` 解码、`ELF32` 栈内存门禁与纯 C 宿主机状态机单测（16 工具 MCP） |
| **[agent-browser-bridge](https://github.com/linxi27667/agent-browser-bridge)** | `Browser & Desktop CDP` | **跨浏览器与桌面统一自动化底座（v0.8.0）**｜专用 Profile 身份校验、混合 `@ref` 语义快照、多 Agent 标签租约防冲突与增量 Diff，132 项单测通过 |
| **[agent-mobile-auto](https://github.com/linxi27667/agent-mobile-auto)** | `Android & iOS Device` | **跨平台移动真机自动化底座（`u2/ADB` + `WDA/pmd3`）**｜L1/L2 紧凑快照、SoM 标注截图、`ego-lite` 语义定位与热连接 Daemon（17 工具 MCP） |
| **[agent-desktop](https://github.com/linxi27667/agent-desktop)** | `Windows Native UIA` | **Rust 原生受控 Windows 桌面自动化引擎**｜原生 UIA 读写分离、非阻塞窗口恢复与单进程原子批量执行，245 项集成测试通过 |

---

## 🚀 Flagship Embedded & Desktop Projects（嵌入式系统与工具代表作）

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| **[xiaozhi_p4](https://github.com/linxi27667/xiaozhi_p4)** | `ESP32-P4/C6/S3` `LVGL 9` `MCP` `ESP-DL` | **全国嵌入式竞赛二等奖**｜P4 触控中控 + C6 无线协处理 + 三层 S3 分布式架构；MCP 受约束工具调用、1024×600 面板、二进制 MQTT 协议与并发内存峰值治理 |
| **[garden](https://github.com/linxi27667/garden)** | `ESP32-S3` `MQTT` `MCP` `3D Twin` | **「云亭智联」AIoT 智慧庭院**｜主从协同控制、从机本地火灾熔断安全闭环、语音/MCP 联动与 3D 数字孪生 |
| **[esp_mosicrokey](https://github.com/linxi27667/esp_mosicrokey)** | `ESP32-S31` `Lua` `LVGL` `AI` | **MosiCrokey 双 AI 掌上终端固件**｜集成小智语音、ESPClaw、受限沙箱 Lua 游戏运行环境与 LVGL 交互界面 |
| **[Mspm0_Track_Car](https://github.com/linxi27667/Mspm0_Track_Car)** | `MSPM0G3507` `PID` `ESP-01S` `Python` | **5ms 实时闭环循迹系统**｜灰度位置环 + 编码器速度双环 PID、电机安全输出闸门与 Wi-Fi 远程实时调参上位机 |
| **[Mcu_Bsp_Toolkit](https://github.com/linxi27667/Mcu_Bsp_Toolkit)** | `C` `STM32` `MSPM0` `FreeRTOS` | **`BSP-APP-TASK` 三层分离嵌入式实践库**｜驱动层与原子业务层完全解耦，仅替换顶层即可在裸机时标切片与 FreeRTOS 任务间无痛切换 |
| **[Pyqt_Rtt_Viewer](https://github.com/linxi27667/Pyqt_Rtt_Viewer)** | `Python` `PyQt5` `PyOCD` `SEGGER RTT` | **独立 ARM Cortex-M SEGGER RTT 主机查看器**｜脱离官方 J-Link 工具，经 PyOCD 支持 DAPLink / ST-Link 读写 RTT 环形缓冲、彩色日志与实时波形 |
| **[LexiGlass](https://github.com/linxi27667/LexiGlass)** | `Rust` `Tauri v2` `JavaScript` | **琉璃记桌面效率工具**｜基于 Rust + Tauri v2 的现代毛玻璃全能记忆软件与大屏角落悬浮「随手记」气泡窗 |

> **工业硬件与商业量产闭环（商业项目，源码未公开）**：
> - **STM32F407 多联工业同步控制固件**：1～12 柱主从同固件、RS485 编码器高度闭环比例阀 PWM 调平、40mm 超差/急停本地安全停机、16 字节 CRC16 双通道帧与 Ymodem Bootloader。
> - **STM32F407 + 4G/GNSS/以太网/NFC 四层工业控制板**：`160×120 mm` 四层 PCB（450+ 器件、IEC 60664-1 220VAC 爬电净距 `>=2.62mm`、50Ω 零残桩射频、全门禁 0-DRC 定版）。
> - **跨端工业移动 App（Android）**：Vue/H5 + Capacitor + Java 原生升级插件 + 多仓实时库存镜像与电子签收双轨回写 ERP。

<details>
<summary>📦 <b>Early Labs, UI Simulators & Single-Module Demos（点击展开 10 个早期实验与课程归档仓库）</b></summary>
<br>

| Repository | Type | Notes |
| :--- | :--- | :--- |
| [Esp32p4_Lvgl_Demo](https://github.com/linxi27667/Esp32p4_Lvgl_Demo) | `Demo` | ESP32-P4 MIPI-DSI LVGL v9 触控界面移植与显示演示 |
| [Lvgl_Smarthome_Sim](https://github.com/linxi27667/Lvgl_Smarthome_Sim) | `Simulator` | LVGL v9 智能家居 UI 桌面无板级模拟器 |
| [Esp32_Yinling_Care](https://github.com/linxi27667/Esp32_Yinling_Care) | `Lab / Demo` | 小智 AI + MCP + ESP-NOW 智慧养老多节点通信实验 |
| [Esp32s3_Vision_Yolo](https://github.com/linxi27667/Esp32s3_Vision_Yolo) / [Esp32s3_Vision_Assist](https://github.com/linxi27667/Esp32s3_Vision_Assist) | `Lab / Demo` | ESP32-S3 双核边缘视觉检测、大分区 YOLO 模型推理与 Web 实时图传实验 |
| [esp32s31-linux-lab](https://github.com/linxi27667/esp32s31-linux-lab) | `Lab` | ESP32-S31 核心板嵌入式 Linux 以太网与 SSH Bring-up 记录 |
| [Stm32g431_Freertos_Lab](https://github.com/linxi27667/Stm32g431_Freertos_Lab) / [Esp32s3_Contest_Lab](https://github.com/linxi27667/Esp32s3_Contest_Lab) | `Lab` | 串口 `IDLE+DMA+RingBuffer` 通信范式与 `HAL/APP/Task` 三层竞赛模板 |
| [Mspm0_Line_Follower](https://github.com/linxi27667/Mspm0_Line_Follower) | `Lab / Demo` | MSPM0G3507 早期单模块循迹实验固件（完整双环版见 `Mspm0_Track_Car`） |
| [Cinnamoroll_Desk](https://github.com/linxi27667/Cinnamoroll_Desk) | `Demo` | 基于 RustDesk 客户端二次开发的主题定制远程桌面练习 |

</details>

---

## 🧠 Engineering Philosophy

> **AI 是杠杆，架构边界与确定性验收才是护城河。**
>
> 日常研发维护一套 **Obsidian 人机共读知识库**（涵盖嵌入式软硬件底层、原厂芯片手册与整板逐颗原理图精讲、网络运维、制造系统与 Agent 工程 Spec）及 **30+ 可执行 Agent Skills**，将“五表硬件冻结、代码三层解耦、ISR 边界、网表真值与 DRC 门禁、HIL 实机验收”固化为机器可读约束——让 AI 懂工程，让自己聚焦系统架构与软硬闭环。
