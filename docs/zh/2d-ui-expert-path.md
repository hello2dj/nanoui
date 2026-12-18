# 2D UI 专家路径（跟读 nanoui）

跟读本仓库成为自绘 2D UI 方向的专家：**机制、正确性、架构分叉能讲能判能改**。不重写框架；迷你实验只作卡点突破。

相关精读：[ui-architecture.md](ui-architecture.md)、[ui-programming-model.md](ui-programming-model.md)、[ui-rendering-pipeline.md](ui-rendering-pipeline.md)、[ui-memory-and-scheduling.md](ui-memory-and-scheduling.md)、[ui-testing.md](ui-testing.md)。英文特效/动画：[../motion.md](../motion.md)、渲染管线中的[玻璃一节](ui-rendering-pipeline.md#玻璃liquid-glass)。

约定：Plan 模式讲读；改核心+跑测试切 Agent。不弹窗、不碰真屏（`ui.Tester`、`--nanoui-snapshot`）。

---

## 当前进度

| 块 | 状态 |
| --- | --- |
| 阶段 1–4（帧管线、文字/parity、布局输入 IME、框架对照） | 已完成 |
| P0 诊断手册 | 已完成（见下「诊断速查」） |
| P1 retain / 命中 / 焦点 / Mac IME | 已加深 |
| P2 tt 轮廓、线程投递、CPU damage、a11y | 已完成 |
| P3 motion（spring / presence / `animating`） | 已讲 |
| **FX 特效** | 刀1 阴影已讲；**指针 → 刀2 Layer** |
| 阶段 5A 动手物证 | 未做 |

---

## 下一步（按顺序）

1. **FX 刀2 — Layer 弱合成**  
   读 `gpu.Kind.layer_begin/end/composite`、paint 何时开 group/layer；弄清与 opacity/transform、retain/damage 的关系。完成标准：能说「何时必须离屏」「为何杀 retain」。IR layer ≠ OS compositor。

2. **FX 刀3 — Glass 分段回读**  
   读 [`src/ui/glass.zig`](../../src/ui/glass.zig)：`material` → `backdropOf` → 各后端 glass。默画：切段→blur→lens→tone→rim；能判 shadow vs glass vs 真 layer。

3. **FX 收束**  
   对照 Flutter BackdropFilter / Compose graphicsLayer / GPUI 一句；可选把特效症状补进下方诊断表。

4. **5A — 动手物证**（Agent）  
   最小核心改动 + 测试；`zig build test`；可审小 diff。勿与 FX 讲课混在同一次大改里。

5. **可选**  
   5C 出题自测；完整 BiDi / Wayland compositor / Qt 伴生等按产品再开。

对话里说「继续」→ 讲当前指针；说「5A」→ Agent 动手。

---

## 特效专题 Effect

绘制侧光学与合成；**不含** `ui.motion` 的 spring/presence（属动画驱动，已讲）。

| 算进专题 | 不算 |
| --- | --- |
| Gaussian 阴影（含 knockout） | 普通 quad / 圆角 / 边框 |
| `layer_*` 弱合成 | flex、滚动坐标系 |
| Liquid Glass（backdrop 回读） | IME / a11y / 虚拟列表 |
| 「何时必须真 offscreen」 | 字体 shaping |

### 三刀

1. **阴影（已讲）** — [`types.Shadow`](../../src/ui/types.zig)、[`paintShadow`](../../src/ui/paint.zig) → `Kind.shadow` / `shadow_out`。CSS blur = 2σ（Instance `border_width = blur/2`）；脏区约 ±3σ；**不进 hit**。CPU 贵见 `docs/linux-perf.md`；`shadow_samples` / `--cheap-shadow`。

2. **Layer（下一步）** — IR 内嵌套离屏合成；与 retain/damage 互斥；≠ 系统全屏 Compositor。

3. **Glass** — [`glass.zig`](../../src/ui/glass.zig) + `metal_glass` / `d3d11_glass` / CPU `drawPane`；按 pane 切帧、回读已画内容。打断一次 submit；杀 retain。

口诀：**能 shader 内算就不离屏；要采「已画场景」就要切段或真 layer。**

完成标准：默画 shadow 字段与 glass 一帧路径；能判只用 shadow / 必须 glass / 必须平台 layer。

---

## 核心口诀（已吃透部分）

- 帧：retain → begin → build≤3 → layout → paint → hits；**Nothing polls**；动则 `animating`。
- 几何：**layout = paint = hit** 同一套矩形。
- 交互读**上一帧**布局；改状态要 `changed`。
- 文字：shaping → atlas → Instance；快路径须对照慢路径（parity）。
- 列表：`ui.key` / 数据下标稳 id，勿用屏上序号。
- a11y：语义树 ≠ 视觉树；模态 = 藏画 + 不 interact + `access.hide`。
- motion：每帧报 Target；spring 保位置与速度；还在动才要帧。

分叉：有限图元壳 → nanoui/GPUI；强合成跨端 → Flutter/Compose；桌面全家桶 → Qt。

---

## 诊断速查

| 症状 | 先查 | 常见根因 |
| --- | --- | --- |
| 点不准 | rect vs hit vs 画面 | 只改绘制；scroll/transform 未进 hit |
| 看得见点不着 | hits / occlude | 上层 occlude；未 interactive |
| hover 对、click 无 | active / released | 移出 hot；未同帧 rebuild |
| 按钮慢一拍 | `changed` / passes | 未标脏；读了本帧未布局 rect |
| Tab 乱跳 | focus ids / key | 列表 key 不稳；overlay 未 trap |
| 字糊 / 位偏 | scale / snap / atlas | 未 snap；GlyphSnap 不一致 |
| 改 shader 一边花 | shader_sync | 只改 Metal 忘 GL/CPU |
| 滚动仍全量 | retain | 嵌套 clip；list；animating |
| CPU 高空闲 | `animating` | 动画标志未停 |
| 局部重画花屏 | damage | 纹理/渐变未整帧 |
| a11y 读到背景 | `access.hide` | 只藏画没藏语义 |

排查顺序：输入边沿？→ focus/hot/active？→ 上帧 rects/hits？→ layout？→ Instance？→ 后端/atlas？→ 平台 IME？

---

## 已跟读锚点（备忘）

- IR：`src/ui/gpu.zig` Instance；paint → Metal / GL / D3D / CPU raster  
- 文字：`text` / `shaper` / `tt/` / `atlas*`  
- 输入：`context_hits`、`textinput`、平台 IME  
- 调度：`animationFrame`、`requestFrameFromAnyThread`、`dispatchMain`  
- motion：`src/ui/motion/`（Channel、Spring 闭式解、present、layout FLIP）  
- a11y：`src/ui/access.zig`  
