# gui-kit

[English](README.md) | 简体中文

基于 **`lin-community/gui@0.3.0`** 构建的纯 Lin GPUI-Component 原生桌面组件库，默认内置 **macOS Native Crisp** 主题（`KitTheme.Default() == KitTheme.MacOsLight()`），同时完整保留 **`UiSurface` 依赖倒置 Trait** 与确定性无头 `SoftwareSurface` 光栅后端（相对 `0.1.2` 零破坏性变更 `0 breaking`）。100% 纯安全 Lin（`[pure]`、零 `unsafe`、零 FFI、`wasm32-wasi` 0 警告）。

## 环境要求

- Lin `>= 0.22.0-rc.1`（已在 `0.22.0-rc.2` 完整验证）

## 安装

```toml
[dependencies]
"lin-community/gui-kit" = "0.2.0"
```

## 核心能力

- **macOS Native Crisp 默认主题（`src/gpui_theme.lin`、`src/theme.lin`）**：
  - `KitTheme` 封装 `gui.DesignTheme`，`KitTheme.Default()` 默认返回 **`MacOsLight()`**（`#F5F5F7` 侧栏、`#FFFFFF` 主画布、`#007AFF` 强调色），内置 `MacOsDark()`、`AcornForest(dark)`、`LinCyan(dark)`、`EveronObsidian()`、`WithAccent(c)`、交通灯色值及语义化卡片/按钮/行/徽章辅助方法。
  - 兼容层保留 `DefaultThemeTokens(mode)` 不变，并新增 `MacOsThemeTokens(mode)`。
- **24 个 GPUI-Component 桌面组件（基于 `gui@0.3.0` `Div` / `Scene` / `UniformList` / `FocusTree` / `TextSystem`）**：
  - **窗口与导航框架（`src/gpui_chrome.lin`、`src/gpui_nav.lin`）**：`TitleBar`（macOS `#FF5F57`/`#FEBC2E`/`#28C840` 三色交通灯 + 标题 + 工具栏槽位）、`Toolbar` & `ToolbarButton`、`Sidebar`（分组、圆角 6px 选中胶囊、计数徽章）、`SplitPane`（可拖拽夹紧比例 + 1px 细分割线）、`Breadcrumb`、`Tabs`（胶囊/下划线双模式）、`StatusBar`。
  - **表单与交互控件（`src/gpui_controls.lin`、`src/gpui_inputs.lin`）**：`Button`（`Primary`/`Secondary`/`Ghost`/`Danger`、`Sm`/`Md`/`Lg`、禁用/加载态）、`SegmentedControl`、`TextInput`（单行/搜索/密码 + 选区高亮 + 光标 + `ImeCompositionState` 波浪/实线 `SceneUnderline`）、`Checkbox`、`Switch`、`Slider`、`Badge`、`ProgressBar`（进度百分比 + 吞吐/ETA + 取消按钮）。
  - **高密度数据与检查器（`src/gpui_data.lin`、`src/gpui_inspector.lin`）**：`VirtualTable`（直连 `gui.UniformListState`、列排序 `^`/`v`、聚焦 `#007AFF` / 失焦 `#E5E5EA` 选中态、多选复选框、**10 万行 `O(visible)` 渲染仅 `126.9 us`**）、`TreeView`（深度上限 + 键盘导航）、`QuickPreviewDrawer`（元数据标签、文本/代码 + `ScenePolychromeSprite` 图像预览）、`BlockHealthGrid`（Reed-Solomon `Healthy`/`Corrupted`/`Healed`/`Parity`/`Missing` 块健康热力图）。
  - **分层浮层与反馈（`src/gpui_overlays.lin`、`src/gpui_feedback.lin`）**：`Modal` / `Modal.Sheet`（`Z_LAYER_MODAL`、12px 圆角、遮罩层、`ShadowLg`）、`Popover`、`ContextMenu`（右对齐快捷键如 `Cmd+O`、分隔线、禁用项、子菜单 `>`、`#007AFF` 悬浮高亮）、`Tooltip`、`Toast`（`Info`/`Success`/`Warning`/`Error`）、`EmptyState`、`DropZone`（虚线边框与拖拽高亮）。
- **100% 向后兼容 `UiSurface` DIP 与平台 Trait 层**：
  - `src/surface_rect.lin`、`src/surface_cmd.lin`、`src/surface_software.lin`、`src/surface_blit.lin`、`src/widgets_*.lin`、`src/layout.lin`、`src/font_provider.lin`、`src/platform.lin` 保持全部 `v0.1.2` 公开 API 零破坏兼容。

## 基准测试

实测环境：`aarch64-macos`、`Lin 0.22.0-rc.2`、`lin bench . --opt speed --filter BenchGpuiKit --samples 5 --time 200ms`（100% 纯安全 Lin、**`0 unsafe`**）：

| 基准项 | 中位数 | 均值 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchGpuiKitVirtualTable100k` | **`126.9 us`** | `128.8 us` | `19.3 KB` | `443` |
| `BenchGpuiKitCompositeFrame` | **`193.0 us`** | `193.7 us` | `79.1 KB` | `929` |

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
