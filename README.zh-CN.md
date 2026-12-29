# gui-kit

[English](README.md) | 简体中文

纯 Lin 零依赖原生桌面复合 UI 组件库，定义跨层依赖倒置 **`UiSurface` Trait**，内置 Lin Cyan Editorial 亮/暗双主题 Token 与确定性无头 `SoftwareSurface` RGBA8888 软件光栅后端。100% 纯安全 Lin（零 `unsafe`、零 FFI、零 OS 依赖）。

## 环境要求

- Lin `>= 0.22.0`

## 安装

```toml
[dependencies]
"lin-community/gui-kit" = "0.1.2"
```

## 核心能力

- **`UiSurface` DIP Trait 与无头 `SoftwareSurface`（`src/surface.lin`）**：
  - `trait UiSurface`：`Width`/`Height`/`Clear`/`PushClip`/`PopClip`/`FillRect`/`StrokeRect`/`DrawLine`/`DrawText`/`BlitRgba`，供 L4 `window`/`wgpu` 或 `wasm32-none` Canvas2D 向上实现，杜绝 L2→L4 反向倒挂。
  - 可复用 `DrawCmdBuffer` 命令批处理缓冲（`Reset()` 保留容量跨帧复用）。
  - 确定性 `SoftwareSurface`：硬尺寸/像素防炸弹上限（`MAX_SURFACE_DIM = 8192`、`MAX_SURFACE_PIXELS = 16777216`）、裁剪栈上限（`MAX_CLIP_DEPTH = 64`）、无溢出坐标夹紧、精确整数 `BlendOver` Alpha 混合、内置 `.rodata` 5×7 ASCII 位图字模、不透明矩形与整字模快路径及 `FramebufferHash64()`（FNV-1a）。
- **主题 Token（`src/theme.lin`）**：
  - 与 `loom-ui` 统一的 Lin Cyan Editorial 亮/暗双主题色板（`#22d3ee` / `#0891b2`）及端序无关 `RGBA8888` 辅助函数。
- **布局与交互状态（`src/layout.lin`）**：
  - `LayoutHStack`/`LayoutVStack`/`LayoutGrid`、统一 `InputEvent`、`UiState`（hover/active/focused、`Tab`/`Shift+Tab` 焦点环遍历、滚动夹紧与脏矩形合并）。
- **16 类桌面复合控件**：
  - **基础控件（`src/widgets_basic.lin`）**：`Button`、`ToggleSwitch`/`Checkbox`/`RadioGroup`、`TextInput`（`MAX_INPUT_LEN = 4096` 硬上限/光标/选区/密码遮罩）、`TextArea`、`Select`、`Slider`/`ProgressBar`、`Badge`/`Label`。
  - **布局与浮层（`src/widgets_layout.lin`）**：`Tabs`、`SplitPane`、`DockPanel`、`MenuBar`/`ContextMenu`、`ToolBar`/`StatusBar`、`Modal`/`Dialog`、有界 `ToastQueue`（`MAX_TOASTS = 16` + TTL 淘汰）。
  - **重型数据与媒体（`src/widgets_data.lin`）**：`VirtualList`（`O(visible)` 窗口化渲染 10 万+ 项）、`DataTable`、`TreeView`（硬深度上限 `HARD_TREE_MAX_DEPTH = 64`）、`CanvasViewport`（`BlitRgba`）、`TimelineScrubber`（多轨播放头与缩放夹紧）。
- **字体抽象与平台 DIP 层（`src/font_provider.lin`、`src/platform.lin`）**：
  - `trait FontProvider` 与 `trait GlyphRasterizer`（内置 `BitmapFont5x7` 回退，严格 `DecodeUtf8At` 支持 ASCII/CJK/emoji 并拦截非法序列，8 位覆盖率抗锯齿 `DrawTextWithFont`、`MeasureTextWithFont`、`WrapTextWithFont` 及字形防 OOM 上限 `MAX_GLYPH_DIM = 512` / `MAX_GLYPH_PIXELS = 262144`）。
  - `ImeCompositionState`（UTF-8 边界对齐 preedit 文本/光标/选区、`Commit`/`Cancel`/`ApplyToInput`）。
  - `trait ClipboardBackend`（`MemoryClipboard`）、`trait WindowBackend`（`MockWindowBackend` 事件泵、缩放/DPI 夹紧、焦点与光标形状）与 `trait SurfacePresenter`（`MockSurfacePresenter` 脏矩形局部提交校验与 FNV-1a 哈希追踪）。

## 基准测试

实测环境：`aarch64-macos`、`Lin 0.22.0-rc.1`、`lin bench . --opt speed --samples 5 --time 200ms`（100% 纯安全 Lin、**`0 unsafe`**，全部 4 项 **`0 B / 0 allocs/op`**）：

| 基准项 | 基线 (`0.1.1`) | 优化后 (`0.1.2`) | 加速比 | 吞吐率 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchVirtualList100kRender` | `417.1 us` | **`131.8 us`** | **`3.16×`** | - | `0 B` | `0` |
| `BenchSoftwareRaster720pDashboard` | `983.9 us` | **`505.3 us`** | **`1.95×`** | **`6.80 GB/s`** | `0 B` | `0` |
| `BenchBlitRgba720pFrame` | `1.0 ms` | **`592.9 us`** | **`1.69×`** | **`5.79 GB/s`** | `0 B` | `0` |
| `BenchLayout1000Nodes` | `16.4 us` | **`11.4 us`** | **`1.44×`** | - | `0 B` | `0` |

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
