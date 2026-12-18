# 内存管理与帧调度

## 内存模型总览

nanoui 把内存按寿命分成两类：**每帧数据**走 arena 整体回收，
**跨帧数据**走挂在 `Context` 上的持久容器（容量复用），平台对象
（ObjC/COM/GL）遵循各平台的手动所有权规则。

## 每帧 arena

`Context` 内含一个 `std.heap.ArenaAllocator`（`src/ui/context.zig`）：

- 视图代码通过 `c.alloc()` 拿分配器，`c.print(comptime fmt, args)`
  在其中格式化字符串；
- 每次 `Context.begin()` 执行 `arena.reset(.retain_capacity)`：
  逻辑上全部释放，实际保留已申请的容量供下一帧复用，稳态后每帧
  热路径几乎不向系统申请内存；
- 因此视图代码里没有单个对象的 free，也不能把帧内存泄漏到帧外使用。

这正是"字符串必须来自应用内存或帧 arena、不能是栈缓冲"这条规则的
根源：绘制发生在视图返回之后，栈缓冲已经失效，而帧 arena 保证
活到帧末。

可选的 runtime 集成（`src/rt.zig`，默认关闭）下，`alloc`、`open`、
`button` 等会转发到外部 runtime 提供的 extern 实现，便于嵌入式
脚本运行时接管分配与构建。

## 持久容器：池化而非重分配

`Context` 持有几十个 `ArrayListUnmanaged` / `AutoHashMapUnmanaged`：
节点数组、盒子栈、矩形表（`rects` / `prev_rects`）、命中列表、
动画 map、滚动状态、选择区、焦点序列、a11y 项、layer 列表等。

- 全部由应用传入的 GPA（通用分配器）分配；
- 每帧用 `clearRetainingCapacity()` 清空，容量随窗口稳态规模增长
  一次后保持稳定；
- `Context.deinit` 集中逐个 `deinit`，连同 arena 一起释放，没有
  散布在控件里的清理责任。

## 跨帧缓存

- 文字 shape 与换行布局缓存（约 4096 条）、截断结果表；
- id → 矩形的 `rects` / `prev_rects` 双表，交互判定与布局依赖
  检测都读上一帧的表；
- 动画值按盒子 id 存在动画 map 与 motion store 中，每 120 帧清理
  长期消失的控件条目，motion 通道每帧 prune；
- 字形图集、图片图集、渲染器的 instance buffer ring 均为增长式
  复用资源，不随帧释放。

## 平台对象所有权

### Objective-C（macOS/iOS）

- `alloc` / `new` 返回的对象归 nanoui 所有，必须 release；产生
  临时对象的代码段包在 `objc.Pool` 自动释放池中；
- 回调可能在 teardown 之后才执行（排队的 flush、帧回调），因此
  `Page`、`Surface` 使用 `dead` 标志，迟到回调自行释放而不是解引用
  已死对象；
- `Surface` 的 tick 与 wake 只携带 surface id 而非指针，经
  `surface_wake.find` 查表；app 停止时未执行的唤醒永不运行，
  `App.destroy` 的 `sweep` 统一回收它们本该触及的资源。

### 其他平台

- GTK 与 GL 经 `dlopen`/`dlsym` 动态加载，无构建期链接；
- Windows COM（WebView2、D3D11）按 COM 规则管理引用与设备，
  全应用共享一个 D3D 设备（`d3d11_device.zig`），支持多线程；
- Android 经 JNI 函数表调用 Java 对象，nanoui 自身没有 Java 代码。

## 零轮询的帧调度

硬规则：**空闲应用不消耗 CPU**。帧只在三类事件下产生：

1. 输入事件（指针、键盘、滚轮、IME、拖拽）；
2. 窗口 resize / 屏幕变化 / 主题变化；
3. 动画正在运行期间。

`Surface.requestFrame`（`src/ui/surface.zig`）的策略：

- 若未处于 display pacing 且当前不在帧内、时间点已到，立即同步
  出一帧；
- 否则挂到 display link（Mac 的显示链接，Windows 的 vblank 时钟，
  Linux/Android 的平台帧回调），动画期间按显示刷新率持续取帧，
  动画结算后自动停止调度；
- 窗口被遮挡（occlusion）时暂停，重新可见时恢复并先重建渲染目标。

动画系统只在有运动值时请求帧；光标闪烁等周期视觉也只在自己的
时间边沿请求下一帧（参见 `docs/caret-lifecycle.md`），没有任何
后台定时器在空转。

## 线程模型

- AppKit、WebKit 与全部 UI 都在主线程；
- 其他线程的工作通过 `Context.requestFrameFromAnyThread`
  （Mac 下走 libdispatch `dispatchMain` 回主线程）唤醒 UI；
- Windows 的 vblank 等待在独立线程，只负责报节拍，帧仍在 UI 线程
  汇总输入后绘制；
- D3D11 设备支持多线程，视频纹理等可在后台准备，呈现回到 UI 线程。

## 与 webview 侧的对比

webview 页面（`src/page*.zig`）的内存主题不同：IPC 有 outbox、
held message 与资源表，JS 侧管理网页自己的堆；而 native UI 没有
跨语言边界，视图的全部临时状态都封闭在单次帧的 arena 里。
