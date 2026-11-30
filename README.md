# colorful-theme
A userChrome.css that gives the URL bar, suggestions dropdown, menus and panels a translucent gradient built from your active Firefox theme, in both light and dark mode. Tabs get rotating colors.
# Gradient Glass for Firefox

A `userChrome.css` that gives Firefox a translucent, gradient "glass" look. The URL bar, its suggestions dropdown, the main menu and the panels all share one gradient that is **derived from your active Firefox theme**, in both light and dark mode. Tabs get their own rotating colors.

<p>
  <img src="screenshots/Screenshot From 2026-11-30 17-01-42.png" width="49%" alt="Light mode">
  <img src="screenshots/Screenshot From 2026-11-30 19-25-04.png" width="49%" alt="Dark mode">
</p>
![Light mode](screenshots/Screenshot From 2026-11-30 17-01-42.png)
![Light mode](screenshots/Screenshot From 2026-11-30 17-02-40.png)
![Dark mode](screenshots/Screenshot From 2026-11-30 19-25-04.png)
![Dark mode](screenshots/Screenshot From 2026-11-30 17-03-37.png)

## Features

- **Theme-aware gradient.** The URL bar, the suggestions dropdown, the hamburger menu and the panels use three shades taken from your theme's accent color (`--lwt-accent-color`).
  - **Light mode:** three shades that are always *lighter* than the theme color, so dark text stays readable.
  - **Dark mode:** three darker shades. If the theme is black or gray (no real color in it), it falls back to a built-in purple → red → teal gradient.
- **Translucent dropdown.** The URL bar suggestions list is see-through. Duplicate opaque layers are removed so only one gradient layer is drawn.
- **Gradient pill border** around the typing row when the URL bar is open. The bar stays in place and does not grow or jump upward.
- **Panel borders derived from the panel itself.** The border of the right-hand menu and other panels is a darker shade of its own background gradient, not a fixed color.
- **Per-tab colors.** Tabs cycle through magenta, lime, orange and cyan. The selected tab uses a lighter version of its own color for text, background and border. In light mode the selected tab's text and border are darker for contrast.
- **Mask-based icons** for the Side View, Firefox PWA and Reading List buttons, so they follow the current text color.
- **Search field focus ring** on `about:addons` is removed.

## Requirements

- Firefox with custom stylesheets enabled: in `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
- A recent Firefox. The file uses `oklch(from ...)` relative colors (Firefox 128+), `color-mix()`, `:has()` and `::part()`.
- For real see-through areas, the Firefox theme or window must not paint an opaque background behind the toolbar.

## Installation

1. Open `about:support` and click **Open Folder** next to *Profile Folder*.
2. Create a folder named `chrome` inside it if there isn't one.
3. Copy these files into `chrome/`:
   - `userChrome.css`
   - `side-view.svg` and `pwa-install-mono.svg` (only needed for the icon rules; see below)
4. Make sure the `about:config` setting above is `true`.
5. Restart Firefox.

> The Side View and PWA icon rules load `side-view.svg` and `pwa-install-mono.svg` from the same folder as `userChrome.css`. If you don't use those buttons, delete the two rules at the top of the file.

## Customization

Everything is controlled by CSS variables. Edit the values in `userChrome.css`.

### Gradient and transparency

| Variable | Where | What it does |
|---|---|---|
| `--c1`, `--c2`, `--c3` | top `:root` | Fallback gradient colors (`R, G, B`) used when the theme has no real color (dark mode) |
| `--a-bar` | top `:root` | Opacity of the URL bar gradient in dark mode |
| `--a-panel` | top `:root` | Opacity of the menu and panel gradient in dark mode |
| `--a-menu` | top `:root` | Solid color layer under menus. `0` means gradient only |
| `--theme-alpha` | light-mode block (end of file) | How much of the gradient color shows. `85%` means 85% color, 15% see-through |
| `--theme-step` | light-mode block | Lightening step between the three shades. Lower is darker and more subtle, higher is lighter |
| `--theme-lmin` | light-mode block | Minimum lightness, so dark themes stay readable. `0` disables it |
| `--theme-cmin` | light-mode block | Minimum color intensity, so gray themes still get a hint of color |
| `--theme-max-alpha` | dark-mode block | Maximum opacity of the theme layer in dark mode |
| `--menu-dim` | dark-mode block | Extra darkening on the dropdown and menus. `0` is none |

### Borders

| Variable | What it does |
|---|---|
| `--b1`, `--b2`, `--b3` | URL bar pill border gradient in **dark** mode (`R, G, B`) |
| `--d1`, `--d2`, `--d3` | URL bar pill border gradient in **light** mode (`R, G, B`) |
| `--urlbar-border-w` | Thickness of the URL bar pill border (same in both modes) |
| `--menu-border-dark` | How much darker the panel border is than the panel background |
| `--menu-border-alpha` | Opacity of the panel border (dark mode) |
| `--sel-border-width` | Selected tab border width |

### Layout

| Variable | What it does |
|---|---|
| `--card-top-cut` | Trims the top of the URL bar card when open. Raise it to move the card down |
| `--tab-lift` | Color used to lighten the selected tab. Use `black` for a darker selected tab |

### Tab colors

Tab colors are set in the four `nth-child(4n+…)` rules (`--tab-c`). In light mode, the darker text and border colors are in the `--tab-fg-sel` rules near the end of the file.

## How it is organized

The file is meant to be read top to bottom, and **later rules win**. The theme-derived gradients and the light-mode URL dropdown rules are at the end on purpose, so they override the earlier defaults. If you add your own overrides, put them at the very end.

## Notes and limitations

- Firefox changes its internal UI from time to time. If an update breaks a selector, open the Browser Toolbox (`Ctrl+Shift+Alt+I`) to find the new one.
- Transparency depends on the active Firefox theme. With a theme that paints an opaque toolbar, the see-through areas will look solid.
- The Firefox Color or accent color has to be exposed by the theme. If a theme doesn't set one, the fallback colors are used.
- The file is a stylesheet only. It does not include or require any extension.

## License

MIT.
