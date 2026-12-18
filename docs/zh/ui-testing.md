# 测试与无头校验

nanoui 的硬规则是**绝不在开发者屏幕上弹窗、绝不驱动真实输入设备**。
native UI 的全部验证都在离屏环境完成，且与真实窗口共用同一套帧管线。

## Tester：无窗口视图测试

`src/ui/tester.zig` 是核心测试设施：

- 内部跑真实的 `frame.run`，与窗口唯一的区别是输出到离屏缓冲而非
  窗口：Mac 上用 Metal 离屏渲染，portable 路径用 CPU 渲染器；
- 在进程内模拟输入（点击、输入文本、按键、滚轮、时间推进），
  不触碰系统鼠标键盘；
- 可渲染成 PNG 快照做断言；
- 自带测试专用剪贴板，不读写系统剪贴板，也不碰应用默认配置与
  临时目录之外的文件。

典型用法（`tester.zig` 头部示例）：

```zig
var t: ui.Tester = undefined;
try t.init(gpa, .init(&state, State.view), .{});
defer t.deinit();
try t.clickText("Increment");
try std.testing.expect(t.hasText("1"));
```

`tester_script.zig` / `tester_shared.zig` 提供可复用的测试动词
（verbs），Tester 与无头 app 脚本共享同一套动词语义。

## 测试分层

`src/ui/` 下有六十余个 `tests_*.zig`，大致分为：

- **控件行为**：`tests.zig`（widget 行为主集）、`tests_menu.zig`、
  `tests_dock.zig`、`tests_scroll_*.zig`、`tests_tooltip_parity.zig` 等，
  约定每个新控件行为都在这里落测试；
- **文本**：`tests_text_*.zig`、`tests_textedit.zig`、
  `tests_textfield_parity.zig`、`tests_wrap.zig`、`tests_keymap.zig`
  （系统/Emacs/Vim 键位），自研 TrueType 的测试在 `ui/tt/tests.zig`；
- **渲染 parity**：`tests_paint_parity.zig`、`tests_raster.zig`、
  `tests_raster_groups.zig`、`tests_opengl.zig`（无窗口 EGL 上下文里
  对比 GL 与 CPU 输出）、`tests_shader_sync.zig`，保证五个后端
  对同一批 instance 画出同样的像素；
- **动画与运动**：`tests_motion.zig`、`tests_motion_more.zig`、
  `tests_effects.zig`、`motion/tests_reduced_motion.zig`、
  `tests_settle.zig`；
- **可访问性**：`tests_a11y*.zig`、`tests_access*.zig`；
- **平台专项**：`tests_d3d11*.zig`、`tests_dwrite.zig`、
  `tests_hdr_surface.zig`、`tests_image_orientation.zig` 等。

`ui.zig` 底部的 `test` 块把这些模块汇入统一测试入口。

## 无头应用校验

真实 app 通过 `src/dev.zig` 实现的 `--nanoui-*` 标志校验，窗口保持
隐藏：

```sh
# 脚本驱动后截图：点击 Tasks、输入 Hi、回车，输出 PNG
zig-out/bin/gallery \
  --nanoui-snapshot=/tmp/g.png \
  --nanoui-script="click:Tasks;type:Hi;key:enter"

# webview 页面内执行 JS，完成后自行关窗
zig-out/bin/hello \
  --nanoui-eval='nanoui.call("Greeter.greet","Ada").then(v=>{nanoui.log(v);nanoui.window.close()})'

# 等待异步工作 settle 后再截图
zig-out/bin/gallery --nanoui-snapshot=/tmp/g.png --nanoui-wait
```

移动端同理：iOS 在无头启动的模拟器中跑（`tools/ios/sim.sh`），
Android 在无窗口模拟器中跑（`tools/android/emulator.sh`），
通过 `adb shell input` 与 `adb exec-out screencap` 驱动和取证。

## 平台测试矩阵

- **Mac**：`zig build test`，Metal + CoreText 离屏；
  `zig build test -Dportable=true` 强制自研文字 + CPU 渲染路径；
- **Linux**：交叉构建 test-bin 后在容器
  （`tools/linux.Dockerfile`，GTK + Xvfb）内运行；
- **Windows**：Wine 测试镜像（`tools/*.Dockerfile`）；
- **iOS**：模拟器无头构建运行；
- **Android**：测试二进制推到设备 `/data/local/tmp` 执行，
  构建工具自身另有 `zig build test-tools`。

## 性能把关：hillclimb

性能改动不靠感觉，靠 `hillclimb/` 的无头爬坡基准：改动前后各跑一次
并标注 label，与 mygo 和历史记录对比，只有真正"爬坡"的改动才保留。

约定：**绝不为速度牺牲正确性**。每个快速路径都要有证明它与慢速路径
等价的测试，例如 ASCII 专用 shaper（`shaper.zig`）对通用排版路径的
一致性测试。帧自身还带 `FrameStats`（build/layout/paint 毫秒、
节点与 instance 数、pass 数）与 `frame_log.zig` 帧日志，供定位
回归使用。

## 600 行红线

包括文档在内，每个文件不得超过 600 行，由 `zig build lines`
（`tools/lines.zig`）强制检查；超限就按职责拆文件（控件集、后端
关注点、布局 pass 等），唯一例外是 `third_party/licenses/` 中
原样保留的上游许可证文本。
