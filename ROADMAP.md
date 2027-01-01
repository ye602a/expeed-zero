# EXPEED // 0 演进路线图 / Roadmap

> **当前公开阶段**：`v0.1-preview`（只读架构预览 · 零闪存写入 · 无公开 `.BIN` 分发）  
> **最新离线审计基线**：`P4.0r1`（超集，完整覆盖 `P3.0r1` + `P3.1r1` + Stage-2 只读链式加载与 NAND `SAPHIST2` 巡检；均待物理 Z5II 实机验收）  
> **目标硬件**：Nikon Z5II（`2270`，固件 `C 1.20`）

---

## 简体中文路线图

### 已在物理 Nikon Z5II（`C 1.20`）真机通关的里程碑

- [x] **P1.5 · 首帧点屏与双图切换闭环**：零闪存写入、零 CGN 污染，完成 140-word SIO 点屏、A/B 切换与安全熄屏。
- [x] **P2.0 / P2.1 · EL3 缓存与双缓冲原子翻页**：实锤 Z5II 面板 180° 物理方向，锁定硬件自带 sRGB 响应（`--gamma 10` 最佳），实现无撕裂 60.0 FPS 基础动效。
- [x] **P2.2r4 · 物理 SD 卡槽 1 半暖只读破冰**：真机读取 256 GB exFAT 卡 MBR 与 VBR，完成 1.8V 电源、时钟与 HC2 干净清零收尾。
- [x] **P2.2r5 / P2.2r6 · 电容触控真机硬件复位定位**：锁定真实触控复位脚为 `8a`（GPIO9.13，60 ms 拉起 INT），首次真机读出 2 字节就绪 ACK `0x0080`。
- [x] **P2.3r1 · 实时手指触控 + 完整 `v8` 图形交互闭环**：验证实机 TPL 校准包与 `--touch-flip 3` 坐标映射，跑通全页面触控与一键退出关屏。
- [x] **P2.4 · EL3 原生 ARMv8 NEON 加速破冰**：实锤真机 `pfr0=0x01002222`、`CPTR_EL3` 出厂即解锁，平均渲染由 `61.5 ms` 降至 `5.14 ms`（**`11.96×` 提速**），双主题与三档背光全通关。
- [x] **上游模拟器回报**：提交 [emf37/z5ii-qemu#5](https://github.com/emf37/z5ii-qemu/pull/5)（I²C Bank 3 `0x38` 眼传感器分离 + `8a/8c` 双脚复位监视）。

### 已通过独立双审离线封存 · 待下一轮物理 Z5II 实机验收（`P3.0r1` → `P3.1r1` → `P4.0r1` 超集）

- [ ] **P3.0r1 · 增量 60 FPS + 只读 `exFAT/FAT32` + 独立自启底座**（🧪 离线审计通过，待实机）：
  - Track 1（有线 `BENCH`）：物理 SD 槽 1 暗屏只读完整文件读取与裸机 `SHA-256 / CRC32`、7 寄存器关断回读清零（含 `SD1+0x114` PAD 1.8V bit 18），以及物理 Z5II 实测 **60.0 FPS** 与 **`max_usb_gap_us <= 2000 us`**。
  - Track 2（拔线 `AUTO`，仅在 Track 1 全绿后放行）：纯电池冷启动直达 60fps 触控界面、硬件故障保持黑屏停机、插线读回 `bootlog` 黑匣子，并补录无 USB 真机实拍视频。
- [ ] **P3.1r1 · 零写入机内巡检 + `v0.3.1` 100% FPW UIKIT 源码对齐**（🧪 离线双审 `GO`，待实机）：
  - 零写入 XIP `NOR` 只读指纹校验（直接读 `0x40000000` 与启动带位，0 笔控制器写）；
  - SD 槽 1 只读 `SAPLUGIN v6/v7`（`.zplugin`）插件包扫描；
  - 零写入 `EX2270` 状态快照诊断（采集 `PDR3/DDR3/PDR4/AP22/SPI0/SPI1` 真实冷态寄存器，同时给 `DDR3` 加上硬件写围栏）；
  - 冻结 `v0.3.1` UI 引擎完成全部 3 处 `fpw-ui-kit` 源码微差收口（独立星野深红 `danger=#E2442F`、`#0D0D0E/#17171A/#4CC984/#A9C66B` 精确色板、纯双字族白名单），203/203 帧逐字节一致。
- [ ] **P4.0r1 · Stage-2 只读链式加载（1.5 MiB 扩展舱）+ 只读 NAND `SAPHIST2` 巡检**（🧪 离线双审 `GO`，184/184 模糊与主机回归全绿，待实机）：
  - 突破 SAPP 单引导文件 320 KiB 体积限制：Stage-1 保持精简安全底座并负责 SD1 验签加载 `STAGE2.BIN`（`EX0STG2` v1 容器头 + `SHA-256` 校验 + 失败/卸载自动全区零清擦）至独立 `1.5 MiB` DRAM 窗口；
  - Stage-2 通过硬件只读回调围栏（禁止直接 MMIO、固定 NF DMA 地址、严格拒绝任何写命令）执行只读 NAND `SAPHIST2` 历史解析，并提前吸收上游 `ZFlashCore PR #2` 对 Z5II `C 1.20` 历史的兼容修复。

### 当前离线筹备与中长期硬门槛（真实刷机落地前）

- [ ] **P4.1（筹备中 · 零闪存写入）· Stage-2 完整包验签与 SD DMA 避坑设计**：
  - 在 Stage-2 1.5 MiB 窗口内构建纯只读的固件包 / `.zplugin` 头部与分段哈希校验器（核对机型 `2270` 与版本门禁）；
  - 针对上游 `AnyZcam/ZFlashCore` Issue #4（SD DMA 退场缺陷）完成洁净室分析与安全替代方案设计；
  - 整理 `EX2270` 实机 `ex2270-diag` 回传后的快速解码方案，为电量门禁与安全关机铺路。
- [ ] **P4.2 · EX2270 协处理器通信（电量门禁 + 实体按键 + 软件关机）**：
  - 依据实机 `ex2270-diag` 证据验证 SAPP 态激活 `EX2270` SPI 链路；
  - 读取真实电池百分比并设置低电量写闪存硬拦截阈值；
  - 支持方向键 / OK 键实体操控兜底与安全软件断电。
- [ ] **P4.3 · 事务安全 NOR 闪存只读备份与写入引擎**：
  - 先落纯只读全片双读备份到 SD 卡（自动生成校验清单）；
  - 再接入经过独立审计的事务写入与一键恢复原厂闭环（断电/验签失败保护）。
- [ ] **P5 · 洁净室源码公开、插件包协议对接与多机型评估**：
  - 在 `P4.0r1` 实机通关并剥离内部测试桩、完成 `CC BY-NC-SA 4.0` 合规复核后分阶段开源裸机工程源码；
  - 对接 `FurryKON`、`Konestra-Z5II`、`.ZSP` 主体包与 `SAPLUGIN` 目录标准，并评估向其他 EXPEED 7 机身迁移 HAL 的可行性。

---

## English Roadmap

### Live-Verified on Physical Nikon Z5II (`C 1.20`)
- [x] **P1.5–P2.1**: First panel bring-up (140-word SIO, zero CGN pollution), EL3 L2 cache, tear-free double-buffered flips, 180° panel calibration, and hardware sRGB gamma characterization (`--gamma 10`).
- [x] **P2.2r4–P2.2r6**: Read-only Slot 1 MBR/VBR bring-up with clean 1.8V teardown; confirmed touch reset pin `8a` (`GPIO9.13`, 60 ms INT) and first live `0x0080` ACK.
- [x] **P2.3r1–P2.4**: Full touch-driven `v8` UI loop (`--touch-flip 3` + live TPL profile) and EL3 native ARMv8 integer NEON acceleration (`61.5 ms -> 5.14 ms`, `11.96×` speedup, `48.4 FPS` live across both themes and 3 backlight tiers).
- [x] **Upstream Contribution**: [emf37/z5ii-qemu#5](https://github.com/emf37/z5ii-qemu/pull/5).

### Dual-Audited Offline · Pending Next Physical Z5II Bench Run (`P3.0r1` → `P3.1r1` → `P4.0r1` Superset)
- [ ] **P3.0r1 (`BENCH` + gated `AUTO`)**: Live `exFAT/FAT32` read-only `SHA-256/CRC32`, 7-register teardown verification (incl. `SD1+0x114` PAD 1.8V bit 18), sustained `60.0 FPS` / `<= 2 ms` USB gap, and unplugged battery-only `AUTO` boot + video capture (held until `BENCH` passes).
- [ ] **P3.1r1 (Zero-Write Diagnostics + `v0.3.1` UIKIT Alignment)**: 0-write XIP NOR fingerprint check, read-only `SAPLUGIN v6/v7` scanner, 0-write `EX2270` register snapshot (`PDR3/DDR3/PDR4/AP22/SPI0/SPI1`) with `DDR3` write fence, and `v0.3.1` UI engine closing all 3 `fpw-ui-kit` source deltas (203/203 frames bit-exact offline).
- [ ] **P4.0r1 (Stage-2 Chainloader + Read-Only NAND `SAPHIST2`)**: Verified SD1 -> `1.5 MiB` Stage-2 chainloading (`EX0STG2` v1 header + `SHA-256` + zero-wipe on failure/unload) breaking the 320 KiB Stage-1 SAPP ceiling, plus read-only NAND `SAPHIST2` inspection through a zero-write callback fence (incorporating `ZFlashCore PR #2` for Z5II `C 1.20`; dual-audited `GO`, `184/184` adversarial fuzz/CLI checks passing offline).

### In Preparation & Upcoming Milestones (Before Any Real Flash Writes)
- [ ] **P4.1 (Offline Prep · Zero Flash Writes)**: Stage-2 read-only firmware / `.zplugin` package manifest & digest verifier, clean-room mitigation design for upstream `ZFlashCore` Issue #4 (SD DMA retirement bug), and `EX2270` live-log decoding prep.
- [ ] **P4.2**: `EX2270` SPI bring-up for real battery percentage interlock, physical button fallback, and clean software power-off.
- [ ] **P4.3**: Read-only dual-read NOR flash backup to SD, followed by audited transactional flash/restore workflows.
- [ ] **P5**: Phased clean-room `CC BY-NC-SA 4.0` source publication, standardized SD package layout for `FurryKON` / `Konestra-Z5II` / `.ZSP`, and cross-EXPEED-7 HAL research.
