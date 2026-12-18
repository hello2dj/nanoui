# nanoui native UI 架构总览

本文是 nanoui 自绘 native UI（`src/ui/`）的中文架构入口。nanoui 的窗口
有两种形态：一种承载系统 webview（WKWebView / WebView2 / WebKitGTK），
另一种由 nanoui 自己绘制全部 UI，本文只讲后者。它没有 HTML、没有
JavaScript、没有 webview：**视图就是应用状态的 Zig 函数，绘制在 GPU
（或 CPU）上**，设计方式参考 GPUI。

## 一句话模型

立即模式（immediate mode）的 API，加上一个内部保留态的 `Context`：

- 视图函数在每个事件到来时整体重跑，声明这一帧要出现的盒子（box）树；
- 盒子的身份（id）稳定，动画值、滚动位置、焦点、文本编辑状态等跨帧
  数据由 `Context` 按 id 保存，因此应用侧不需要维护控件对象；
- 交互判定读取上一帧的布局，若交互改变了状态，本帧绘制前会再构建一遍，
  屏幕永远不滞后于状态。

## 数据流

```
应用状态 (*State)
   │  View.build(ptr, c) —— 每个事件/动画帧重跑
   ▼
盒子树 (Context.nodes，立即模式构建，id 稳定)
   │  layout.zig：measure 自下而上 → arrange 自上而下（flexbox 两遍）
   ▼
布局后的树 (Node.rect)
   │  paint.zig：拍平成统一的实例数组
   ▼
gpu.Instance[]（实例化四边形，192 字节/个，渲染器无关的中间表示）
   │  Metal / OpenGL(ES) / D3D11 / WebGPU / CPU raster
   ▼
窗口 present（Surface / Tester 共用同一条 frame.run 管线）
```

五个渲染后端消费同一批 `Instance`，像素一致性由 parity 测试锁死。

## 分册导航

建议按以下顺序阅读：

1. [UI 编程模型](ui-programming-model.md) —— 视图怎么写、id 与交互、
   虚拟化列表、字符串生命周期；
2. [帧管线与渲染后端](ui-rendering-pipeline.md) —— 一帧的五个阶段、
   flexbox 布局、Instance 中间表示、五个渲染后端、文字与图集、滚动复用；
3. [内存管理与帧调度](ui-memory-and-scheduling.md) —— 每帧 arena、
   持久容器池化、ObjC 所有权、零轮询调度与线程模型；
4. [测试与无头校验](ui-testing.md) —— Tester、parity 测试、
   `--nanoui-snapshot` 与 hillclimb 性能把关。

动画系统另有英文专文：[../motion.md](../motion.md) 与
[../motion-catalog.md](../motion-catalog.md)。

## 关键源文件地图

| 文件 | 职责 |
| --- | --- |
| `src/ui/ui.zig` | native UI 公共 API；`View`（状态指针 + build 函数的类型擦除） |
| `src/ui/context.zig` | 每帧上下文：盒子树、id、输入、命中测试、动画值、arena |
| `src/ui/frame.zig` | 一帧的完整流程 `run`，窗口与 Tester 共用；同帧 rebuild 循环 |
| `src/ui/widgets.zig` | 函数式控件：column/row/text/button/toggle/slider 等 |
| `src/ui/div.zig` | GPUI 风格链式元素：`ui.div(c).row().gap(8).bg(...)` |
| `src/ui/layout.zig` | flexbox 两遍布局（measure / arrange） |
| `src/ui/paint.zig` | 布局树 → `gpu.Instance` 列表，记录命中测试可视矩形 |
| `src/ui/gpu.zig` | 渲染器无关的绘制原语 `Instance` 与 kind 定义 |
| `src/ui/metal.zig` / `opengl.zig` / `d3d11.zig` / `webgpu*.zig` / `raster.zig` | 五个渲染后端 |
| `src/ui/text.zig` | 文字统一接口，背后切换 CoreText 或自研 TrueType |
| `src/ui/tt/` | 自研 TrueType：字体文件、覆盖度、sfnt/woff2/brotli |
| `src/ui/atlas*.zig` | 字形/图标图集与内存图集 |
| `src/ui/retain.zig` | 纯滚动帧复用：平移上一帧场景，跳过重建与排版 |
| `src/ui/canvas.zig` | CPU 窗口的像素画布，按 damage 只画变化区域 |
| `src/ui/list.zig` | 虚拟化列表（GPUI `uniform_list` 式） |
| `src/ui/surface.zig` | 窗口与 native UI 的连接：事件、display link、按需取帧 |
| `src/ui/tester.zig` | 无窗口测试器：同一套帧管线，离屏渲染 PNG |
| `src/kit/` | nanoui.kit 高层组件（按钮、overlay、tab、表单、菜单等） |
| `src/ui/motion/` | 动画：spring、tween、presence、keyframes、共享元素等 |

## 平台分工速览

- **macOS / iOS**：Metal + CoreText；
- **Linux（GTK 3，dlopen 加载）**：有 GPU 时 OpenGL 3.3，否则 CPU 渲染，
  文字走 nanoui 自研 TrueType；
- **Windows（Win32）**：D3D11（或 CPU），自研 TrueType 文字；
- **Android（NativeActivity + JNI）**：OpenGL ES 3 或 CPU，自研文字。

任何机器都能交叉构建全部平台；`-Dportable=true` 可在 Mac 上强制走
自研文字 + CPU 渲染路径来测试它。
