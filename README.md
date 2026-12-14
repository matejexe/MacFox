# MacFox 🦊

![Status: Work in Progress](https://img.shields.io/badge/status-work%20in%20progress-orange?style=flat-square)
![Firefox](https://img.shields.io/badge/Firefox-CSS%20Theme-blue?style=flat-square&logo=firefox-browser&logoColor=white)

> [!WARNING]
> **Work in Progress:** This project is actively being worked on. Things might break, shift around, or look incomplete as I continue to tweak and update the stylesheets.

**MacFox** is a custom Firefox CSS theme built on top of the [WhiteSur](https://github.com/vinceliuice/WhiteSur-firefox-theme) theme. The goal is pretty simple: take the solid foundation of WhiteSur and refine it to look even better, feel smoother, and fix the visual bugs and rough edges that pop up in daily use. ✨

---

## 🎨 What's Inside & What's Changed

Since this is an active rework, I'm going through the stylesheets piece by piece. Based on the current repository structure, the theme includes:

- **Core Styles (`userChrome.css` & `userContent.css`):** Custom styling for both the browser UI and internal Firefox pages.
- **Modular Tweaks (`WhiteSur/` & `WhiteSur/parts/`):** Cleaned-up rules for the tabs bar, vertical tabs, URL bar, popups, panels, and title buttons.
- **Light & Dark Support (`WhiteSur/colors/`):** Dedicated color palettes for both light and dark modes, plus fixes for inactive windows and private browsing.
- **Custom Icons & Window Controls (`WhiteSur/icons/` & `WhiteSur/titlebuttons/`):** macOS-style traffic light buttons and symbolic SVG icons.

<details>
<summary><b>🧩 Optional Add-on Stylesheets (Click to expand)</b></summary>

Inside the `WhiteSur/` directory, there are extra stylesheets you can toggle depending on your setup:
- `hide-single-tab.css`
- `rounded-title-buttons.css`
- `symbolic-tab-icons.css`
- `drag-window-headerbar-buttons.css`
- `hide-window-buttons.css`
- `matching-autocomplete-width.css`
- `system-icons.css`

</details>

---

## 🛠️ Installation

1. Open Firefox and navigate to `about:config` in the URL bar.
2. Search for the following preference and set it to **`true`**:
   ```text
   toolkit.legacyUserProfileCustomizations.stylesheets
   ```
3. Go to `about:support`, locate **Profile Folder**, and click **Open Folder** (or **Show in Finder** / **Open Directory** depending on your OS).
4. Create a folder named `chrome` inside your profile directory if it doesn't already exist.
5. Copy `userChrome.css`, `userContent.css`, and the `WhiteSur` folder into that `chrome` folder so your directory looks like this:
   ```text
   <your-firefox-profile>/
   └── chrome/
       ├── userChrome.css
       ├── userContent.css
       └── WhiteSur/
   ```
6. Restart Firefox to apply the theme.

---

## 🙏 Credits

- Massive credit to [vinceliuice](https://github.com/vinceliuice) for creating the original WhiteSur Firefox theme that this project is based on.

---

*Found a bug or have a suggestion? Feel free to open an issue or submit a pull request.* 🐛