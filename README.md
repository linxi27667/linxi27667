# Hi, I'm Jeason.Liu (刘峻丞)

**Embedded Software & AIoT Systems Engineer** · `STM32 / ESP32 / MSPM0` · `FreeRTOS` · `4-Layer Industrial PCB` · `AI-Native Engineering`

专注 **MCU/RTOS 工业控制与 AIoT 智能硬件**，具备从 **原理图/四层工业 PCB 硬件协同 → 裸机/FreeRTOS 固件 → 4G/MQTT 云端 → Android 跨端 App** 的全链路独立交付能力；同时自研开源 **`agent-*` 软硬件与跨端工程自动化套件**，并维护 **Obsidian 人机共读工程知识库**，把芯片手册约束、EMC 降额、寄存器真值、PCB 八门禁与自动化验收固化为机器可执行规范。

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
| **`01-Agent/`** | [`topic:cat-agent`](https://github.com/search?q=user%3Alinxi27667+topic%3Acat-agent&type=repositories) | AI-Native 工程自动化与跨端底座 | `agent-eda-flow` · `agent-mcu-flow` · `agent-solidworks-flow` · `agent-re-flow` · `agent-pilot` · `agent-wechat-flow` · `agent-mobile-auto` · `agent-desktop` · `agent-motion-video` · `agent-sci-media` · `agent-csi-sense` |
| **`02-Embedded/`** | [`topic:cat-embedded`](https://github.com/search?q=user%3Alinxi27667+topic%3Acat-embedded&type=repositories) | MCU / RTOS / AIoT 完整系统 | `xiaozhi_p4` · `garden` · `esp_mosicrokey` · `Mspm0_Track_Car` · `Mcu_Bsp_Toolkit` · `agent-csi-sense` |
| **`03-Tools/`** | [`topic:cat-tools`](https://github.com/search?q=user%3Alinxi27667+topic%3Acat-tools&type=repositories) | 嵌入式调试上位机与桌面效率工具 | `Pyqt_Rtt_Viewer` · `LexiGlass` |
| **`04-Lab-Demo/`** | [`topic:cat-lab`](https://github.com/search?q=user%3Alinxi27667+topic%3Acat-lab&type=repositories) | 早期实验、UI 模拟器与单模块归档（Archived） | `Esp32p4_Lvgl_Demo` · `Lvgl_Smarthome_Sim` · `Stm32g431_Freertos_Lab` 等 10 仓 |

---

## 🔧 Core Engineering Stack

| Domain | Technologies & Verified Practices |
| :--- | :--- |
| **MCU & RTOS** | `C / C++` · `STM32F407 / F103 / G431 / H743` · `ESP32-P4 / S3 / C6` · `MSPM0` · `CH32V (RISC-V)` · `FreeRTOS` · `BSP-APP-TASK` 三层解耦架构 · 非阻塞状态机 · `ELF32` 栈水位门禁 |
| **Hardware, Schematic & EMC** | `EasyEDA Pro (嘉立创 EDA)` · 四层工业控制板 PCB（`160×120 mm` / `454` 器件 / 双轮 `0-DRC` 定版） · `24V` 三级浪涌防护（PPTC/MOV/TVS） · 光耦输入 / P-MOS 高边电磁阀 / 220VAC 继电器爬电隔离 · RS485/CAN 接口防护 · `50Ω` 零残桩射频微带线 · 示波器 / J-Link / RTT / 贴片焊接返修 |
| **Bus, Protocol & GUI** | `UART+DMA+RingBuffer` · `RS485 / RMII Ethernet / NFC (PN532)` · `SPI / I2C / I2S / SDIO` · `MQTT (QoS1 幂等 / 二进制帧)` · `4G Cat.1/GNSS` · 自定义 `CRC16` 主从帧 · `LVGL 9` · `MIPI-DSI/CSI` |
| **Cloud, App & AI-Native** | `Vue/H5 + Capacitor (Android Java 原生插件)` · `Node.js` · `ASP.NET Core` · `SQL Server / SQLite` · **开源 `agent-*` 工程自动化套件** · **Obsidian 工程知识库** · `MCP Server` |

---

## 🛠️ `agent-*` AI-Native Engineering Suite（自研开源工程自动化矩阵）

> 打通 **硬件原理图与四/六层 PCB 签核 ↔ 机械结构 CAD/DFM ↔ 单片机固件与六后端 HIL 闭环 ↔ Wi-Fi CSI 空间感知 ↔ 浏览器 / 站点 / 微信 / 桌面 / 移动真机 ↔ 科研配图与代码驱动视频** 的全栈确定性 Agent 执行底座（均原生支持 CLI，绝大多数内置免重依赖 stdio MCP）：

```mermaid
flowchart LR
    EDA["agent-eda-flow v3.10.0<br/>.eprj3 · LVS/SPICE · 50 CLI / 53 MCP"]
    CAD["agent-solidworks-flow v0.3.0<br/>SolidWorks · EDA Bridge · SheetMetal · 30 MCP"]
    MCU["agent-mcu-flow v0.6.0<br/>6-Backend HIL (probe-rs/virtual/velxio) · 29 CLI / 28 MCP"]
    CSI["agent-csi-sense v0.1.0<br/>Wi-Fi CSI · ADR-018/081 · 7 CLI / 5 MCP"]
    RE["agent-re-flow v0.1.0<br/>REA Base · Firmware/PE/ELF/CRC · 18 MCP"]
    WEB["agent-pilot v0.10.1 (main@3f41348)<br/>CDP · 9 Site Adapters · Ego HUD · 21 MCP"]
    WX["agent-wechat-flow v3.0.1<br/>WAL/FTS Read-Only · wx/wecom/im"]
    MOB["agent-mobile-auto v0.4.0<br/>Assertions · Logcat · 20 MCP"]
    WIN["agent-desktop<br/>Windows UIA Batch Fork"]
    SCI["agent-sci-media v0.1.0<br/>Super-Res · SVG Diagrams · 8 CLI / 8 MCP"]
    VID["agent-motion-video v1.3.0 (main@68bd94a)<br/>Launch · Native Video · Blender 3D · 16 Recipes"]

    EDA -->|"hardware_spec.json<br/>BOARD_PINS_SPEC_SHA256"| MCU
    EDA -->|"export_mechanical_envelope()"| CAD
    CSI -->|"ADR-018/081 · ESP32 Bridge"| MCU
    RE -->|"re_hardware_hints.json"| MCU
    MCU -->|"Web / Portal E2E"| WEB
    MCU -->|"Companion App"| MOB
    WEB <-->|"Desktop Adapter"| WIN
    WEB -->|"Session / Digest"| WX
    WEB -->|"Demo Capture"| VID
    SCI -->|"Figures & SVG Assets"| VID
```

| Repository | Release & Stack | Key Capabilities & Verified Metrics |
| :--- | :--- | :--- |
| **[agent-eda-flow](https://github.com/linxi27667/agent-eda-flow)** | [`v3.10.0`](https://github.com/linxi27667/agent-eda-flow/releases/tag/v3.10.0) · `Hardware EDA & EMC` | **嘉立创 EDA 专业版全栈硬件工程引擎**｜原生 `.eprj3` 引擎、4L/6L 全链路签核、RS-274X 独立实铜 LVS、受控 `ngspice` 仿真、`BOARD_PINS_SPEC_SHA256` 双向引脚契约、`export_mechanical_envelope()`、专业版伴生 `.eext` 与 **50 CLI / 53 工具 MCP** |
| **[agent-mcu-flow](https://github.com/linxi27667/agent-mcu-flow)** | [`v0.6.0`](https://github.com/linxi27667/agent-mcu-flow/tree/v0.6.0) · `MCU Firmware & HIL` | **跨芯片单片机全流程与六后端 HIL 平台**｜原生 `probe-rs` 后端、离线 `virtual` 与可选外部 `velxio` 双模式虚拟 HIL（严格标 `hardware_verified: false`）、`probe-rs / jlink / openocd / pyocd / virtual / velxio` 统一切换；`pin-audit` 防漂移、`rtos-audit`、`rtt-audit`（对接 `Pyqt_Rtt_Viewer v2.0` JSONL）、`build-sync` 与 `BSP-APP-TASK` 门禁（**29 CLI / 28 MCP / `90/90` pytest & 4-Job CI**） |
| **[agent-solidworks-flow](https://github.com/linxi27667/agent-solidworks-flow)** | [`v0.3.0`](https://github.com/linxi27667/agent-solidworks-flow/releases/tag/v0.3.0) · `CAD & Mechanical DFM` | **SolidWorks 2020–2026 & EDA 机电协同平台**｜`eda_bridge`（PCB 包络编译外壳/DXF）、钣金折弯吨位 & 激光报价、装配孔同心度审计（`audit-mates`）、工艺感知 DFM、零 CDN HTML+SVG 工程报告与 **30 工具 MCP**（**`30/30` pytest & 双平台 CI**） |
| **[agent-pilot](https://github.com/linxi27667/agent-pilot)** | [`v0.10.1`](https://github.com/linxi27667/agent-pilot/releases/tag/v0.10.1) · `main@3f41348` · `CDP & Site Adapters` | **跨端副驾驶自动化底座（原 `agent-browser-bridge`）**｜零抢焦多标签 Edge/Chrome CDP、单端口并发、Windows UIA/托盘唤醒、`14ms` 光标回位、原生 Ego HUD（`WDA_EXCLUDEFROMCAPTURE`）与人机抢占熔断；新增零新增 npm 依赖 `lib/sites/` **9 个站点适配器**（`web`/`bilibili`/`github`/`intel`/`feed`/`hackernews`/`v2ex`/`docs`/`session-example`）、CJK HTML→MD 与 CDP 会话模板（MIT License，**21 MCP**，核心/站点 **`195/197`** 通过 / `2` 跳过、OCR 套件 **`20/21`** 通过） |
| **[agent-wechat-flow](https://github.com/linxi27667/agent-wechat-flow)** | [`v3.0.1`](https://github.com/linxi27667/agent-wechat-flow/releases/tag/v3.0.1) · `CLI-First IM Engine` | **微信 & 企微本地只读数据引擎（Fork 深度二开）**｜4-DB + WAL 增量回放、零子进程快照复用、增量 FTS5、`im` 双源聚合简报与 `.git` 防泄露门禁（**`1508` 项离线单测通过 / 0 失败**） |
| **[agent-mobile-auto](https://github.com/linxi27667/agent-mobile-auto)** | [`v0.4.0`](https://github.com/linxi27667/agent-mobile-auto/releases/tag/v0.4.0) · `Android & iOS Device` | **跨平台移动真机自动化底座**｜Android `u2/ADB` + iOS `WDA/pmd3`、UI 快照 Diff 与确定性断言引擎、Android Logcat 崩溃/ANR 审计、回放脚本编译器、环回 Daemon 与 **20 工具 MCP**（**`35/35` pytest**） |
| **[agent-desktop](https://github.com/linxi27667/agent-desktop)** | `Rust` · `Windows UIA Fork` | **Windows 原生 UIA 批处理增强分支**｜基于 `vercel-labs/agent-desktop` 增强 `--stdin` 批量执行与 Windows 窗口探针加固 |
| **[agent-motion-video](https://github.com/linxi27667/agent-motion-video)** | [`v1.3.0`](https://github.com/linxi27667/agent-motion-video/releases/tag/v1.3.0) · `main@68bd94a` · `Deterministic Video` | **代码驱动 30/60fps 演示与发布会视频引擎**｜HTML5 Canvas + Headless Chromium/Edge 确定性渲染、词级同步教程与音轨预览；`main` 新增原生 `scene.video` 视频轨、`launch` 满屏发布模式与跨幕转场、Blender 3D 棚拍桥（`render-3d`），并融合 `video-use` 剪辑原语、`rea-video` 逆向拆解、`video-shotcraft` **16 套** 镜头配方与可选本地 `voicebox` TTS 适配（MIT，**`61/61` pytest**） |
| **[agent-sci-media](https://github.com/linxi27667/agent-sci-media)** | `v0.1.0` · `main@37631f6` · `Scientific Figures` | **科研图片超分去模糊、矢量图与只读体检工具**｜多后端自动路由（`realesrgan-ncnn-vulkan` → PyTorch `Real-ESRGAN` → OpenCV → Pillow/NumPy 经典去卷积，严格标注 `is_ai_super_resolution`）、**4 套** 出版级 HTML/SVG/PNG 矢量模板、只读论文配图 DPI/清晰度体检（`audit`）与环境诊断（`doctor`）（MIT，**8 CLI / 8 MCP / `23/23` pytest**） |
| **[agent-csi-sense](https://github.com/linxi27667/agent-csi-sense)** | `v0.1.0` · `main@63de06b` · `Wi-Fi CSI Sensing` | **Wi-Fi CSI 空间感知与生命体征原型底座**｜ADR-018/110 与 ADR-081（CRC32）协议编解码、Hampel/EMA/IIR 滤波管线、存在（施密特滞回）/ 呼吸 / 心率（谐波抑制）/ 跌倒（静止确认）与异常告警、UDP/串口/回放/仿真统一接口，面向 ESP32-S3/P4 与 `Esp32_Yinling_Care`（严格标注 `data_source` 与 `clinical_grade: false`，MIT，**7 CLI / 5 MCP / `27/27` pytest**） |
| **[agent-re-flow](https://github.com/linxi27667/agent-re-flow)** | [`v0.1.0`](https://github.com/linxi27667/agent-re-flow/releases/tag/v0.1.0) · `main@de215ca` · `Reverse Engineering` | **基于 `morluto/rea` 的低 Token 逆向工程与蓝队审计平台**｜将 REA 20 大工具族/214+ 命令封装为 **`7.01 KB`** 渐进式 Stdio MCP（较原版 1.83 MB 缩减 `267×`）；内置纯 Python 零依赖 PE/ELF/Mach-O/APK/ASAR/ARM Cortex-M/ESP-IDF/HEX/UF2 静态引擎、串口/USB/Modbus 11 种 CRC 推断与解析器脚手架、蓝队防逆向暴露评分、Evidence 账本/声明验证/差分重建核验与零 CDN HTML+SVG 报告（MIT，**18 MCP / `16/16` pytest**） |

---

## 🚀 Flagship Embedded & Desktop Projects（嵌入式系统与工具代表作）

| Project | Stack & Release | Highlights |
| :--- | :--- | :--- |
| **[xiaozhi_p4](https://github.com/linxi27667/xiaozhi_p4)** | `ESP32-P4/C6/S3` `LVGL 9` `MCP` `ESP-DL` | **全国大学生嵌入式竞赛二等奖**（队长）｜P4 触控中控 + C6 无线协处理（SDIO）+ 三层 S3 分布式节点；MCP 受约束工具调用、1024×600 面板、二进制 MQTT 协议与并发 DMA 内存峰值治理 |
| **[garden](https://github.com/linxi27667/garden)** | `ESP32-S3` `MQTT` `MCP` `3D Twin` | **「云亭智联」AIoT 智慧庭院**｜主从协同控制、从机本地火灾熔断安全闭环、语音/MCP 联动与 Android 3D 数字孪生 |
| **[esp_mosicrokey](https://github.com/linxi27667/esp_mosicrokey)** | `ESP32-S31` `Lua` `LVGL` `MIT` | **MosiCrokey 双 AI 掌上终端固件**｜集成小智语音、ESPClaw、受限沙箱 Lua 游戏运行环境、LVGL 交互界面与硬件板级契约验证 |
| **[Mspm0_Track_Car](https://github.com/linxi27667/Mspm0_Track_Car)** | `MSPM0G3507` `PID` `ESP-01S` `MIT` | **5ms 实时闭环循迹系统**｜灰度位置环 + 编码器速度双环 PID、电机安全输出闸门与 Wi-Fi 远程实时调参上位机 |
| **[Mcu_Bsp_Toolkit](https://github.com/linxi27667/Mcu_Bsp_Toolkit)** | [`v2.0.0`](https://github.com/linxi27667/Mcu_Bsp_Toolkit/releases/tag/v2.0.0) · `Pure C` `STM32` `MSPM0` | **`BSP-APP-TASK` 三层分离纯 C 嵌入式驱动库**｜原内置 `RTTView` 已独立升级为 `Pyqt_Rtt_Viewer v2.0.0`；驱动与原子业务层完全解耦，自带 23 路纯 C 模块 `gcc -fsyntax-only` 与头文件守卫 CI |
| **[Pyqt_Rtt_Viewer](https://github.com/linxi27667/Pyqt_Rtt_Viewer)** | [`v2.0.0`](https://github.com/linxi27667/Pyqt_Rtt_Viewer/releases/tag/v2.0.0) · `PyQt5` `WebUSB` `CLI` | **多探针 ARM/RISC-V SEGGER RTT 桌面 + Web + 无头 CLI 调试平台**｜支持 J-Link / ST-Link / DAPLink (`pyocd`) / OpenOCD、CMSIS-SVD 外设树、SWO/ITM 跟踪、FreeRTOS 栈分析与 `rtt-viewer-cli` 无头解析（**`33/33` pytest & 双平台 CI**） |
| **[LexiGlass](https://github.com/linxi27667/LexiGlass)** | [`v0.2.0`](https://github.com/linxi27667/LexiGlass/releases/tag/v0.2.0) · `Rust` `Tauri v2` `MIT` | **琉璃记桌面效率工具**｜Rust + Tauri v2 毛玻璃记忆工作台（SM-2 算法）与角落悬浮「随手记」气泡窗，支持可配置 Obsidian CET-4/CET-6 双词库同步与 Rust 单元测试（**`8/8 cargo test`**） |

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
