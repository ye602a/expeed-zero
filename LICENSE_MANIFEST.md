# 许可清单 / License Manifest

本清单沿用 [FPW (`fursuit-photo-workflow`)](https://github.com/ye602a/fursuit-photo-workflow/blob/main/LICENSE_MANIFEST.md) 的透明披露规范，明确区分本仓库自有内容、上游衍生边界与随附字体许可。

---

## 1. 本仓库原创文档、视觉规范与后续衍生代码

- **主许可协议**：[CC BY-NC-SA 4.0（署名-非商业性使用-相同方式共享 4.0 国际）](LICENSE)
- **选择原因与上游一致性**：
  - `EXPEED // 0` 的裸机 SAPP 引导与 USB 传输层（`board.o` 等）衍生自 [AnyZcam/ZFlashCore](https://github.com/AnyZcam/ZFlashCore)（`CC BY-NC-SA 4.0`），因此整仓默认采用 `CC BY-NC-SA 4.0` 以严格满足上游的署名与相同方式共享（ShareAlike）条款，并与 [FurryKON](https://github.com/ye602a/FurryKON) 保持生态许可一致。
  - 若未来独立剥离 100% 原创且不依赖 `ZFlashCore` 的嵌入式 UI 渲染库（如独立纯 C/NEON 图形模块），将在独立子目录或独立清单中明确标注其专属许可边界。

## 2. 设计规范与字体许可

本仓库顶部横幅与界面渲染所采用的字族遵循 `fpw-ui-kit` 白名单字体契约（均为可再分发 `OFL-1.1` 开源字体，本仓库不包含原始 `.ttf`/`.otf` 二进制字体文件，仅留存许可原文供溯源）：

| 资源 | 许可协议 | 许可原文 |
| :--- | :--- | :--- |
| **Google Sans Flex**（拉丁与数字） | `OFL-1.1` | [licenses/GoogleSansFlex-OFL.txt](licenses/GoogleSansFlex-OFL.txt) |
| **Source Han Sans SC / 思源黑体 OTF**（中文） | `OFL-1.1` | [licenses/SourceHanSansSC-OFL.txt](licenses/SourceHanSansSC-OFL.txt) |

> 注：`v0.3.1`（`P3.1r1` / `P4.0r1`）裸机字模已全面收口回纯 `Google Sans Flex + 思源黑体 OTF` 双字族白名单（均为 `OFL-1.1`），彻底移除了早期 `P2.3–P3.0r1` 离线调试期残留的第三方等宽字族。

## 3. 明确排除的内容（Zero Vendor Assets）

本仓库严格排除以下内容：
- 任何尼康原厂固件镜像、解密密钥、原厂机器码或内存转储；
- 任何预编译 `.BIN` / `.elf` 可执行固件产物；
- 任何第三方私有校准文件、本机绝对路径日志或未脱敏调试快照。
