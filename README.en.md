<div align="center">

<img src="docs/assets/expeed_zero_hero_banner.png" alt="EXPEED // 0 — Bare-Metal EL3 Graphical Recovery Bay for Nikon Z5II" width="100%" />

# EXPEED // 0 (`expeed-zero`)

**Bare-Metal AArch64 EL3 Graphical Recovery Bay & Maintenance Environment for Nikon Z5II (EXPEED 7)**

*Zero Vendor Firmware · Zero Flash Writes Early Architecture Preview (`v0.1-preview`) · Aligned with FPW UIKIT Matte Darkroom Spec*

<p>
  <img src="https://img.shields.io/badge/Stage-v0.1--preview_(Read--Only)-E04426?style=flat-square&labelColor=17171A" alt="Stage v0.1-preview" />
  <img src="https://img.shields.io/badge/Target-Nikon_Z5II_(C_1.20)-4CC984?style=flat-square&labelColor=17171A" alt="Target Nikon Z5II C 1.20" />
  <img src="https://img.shields.io/badge/Runtime-AArch64_EL3_%2B_AdvSIMD_NEON-2D6A5E?style=flat-square&labelColor=17171A" alt="AArch64 EL3 + NEON" />
  <img src="https://img.shields.io/badge/Display_%26_Touch-1024x682_%2B_I2C_8a_Live-2C3E4A?style=flat-square&labelColor=17171A" alt="Display & Touch Live" />
  <img src="https://img.shields.io/badge/UI_Spec-FPW_UIKIT_Atelier_Matte-3F3F46?style=flat-square&labelColor=17171A" alt="FPW UIKIT" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-6B5B45?style=flat-square&labelColor=17171A" alt="License CC BY-NC-SA 4.0" /></a>
</p>

<p>
  <a href="README.md">简体中文</a> ·
  <strong>English</strong> ·
  <a href="ROADMAP.md">Roadmap</a> ·
  <a href="docs/FPW_UIKIT_EMBEDDED_SPEC.md">FPW UIKIT Embedded Spec</a> ·
  <a href="NOTICE.md">Attribution &amp; Notice</a> ·
  <a href="LICENSE_MANIFEST.md">License Manifest</a>
</p>

</div>

---

> [!WARNING]
> **Early Architecture Preview — Read-Only Bring-Up Stage**
>
> - **No downloadable `.BIN` binaries and zero flash-write functionality yet**: all backup / install / restore progress screens shown here are read-only UI and workflow previews with **0 bytes written to camera NOR flash**.
> - **100% Clean-Room Boundary**: this repository contains **0 bytes** of Nikon firmware images, vendor instructions, decryption keys, or proprietary assets. This is an independent research project and is **not affiliated with Nikon Corporation**.
> - **Ecosystem Role**: built atop the SAPP bootstrap and USB transport foundation of [AnyZcam/ZFlashCore](https://github.com/AnyZcam/ZFlashCore) (`CC BY-NC-SA 4.0`), `expeed-zero` explores a standalone on-camera graphical recovery experience complementing [ZFlashKit](https://github.com/AnyZcam/ZFlashKit), [FurryKON](https://github.com/ye602a/FurryKON), and [Konestra-Z5II](https://github.com/ye602a/Konestra-Z5II).

---

## What Is `EXPEED // 0`?

Existing EXPEED 7 SAPP service-boot workflows run headless (dark screen) and require a tethered host PC for every step.

**`EXPEED // 0` (`expeed-zero`)** brings a high-frame-rate, glare-free, touch-native **bare-metal AArch64 EL3 graphical recovery bay** directly to the **Nikon Z5II (`C 1.20`)**:

- **Zero-Dependency Bare-Metal Rendering**: native `1024×682` vector rendering, antialiased CJK/Latin glyph atlases, and critically damped spring animations implemented in heap-free, zero-FP C + hand-written ARMv8 integer AdvSIMD (NEON) assembly.
- **FPW UIKIT Matte Darkroom Compliance**: strictly derived from the real Rust source tokens of [FPW (`fpw-ui-kit`)](https://github.com/ye602a/fursuit-photo-workflow) (`Obsidian` and `AstroNight` pitch-black matte hardware mode, zero liquid glass, `ScaleNeedle2B` vernier geometry, and 45° caution hatching).
- **Fail-Closed Hardware Discipline**: SD Slot 1 read-only power-up, LCD power-on/off, and touch reset paths enforce explicit register readback gates and dark-screen halts on electrical anomalies, leaving stock Nikon boot untouched once the card is removed.

---

## Current Capability Matrix (Live Hardware vs Offline Audit vs Planned)

| Subsystem | Status | Verification & Scope |
| :--- | :--- | :--- |
| **EL3 Bootstrap, L2 Cache & Native NEON** | ✅ **Verified on Physical Z5II** | Confirmed `pfr0=0x01002222`, `CPTR_EL3` unlock & integer AdvSIMD acceleration (`P2.4`), zero faults/flash writes |
| **Physical LCD (`1024×682`) & 3-Step Backlight** | ✅ **Verified on Physical Z5II** | Tear-free double-buffered atomic flips, 180° orientation calibration, 3 brightness tiers & 13-field verified panel-off |
| **Capacitive Touch (`I2C0 0x55`)** | ✅ **Verified on Physical Z5II** | Confirmed hardware reset pin `8a` (60 ms INT), live TPL profile validation & `--touch-flip 3` coordinate mapping |
| **Dual-Theme Touch UI Loop** | ✅ **Verified on Physical Z5II** | Boot preflight, bay menu, Obsidian/AstroNight themes, brightness selector & clean shutdown (`48.4 FPS` live in `P2.4`) |
| **SD Slot 1 Read-Only Sector Bring-Up** | ✅ **Verified on Physical Z5II** | Read 256 GB exFAT MBR/VBR on physical Z5II (`P2.2r4`) with clean 1.8V rail & clock teardown |
| **Incremental Dirty-Row 60.0 FPS + USB ≤ 2 ms** | 🧪 **Offline Audited · Live Pending** | `P3.0r1` verified 203/203 frames bit-exact (`PROGRESS` skips 84.2% rows); physical Z5II run scheduled next |
| **Dark-Screen Read-Only `exFAT / FAT32` + `SHA-256`** | 🧪 **Offline Audited · Live Pending** | `P3.0r1` verified across 112 isolated 7-register teardown faults (incl. `SD1+0x114` PAD 1.8V bit); live run pending |
| **Unplugged Battery-Only Auto-Boot (`AUTO`)** | 🧪 **Offline Audited · Gated (`HOLD`)** | Held until tethered `BENCH` track passes on real Z5II; includes `bootlog` ring-buffer telemetry |
| **EX2270 Battery Telemetry / Physical Keys / Power-Off** | 🚧 **Not Yet Implemented** | Cold-state `EX2270` SPI confirmed disabled at SAPP entry; true battery % gate & software power-off pending |
| **Transactional NOR Flash Backup / Flash / Restore** | 🚧 **Not Yet Implemented** | **0 bytes written to flash today**; gated behind battery safety lock, power-loss protocol & independent audit |

---

## Visual Preview (Native `1024×682` Bare-Metal C + NEON Engine Output)

### 60 FPS Full Interaction Walkthrough (Rendered by `EXPEED // 0 v0.3.0` Bare-Metal C Engine)

> Note: Captured frame-by-frame directly from the bare-metal C renderer at native `1024×682`. Untethered real-camera video on physical Z5II will be added once `P3.0r1` hardware validation completes.

<p align="center">
  <img src="docs/assets/expeed_zero_p30_demo_60fps.webp" alt="EXPEED // 0 v0.3.0 60fps bare-metal UI walkthrough" width="88%" />
</p>

### Key Screens (`Obsidian` Darkroom & `AstroNight` Starfield)

<table>
  <tr>
    <td width="50%"><img src="docs/assets/ui_01_boot_ready_obsidian.png" alt="Boot Preflight Ready - Obsidian" width="100%" /></td>
    <td width="50%"><img src="docs/assets/ui_02_bay_obsidian.png" alt="Recovery Bay Home - Obsidian" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>1. Boot Preflight &amp; Mistouch Gate (Obsidian)</b><br>Pitch-black matte ground + vector totem + 100% locked entry</sub></td>
    <td align="center"><sub><b>2. Recovery Bay Menu (Obsidian)</b><br>3.2" legible scale + honest live telemetry (battery <code>--%</code> until EX2270)</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/ui_03_settings_astronight.png" alt="Settings &amp; Body Profile - AstroNight" width="100%" /></td>
    <td width="50%"><img src="docs/assets/ui_04_restore_progress.png" alt="Uninterruptible Progress View" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>3. Theme, Brightness &amp; Body Profile (AstroNight)</b><br>Obsidian / AstroNight switch + 3 backlight tiers</sub></td>
    <td align="center"><sub><b>4. Critical Operation Progress (Read-Only Simulation)</b><br>FPW <code>ScaleNeedle2B</code> vernier scale + 45° caution hatching</sub></td>
  </tr>
</table>

---

## Performance Progression (Physical Z5II vs `P3.0r1` Offline Target)

| Milestone | Rendering Architecture | Avg Frame | Peak Frame | FPS | Validation |
| :--- | :--- | ---: | ---: | ---: | :--- |
| **`P1.5`** | Uncached scalar first frame | `~7,405 ms` | `~7,413 ms` | Static frame | ✅ Physical Z5II |
| **`P2.1`** | EL3 L2 cache + scalar double-buffer | `8.3–14.0 ms` | — | `60.0 FPS` (lean anim) | ✅ Physical Z5II |
| **`P2.3r1`** | Full `v8` interactive UI (scalar) | `61.5 ms` | `140.1 ms` | `14.0 FPS` | ✅ Physical Z5II |
| **`P2.4`** | **EL3 Native AdvSIMD NEON Kernel** | **`5.14 ms`** (`11.96×`) | **`24.8 ms`** | **`48.4 FPS`** | ✅ Physical Z5II |
| **`P3.0r1`** | **NEON + Incremental Dirty-Row Tracking** | *Live pending* | *Live pending* | **`60.0 FPS`** (offline) | 🧪 1,015-item offline audit |

---

## Design Spec & Upstream Contributions

- **FPW UIKIT Source Alignment**: see [docs/FPW_UIKIT_EMBEDDED_SPEC.md](docs/FPW_UIKIT_EMBEDDED_SPEC.md) and [docs/fpw_uikit_embedded_tokens.json](docs/fpw_uikit_embedded_tokens.json), audited line-by-line against `fpw-ui-kit` (`tokens.rs`, `atelier/mod.rs`, `atelier/instruments.rs`, `motion.rs`).
- **Upstream Emulator Contribution**: hardware findings for the Z5II I²C eye sensor & `8a` touch reset pin were contributed upstream in [emf37/z5ii-qemu#5](https://github.com/emf37/z5ii-qemu/pull/5).
- **Source Release Plan**: firmware build sources will be cleaned, scrubbed of bench harnesses, verified for full `CC BY-NC-SA 4.0` compliance with `AnyZcam/ZFlashCore`, and published in a subsequent milestone after `P3.0r1` hardware validation.

See [ROADMAP.md](ROADMAP.md), [NOTICE.md](NOTICE.md), and [LICENSE_MANIFEST.md](LICENSE_MANIFEST.md) for full details.
