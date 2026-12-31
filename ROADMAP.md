# EXPEED // 0 演进路线图 / Roadmap

> **当前公开阶段**：`v0.1-preview`（只读架构预览 · 零闪存写入 · 无公开 `.BIN` 分发）  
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

### 已通过离线审计 · 下一轮物理实机验收（`P3.0r1`）

- [ ] **Track 1（有线 `BENCH` 受控实机验收）**：
  - 验证物理 SD 槽 1 暗屏只读完整 `exFAT / FAT32` 文件读取与裸机 `SHA-256 / CRC32`；
  - 验证 7 寄存器关断回读清零（含 `SD1 + 0x114` PAD 1.8V bit 18）与卡在位校验；
  - 验证增量脏矩形 NEON 引擎在物理 Z5II 上达成 **锁死 60.0 FPS** 与 **`max_usb_gap_us <= 2000 us`**。
- [ ] **Track 2（拔 USB 脱离 PC 电池独立自启 `AUTO`）**：
  - 仅在 Track 1 实机全项通过后放行；
  - 验证纯电池冷启动直达 60fps 触控界面、62 组硬件故障保持黑屏停机、以及插线读回 `bootlog` 黑匣子；
  - 补录无 USB 真机实拍视频更新至本仓库首页。

### 中长期关键攻关（真实刷机落地前的硬门槛）

- [ ] **P3.1 · FPW UIKIT 代码级微调与干净源码公开**：
  - 修复 3 处与真实 `fpw-ui-kit` 源码对照出的细微色值/字族偏差（独立 `AstroNight danger=#E2442F`、`surface/safe` 精确色值对齐、字体白名单收口）；
  - 剥离内部台架调试桩、完成 `CC BY-NC-SA 4.0` 洁净室复核后分阶段开源裸机工程源码。
- [ ] **P4.1 · EX2270 协处理器通信（电量门禁 + 实体按键 + 软件关机）**：
  - 逆向/验证 SAPP 态激活 `EX2270` SPI 链路；
  - 读取真实电池百分比并设置低电量写闪存硬拦截阈值；
  - 支持方向键 / OK 键实体操控兜底与安全软件断电/重启。
- [ ] **P4.2 · 事务安全 NOR 闪存只读备份与写入引擎**：
  - 先落纯只读全片双读备份到 SD 卡（自动生成校验清单）；
  - 再接入经过独立审计的事务写入与一键恢复原厂闭环（断电/验签失败保护）。
- [ ] **P5 · 插件包协议对接与多机型评估**：
  - 对接 `FurryKON`、`Konestra-Z5II`、`.ZSP` 主体包与 `SAPLUGIN v6` 目录标准；
  - 评估向其他 EXPEED 7 机身（如 Z8 / Z6III / Z50II / ZR）迁移硬件抽象层的可行性。

---

## English Roadmap

### Live-Verified on Physical Nikon Z5II (`C 1.20`)
- [x] **P1.5–P2.1**: First panel bring-up (140-word SIO, zero CGN pollution), EL3 L2 cache, tear-free double-buffered flips, 180° panel calibration, and hardware sRGB gamma characterization (`--gamma 10`).
- [x] **P2.2r4–P2.2r6**: Read-only Slot 1 MBR/VBR bring-up with clean 1.8V teardown; confirmed touch reset pin `8a` (`GPIO9.13`, 60 ms INT) and first live `0x0080` ACK.
- [x] **P2.3r1–P2.4**: Full touch-driven `v8` UI loop (`--touch-flip 3` + live TPL profile) and EL3 native ARMv8 integer NEON acceleration (`61.5 ms -> 5.14 ms`, `11.96×` speedup, `48.4 FPS` live across both themes and 3 backlight tiers).
- [x] **Upstream Contribution**: [emf37/z5ii-qemu#5](https://github.com/emf37/z5ii-qemu/pull/5).

### Audited Offline · Pending Next Physical Z5II Bench Run (`P3.0r1`)
- [ ] **Track 1 (`BENCH`)**: Live 570-sector `exFAT/FAT32` read-only `SHA-256/CRC32`, 7-register teardown verification (including `SD1+0x114` PAD 1.8V bit 18), and sustained `60.0 FPS` / `<= 2 ms` USB gap.
- [ ] **Track 2 (`AUTO`)**: Strictly gated after Track 1 passes; unplugged battery-only boot, dark-halt safety on electrical faults, `bootlog` readback, and untethered real-camera video capture.

### Upcoming Milestones (Required Before Any Real Flash Writes)
- [ ] **P3.1**: Close 3 minor token/font deltas against upstream `fpw-ui-kit` source and publish scrubbed clean-room source code under `CC BY-NC-SA 4.0`.
- [ ] **P4.1**: `EX2270` SPI activation for real battery percentage interlock, physical button fallback, and clean software power-off/reboot.
- [ ] **P4.2**: Read-only dual-read NOR flash backup to SD, followed by audited transactional flash/restore workflows.
- [ ] **P5**: Standardized SD package layout for `FurryKON` / `Konestra-Z5II` / `.ZSP` and cross-EXPEED-7 hardware abstraction research.
