# MacFox 🦊

![Status: Work in Progress](https://img.shields.io/badge/status-work%20in%20progress-orange?style=flat-square)
![Firefox](https://img.shields.io/badge/Firefox-CSS%20Theme-blue?style=flat-square&logo=firefox-browser&logoColor=white)

> [!WARNING]
> **Work in Progress:** This project is actively being worked on. Right now, half of the UI looks themed while the other half still falls back to stock Firefox styling, and things might break or look incomplete as I update the stylesheets. New Firefox updates frequently break custom CSS, so **I advise holding off on updating Firefox immediately** when a new version drops until the theme catches up.

**MacFox** is a custom Firefox CSS theme built on top of the [WhiteSur](https://github.com/vinceliuice/WhiteSur-firefox-theme) theme. The goal is pretty simple: take the solid foundation of WhiteSur and refine it to look even better, feel smoother, and fix the visual bugs and rough edges that pop up in daily use. ✨

## 🐛 Known Bugs & Visual Issues

> [!CAUTION]
> **Heads up — lots of things are still broken or half-themed.** Because MacFox is still catching up to newer Firefox releases, several UI parts either look off or fall back to stock Firefox styling. Help tracking down or fixing these is always welcome!

| Area | What's Wrong | Status |
| :--- | :--- | :---: |
| **Popups & Menus** | Top-right hamburger menu, extension popups, and downloads popup are overly rounded (instead of squared like the rest of the theme) and have off colors. | 🔴 Broken |
| **URL Bar Dropdown** | Results dropdown doesn't match the URL bar visually, and there is a noticeable gap between the URL bar and the dropdown. | 🔴 Broken |
| **Settings & Menus** | `about:preferences` (Settings) and related internal menus don't match the theme's UI. | 🔴 Broken |
| **SVG Icons** | Some custom SVGs appear to get overwritten or ignored by newer Firefox updates. | 🟡 Unsure / Investigating |
| **Windows Taskbar Web Apps** | Moving/pinning a tab to the Windows taskbar to open as a standalone web app causes custom SVGs and theme UI to disappear completely. | 🔴 Broken |
| **Half Stock / Half Themed UI** | Roughly half of the browser renders with MacFox styling while newer Firefox components stay stock. | 🟠 Ongoing |

---

## 💻 Supported Platforms

Based on the window control and OS-specific stylesheets included in the theme, MacFox supports:

* **Linux** (GTK / GNOME / KDE — primary target with full CSD and traffic light support)
* **Windows** (Windows 10 / 11 window controls and title button styling)
* **macOS** (native window integration)

*Tested primarily on standard desktop Firefox releases. Forks like LibreWolf or Floorp may work, though minor layout tweaks might be needed.*

## 📋 Requirements

Before installing, make sure your Firefox setup meets the following:

* **Firefox:** Recent desktop version (v115+ recommended). Consider delaying major Firefox updates, as Mozilla's UI changes can break `userChrome.css` themes.
* **Firefox Theme Setting:** Set to **System theme — auto**, **Light**, or **Dark** under `Add-ons and themes` (`about:addons`) so `colors/light.css` and `colors/dark.css` switch properly. If using Adaptive Tab Bar Colour, allow the extension to manage theme colors.
* **Required `about:config` preferences:**
  * `toolkit.legacyUserProfileCustomizations.stylesheets` → `true`
  * `svg.context-properties.content.enabled` → `true`
  * `layout.css.has-selector.enabled` → `true`
* **Required extension:** [Adaptive Tab Bar Colour](https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/) (ATBC) — a dependency for dynamic Safari-style headerbar tinting.

## 🎨 What's Inside & What's Changed

Since this is an active rework focused on catching up to Firefox updates and fixing regressions, I'm going through the stylesheets piece by piece. Based on the current repository structure, the theme includes:

* **Adaptive Tab Bar Colour Support:** Supports the [Adaptive Tab Bar Colour](https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/) extension so the headerbar and tab bar can match the active website's color.
* **Core Styles (`userChrome.css` & `userContent.css`):** Custom styling for both the browser UI and internal Firefox pages.
* **Modular Tweaks (`MacFox/` & `MacFox/parts/`):** Cleaned-up rules for the tabs bar, vertical tabs, URL bar, popups, panels, and title buttons.
* **Light & Dark Support (`MacFox/colors/`):** Dedicated color palettes for both light and dark modes, plus fixes for inactive windows, private browsing, and dynamic extension themes.
* **Custom Icons & Window Controls (`MacFox/icons/` & `MacFox/titlebuttons/`):** macOS-style traffic light buttons and symbolic SVG icons.

Inside the `MacFox/` directory, there are extra stylesheets you can import or toggle in `userChrome.css` depending on your setup:

* `hide-single-tab.css` — Hides the tab bar when only one tab is open
* `rounded-title-buttons.css` — Adjusts window control button rounding
* `symbolic-tab-icons.css` — Uses monochrome symbolic icons for tabs
* `drag-window-headerbar-buttons.css` — Improves window dragging around headerbar controls
* `hide-window-buttons.css` — Hides the traffic light window buttons
* `matching-autocomplete-width.css` — Matches the URL bar dropdown width to the address bar
* `system-icons.css` — Integrates system-style icons across the UI

## 🛠️ Installation

1. Open Firefox and navigate to `about:config` in the URL bar.
2. Search for and enable the required preferences:
   ```text
   toolkit.legacyUserProfileCustomizations.stylesheets = true
   svg.context-properties.content.enabled = true
   layout.css.has-selector.enabled = true
   ```
3. Go to `about:support`, locate **Profile Folder**, and click **Open Folder** (or **Show in Finder** / **Open Directory** depending on your OS).
4. Create a folder named `chrome` inside your profile directory if it doesn't already exist.
5. Copy `userChrome.css`, `userContent.css`, and the `MacFox` folder into that `chrome` folder so your directory looks like this:
   ```text
   <your-firefox-profile>/
   └── chrome/
       ├── userChrome.css
       ├── userContent.css
       └── MacFox/
   ```
6. Install [Adaptive Tab Bar Colour](https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/) from Firefox Add-ons — it is required for Safari-style dynamic tab bar coloring.
7. Restart Firefox to apply the theme.

## 🙏 Credits

* Massive credit to [vinceliuice](https://github.com/vinceliuice) for creating the original WhiteSur Firefox theme that this project is based on.
* [Claude](https://claude.com/product/claude-code) (Anthropic) — AI contributor for CSS theming, bug fixes, and documentation.

## Acknowledgments

* **Google Gemini** — Architecture & code assistance
* **Bonsai 2.5 (PrismML)** — Local agentic coding & tool execution

*Found a bug or have a suggestion? Feel free to open an issue or submit a pull request.* 🐛
