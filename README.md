# Hi, I'm Jeason.Liu (刘峻丞)

**Embedded Software & AIoT Systems Engineer** · `STM32 / ESP32 / MSPM0` · `FreeRTOS` · `4-Layer Industrial PCB` · `AI-Native Engineering`

专注 **MCU/RTOS 工业控制与 AIoT 智能硬件**，具备从 **原理图/四层工业 PCB 硬件协同 → 裸机/FreeRTOS 固件 → 4G/MQTT 云端 → Android 跨端 App** 的全链路独立交付能力；同时自研开源 **`agent-*` 软硬件与跨端工程自动化七件套**，并维护 **Obsidian 人机共读工程知识库**，把芯片手册约束、EMC 降额、寄存器真值、PCB 八门禁与自动化验收固化为机器可执行规范。

- 📍 **Location**: Guangzhou, China
- 🎓 **Education**: B.Eng. in Internet of Things Engineering, Guangzhou College of Commerce (Class of 2027)
- 🏆 **Awards**: 全国大学生嵌入式芯片与系统设计竞赛 **全国二等奖**（队长）、传智杯 AIoT **全国三等奖**（队长）、蓝桥杯嵌入式省三等 **7 项国/省奖**
- 🧭 **Leadership**: 多次国/省赛队长 · 企业 **4 人技术/数字化小组组长** 实践（任务拆解、排期看板与发版/数据变更门禁）
- 📫 **Contact**: `3081795804@qq.com`

---

## 📂 Repository Directory（按文件夹分类导航）

> 所有公开仓库已统一挂载 `cat-*` 主题标签，早期单模块实验已归档折叠，点击分类即可按“文件夹”视图筛选全部同类项目：

| Directory | Topic Filter | Focus | Representative Repos |
| :--- | :--- | :--- | :--- |
| **`01-Agent/`** | [`topic:cat-agent`](https://github.com/search?q=user%3Alinxi27667+topic%3Acat-agent&type=repositories) | AI-Native 工程自动化与跨端底座 | `agent-eda-flow` · `agent-mcu-flow` · `agent-solidworks-flow` · `agent-browser-bridge` · `agent-mobile-auto` · `agent-desktop` · `agent-motion-video` |
| **`02-Embedded/`** | [`topic:cat-embedded`](https://github.com/search?q=user%3Alinxi27667+topic%3Acat-embedded&type=repositories) | MCU / RTOS / AIoT 完整系统 | `xiaozhi_p4` · `garden` · `esp_mosicrokey` · `Mspm0_Track_Car` · `Mcu_Bsp_Toolkit` |
| **`03-Tools/`** | [`topic:cat-tools`](https://github.com/search?q=user%3Alinxi27667+topic%3Acat-tools&type=repositories) | 嵌入式调试上位机与桌面效率工具 | `Pyqt_Rtt_Viewer` · `LexiGlass` |
| **`04-Lab-Demo/`** | [`topic:cat-lab`](https://github.com/search?q=user%3Alinxi27667+topic%3Acat-lab&type=repositories) | 早期实验、UI 模拟器与单模块归档（Archived） | `Esp32p4_Lvgl_Demo` · `Lvgl_Smarthome_Sim` · `Stm32g431_Freertos_Lab` 等 10 仓 |

---

## 🔧 Core Engineering Stack

| Domain | Technologies & Verified Practices |
| :--- | :--- |
| **MCU & RTOS** | `C / C++` · `STM32F407 / F103 / G431 / H743` · `ESP32-P4 / S3 / C6` · `MSPM0` · `CH32V (RISC-V)` · `FreeRTOS` · `BSP-APP-TASK` 三层解耦架构 · 非阻塞状态机 · `ELF32` 栈水位门禁 |
| **Hardware, Schematic & EMC** | `EasyEDA Pro (嘉立创 EDA)` · 四层工业控制板 PCB（`160×120 mm` / `454` 器件 / 双轮 `0-DRC` 定版） · `24V` 三级浪涌防护（PPTC/MOV/TVS） · 光耦输入 / P-MOS 高边电磁阀 / 220VAC 继电器爬电隔离 · RS485/CAN 接口防护 · `50Ω` 零残桩射频微带线 · 示波器 / J-Link / RTT / 贴片焊接返修 |
| **Bus, Protocol & GUI** | `UART+DMA+RingBuffer` · `RS485 / RMII Ethernet / NFC (PN532)` · `SPI / I2C / I2S / SDIO` · `MQTT (QoS1 幂等 / 二进制帧)` · `4G Cat.1/GNSS` · 自定义 `CRC16` 主从帧 · `LVGL 9` · `MIPI-DSI/CSI` |
| **Cloud, App & AI-Native** | `Vue/H5 + Capacitor (Android Java 原生插件)` · `Node.js` · `ASP.NET Core` · `SQL Server / SQLite` · **开源 `agent-*` 七件套** · **Obsidian 工程知识库（257+ 篇系统知识 / 26+ 份规则 / 30 个 Skills）** · `MCP Server` |

---

## 🛠️ `agent-*` AI-Native Engineering Suite（自研开源自动化七件套）

> 打通 **硬件原理图与四层 PCB 签核 → 机械结构 CAD/DFM → 单片机寄存器与 HIL 闭环 → Web / 桌面 / 移动真机 → 代码驱动演示视频** 的全栈确定性 Agent 执行底座（均原生支持 CLI 与 MCP）：

```mermaid
flowchart LR
    EDA["agent-eda-flow v0.8<br/>.eprj3 · SI/PI · 6-Gate EMC<br/>33-Tool MCP"]
    CAD["agent-solidworks-flow<br/>SolidWorks 2020-2026<br/>STEP/DXF · DFM · 24 MCP"]
    MCU["agent-mcu-flow v0.2<br/>STM32 / ESP32 / MSPM0<br/>SVD · ELF32 Stack · HIL"]
    WEB["agent-browser-bridge<br/>v0.8 · CDP · @ref Lease"]
    MOB["agent-mobile-auto<br/>v0.3 · u2 / WDA · SoM"]
    WIN["agent-desktop<br/>Rust Windows UIA"]
    VID["agent-motion-video<br/>30/60fps Canvas<br/>TTS & BGM Sync"]

    EDA -->|"hardware_spec.json<br/>C11 board_pins.h"| MCU
    EDA <-->|"Enclosure / Mounting"| CAD
    MCU -->|"Cloud / Web E2E"| WEB
    MCU -->|"Companion App"| MOB
    WEB <-->|"Unified CLI & MCP"| WIN
    WEB -->|"Demo Capture"| VID
```

| Repository | Layer | Key Capabilities & Verified Metrics |
| :--- | :--- | :--- |
| **[agent-eda-flow](https://github.com/linxi27667/agent-eda-flow)** | `Hardware EDA & EMC` | **嘉立创 EDA 专业版全栈硬件工程引擎**（`v0.8.0`）｜原生 `.eprj3` 零依赖引擎、17 套叠层 SI/PI、约束自动布局布线（100 分 DRC）、Gerber/BOM/CPL 四源物理签核（24 变异体 100% 召回）、六重 EMC 门禁、显微接触表与 **33 工具 MCP** |
| **[agent-mcu-flow](https://github.com/linxi27667/agent-mcu-flow)** | `MCU Firmware & HIL` | **跨芯片单片机全流程与 HIL 平台**（`v0.2.0`）｜`targets/` 多芯片插件（`STM32 / ESP32 / MSPM0 / CH32V`）、CubeMX 事务回滚、零依赖 `CMSIS-SVD` + `CPUID`/ESP32 崩溃解码、`ELF32` 栈水位门禁、纯 C11 零堆状态机主机单测与带安全锁 HIL（**17 CLI / 16 MCP / 56 单测 & 5-Job CI 全绿**） |
| **[agent-solidworks-flow](https://github.com/linxi27667/agent-solidworks-flow)** | `CAD & Mechanical DFM` | **SolidWorks 2020-2026 统一 AI Agent 平台**｜STA COM 工作线程与弹窗守卫、无假成功校验回滚、闭环 OLE 索引、无头 STEP/DXF 审计去重、参数化机械积木块、DFM 规则与 **24 工具零依赖 MCP** |
| **[agent-browser-bridge](https://github.com/linxi27667/agent-browser-bridge)** | `Browser & Desktop CDP` | **跨浏览器与桌面统一自动化底座**（`v0.8.0`）｜专用 Profile 身份校验、混合 `@ref` 语义快照、多 Agent 标签租约防冲突与增量 Diff（**132 项单测通过**） |
| **[agent-mobile-auto](https://github.com/linxi27667/agent-mobile-auto)** | `Android & iOS Device` | **跨平台移动真机自动化底座**（`v0.3.0`）｜Android `u2/ADB` + iOS `WDA/pmd3`、L1/L2 紧凑快照、SoM 视觉标注、`ego-lite` 语义定位、Code-First `exec` 与热连接 Daemon（**17 工具 MCP**） |
| **[agent-desktop](https://github.com/linxi27667/agent-desktop)** | `Windows Native UIA` | **Rust 原生受控 Windows 桌面自动化引擎**｜原生 UIA 读写分离、非阻塞窗口恢复与单进程原子批量执行（**245 项集成测试通过**） |
| **[agent-motion-video](https://github.com/linxi27667/agent-motion-video)** | `Deterministic Video` | **代码驱动 30/60fps 产品演示视频引擎**｜HTML5 Canvas + Headless Chromium/Edge 确定性渲染、播音级 TTS 节奏控制与节拍同步 BGM 自动闪避 |

---

## 🚀 Flagship Embedded & Desktop Projects（嵌入式系统与工具代表作）

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| **[xiaozhi_p4](https://github.com/linxi27667/xiaozhi_p4)** | `ESP32-P4/C6/S3` `LVGL 9` `MCP` `ESP-DL` | **全国大学生嵌入式竞赛二等奖**（队长）｜P4 触控中控 + C6 无线协处理（SDIO）+ 三层 S3 分布式节点；MCP 受约束工具调用、1024×600 面板、二进制 MQTT 协议与并发 DMA 内存峰值治理 |
| **[garden](https://github.com/linxi27667/garden)** | `ESP32-S3` `MQTT` `MCP` `3D Twin` | **「云亭智联」AIoT 智慧庭院**｜主从协同控制、从机本地火灾熔断安全闭环、语音/MCP 联动与 Android 3D 数字孪生 |
| **[esp_mosicrokey](https://github.com/linxi27667/esp_mosicrokey)** | `ESP32-S31` `Lua` `LVGL` `AI` | **MosiCrokey 双 AI 掌上终端固件**｜集成小智语音、ESPClaw、受限沙箱 Lua 游戏运行环境与 LVGL 交互界面 |
| **[Mspm0_Track_Car](https://github.com/linxi27667/Mspm0_Track_Car)** | `MSPM0G3507` `PID` `ESP-01S` `Python` | **5ms 实时闭环循迹系统**｜灰度位置环 + 编码器速度双环 PID、电机安全输出闸门与 Wi-Fi 远程实时调参上位机 |
| **[Mcu_Bsp_Toolkit](https://github.com/linxi27667/Mcu_Bsp_Toolkit)** | `C` `STM32` `MSPM0` `FreeRTOS` | **`BSP-APP-TASK` 三层分离嵌入式实践库**｜驱动层与原子业务层完全解耦，仅替换顶层即可在裸机时标切片与 FreeRTOS 任务间无痛切换 |
| **[Pyqt_Rtt_Viewer](https://github.com/linxi27667/Pyqt_Rtt_Viewer)** | `Python` `PyQt5` `PyOCD` `SEGGER RTT` | **独立 ARM Cortex-M SEGGER RTT 主机查看器**｜脱离官方 J-Link 工具，经 PyOCD 支持 DAPLink / ST-Link 读写 RTT 环形缓冲、彩色日志与实时波形 |
| **[LexiGlass](https://github.com/linxi27667/LexiGlass)** | `Rust` `Tauri v2` `JavaScript` | **琉璃记桌面效率工具**｜基于 Rust + Tauri v2 的现代毛玻璃全能记忆软件与大屏角落悬浮「随手记」气泡窗 |

### 🏭 Industrial Control & Enterprise Delivery（工业控制与企业交付实践 · 商业项目未开源）

- **STM32F407 多联工业同步控制固件 & 4G IoT 闭环**：1～12 柱主从同固件、RS485 编码器高度闭环（分档比例 + 慢积分比例阀 PWM 调平）、`40 mm` 超差/急停本地安全停机、16 字节 `0xFE`+`CRC16` 双通道帧与 W25Q128 本地串口 Ymodem Bootloader（CRC32 + AES-128 回滚）；配套 4G DTU + MQTT QoS1 `msg_id` 幂等回执与 Node.js 设备监控平台。
- **STM32F407 + 4G/GNSS/以太网/NFC 四层工业控制板**：`160×120 mm` 四层 PCB（`SIG-GND-PWR-SIG`、`454` 器件、24V 三级防浪涌电源树、IEC 60664-1 `220VAC` 爬电净距 `>= 2.62 mm`、`50Ω` 零残桩射频微带线），已完成双轮 `0-DRC` 与 8 门禁全绿定版（待首板打样通电实测）。
- **跨端工业移动 App（Android）**：Vue/H5 + Capacitor + Java 原生自动升级插件 + 多仓实时库存镜像与手写电子签收双轨回写 ERP。

<details>
<summary>📦 <b>04-Lab-Demo · Early Labs, UI Simulators & Single-Module Demos（点击展开 10 个已归档实验仓库）</b></summary>
<br>

| Repository | Type | Notes |
| :--- | :--- | :--- |
| [Esp32p4_Lvgl_Demo](https://github.com/linxi27667/Esp32p4_Lvgl_Demo) | `Demo · Archived` | ESP32-P4 MIPI-DSI LVGL v9 触控界面移植与显示演示 |
| [Lvgl_Smarthome_Sim](https://github.com/linxi27667/Lvgl_Smarthome_Sim) | `Simulator · Archived` | LVGL v9 智能家居 UI 桌面无板级模拟器 |
| [Esp32_Yinling_Care](https://github.com/linxi27667/Esp32_Yinling_Care) | `Lab / Demo · Archived` | 小智 AI + MCP + ESP-NOW 智慧养老多节点通信实验 |
| [Esp32s3_Vision_Yolo](https://github.com/linxi27667/Esp32s3_Vision_Yolo) / [Esp32s3_Vision_Assist](https://github.com/linxi27667/Esp32s3_Vision_Assist) | `Lab / Demo · Archived` | ESP32-S3 双核边缘视觉检测、大分区 YOLO 模型推理与 Web 实时图传实验 |
| [esp32s31-linux-lab](https://github.com/linxi27667/esp32s31-linux-lab) | `Lab · Archived` | ESP32-S31 核心板嵌入式 Linux 以太网与 SSH Bring-up 记录 |
| [Stm32g431_Freertos_Lab](https://github.com/linxi27667/Stm32g431_Freertos_Lab) / [Esp32s3_Contest_Lab](https://github.com/linxi27667/Esp32s3_Contest_Lab) | `Lab · Archived` | 串口 `IDLE+DMA+RingBuffer` 通信范式与 `HAL/APP/Task` 三层竞赛模板 |
| [Mspm0_Line_Follower](https://github.com/linxi27667/Mspm0_Line_Follower) | `Lab / Demo · Archived` | MSPM0G3507 早期单模块循迹实验固件（完整双环版见 `Mspm0_Track_Car`） |
| [Cinnamoroll_Desk](https://github.com/linxi27667/Cinnamoroll_Desk) | `Demo · Archived` | 基于 RustDesk 客户端二次开发的主题定制远程桌面练习 |

</details>

---

## 🧠 Engineering Philosophy & Context OS

> **AI 是杠杆，架构边界与确定性验收才是护城河。**
>
> 日常研发维护一套 **Obsidian 人机共读工程知识库**（**257+** 篇六大领域系统知识 + 原厂芯片手册与整板逐颗原理图精讲 + **26+** 份硬约束工程规则）及 **30 个分类维护的可执行 Agent Skills**（含 11 个嵌入式软硬件专项 Skill），将「五表硬件冻结 → `BSP-APP-TASK` 三层解耦 → ISR/栈水位边界 → `.eprj3` 网表真值与 PCB 八门禁 → HIL 实机验收」固化为机器可读约束——让 AI 懂工程规范，让自己聚焦系统架构与软硬闭环。
