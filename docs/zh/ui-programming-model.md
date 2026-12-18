# UI 编程模型

nanoui 的视图是**应用状态的 Zig 函数**。没有控件对象、没有挂载/卸载
生命周期，控件在每一次构建中被声明出来，跨帧状态全部归 `Context` 管。

## 第一个视图

```zig
fn view(s: *Counter, c: *ui.Context) void {
    ui.column(c, .{
        .width = .fill,
        .height = .fill,
        .align_items = .center,
        .justify = .center,
        .gap = 12,
    });
    defer ui.end(c);

    ui.textf(c, .{ .size = 40, .weight = .bold }, "{d}", .{s.n});

    if (ui.button(c, "Increment", .{ .variant = .primary }).clicked) {
        s.n += 1;
    }
}
```

视图通过 `View.init(&state, State.view)` 注册（见 `src/ui/ui.zig` 的
`View`）。`View` 内部只有一个 `*anyopaque` 状态指针和一个 build 函数
指针，comptime 生成的小包装负责把指针还原成具体状态类型。

## 立即模式的语义

- 每个输入事件、窗口 resize、动画推进都会重新执行整个视图函数；
- 交互结果（`clicked`、`hovered`、`pressed` 等）来自**上一帧**记录的
  布局与命中测试，视图里拿到的是"上一帧用户对这个盒子做了什么"；
- 如果交互改了应用状态（框架内部标记 `c.changed`），`frame.run`
  （`src/ui/frame.zig`）会清掉事件边沿并重新构建本帧，最多 3 个 pass，
  然后才布局、绘制——因此点击引发的状态变化在同一帧就上屏；
- 没有关闭的容器会直接 panic：构建结束时检查盒子栈必须只剩根节点，
  错误信息会提示有多少盒子忘了 `end`。

## 三种写 UI 的方式

三种写法最终都调用同一组原语 `Context.open` / `leaf` / `end`，
产出同一棵盒子树。

### 1. 函数式控件（`src/ui/widgets.zig`）

```zig
ui.row(c, .{ .gap = 8, .padding = .xy(12, 16) });
defer ui.end(c);
ui.text(c, "名称", .{ .weight = .semibold });
```

容器类调用负责 `open`，调用方负责 `end`，惯例是紧跟 `defer ui.end(c)`。

### 2. GPUI 风格链式 div（`src/ui/div.zig`）

```zig
const card = ui.div(c).column().p(16).gap(8)
    .bg(th.surface).rounded(12).shadowMd()
    .hover(th.surface_hover);
defer card.end();
if (card.clicked()) s.open = !s.open;
ui.text(c, "Settings", .{ .weight = .semibold });
```

约定顺序：先链式样式方法，再放子节点，最后 `end()`。

### 3. 底层原语

新控件由盒子拼装而成（见 AGENTS.md 的约定）：

```zig
const i = c.open(.{ .direction = .row, .radius = 8, .control = true }, null);
defer c.end();
const it = c.interact(i, .{ .focusable = true });
// 按 it.hovered / it.pressed / it.clicked 调整样式与行为
```

`src/ui/widgets.zig` 里的 `buttonImpl` 就是完整范例：用 `c.animate`
把 hover/press 量做成动画，再把动画值混入背景色与偏移。

## 稳定身份：id 与 key

每个盒子在 `addNode` 时通过 `Context.childId` 得到一个 u64 id：

- 显式传字符串 key 时，对父 id 与 key 做 Wyhash；
- 不传 key 时，用父 id 与"这是第几个孩子"混合生成；
- 也支持传入整数 key。

id 是动画、滚动、焦点、命中测试等所有跨帧状态的索引，因此**列表项
必须保持 id 稳定**（用 `ui.key` 或显式 key），否则数据重排后交互会
错位到错误的行。

交互统一由 `c.interact(index, opts)` 返回 `Interaction`：
`hovered`（含子盒，等价 CSS `:hover` 穿透）、`pressed`、`clicked`、
焦点相关标志等。控件只声明"我可交互、可否聚焦"，判定逻辑全在 Context。

## 虚拟化列表

`src/ui/list.zig` 对应 GPUI 的 `uniform_list`：固定行高，只构建可视区
加上 `overscan`（默认 4 行）范围内的行，十万行的成本等于一屏的成本。

```zig
var rows = ui.list(c, .{ .count = items.len, .row_height = 28 });
while (rows.next()) |i| {
    ui.row(c, .{ .height = .{ .px = 28 }, .align_items = .center });
    defer ui.end(c);
    ui.text(c, items[i].name, .{});
}
rows.end();
```

注意：包含虚拟化列表的滚动帧不能走 `retain.zig` 的整帧平移复用，
必须在新偏移下重新构建。

## 主题与样式

样式是挂在盒子上的普通值结构 `types.Style`（尺寸、padding、gap、
背景、边框、圆角、阴影、透明度、变换、layer 等）。颜色通常取自当前
`Theme`（`c.theme`），控件内部把动画值与主题色做 `mix` 生成最终色。
系统外观切换由 surface 层更新主题并请求新一帧。

## 字符串生命周期（重要约定）

传给控件的字符串要**存活到帧绘制完成**，而绘制发生在视图函数返回
之后。规则（`src/ui/ui.zig` 头部注释）：

- 可以传应用自己持有的内存；
- 可以传帧分配器的内存：`c.alloc()` 或 `c.print("{d}", .{...})`；
- **绝不可以传栈上临时缓冲**。

帧分配器的内存在帧末整体回收，应用侧不需要（也不应该）单独释放。

## 高层组件

`src/kit/` 在基础控件之上提供 nanoui.kit：按钮组、浮层、tab、表单、
子菜单、safe triangle 瞄准预测等。它们遵守同样的规则——盒子拼装、
状态变化置 `c.changed`、行为配测试。
