# gui-kit

English | [简体中文](README.zh-CN.md)

Pure-Lin zero-dependency native desktop composite UI widget library with the cross-layer **`UiSurface` DIP trait**, Lin Cyan Editorial dual themes, and a deterministic headless `SoftwareSurface` RGBA8888 rasterizer. 100% pure safe Lin (zero `unsafe`, zero FFI, zero OS dependency).

## Requirements

- Lin `>= 0.22.0`

## Installation

```toml
[dependencies]
"lin-community/gui-kit" = "0.1.2"
```

## Features

- **`UiSurface` DIP Trait & `SoftwareSurface` (`src/surface.lin`)**:
  - `trait UiSurface`: `Width`, `Height`, `Clear`, `PushClip`, `PopClip`, `FillRect`, `StrokeRect`, `DrawLine`, `DrawText`, `BlitRgba` — intended to be implemented upward by L4 `window`/`wgpu` or `wasm32-none` Canvas2D adapters.
  - Reusable `DrawCmdBuffer` batching (`Reset()` retains capacity across frames).
  - Deterministic headless `SoftwareSurface` with bounded dimensions (`MAX_SURFACE_DIM = 8192`, `MAX_SURFACE_PIXELS = 16777216`), clip stack cap (`MAX_CLIP_DEPTH = 64`), overflow-safe coordinate clamping, exact integer alpha blending (`BlendOver`), built-in `.rodata` 5×7 printable ASCII bitmap font, opaque glyph & row fill fast paths, and `FramebufferHash64()` (FNV-1a).
- **Theme Tokens (`src/theme.lin`)**:
  - Target-independent RGBA8888 `Color` helpers (`Rgba`, `Rgb`, `BlendOver`, etc.).
  - Lin Cyan Editorial **Dark / Light** theme tokens unified with `loom-ui` (`#22d3ee` dark / `#0891b2` light).
- **Layout & Input State (`src/layout.lin`)**:
  - `LayoutHStack`, `LayoutVStack`, `LayoutGrid`, `Edges`, `FlexItem`.
  - Unified `InputEvent` and `UiState` (hover/active/focused state, `Tab`/`Shift+Tab` focus ring traversal, scroll clamping, dirty-rect union).
- **16 Composite Desktop Widget Classes**:
  - **Basic (`src/widgets_basic.lin`)**: `Button`, `ToggleSwitch`, `Checkbox`, `RadioGroup`, `TextInput` (bounded `MAX_INPUT_LEN = 4096`, cursor/selection/password mask), `TextArea` (viewport-clipped with line numbers), `Select`, `Slider`, `ProgressBar`, `Badge`, `Label`.
  - **Layout & Overlays (`src/widgets_layout.lin`)**: `Tabs` (closable), `SplitPane` (min-size clamping), `DockPanel` (collapsible regions), `MenuBar`, `ContextMenu`, `ToolBar`, `StatusBar`, `Modal`/`Dialog`, bounded `ToastQueue` (`MAX_TOASTS = 16`, TTL eviction).
  - **Data & Media (`src/widgets_data.lin`)**: `VirtualList` (`O(visible)` windowing for 100k+ rows), `DataTable` (windowed, sortable columns, row selection, empty state), `TreeView` (hard depth cap `HARD_TREE_MAX_DEPTH = 64`), `CanvasViewport` (`BlitRgba`), `TimelineScrubber` (multi-track playhead & zoom clamp).
- **Font Provider & Platform DIP Layer (`src/font_provider.lin`, `src/platform.lin`)**:
  - `trait FontProvider` & `trait GlyphRasterizer` with built-in `BitmapFont5x7` fallback, strict `DecodeUtf8At` (ASCII / CJK / emoji / invalid byte safe), anti-aliased alpha coverage rendering (`DrawTextWithFont` via `SoftwareSurface.BlendGlyphPixel`), `MeasureTextWithFont`, `WrapTextWithFont`, and OOM glyph caps (`MAX_GLYPH_DIM = 512`, `MAX_GLYPH_PIXELS = 262144`).
  - `ImeCompositionState` (UTF-8-boundary-aligned preedit text, cursor/selection, `Commit`/`Cancel`/`ApplyToInput`, `MAX_IME_PREEDIT_BYTES = 1024`).
  - `trait ClipboardBackend` (`MemoryClipboard`), `trait WindowBackend` (`MockWindowBackend` with event queue, resize/DPI clamping, focus & cursor shapes), and `trait SurfacePresenter` (`MockSurfacePresenter` with dirty-rect partial commit clamping & FNV-1a hash tracking).

## Benchmarks

Measured with `lin bench . --opt speed --samples 5 --time 200ms` on `aarch64-macos` (`Lin 0.22.0-rc.1`, 100% pure safe Lin, **`0 unsafe`**, **all 4 benchmarks `0 B / 0 allocs/op`**):

| Benchmark | Baseline (`0.1.1`) | Optimized (`0.1.2`) | Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchVirtualList100kRender` | `417.1 us` | **`131.8 us`** | **`3.16×`** | - | `0 B` | `0` |
| `BenchSoftwareRaster720pDashboard` | `983.9 us` | **`505.3 us`** | **`1.95×`** | **`6.80 GB/s`** | `0 B` | `0` |
| `BenchBlitRgba720pFrame` | `1.0 ms` | **`592.9 us`** | **`1.69×`** | **`5.79 GB/s`** | `0 B` | `0` |
| `BenchLayout1000Nodes` | `16.4 us` | **`11.4 us`** | **`1.44×`** | - | `0 B` | `0` |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
