# MacFox 🦊

<p align="center">
  A macOS-inspired CSS theme for Firefox's browser UI — traffic-light window controls, a unified rounded URL bar and dropdown, smooth Adaptive Tab Bar Colour transitions, and matching light/dark styling. Built on <a href="https://github.com/vinceliuice/WhiteSur-firefox-theme">WhiteSur</a> and refined for daily use.
</p>

<p align="center">
  <img src="assets/preview.png" alt="MacFox theme preview" width="820">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Linux%20%7C%20Windows%20%7C%20macOS-0071e3?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/Firefox-115%2B-FF7139?style=flat-square&logo=firefox-browser&logoColor=white" alt="Firefox">
  <img src="https://img.shields.io/badge/based%20on-WhiteSur-8957e5?style=flat-square" alt="Based on WhiteSur">
</p>

> [!IMPORTANT]
> MacFox is under active development, and Firefox UI updates can break `userChrome.css` themes. Pause automatic Firefox updates when convenient, and check that **Adaptive Tab Bar Colour** is installed — it is required for the Safari-style adaptive headerbar tint.

> [!CAUTION]
> **Light mode still needs a lot of work and is buggy.** Use dark mode for now.

## Quick Start

1. **Flip the required prefs.** Open `about:config` and set each of these to `true`:
   ```text
   toolkit.legacyUserProfileCustomizations.stylesheets
   svg.context-properties.content.enabled
   layout.css.has-selector.enabled
   ```
2. **Copy the theme into your profile.** In Firefox open `about:support` → **Profile Folder** → **Open Folder**, create a `chrome` folder if needed, then copy `userChrome.css`, `userContent.css`, and the `MacFox/` folder into it:
   ```text
   <firefox-profile>/
   └── chrome/
       ├── userChrome.css
       ├── userContent.css
       └── MacFox/
   ```
3. **Install [Adaptive Tab Bar Colour](https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/)**, then restart Firefox.

## Requirements & Compatibility

| Item | Requirement |
| --- | --- |
| **Firefox** | Recent desktop release (115+ recommended) |
| **Platforms** | Linux (primary), Windows 10/11, macOS |
| **Theme setting** | Set Firefox to **Dark** (recommended) in `about:addons`; let ATBC manage dynamic colours. Light mode is experimental and buggy |
| **Extension** | [Adaptive Tab Bar Colour](https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/) — required |
| **Firefox forks** | LibreWolf or Floorp may work, but minor layout tweaks may be needed |

## What's Included

- **Adaptive colours** — headerbar, toolbar, tabs, URL bar, and popouts follow ATBC theme variables with 300 ms transitions.
- **Core stylesheets** — `userChrome.css` (browser UI) and `userContent.css` (internal pages), built from modular parts under `MacFox/parts/`.
- **Light & dark palettes** — dedicated `MacFox/colors/light.css` and `dark.css`, plus inactive-window, private-window, and increased-contrast handling.
- **macOS window controls & icons** — traffic-light title buttons in `MacFox/titlebuttons/` and symbolic SVG icons in `MacFox/icons/`.
- **URL bar & panels** — joined open URL bar and dropdown surface, adaptive popouts, panel and download styling, vertical tabs, findbar, scrollbars.

### Optional Tweaks

These stylesheets live in `MacFox/` and are not imported by default. Add the matching line to your `userChrome.css` to enable one:

| File | Effect |
| --- | --- |
| `MacFox/hide-single-tab.css` | Hides the tab bar when only one tab is open |
| `MacFox/rounded-title-buttons.css` | Rounds the window control buttons |
| `MacFox/symbolic-tab-icons.css` | Renders monochrome symbolic tab icons |
| `MacFox/drag-window-headerbar-buttons.css` | Enables window dragging from headerbar controls |
| `MacFox/hide-window-buttons.css` | Hides the window buttons when maximized |
| `MacFox/matching-autocomplete-width.css` | Matches URL bar dropdown width to the address bar |
| `MacFox/system-icons.css` | Applies system-style icon colours across the UI |

```css
/* Example: add to the top of userChrome.css */
@import "MacFox/hide-single-tab.css";
```

<details>
<summary><strong>Troubleshooting</strong></summary>

- **Theme not applied:** confirm `toolkit.legacyUserProfileCustomizations.stylesheets` is `true`, the folder is named exactly `chrome` inside the profile folder, and Firefox was fully restarted.
- **Colours don't follow light/dark:** check the Firefox theme setting in `about:addons`, and make sure ATBC is installed and allowed to manage theme colours.
- **Layout breaks after a Firefox update:** wait for a theme update or test with optional tweaks disabled, since Firefox UI changes can affect `userChrome.css`.
- **Strange toolbar or popup rendering:** disable optional tweaks first, then re-enable them one at a time.

</details>

## Credits & Acknowledgements

- [vinceliuice](https://github.com/vinceliuice) — creator of the original [WhiteSur Firefox theme](https://github.com/vinceliuice/WhiteSur-firefox-theme) that MacFox builds on.
- **Claude** (Anthropic) — AI contributor for CSS theming, bug fixes, and documentation.
- **Google Gemini** (Google) — AI contributor for planning and architecture.
- **Ternary Bonsai 2.5** (PrismML) — AI contributor for coding.
