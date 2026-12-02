# Lum UI – porting checklist (Lum Preview → Chromium)

> For Claude on Bartek's machine. **What** the UI must look like is in [`lum-ui-spec.md`](lum-ui-spec.md) and in the
> working mockup [`../ui-preview/`](../ui-preview/) (run `ui-preview/Lum.cmd`, or `npm install` + `npm start` there).
> This file only says **what is already ported, what is next and in which order**. Tick items off here in the same PR
> that ports them, so both machines see the state.
>
> UI design: olehnykorovych. If the spec, the mockup and this list disagree, the mockup wins.

## How to work

1. Read `lum-ui-spec.md` once fully, then the section for the item you are porting.
2. Open the same thing in Lum Preview and look at the exact values in `ui-preview/style.css` and `ui-preview/renderer.js`
   (sizes, colors, timings, curves). Copy the numbers, not an impression of them.
3. One item = one patch in `lum/patches/ui/` (+ a line in `series`), per the rules in `CLAUDE.md`.
   Do not change an already applied patch's diff; fix it with a new patch.
4. Check it side by side with Lum Preview, at 100 % and at 125 % screen scaling (the line must stay crisp).
5. Tick the item below and add a line to the spec's changelog only if the design itself changed.

## Done (PR #12, branch `ui/lum-bar`)

- [x] One 38 px bar instead of the tab strip + toolbar; no overflow menu; other Chromium controls hidden but alive.
- [x] Back / forward / reload, all bar buttons 38 × 38 squares touching each other, no side padding.
- [x] Window dragging by empty bar parts (Aero Snap, double-click to maximize), also while the address is edited.
- [x] Address as plain centered text (host bright, path dimmed), editable in place, field 60 px longer on both sides, no suggestions popup.
- [x] Window buttons in the Round style with colors.
- [x] Black theme colors, light icons and text, no hover fills.
- [x] Tabs next to reload, shown on bar hover: slide-in animation, 26 px high, up to 190 px, min 36 px, dimmed inactive,
      close cross on hover, middle click closes, icons only under 110 px, plus after the last tab, 120 px free on the right.
- [x] Start page and search (`ui/start-page.patch`, `features/search-with-google.patch`, on `main`). Check it against
      the spec's "New tab" section (field exactly in the middle, footer, colors from the theme).

## Next, in this order

The order puts what defines Lum's look first.

1. [x] **The open tab line**: spec "Open tab line". Starts at the top of the left window edge, runs at 37 px, wraps the
       open tab (t=6, r=8), goes back up at the right edge. Edge parts at 30 % opacity. Slides on tab switch (0.42 s),
       appears with 0.55 s delay and is drawn from the left over 2 s. Whole device pixels thick, snapped to the pixel grid.
       Reference: `pixelGrid()`, `tabBump()`, `trackD()`, `strokeMain()`, `strokeEdges()` in `renderer.js`.
2. [x] **Colors under the line**: the inside of the open tab, its bottom outward curves, the corner pockets and the strip
       under the line all in the page color; the theme color strictly above the line. The page color = the most common
       exact color of the 2 px pixel row right under the tab. Sample only after load + paint, keep the old color while
       loading. Tab text light/dark by that color. Reference: `underShape()`, `setShapes()`, `updateTone()`, the `sample`
       handler in `main.js`.
3. [x] **Hidden mode (the default)**: page in the full window, bar invisible and click-through; appears when the cursor
       enters the top 38 px, stays within 80 px of the top. While shown, the page under it ignores clicks.
4. [x] **Plus as an input field** (and Ctrl+T): no tab until Enter, Esc closes it; Ctrl+L behavior; the link/search detection rules.
5. [x] **Tab context menu**: *Copy link* (with the "Link copied" message), *Show QR code*, *Close tab*. The QR dialog
       (reuse Chromium's QR generator, our look). Lum's own menu (icons, "Ctrl+W" hint), QR dialog and toast
       (`ui/lum-preview-parity.patch`).
6. [x] **Drag tabs to reorder**: 5 px threshold, swap past the neighbor's middle, the dragged tab is a solid layer on top
       with no line under it, settles in 0.18 s. No tearing out into a new window.
7. [x] **Mouse wheel scrolls the tabs** when they do not fit; the plus stays visible.
8. [x] **Button feedback**: hover glow (`drop-shadow(0 0 3px)`, 0.45 s), press to 80 %, springy return.
9. [x] **Other bar modes**: Clear (docking at the top, dark shade when scrolled, hysteresis ≤ 40 px), Always visible, Full.
       Clear docks while the page is scrolled to the very top (from the compositor's frame metadata, no script in the
       page); the 84 px shade only over web pages; the open tab stays transparent inside.
10. [x] **Themes, Style (Round / Square, r=0), Window buttons Colored / Plain**. The settings page design is not ready
        (olehnykorovych designs it). Until then keep these as prefs (or `chrome://flags` entries) with no settings UI.
11. [x] **Small things**: thin scrollbar, the "Couldn't open the page" screen in the theme color, "new window" links open a tab
        only after a user click, shortcuts from the spec. The scrollbar (`ui/lum-page-scrollbar.patch`) and the error
        screen (`ui/lum-preview-parity.patch`) were ticked before they were done; now they are.
12. [x] **Downloads** straight to the Downloads folder, no dialog, no download bubble or bar, " (1)" for existing names.

## Lum Preview parity (December 2026)

Found by comparing Lum with Lum Preview side by side; done in `ui/lum-preview-parity.patch` and the small patches next
to it in `series`.

- [x] Window dragging by the bar also in Hidden and Clear (the page's child window let the drag through).
- [x] Hidden mode keeps the bar shown while the address is edited, a menu, the settings or the QR dialog is open; 0.45 s fade.
- [x] Loading: 2 px progress bar at the top, the tab icon pulses; moon icon on the start page, globe without a favicon.
- [x] Curved back / forward icons (19 px) and the circular reload arrow (17 px).
- [x] Start page: no logo, footer with the shortcuts, left-aligned placeholder, 19 px higher in Always / Full,
      re-themed right away, paste anywhere goes into the field. The first run opens it, not ungoogled-chromium's page.
- [x] Page color sampled again when the page scrolls and every 4 s while the window is active.
- [x] Closing the last tab opens a new tab instead of closing the window.
- [x] Plus field slides in, buttons flash on click, reduced motion honored (Windows "Animation effects").
- [x] Location, notifications, microphone and camera blocked by default (`privacy/block-sensitive-permissions-by-default.patch`).
- [x] Settings panel labels all Polish or all English, with the browser language.
- [ ] The omnibox uses Chromium's own link/search detection, not `classify()` from `renderer.js`.
- [ ] Settings panel background blur (the panel is a separate window).

## Waiting for a decision (do not build yet)

- **Ad blocking**: bundled uBlock Origin (MV2 if our base still allows it) vs uBO Lite vs a built-in engine, and how the
  filter lists are updated without breaking rule no. 1 (no network requests without consent).
- **Search engine**: Google (the designer's wish) vs "zero Google services".
- **Settings page**: the look, and which of the mockup's options stay.
