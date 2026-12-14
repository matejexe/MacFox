# MacFox 🦊

> \[!WARNING\]
> **Work in Progress:** This project is actively being worked on. Since I haven't changed a huge amount of the underlying code yet, the theme isn't visually perfect and still has some bugs here and there. On top of that, new Firefox updates frequently break custom CSS—so **I advise holding off on updating Firefox immediately** when a new version drops until the theme catches up.

**MacFox** is a custom Firefox CSS theme built on top of the [WhiteSur](https://github.com/vinceliuice/WhiteSur-firefox-theme) theme. The goal is pretty simple: take the solid foundation of WhiteSur and refine it to look even better, feel smoother, and fix the visual bugs and rough edges that pop up in daily use. ✨

## 💻 Supported Platforms

Based on the window control and OS-specific stylesheets included in the theme (`linux.css`, `windows.css`, `csd.css`, and custom titlebuttons), MacFox supports:

* **Linux** (GTK / GNOME / KDE — primary target with full CSD & traffic light support)

* **Windows** (Windows 10 / 11 window controls & titlebutton styling)

* **macOS** (Native window integration)

*Note: Tested primarily on standard desktop Firefox releases. Forks like LibreWolf or Floorp may work, though minor layout tweaks might be needed.*

## 📋 Requirements

Before installing, make sure your Firefox setup meets the following:

* **Firefox:** Recent desktop version (v115+ recommended; supports modern CSS features and vertical tabs styling). *Tip: Consider delaying major Firefox updates for a bit, as Mozilla's UI changes often break `userChrome.css` themes.*

* **Firefox Theme Setting:** Set to **System theme — auto**, **Light**, or **Dark** under `Add-ons and themes` (`about:addons`) so `colors/light.css` and `colors/dark.css` switch properly. *(If using Adaptive Tab Bar Colour, allow the extension to manage theme colors.)*

* **Required `about:config` preferences:**

  * `toolkit.legacyUserProfileCustomizations.stylesheets` → `true` *(loads `userChrome.css` and `userContent.css`)*

  * `svg.context-properties.content.enabled` → `true` *(allows custom SVG icons to adapt to light/dark themes)*

  * `layout.css.has-selector.enabled` → `true` *(required for modern selector rules used in UI styling)*

* **Optional Recommended Extension:** [Adaptive Tab Bar Colour](https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/) (ATBC) for dynamic Safari-style headerbar tinting.

## 🎨 What's Inside & What's Changed

Since this is an active rework and I'm still working through the stylesheets piece by piece, expect a few rough edges and leftover visual quirks from the base theme. So far, MacFox includes:

* **Adaptive Tab Bar Colour Support:** Unlike the original WhiteSur theme—which overrides or breaks dynamic theme variables—MacFox properly supports the [Adaptive Tab Bar Colour](https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/) extension so your headerbar and tab bar smoothly match the active website's color (just like modern Safari).

* **Core Styles (`userChrome.css` & `userContent.css`):** Custom styling for both the browser UI and internal Firefox pages.

* **Modular Tweaks (`WhiteSur/` & `WhiteSur/parts/`):** Cleaned-up rules for the tabs bar, vertical tabs, URL bar, popups, panels, and title buttons.

* **Light & Dark Support (`WhiteSur/colors/`):** Dedicated color palettes for both light and dark modes, plus fixes for inactive windows, private browsing, and dynamic extension themes.

* **Custom Icons & Window Controls (`WhiteSur/icons/` & `WhiteSur/titlebuttons/`):** macOS-style traffic light buttons and symbolic SVG icons.

Inside the `WhiteSur/` directory, there are extra stylesheets you can import or toggle in `userChrome.css` depending on your setup:

* `hide-single-tab.css` — Hides the tab bar when only one tab is open

* `rounded-title-buttons.css` — Adjusts window control button rounding

* `symbolic-tab-icons.css` — Uses monochrome symbolic icons for tabs

* `drag-window-headerbar-buttons.css` — Improves window dragging around headerbar controls

* `hide-window-buttons.css` — Hides the traffic light window buttons

* `matching-autocomplete-width.css` — Matches the URL bar dropdown width to the address bar

* `system-icons.css` — Integrates system-style icons across the UI

## 🛠️ Installation

1. Open Firefox and navigate to `about:config` in the URL bar.

2. Search for and enable the required flags:

   ```
   toolkit.legacyUserProfileCustomizations.stylesheets = true
   svg.context-properties.content.enabled = true
   layout.css.has-selector.enabled = true
   
   ```

3. Go to `about:support`, locate **Profile Folder**, and click **Open Folder** (or **Show in Finder** / **Open Directory** depending on your OS).

4. Create a folder named `chrome` inside your profile directory if it doesn't already exist.

5. Copy `userChrome.css`, `userContent.css`, and the `WhiteSur` folder into that `chrome` folder so your directory looks like this:

   ```
   <your-firefox-profile>/
   └── chrome/
       ├── userChrome.css
       ├── userContent.css
       └── WhiteSur/
   
   ```

6. *(Optional)* Install [Adaptive Tab Bar Colour](https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/) from Firefox Add-ons if you want Safari-style dynamic tab bar coloring.

7. Restart Firefox to apply the theme.

## 🙏 Credits

* Massive credit to [vinceliuice](https://github.com/vinceliuice) for creating the original WhiteSur Firefox theme that this project is based on.

*Found a bug or have a suggestion? Feel free to open an issue or submit a pull request.* 🐛
