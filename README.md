<p align="center">
  <img src="./assets/cover.jpg" width="100%" alt="Sketch Classic Mode" />
</p>

<p align="center">
  Restore classic Sketch shortcut behaviors (sibling paste <code>⌘V</code>, strict arrange <code>⌘[</code>, Pin-safe align <code>⌃⌘↑</code>…) for Sketch v2025.1 and later.
</p>

<p align="center">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

---

## Overview

| Module | Shortcuts | Behavior |
| :--- | :--- | :--- |
| **Classic Paste** | `⌘V` · `⇧⌘V` | `⌘V` pastes as a sibling above the selected layer, and `⇧⌘V` pastes inside the container. Classic Paste never jumps your canvas viewport away (whereas newer Sketch versions may suddenly jump the viewport elsewhere when pasting). |
| **Classic Arrange** | `⌘[` · `⌘]` | Moves layers strictly one step at a time in Layer List order, without skipping any transparent, hidden, or non-overlapping layers (whereas newer Sketch versions skip layers during step-by-step reordering). |
| **Classic Align** | `⌃⌘←` `⌃⌘→` `⌃⌘↑` `⌃⌘↓` `⌃⌘H` `⌃⌘V` | Aligns layer coordinates without altering Pin constraints (whereas newer Sketch versions silently change a layer's Pin constraints when aligning); intuitively adds chord shortcuts: press `⌃⌘←→` together to center horizontally, and `⌃⌘↑↓` together to center vertically. |

All modules are **enabled by default** and can be toggled independently under **`Plugins → Classic Mode`** to restore native Sketch shortcuts at any time.

<p align="center">
  <img src="./assets/description-plugin-enable.png" width="680" alt="Classic Mode plugin menu toggles" />
</p>

---

## Modules

### Classic Paste
* **`⌘V` Paste**: Pastes as a sibling directly above the currently selected layer (including Sections, Frames, Graphics, and Groups). When a top-level container on the Page is selected, pastes inside it, consistent with Sketch v100 behavior.
* **`⇧⌘V` Paste Inside**: Pastes at the top inside the selected container (Section / Frame / Graphic / Group).
* **Viewport-aware placement**: When the copied source coordinates fall within the visible viewport, pastes at the original coordinates; if the carried source coordinates would fall outside the current viewport, pastes at the center of the current viewport instead — rather than forcing the original coordinates and automatically jumping your canvas viewport to disrupt your workflow like newer Sketch versions do.
* **Text field compatibility**: Automatically preserves native system paste while editing text layers, renaming layers, or entering values in the Inspector.
* **Cross-version conversion**: When copying a Section, Frame, or Graphic from Sketch 2025.1+ and pasting into an earlier version, automatically converts the outermost container into an Artboard (solid fills become the Artboard background color, while image fills, borders, or corner radius are preserved via a bottom Background layer); nested inner Frames are converted to Groups with a Background layer automatically added (set as a Mask when Clip Content is enabled).

### Classic Arrange
* **`⌘]` Bring Forward**: Moves the layer up by 1 position (`index + 1`) in its parent's Layer List.
* **`⌘[` Send Backward**: Moves the layer down by 1 position (`index - 1`) in its parent's Layer List.
* Strictly follows Layer List order without jumping across layers based on visual overlap or visibility like newer Sketch versions do; supports multi-layer selections while preserving their original relative order.

### Classic Align
* **Edge alignment**: `⌃⌘←` Left · `⌃⌘→` Right · `⌃⌘↑` Top · `⌃⌘↓` Bottom
* **Center alignment**: `⌃⌘H` or `⌃⌘←→` Horizontally · `⌃⌘V` or `⌃⌘↑↓` Vertically
* **Pin preservation**: Aligning via shortcuts adjusts position coordinates only and does not silently alter a layer's existing Pin constraints like newer Sketch versions do.

---

## Installation

1. Download the latest `ClassicMode.sketchplugin.zip` from [**Releases**](../../releases/latest).
2. Unzip and double-click **`ClassicMode.sketchplugin`** to install.
3. Restart Sketch (or reopen a document) to activate.

> **Requirements**: Shortcut modules apply to **Sketch 2025.1 and later**; on earlier versions (such as v100), only cross-version paste compatibility conversion is active without altering native shortcuts.
> **Localization**: Menu titles and notifications automatically follow Sketch's active UI language (English / 简体中文).

---

## Project Structure

Each module is maintained as an independent file for clarity and extensibility:

```text
ClassicMode.sketchplugin/Contents/Sketch/
├── manifest.json     # Menu structure & lifecycle definitions
├── main.js           # Version guard & module dispatcher
├── shortcuts.js      # Shortcut management & menu localization sync
├── i18n.js           # Locale loader (follows Sketch UI language)
├── locales/          # Translation files (en.json, zh-Hans.json, ...)
├── paste.js          # Classic Paste module
├── paste-legacy.js   # Cross-version paste compatibility for earlier Sketch
├── arrange.js        # Classic Arrange module
└── align.js          # Classic Align module
```

To contribute a translation, duplicate `locales/en.json`, translate the entries, and open a Pull Request.

---

## Changelog

### v1.0.1
* Added cross-version paste compatibility: pasting a Section, Frame, or Graphic from Sketch 2025.1+ into earlier versions automatically converts it into an Artboard while preserving background styles, corner radius, and nested clipping masks.

### v1.0.0
* Initial release with Classic Paste, Classic Arrange, Classic Align, and automatic English / Simplified Chinese localization.

---

## License

MIT © **ToolPal**

---

<sub>Classic Mode is an independent third-party plugin and is not affiliated with, endorsed by, or sponsored by Sketch B.V. Sketch is a trademark of Sketch B.V.</sub>
