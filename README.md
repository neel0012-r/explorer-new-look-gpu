# Explorer New Look + GPU View

[![Windhawk Mod](https://img.shields.io/badge/Windhawk-explorer--new--look--gpu-a78bfa?style=flat-square&logo=windows&logoColor=white&labelColor=0d1117)](https://windhawk.net/)
[![Version](https://img.shields.io/badge/Version-2.3.1--merged-38bdf8?style=flat-square&labelColor=0d1117)](explorer-new-look-gpu.wh.cpp)
[![Architecture](https://img.shields.io/badge/Arch-x86--64-34d399?style=flat-square&labelColor=0d1117)](explorer-new-look-gpu.wh.cpp)
[![License](https://img.shields.io/badge/License-GPL--2.0-f59e0b?style=flat-square&labelColor=0d1117)](LICENSE)

Combines **Explorer New Look** (`v1.2.0` by DanRotaru) and **GPU-accelerated explorer.exe list and grid views** (`v1.2.3` by DarkionAvey) into a single, deeply integrated, conflict-free Windhawk mod.

> **Important:** Disable the standalone `explorer-new-look` and `gpu-accelerated-explorer-view` mods before enabling this combined mod so they do not conflict.

## What's Integrated

- **Explorer New Look chrome & themes:** Mica, Mica Alt, Acrylic, 20 built-in themes (AMOLED, Onyx, Slate, Darken, Ocean, Sunset, Midnight, Mocha, Orange, etc.), sidebar, Home page, XAML header, rounded tabs, rounded content panel, custom status bar (folder size, git branch popover, view buttons, split view, terminal), custom context menu, folder size column, file-in-use dialog, single window, default folder, and Settings window.
- **GPU-accelerated file list & grid views:** Hardware-accelerated DirectComposition / Direct2D rendering, animated hover & selection highlights, filename-only selection, zebra stripes, smooth scrolling, expandable inline folders in Details view, Miller Columns in List view, detailed tooltips, middle ellipsis, list thumbnails, right-button drag, touch gestures, and XML theming (`gpuThemeXml`).
- **Conflict-free integration:**
  - Native **GPU/Native view toggle button** integrated inside Explorer New Look's status bar (**Ctrl + Alt + F9** also works).
  - Exact panel color/translucency with subpixel-antialiased corner cutout (`D2D1_PRIMITIVE_BLEND_COPY`).
  - Automatically syncs dark/light mode, panel color, accent/selection color, drive bar color, and font family.
  - Yields cleanly to Explorer New Look's **Home page** and follows its active **Split View** pane.

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. Disable standalone `explorer-new-look` and `gpu-accelerated-explorer-view` if installed.
3. Click **Create a new mod**, paste the contents of [`explorer-new-look-gpu.wh.cpp`](explorer-new-look-gpu.wh.cpp), and click **Compile mod**.

## Credits & License

- **Explorer New Look** by [DanRotaru](https://github.com/DanRotaru) (MIT License)
- **GPU-accelerated explorer.exe list and grid views** by [DarkionAvey](https://github.com/DarkionAvey) (GPL-2.0 License)
- Combined mod licensed under **GPL-2.0** — see [LICENSE](LICENSE) for details.
