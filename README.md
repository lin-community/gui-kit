# gui-kit

English | [简体中文](README.zh-CN.md)

Pure-Lin GPUI-Component desktop widget library powered by **`lin-community/gui@0.3.0`** with **macOS Native Crisp** as the default theme (`KitTheme.Default() == KitTheme.MacOsLight()`), alongside full backwards-compatible **`UiSurface` DIP trait** and deterministic headless `SoftwareSurface` RGBA8888 rasterizer (`0 breaking` from `0.1.2`). 100% pure safe Lin (`[pure]`, zero `unsafe`, zero FFI, `wasm32-wasi` 0 warnings).

## Requirements

- Lin `>= 0.22.0-rc.1` (verified on `0.22.0-rc.2`)

## Installation

```toml
[dependencies]
"lin-community/gui-kit" = "0.2.0"
```

## Features

- **macOS Native Crisp Default Theme (`src/gpui_theme.lin`, `src/theme.lin`)**:
  - `KitTheme` wraps `gui.DesignTheme` with `KitTheme.Default()` returning **`MacOsLight()`** (`#F5F5F7` sidebar, `#FFFFFF` canvas, `#007AFF` accent), plus `MacOsDark()`, `AcornForest(dark)`, `LinCyan(dark)`, `EveronObsidian()`, `WithAccent(c)`, traffic-light helpers, and semantic card/button/row/pill helpers.
  - Legacy `ThemeTokens` retains `DefaultThemeTokens(mode)` untouched and adds `MacOsThemeTokens(mode)`.
- **24 GPUI-Component Desktop Widgets (`gui@0.3.0` `Div` / `Scene` / `UniformList` / `FocusTree` / `TextSystem`)**:
  - **Window & Navigation Chrome (`src/gpui_chrome.lin`, `src/gpui_nav.lin`)**: `TitleBar` (macOS `#FF5F57`/`#FEBC2E`/`#28C840` traffic lights + title + toolbar slot), `Toolbar` & `ToolbarButton`, `Sidebar` (grouped sections, rounded-6px active pill, count badges), `SplitPane` (resizable clamped ratio + hairline divider), `Breadcrumb`, `Tabs` (Pill / Underline), `StatusBar`.
  - **Form & Interactive Controls (`src/gpui_controls.lin`, `src/gpui_inputs.lin`)**: `Button` (`Primary`/`Secondary`/`Ghost`/`Danger`, `Sm`/`Md`/`Lg`, disabled/loading), `SegmentedControl`, `TextInput` (SingleLine / Search / Password + selection highlight + caret + `ImeCompositionState` wavy/solid `SceneUnderline`), `Checkbox`, `Switch`, `Slider`, `Badge`, `ProgressBar` (percentage + throughput/ETA + cancel).
  - **High-Density Data & Inspector (`src/gpui_data.lin`, `src/gpui_inspector.lin`)**: `VirtualTable` (built directly on `gui.UniformListState`, sortable `^`/`v`, focused `#007AFF` vs unfocused `#E5E5EA` selection, multi-select checkboxes, **`O(visible)` on 100,000 rows in `126.9 us`**), `TreeView` (depth-capped with keyboard nav), `QuickPreviewDrawer` (metadata pills, text/code + `ScenePolychromeSprite`), `BlockHealthGrid` (Reed-Solomon `Healthy`/`Corrupted`/`Healed`/`Parity`/`Missing` heatmap).
  - **Layered Overlays & Feedback (`src/gpui_overlays.lin`, `src/gpui_feedback.lin`)**: `Modal` / `Modal.Sheet` (`Z_LAYER_MODAL`, 12px radius, backdrop scrim, `ShadowLg`), `Popover`, `ContextMenu` (right-aligned shortcuts e.g. `Cmd+O`, separators, disabled, submenu `>`, `#007AFF` hover pill), `Tooltip`, `Toast` (`Info`/`Success`/`Warning`/`Error`), `EmptyState`, `DropZone` (dashed border + active drag highlight).
- **100% Backwards-Compatible `UiSurface` DIP Layer & Platform Traits**:
  - `src/surface_rect.lin`, `src/surface_cmd.lin`, `src/surface_software.lin`, `src/surface_blit.lin`: `Rect`, `UiSurface`, `DrawCmdBuffer`, deterministic `SoftwareSurface` with SIMD blit.
  - `src/widgets_basic.lin`, `src/widgets_text.lin`, `src/widgets_layout.lin`, `src/widgets_data.lin`, `src/layout.lin`, `src/font_provider.lin`, `src/platform.lin`: all `v0.1.2` widgets, `ImeCompositionState`, `ClipboardBackend`, `WindowBackend`, and `SurfacePresenter` preserved with `0 breaking`.

## Benchmarks

Measured with `lin bench . --opt speed --filter BenchGpuiKit --samples 5 --time 200ms` on `aarch64-macos` (`Lin 0.22.0-rc.2`, 100% pure safe Lin, **`0 unsafe`**):

| Benchmark | Median | Mean | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchGpuiKitVirtualTable100k` | **`126.9 us`** | `128.8 us` | `19.3 KB` | `443` |
| `BenchGpuiKitCompositeFrame` | **`193.0 us`** | `193.7 us` | `79.1 KB` | `929` |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
