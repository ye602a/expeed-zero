# FPW UIKIT 相机嵌入式哑光规范（EXPEED // 0 对齐文档）

> **上游真实源码基准**：`fursuit-photo-workflow/native/crates/fpw-ui-kit`
> - `src/tokens.rs`（全局字号下限、同心圆角、间距与锁定字族）
> - `src/atelier/mod.rs`（`AtelierSurface::Obsidian` / `AstroNight` 精确色板与独立 `danger` 语义）
> - `src/atelier/instruments.rs`（`ScaleNeedle2B` 精密游标几何）
> - `src/motion.rs`（无回弹临界阻尼弹簧 `Spring::EMERGE` / `Spring::RECEDE`）
> - 跨项目反哺契约：`INT-004 · fpw-uikit.embedded-surface/v1`

---

## 1. 核心设计原则（为什么零液态玻璃）

桌面端 FPW 在高亮度环境下支持 Liquid Glass 液态玻璃，但相机背屏在暗房、夜拍与维护引导场景中面对的是纯黑 `#000000` 物理底面：

1. **严格哑光硬件模式（Pitch-Black Hardware Mode）**：`liquid_glass = false`、`specular_glaze = false`，禁止任何模拟毛玻璃模糊、顶部镜面高光与装饰性光晕。
2. **仅靠中性明度阶梯 + 1px 极细发丝线建立层级**：`#000000`（背屏纯黑底）→ `#0C0C0E`（内凹槽 `well`）→ `#0D0D0E`（主垫面 `mat`）→ `#17171A`（控件载体 `mount`），辅以 `rgba(255,255,255,0.094)` 极细描边。
3. **3.2 英寸物理屏高可读收敛**：以 30–40 cm 手持视距反推物理字高，剔除人类不可读的原始哈希/技术废话，所有可点控件满足手指盲按热区与防误触门禁。
4. **双光学主题严格区分信号色与危险色**：
   - **暗房（`Obsidian`）**：中性碳黑 + 朱红信号 `#E04426` + 翡翠安全绿 `#4CC984`；
   - **星野（`AstroNight`）**：深酒红暗夜底 `#0E0809` + 暖琥珀信号 `#E8A838` + **独立深红危险色 `#E2442F`**（避免夜视保护模式下普通激活态与高危操作混淆）。

---

## 2. 真实源码 Token 对照表

精确机器可读定义见同目录 [fpw_uikit_embedded_tokens.json](fpw_uikit_embedded_tokens.json)。

| Token | 暗房 (`Obsidian`) | 星野 (`AstroNight`) | 上游源码位置 |
| :--- | :--- | :--- | :--- |
| `ground`（纯黑硬件底） | `#000000` | `#000000` | `INT-004` |
| `mat`（主垫面） | `#0D0D0E` | `#0E0809` | `atelier/mod.rs` |
| `console_well`（内凹槽） | `#0C0C0E` | `#0E0709` | `atelier/mod.rs` |
| `mount`（卡片/按钮载体） | `#17171A` | `#221215` | `atelier/mod.rs` |
| `hairline` | `rgba(255,255,255,0.094)` | `rgba(235,118,92,0.133)` | `atelier/mod.rs` |
| `hairline_strong` | `rgba(255,255,255,0.188)` | `rgba(240,168,86,0.282)` | `atelier/mod.rs` |
| `ink`（主文字） | `rgba(244,242,237,0.95)` | `rgba(245,214,166,0.96)` | `atelier/mod.rs` |
| `ink_secondary` | `rgba(216,213,206,0.82)` | `rgba(218,154,126,0.85)` | `atelier/mod.rs` |
| `ink_tertiary` | `rgba(172,169,162,0.58)` | `rgba(180,110,96,0.70)` | `atelier/mod.rs` |
| `signal`（主信号色） | `#E04426` | `#E8A838` | `atelier/mod.rs` |
| `danger`（高危/不可逆操作） | `#E04426` | `#E2442F` | `atelier/mod.rs` |
| `good`（校验通过/安全态） | `#4CC984` | `#A9C66B` | `atelier/mod.rs` |

### 几何、字族与动效契约

- **同心圆角（`tokens.rs::RADII`）**：`sm = 6px`、`md = 8px`、`lg = 12px`、`pill = 22px`（外框与内嵌滑块严格满足 `r_inner = r_outer - inset`）。
- **锁定字族（`tokens.rs::FontPreset::GoogleSansFlex`）**：拉丁与等宽数字采用 `Google Sans Flex`（`OFL-1.1`），中文采用静态 CFF `Source Han Sans SC OTF`（`OFL-1.1`），裸机端预烘为无堆分配的 4-bit Zero-RLE 抗锯齿位图。
- **游标标尺（`ScaleNeedle2B`）**：标准十进制分度（主刻度 + 5% 次刻度）、`1 - d^1.8` 边缘幂次渐隐、中央信号指针 + 顶部倒三角游标、100% 终点红线对齐、高危不可中断阶段叠加 `45°` 细斜线警戒带。
- **动效物理（`motion.rs::Spring`）**：进场与页面切换采用临界阻尼无回弹弹簧（对齐 `Spring::EMERGE` `0.45s, bounce=0.0` 与 `Spring::RECEDE` `0.30s, bounce=0.0`），以定点整数 `Q30` 闭式求解实现零浮点 60fps 渲染。

---

## 3. 代码级对齐审计记录（已于 `v0.3.1` / `P3.1r1` 完成全量收口）

逐行比对裸机渲染资产与真实 `fpw-ui-kit` Rust 源码后，早期 `P3.0r1` 阶段记录的 **3 处微差已于 `v0.3.1`（`P3.1r1` / `P4.0r1`）全部完成代码级收口**，并通过离线 `qemu-aarch64` 203/203 帧（72 满帧 + 131 交替增量帧）100% 逐字节一致性验证（`missing_glyphs = 0`、零浮点指令、零堆分配；实机视觉将随下一轮物理 Z5II 验收一并确认）：

1. **`AstroNight` 拆分独立 `danger` 字段（✅ 已收口）**：高危确认框与 45° 警戒带在星野模式下已从琥珀 `signal (#E8A838)` 独立切换为上游源码规定的深红 `danger (#E2442F)`。
2. **`surface / good` 色值逐位回归（✅ 已收口）**：`Obsidian` 基底已回归纯中性 `#0D0D0E / #17171A`，安全绿已同步至上游精确值 `#4CC984`（暗房）与 `#A9C66B`（星野）。
3. **字体白名单收口（✅ 已收口）**：已彻底移除早期离线测试残留的额外等宽字体依赖，统一收口为 `Google Sans Flex` 等宽数字 + 静态 CFF `Source Han Sans SC OTF` 纯双字族（均为 `OFL-1.1`）。
4. **诚实状态与交互收敛（✅ 已收口）**：第四卡片文案诚实收口为“安全关机 · 熄屏停机，拨电源重启”，并在机身档案页接入只读 NOR 状态、`.zplugin` 扫描数与 `v0.3.1` 版本标识。
