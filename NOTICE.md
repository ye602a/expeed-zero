# Attribution, Clean-Room Boundary, and Liability Notice

## 1. Independent Project & Clean-Room Boundary

**`EXPEED // 0` (`expeed-zero`)** is an independent open-source research project and is **NOT affiliated with, endorsed by, or sponsored by Nikon Corporation**.

- **Zero Vendor Firmware or Keys**: This repository contains **0 bytes** of Nikon firmware images, decryption keys, stock ARM64/BA2 binaries, proprietary panel firmware blobs, or prebuilt `.BIN` payloads.
- **No Exploit Claims**: The target SAPP runtime mechanism relies solely on the camera's unprotected service boot interface over removable storage for educational and interoperability research.
- **Read-Only Preview Stage (`v0.1-preview`)**: No NOR flash write capability is distributed or enabled in this preview.

## 2. Design System & Community Acknowledgements

This work builds upon open EXPEED 7 community research and shared design standards:

- **FPW UIKIT (`fpw-ui-kit`)** — Optical darkroom design system (`AtelierSurface::Obsidian` / `AstroNight`, `ScaleNeedle2B`, critically damped spring motion, and pitch-black hardware matte specification) authored by **@折纸千野** ([ye602a/fursuit-photo-workflow](https://github.com/ye602a/fursuit-photo-workflow)).
- **AnyZcam (`ZFlashCore` / `ZFlashKit` / `ZFlashCli`)** — Clean-room EXPEED 7 SAPP bootstrap (`board.o`), USB CDC transport, and transaction flashing foundation ([AnyZcam/ZFlashCore](https://github.com/AnyZcam/ZFlashCore), licensed under **CC BY-NC-SA 4.0**). Any derived firmware components strictly preserve attribution and **CC BY-NC-SA 4.0** ShareAlike obligations.
- **emf37 (`z5ii-qemu`)** & **WonderLantern (`z8-qemu` / `Fenestra`)** — EXPEED 7 QEMU emulation and runtime architecture research ([emf37/z5ii-qemu](https://github.com/emf37/z5ii-qemu), [WonderLantern/Fenestra](https://github.com/WonderLantern/Fenestra)).
- **YCX81 (`expeed7-models` / `z8-extended`)** & the broader open Nikon EXPEED 7 community.

## 3. Experimental Risk & Liability Disclaimer

**English**:
Low-level bare-metal camera software and firmware research carry inherent risk of data loss, memory card corruption, hardware malfunction, or permanent camera damage ("bricking") and may void manufacturer warranties. Everything in this repository is provided strictly **"AS IS"** without warranty of any kind, express or implied. In no event shall the authors or contributors be liable for any camera damage, data loss, or other damages arising from the use of this documentation, specifications, or future software releases.

**简体中文**：
面向相机的底层裸机软件与固件研究天然存在数据丢失、存储卡损坏、硬件异常或相机永久变砖的风险，且可能影响厂商保修。本仓库中的所有文档、规范与后续开源成果均按“现状（AS IS）”提供，不作任何明示或默示担保。在适用法律允许的最大范围内，作者及贡献者不对因使用本项目内容或衍生程序造成的任何相机损坏、数据丢失或其他损失承担责任。
