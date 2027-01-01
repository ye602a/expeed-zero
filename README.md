<div align="center">

<img src="docs/assets/expeed_zero_hero_banner.png" alt="EXPEED // 0 — Bare-Metal EL3 Graphical Recovery Bay for Nikon Z5II" width="100%" />

# EXPEED // 0 (`expeed-zero`)

**面向尼康 Nikon Z5II（EXPEED 7）的裸机 EL3 图形维护仓与独立恢复环境**

*零原厂固件 · 零闪存写入早期架构预览（`v0.1-preview`） · 遵循 FPW UIKIT 纯黑屏哑光暗房规范*

<p>
  <img src="https://img.shields.io/badge/Stage-v0.1--preview_(Read--Only)-E04426?style=flat-square&labelColor=17171A" alt="Stage v0.1-preview" />
  <img src="https://img.shields.io/badge/Target-Nikon_Z5II_(C_1.20)-4CC984?style=flat-square&labelColor=17171A" alt="Target Nikon Z5II C 1.20" />
  <img src="https://img.shields.io/badge/Runtime-AArch64_EL3_%2B_AdvSIMD_NEON-2D6A5E?style=flat-square&labelColor=17171A" alt="AArch64 EL3 + NEON" />
  <img src="https://img.shields.io/badge/Display_%26_Touch-1024x682_%2B_I2C_8a_Live-2C3E4A?style=flat-square&labelColor=17171A" alt="Display & Touch Live" />
  <img src="https://img.shields.io/badge/UI_Spec-FPW_UIKIT_Atelier_Matte-3F3F46?style=flat-square&labelColor=17171A" alt="FPW UIKIT" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-6B5B45?style=flat-square&labelColor=17171A" alt="License CC BY-NC-SA 4.0" /></a>
</p>

<p>
  <strong>简体中文</strong> ·
  <a href="README.en.md">English</a> ·
  <a href="ROADMAP.md">路线图 / Roadmap</a> ·
  <a href="docs/FPW_UIKIT_EMBEDDED_SPEC.md">FPW UIKIT 嵌入式规范</a> ·
  <a href="NOTICE.md">致谢与边界</a> ·
  <a href="LICENSE_MANIFEST.md">许可清单</a>
</p>

</div>

---

> [!WARNING]
> **早期架构预览（Early Architecture Preview · 仅只读验证阶段）**
>
> - **当前不提供可下载 `.BIN` 二进制，亦不包含任何真实闪存刷写功能**：所有展示中的备份 / 安装 / 恢复原厂进度页面均为只读界面与流程验证，**全程零 NOR 闪存写入**。
> - **100% 洁净室边界**：本仓库包含 **0 字节** 尼康原厂固件镜像、原厂指令、解密密钥或专有资产；本项研究与尼康公司（Nikon Corporation）无任何关联。
> - **独立底层生态定位**：`expeed-zero` 站在 [AnyZcam/ZFlashCore](https://github.com/AnyZcam/ZFlashCore)（`CC BY-NC-SA 4.0`）的 SAPP 引导与 USB 通信底座之上探索**脱离电脑的机内图形恢复/维护体验**，与 [FurryKON](https://github.com/ye602a/FurryKON)、[Konestra-Z5II](https://github.com/ye602a/Konestra-Z5II) 及 PC 端工具 [ZFlashKit](https://github.com/AnyZcam/ZFlashKit) 互补解耦。

---

## 这是什么？为什么做它？

在目前的尼康 EXPEED 7 开源研究与插件生态中，通过相机 SAPP 服务引导模式执行底层维护时，相机端通常处于**黑屏状态**，必须全程连接电脑并依赖主机端命令行或桌面工具。

**`EXPEED // 0`（`expeed-zero`）** 探索在 **Nikon Z5II（`C 1.20`）裸机 AArch64 EL3** 环境下，直接构建一套**高帧率、低眩光、全触控、可脱离 PC 独立运行的相机端图形维护仓（类似移动设备的 Recovery 环境）**：

- **零依赖原生渲染**：整套 `1024×682` 矢量图形、抗锯齿中文与数字字模、临界阻尼弹簧动效全部由无堆分配、零浮点指令的 C + 手写 ARMv8 NEON 汇编实现。
- **严格沿用 FPW UIKIT 暗房规范**：对齐 [FPW (`fpw-ui-kit`)](https://github.com/ye602a/fursuit-photo-workflow) 的 `AtelierSurface::Obsidian`（暗房）与 `AtelierSurface::AstroNight`（星野）纯黑屏硬件哑光规范，**零液态玻璃**、保留 `ScaleNeedle2B` 游标与 45° 警戒斜线语言，面向 3.2 英寸相机背屏针对性做大字号与高可读性收敛。
- **硬件安全优先**：所有 SD 槽 1 只读供电、背屏切换、触控复位与关屏动作均遵循严格的寄存器读回与故障黑屏停机门禁，确保拔卡后原厂尼康系统完好如初。

---

## 能力现状（严格区分实机已验证 / 离线已审计 / 待开发）

| 能力模块 | 当前状态 | 证据与边界说明 |
| :--- | :--- | :--- |
| **裸机 EL3 引导、L2 缓存与原生 NEON** | ✅ **物理 Z5II 实机通过** | `P2.4` 实机确认 `pfr0=0x01002222`、`CPTR_EL3` 解锁与整数 AdvSIMD 加速，零异常、零闪存写入 |
| **物理背屏驱动（`1024×682`）与三档亮度** | ✅ **物理 Z5II 实机通过** | 双缓冲无撕裂原子翻页、180° 正立校准、三档背光调节与 13 字段严格安全关屏熄灭 |
| **物理电容触控闭环（I²C0 `0x55`）** | ✅ **物理 Z5II 实机通过** | 锁定真实复位脚 `8a`（60 ms 拉起 INT）、实机 TPL 校准包与 `--touch-flip 3` 坐标精确映射 |
| **双主题交互 UI 与全流程触控** | ✅ **物理 Z5II 实机通过** | 进场校验、维护仓、暗房/星野双主题、三档亮度与退出关屏闭环（`P2.4` 实机 `48.4 FPS`） |
| **物理 SD 槽 1 只读冷启读扇区** | ✅ **物理 Z5II 实机通过** | `P2.2r4` 实机成功读取 256 GB exFAT 卡 MBR/VBR，并完成 1.8V 电源/时钟完整清零收尾 |
| **增量脏矩形 60.0 FPS + USB ≤ 2 ms** | 🧪 **离线双审通过 · 待实机验收** | `P3.0r1`–`P4.0r1` 离线 203/203 帧逐字节一致、`PROGRESS` 跳过 84.2% 屏幕行；待物理 Z5II 实测 |
| **暗屏只读 `exFAT / FAT32` + 裸机 `SHA-256`** | 🧪 **离线双审通过 · 待实机验收** | 通过 112 组 7 寄存器关断故障注入（含 `SD1+0x114` PAD 1.8V 位）；待物理 Z5II 实测 |
| **零写入 XIP NOR 巡检 + `.zplugin` 扫描 + EX2270 诊断** | 🧪 **离线双审通过 · 待实机验收** | `P3.1r1` 零控制器写校验 `C 1.20` NOR 指纹、扫描 `SAPLUGIN v6/v7`、采集 EX2270 寄存器并设 `DDR3` 写围栏 |
| **`v0.3.1` 100% FPW UIKIT 源码对齐引擎** | 🧪 **离线双审通过 · 待实机验收** | 独立星野深红 `danger=#E2442F`、纯中性 `#0D0D0E/#17171A`、纯双字族（`Google Sans Flex + 思源黑体 OTF`） |
| **Stage-2 只读链式加载（`1.5 MiB`）+ NAND `SAPHIST2` 巡检** | 🧪 **离线双审通过 · 待实机验收** | `P4.0r1` 突破 320 KiB SAPP 体积上限，零写回调围栏 + `ZFlashCore PR #2` 适配（`184/184` 模糊/主机回归全绿） |
| **拔 USB 脱离 PC 电池独立自启（`AUTO`）** | 🧪 **离线双审封存 · 门禁待放行** | 审计裁决须先通过有线 `BENCH` 实测后放行实机冷启，配 `bootlog` 黑匣子遥测 |
| **EX2270 电池电量监测 / 实体按键 / 真关机** | 🚧 **待开发** | 已实测冷态 `EX2270` SPI 默认未使能，待 `P4.0r1` 实机 `ex2270-diag` 回传真实寄存器证据后推进 |
| **事务安全 NOR 闪存备份、刷写与恢复原厂** | 🚧 **待开发** | **当前版本零闪存写入**；需在电量门禁、SD 写入安全设计与断电事务校验完成后按独立审计流程分阶段落地 |

---

## 界面预览（裸机 C + NEON 引擎原生 `1024×682` 输出）

### 60 FPS 全流程交互演示（P3.0 裸机引擎离线逐帧渲染）

> 注：以下动图由实际 `EXPEED // 0 v0.3.0` 裸机 C 渲染代码以原生 `1024×682` 分辨率逐帧输出。不插 USB 线的物理 Z5II 独立自启实拍视频将在 `P3.0r1` 实机验收完成后第一时间补录上线。

<p align="center">
  <img src="docs/assets/expeed_zero_p30_demo_60fps.webp" alt="EXPEED // 0 v0.3.0 60fps 裸机界面交互演示" width="88%" />
</p>

### 关键界面静态帧（`v0.3.1` 100% FPW UIKIT 对齐 · 暗房 Obsidian / 星野 AstroNight）

<table>
  <tr>
    <td width="50%"><img src="docs/assets/ui_01_boot_ready_obsidian.png" alt="启动校验就绪 · 暗房主题" width="100%" /></td>
    <td width="50%"><img src="docs/assets/ui_v031_01_bay_obsidian.png" alt="维护仓主页 v0.3.1 · 暗房主题" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>① 启动自检与防误触入口（暗房）</b><br>纯黑屏哑光基底 + 矢量图腾 + 100% 就绪锁定</sub></td>
    <td align="center"><sub><b>② 维护仓主菜单（<code>v0.3.1</code> · 暗房）</b><br>回归纯中性 <code>#0D0D0E/#17171A</code> + <code>#4CC984</code> 翡翠安全绿 + 诚实“安全关机”入口</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/ui_v031_02_settings_astronight.png" alt="设置与机身档案 v0.3.1 · 星野主题" width="100%" /></td>
    <td width="50%"><img src="docs/assets/ui_v031_03_confirm_astronight.png" alt="高危操作二次确认 v0.3.1 · 星野独立深红危险态" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>③ 主题/亮度与实时机身档案（<code>v0.3.1</code> · 星野）</b><br>接入只读 NOR 指纹状态、<code>.zplugin</code> 扫描数与 <code>#A9C66B</code> 橄榄绿</sub></td>
    <td align="center"><sub><b>④ 高危确认弹窗（<code>v0.3.1</code> · 星野独立危险红）</b><br>严格区分星野琥珀 <code>signal (#E8A838)</code> 与深红 <code>danger (#E2442F)</code></sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="docs/assets/ui_v031_04_progress_astronight.png" alt="不可中断操作进度页 v0.3.1 · 星野警戒游标" width="66%" /><br><sub><b>⑤ 高危流程进度视图（<code>v0.3.1</code> 只读模拟态 · 星野）</b><br>FPW <code>ScaleNeedle2B</code> 标尺 + 100% 终点红线对齐 + 深红 45° 警戒斜线</sub></td>
  </tr>
</table>

---

## 性能演进（物理 Nikon Z5II 实测 vs P3.0r1 离线目标）

| 阶段 | 渲染架构 | 平均单帧渲染 | 峰值单帧渲染 | 实测 / 离线帧率 | 实机状态 |
| :--- | :--- | ---: | ---: | ---: | :--- |
| **`P1.5`** | 无缓存标量首帧 | `~7,405 ms` | `~7,413 ms` | 单帧静态 | ✅ 物理 Z5II 实测 |
| **`P2.1`** | EL3 L2 缓存 + 标量双缓冲 | `8.3–14.0 ms` | — | `60.0 FPS`（精简动效） | ✅ 物理 Z5II 实测 |
| **`P2.3r1`** | 完整 `v8` 交互 UI（纯标量） | `61.5 ms` | `140.1 ms` | `14.0 FPS` | ✅ 物理 Z5II 实测 |
| **`P2.4`** | **EL3 原生 AdvSIMD NEON 内核** | **`5.14 ms`**（`11.96×`） | **`24.8 ms`** | **`48.4 FPS`** | ✅ 物理 Z5II 实测 |
| **`P3.0r1`–`P4.0r1`** | **NEON + 双缓冲增量脏矩形 + Stage-2 链式扩展** | *待实机测量* | *待实机测量* | **`60.0 FPS`**（离线 203/203 锁帧） | 🧪 离线独立双审 `GO`，待实机 |

---

## 系统架构

```mermaid
flowchart TB
    SAPP["Nikon Z5II SAPP Service Boot (AArch64 EL3 · <= 320 KiB Stage-1)"]
    BASE["Stage-1 Resident Base (S0 / ZFlashCore Derived)\n(board.o · USB CDC · MMU / EL3 Cache · Write Fences · Safe Shutdown)"]
    NEON["EL3 Native AdvSIMD NEON Kernel\n(Zero FP · Zero v8..v15 · Incremental Dirty-Row Blit)"]
    UI["EXPEED // 0 v0.3.1 Bare-Metal UI Engine\n(100% FPW UIKIT Matte · Obsidian / AstroNight · 1024x682)"]
    DISP["LCD Panel & Backlight Driver\n(Double-Buffered Atomic Flip · 13-Field Verified Off)"]
    TOUCH["Capacitive Touch Driver\n(I2C0 0x55 · GPIO9.13 Reset 8a · Live TPL Profile)"]
    SD["Dark-Screen Read-Only SD Slot 1\n(Half-Warm Init · exFAT/FAT32 · SHA-256 · SAPLUGIN Scan · 7-Reg Teardown)"]
    DIAG["Zero-Write On-Camera Probes (P3.1r1)\n(XIP NOR Fingerprint @ 0x40000000 · EX2270 Reg Snapshot + DDR3 Fence)"]
    STG2["Stage-2 Read-Only Extension Bay (P4.0r1 · 1.5 MiB DRAM Window)\n(EX0STG2 v1 + SHA-256 Verified · Zero-Write CB Fence · NAND SAPHIST2)"]
    FUT["Future P4.2 / P4.3 (Not Yet Implemented)\n(EX2270 Battery/Keys/Power-Off · Transactional NOR Backup & Flash)"]

    SAPP --> BASE
    BASE --> NEON --> UI --> DISP
    BASE --> TOUCH --> UI
    BASE --> SD --> UI
    BASE --> DIAG --> UI
    SD -->|"Verified Chainload"| STG2
    BASE -->|"Zero-Write RO Callback Fence"| STG2
    BASE -.->|"Planned / Gated"| FUT
```

---

## 设计规范：严格对齐 FPW UIKIT

本项目的相机端界面规范直接继承并严格核对自 [FPW (`native/crates/fpw-ui-kit`)](https://github.com/ye602a/fursuit-photo-workflow) 的真实源码（`tokens.rs`、`atelier/mod.rs`、`atelier/instruments.rs`、`motion.rs`）及嵌入式反哺契约：

- **纯黑屏硬件哑光态**：关闭一切液态玻璃与顶部镜面高光，避免暗室/夜间拍摄眩光。
- **双光学主题**：`Obsidian`（暗房：`#0D0D0E` / `#E04426` / `#4CC984`）与 `AstroNight`（星野：`#0E0809` / `#E8A838` / 独立危险红 `#E2442F`）。
- **精密游标语言**：沿用 `ScaleNeedle2B` 分级刻度、`1 - d^1.8` 边缘幂次渐隐、45° 警戒斜线与无回弹临界阻尼弹簧。
- **锁定字族**：`Google Sans Flex`（数字与拉丁）+ 静态 CFF `Source Han Sans SC OTF`（中文），均为 `OFL-1.1`。

完整技术规范、机器可读色板 Token 与当前代码对齐审计记录见：
- [docs/FPW_UIKIT_EMBEDDED_SPEC.md](docs/FPW_UIKIT_EMBEDDED_SPEC.md)
- [docs/fpw_uikit_embedded_tokens.json](docs/fpw_uikit_embedded_tokens.json)

---

## 开源计划与社区协作

本预览仓（`v0.1-preview`）用于公开架构设计、视觉规范、真实硬件阶段进展与边界说明：

1. **下一步实机验证**：在物理 Nikon Z5II 上完成最新超集 `P4.0r1` 双轨验收（有线 `BENCH` 实测只读 XIP NOR、`.zplugin` 扫描、`EX2270` 寄存器快照、Stage-2 链式加载与只读 NAND `SAPHIST2`、以及 60.0 FPS 增量渲染 → 拔线 `AUTO` 独立冷启与实拍视频补录）。
2. **源码整理与分阶段开源**：底层裸机工程已完成全部 3 处 FPW UIKIT 色值/字族源码收口，将在 `P4.0r1` 实机验收、剥离内部测试桩并完成 `AnyZcam/ZFlashCore`（`CC BY-NC-SA 4.0`）洁净室复核后分阶段整理开源。
3. **上游回报**：研发过程中定位的 Z5II I²C 眼传感器 / `8a` 触控复位硬件模型已向上游模拟器提交 PR：[emf37/z5ii-qemu#5](https://github.com/emf37/z5ii-qemu/pull/5)。

相关生态项目：
- [ye602a/FurryKON](https://github.com/ye602a/FurryKON) — EXPEED 7 机内原生兽装主体与眼部对焦系统
- [ye602a/Konestra-Z5II](https://github.com/ye602a/Konestra-Z5II) — Nikon Z5II 通用卡载插件底座
- [ye602a/fursuit-photo-workflow](https://github.com/ye602a/fursuit-photo-workflow) — FPW 原生暗房工作台与 `fpw-ui-kit` 上游设计系统

详细致谢、协议边界与免责声明请参阅 [NOTICE.md](NOTICE.md) 与 [LICENSE_MANIFEST.md](LICENSE_MANIFEST.md)。
