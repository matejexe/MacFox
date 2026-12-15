---
name: macfox-phase2-reorg
description: Phase 2 - Reorganisation Plan for MacFox Firefox CSS theme
metadata:
  type: project
---

# Phase 2: Reorganisation Plan

## Overview
This plan proposes structural improvements to the MacFox Firefox theme based on Phase 1 audit findings. All changes require **user confirmation** before execution.

---

## Current File Layout

```
MacFox/
├── theme.css              # Main @import dispatcher (imports parts/ and custom/)
├── colors/
│   ├── dark.css           # Dark scheme variables
│   └── light.css          # Light scheme variables
├── parts/
│   ├── tabsbar.css        # Tab bar styling
│   ├── headerbar-urlbar.css  # URL bar & header
│   ├── headerbar.css          # Header bar
│   ├── buttons.css          # Buttons
│   ├── toolbox.css          # Toolbox
│   ├── popups.css           # Popups
│   ├── inactive-window.css  # Inactive window
│   └── contrast.css         # Contrast rules
├── custom/
│   ├── increase-contrast.css  # Contrast override
│   └── theme-dracula.css      # Dracula theme variant
├── userChrome.css         # Entry point (imports theme.css + customChrome.css)
└── userContent.css        # Content styles (imports colors/ + custom/)
```

---

## Phase 2 Proposals

### **P0: Fix Missing `customChrome.css` Reference**

**Issue:** `userChrome.css:3` references `@import "customChrome.css"` which does not exist in the repository.

**Proposal:** 
- **Option A:** Remove the `@import "customChrome.css"` line from `userChrome.css`
- **Option B:** Create `customChrome.css` with appropriate content (if intentionally needed)

**Recommendation:** Option A — remove the broken import. The file was likely a leftover from the WhiteSur fork.

---

### **P1: Standardize @import Paths for Cross-Platform Reliability**

**Issue:** Some `@import` paths use inconsistent casing (`MacFox/...` vs `Macfox/...`). The `userContent.css` comment notes that `Macfox` (lowercase) silently fails on case-sensitive filesystems.

**Current paths (all using `MacFox/` capitalization):**
- `userChrome.css:@import "MacFox/theme.css"` ✓
- `userChrome.css:@import "customChrome.css"` ✗ (missing)
- `userContent.css:@import "MacFox/colors/light.css"` ✓
- `userContent.css:@import "MacFox/colors/dark.css"` ✓
- `theme.css:@import "parts/toolbox.css"` ✓
- `theme.css:@import "parts/buttons.css"` ✓
- etc.

**Proposal:** No path changes needed — all existing paths use correct `MacFox/` casing. The `userContent.css` comment about `Macfox` casing is a historical note; current paths are consistent.

---

### **P2: Consolidate Duplicate/Redundant Imports**

**Issue:** `theme.css` has import chain that may include duplicates:

**`theme.css` imports:**
- `parts/toolbox.css` (line ~5)
- `parts/buttons.css` (line ~6)
- `parts/tabsbar.css` (line ~7)
- `parts/headerbar-urlbar.css` (line ~8)
- `parts/headerbar.css` (line ~9)
- `parts/in-content.css` (line ~10)
- `parts/popups.css` (line ~11)
- `parts/inactive-window.css` (line ~12)
- `custom/theme-dracula.css` (line ~60)
- `parts/contrast.css` (line ~63)
- `custom/increase-contrast.css` (line ~64)

**`parts/contrast.css`** also imports: `contrast-rules.css` via `@import "contrast-rules.css" (prefers-contrast: more) and (forced-colors: none);`

**`custom/increase-contrast.css`** may also import contrast rules.

**Proposal:** 
- Audit the import chain to identify actual duplicates
- Remove `custom/increase-contrast.css` if its rules are already in `contrast.css`
- Or consolidate contrast-related imports into a single file

---

### **P3: Harmonize Transition Durations**

**Issue:** Transition duration mismatch:
- `userChrome.css:60-74` declares `300ms` transitions for tab background states
- `MacFox/parts/tabsbar.css:293-297` declares `200ms` transition on `.tab-background`

**Proposal:** 
- **Option A:** Remove the `transition: all 200ms` from `tabsbar.css` and keep `300ms` in `userChrome.css`
- **Option B:** Update `userChrome.css` to use `200ms` consistently
- **Option C:** Keep both but scope them differently (e.g., 200ms for base tabs, 300ms for selected state)

**Recommendation:** Option A — remove the 200ms from tabsbar.css since userChrome.css already declares the global tab transition. This avoids conflicts.

---

### **P4: Scope `fill-opacity` on Toolbar Buttons**

**Issue:** `tabsbar.css:52-54`:
```css
#TabsToolbar toolbarbutton {
    fill-opacity: .6 !important;
}
```
This applies to **all** toolbar buttons, including those whose icons ATBC may colorize.

**Proposal:** 
- Scope the selector to only MacFox-controlled buttons, e.g.:
  ```css
  #TabsToolbar .macfox-toolbarbutton {
      fill-opacity: .6 !important;
  }
  ```
- Or remove it entirely if ATBC handles icon styling

**Recommendation:** Remove or heavily scope this rule. ATBC likely manages its own icon styling.

---

### **P5: Fix Hardcoded Backgrounds Overriding ATBC**

**Issue (from Phase 1):** 
- `colors/dark.css:17`: `--gnome-toolbar-background: #373737` (hardcoded)
- `colors/dark.css:18`: `--gnome-tabstoolbar-background: #1e1e1e` (hardcoded)
- `colors/light.css:16`: `--gnome-toolbar-background: #ffffff` (hardcoded)
- `colors/light.css:17`: `--gnome-tabstoolbar-background: #E5E5E5` (hardcoded)

**Proposal:** 
Replace with `var(--lwt-accent-color, ...)` fallbacks:
```css
--gnome-toolbar-background: var(--lwt-accent-color, #373737);
```
This preserves the original color as a fallback if ATBC is not installed, while allowing ATBC to override.

**Files to modify:**
- `MacFox/colors/dark.css` lines 17-18
- `MacFox/colors/light.css` lines 16-17

---

### **P6: Verify Brace Balance in `colors/dark.css`**

**Issue:** Potential missing closing brace for `:root {` 

**Proposal:** 
- Read the file and verify `:root {` at line 9 has matching `}`
- If missing, add the closing brace

**Status:** Needs verification during Phase 3 execution.

---

## Phase 2 Confirmation Required

Before proceeding to Phase 3, please confirm which of the following you want applied:

### **Must-Apply (P0 + P5):**
- [ ] Remove `@import "customChrome.css"` from `userChrome.css` (P0)
- [ ] Replace hardcoded backgrounds with `var(--lwt-accent-color, ...)` fallbacks in `colors/dark.css` and `colors/light.css` (P5)

### **Should-Apply (Pick 2+):**
- [ ] Harmonize transition durations (P3) — remove 200ms from tabsbar.css
- [ ] Scope or remove `fill-opacity` on toolbar buttons (P4)
- [ ] Audit and consolidate duplicate @imports in theme.css (P2)
- [ ] Verify and fix brace balance in `colors/dark.css` (P6)

### **Nice-to-Have:**
- [ ] Create `customChrome.css` if needed (P0, Option B)
- [ ] Other: _______________

**Please reply with your selections**, and I will proceed to Phase 3 to apply the confirmed changes.

---

*This plan was generated based on Phase 1 audit findings. No files have been modified yet. All changes will be verified with `git diff` after execution.*