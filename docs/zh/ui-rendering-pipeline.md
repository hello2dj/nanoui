# 帧管线与渲染后端

一帧 native UI 的完整流程集中在 `src/ui/frame.zig` 的 `run`，真实窗口
（`Surface`）和无头测试器（`Tester`）走的是同一条管线。

## 一帧的五个阶段

```
begin → build（含同帧 rebuild 循环）→ layout → paint → 后端 present
```

1. **begin**（`Context.begin`）：复位每帧状态——arena 重置保留容量、
   节点/栈/命中列表清空保留容量、输入边沿整理、放入填满窗口的根节点。
2. **build**：执行 `view.build`。若 `c.changed` 被置位或还有待处理按键，
   `rebuild()` 清边沿后再来一遍，最多 3 个 pass；结束时断言所有容器
   都已 `end`。
3. **layout**：flexbox 两遍布局（见下节），随后可选像素对齐
   （`snapToPixels`），并把每个 id 的矩形写入 `rects`（与 `prev_rects`
   交换，供下一帧交互与布局依赖判定）。
4. **paint**：`src/ui/paint.zig` 把布局树按绘制顺序拍成 `gpu.Instance`
   数组，同时记录可交互盒的可视矩形供命中测试；高 layer 的节点收集后
   按层级重排补画。
5. **present**：平台渲染器消费 instance 数组上屏。

`FrameStats` 记录各阶段耗时、pass 数、节点数与 instance 数。

两个特殊重绘点：文字/图片图集在绘制中被填满并重置时，早期精灵失效，
本帧会重新 paint 一遍。

## flexbox 两遍布局（`src/ui/layout.zig`）

- **measure，自下而上**：由内容（文字排版、图片、固定尺寸）量出每个
  盒子的期望尺寸；可换行文本盒子标记为 flexible，在行内可以收缩。
- **arrange，自上而下**：按 row/column 方向放置盒子，处理 gap、
  padding、对齐，把剩余空间分给声明 grow 的盒子；支持 shrink、
  absolute 定位、滚动与行换行（`layout_wrap.zig`）。

标注了 layout-dependent 的盒子在尺寸变化时会请求另一帧，保证依赖
既定尺寸构建的内容不会停在旧布局上。

## 统一中间表示：`gpu.Instance`

`src/ui/gpu.zig` 定义了渲染器唯一消费的图元——一个 192 字节的
**实例化四边形**，字段包括：

- 矩形、主色、边框色与边框宽、圆角；
- 图集 UV（字形、图标、图片）；
- 裁剪矩形及其圆角、不透明度；
- `kind`：圆角矩形/边框、字形、图标、高斯阴影、图片、玻璃等；
- 平面仿射矩阵、翻转变换（turn）、运动模糊速度向量、脉冲参数等。

也就是说，整个 UI 被表达成"一批带裁剪与样式参数的四边形"，渲染器
不需要理解盒子树。

## 五个渲染后端，同一批像素

| 后端 | 文件 | 平台 | 要点 |
| --- | --- | --- | --- |
| Metal | `metal.zig` + `shader.metal`/`glass.metal` | macOS、iOS | 一条 pipeline，每帧一次 instanced draw；玻璃分段回读已画内容 |
| OpenGL 3.3 / ES 3 | `opengl.zig`、`gl.zig`、`shader.glsl` | Linux、Android | 函数全部 dlopen 加载，构建期无头文件无库依赖 |
| D3D11 | `d3d11.zig`、`shader.hlsl` | Windows | 含视频纹理（NV12/P010/BGRA）色彩阶段与着色器缓存 |
| WebGPU | `webgpu*.zig`、`shader.wgsl` | 跨平台实验路径 | 自带 damage 与玻璃 pass |
| CPU raster | `raster.zig`（+ `raster_*.zig`） | 全平台兜底 | BGRA 预乘 sRGB，混合公式刻意对齐 GPU |

CPU 渲染器与 GPU 渲染同一份 instance 数组，输出同样的像素；
`tests_raster`、`tests_paint_parity`、`tests_opengl` 等 parity 测试
在离屏环境里逐像素比对各后端，防止语义漂移。

## 文字：双实现，统一接口

`src/ui/text.zig` 按平台与编译选项切换实现，对外只暴露一套
字体、排版、换行、光标、图集接口：

- **CoreText**（`text_mac.zig`）：macOS、iOS 默认；
- **自研 TrueType**（`text_tt.zig` + `ui/tt/`）：Linux、Windows、
  Android 默认，Mac 上可用 `-Dportable=true` 强制启用。

自研路径包含 sfnt 解析、轮廓到覆盖度、woff2/brotli 解压、web 字体
回写 sfnt、字体回退（`glyph_fallback.zig`）等。排版结果带缓存
（上限 4096 条布局），ASCII 常见路径有专门的快速 shaper，且快/慢
路径的一致性有测试证明。

## 图集

- **字形/图标图集**（`atlas.zig` / `atlas_tt.zig`、`icons.zig`）：
  光栅化结果缓存在增长式图集中，Mac 走 Metal 纹理，其他平台在内存；
  图集耗尽会增长或重置，重置触发本帧重画。
- **图片图集**（`images*.zig`、`png_decode.zig`、`jpeg_decode.zig`、
  `gif_decode.zig`）：图片只解码一次，打包进 BGRA 图集；支持房间式
  原地整理（images_room）与逐帧解码控制。

## 玻璃（Liquid Glass）

玻璃材质不是普通四边形：`glass.zig` 与各后端的 glass 文件
（`metal_glass.zig`、`d3d11_glass.zig`、`webgpu_glass.zig`、
CPU 侧 `raster_group.zig`）把帧按玻璃 pane 切开，每个 pane 先采样
它之前画下的内容做背景模糊与光学处理，再画 pane 自身。CPU 路径
实现同样的效果以保持 parity。

## 滚动复用与 CPU damage

- **整帧平移复用**（`retain.zig`）：滚动只改偏移、且场景不含虚拟化
  列表或嵌套裁剪、也不在动画/状态变化中时，直接把上一帧的 instance
  场景平移上屏，跳过 build、文字排版与 paint；外围保留 384pt 的
  skirt 缓冲。`frame.run` 开头的 `retain.shift` 是这条快速路径。
- **CPU  damage 画布**（`canvas.zig`）：CPU 渲染的窗口保留上一帧像素，
  只重画发生变化的区域；带动态纹理或多段渐变的帧则整帧重画。

## 平台呈现细节

- Metal 帧进入 `CAMetalLayer`，由 display link  pacing，带 present
  slot 管理与 drawable 等待统计；
- Linux 的 GL 绘制挂在 GtkGLArea 上，GTK 可能给 GLES 上下文，代码
  同时兼容桌面 GL 与 ES；
- Windows 有独立的 vblank 时钟（`vblank.zig`、`frame_pace.zig`），
  在显示节拍上汇总输入后一次成帧；
- Android 经 EGL 管理一个常驻上下文，无窗口时用小 pbuffer 保持
  current。
