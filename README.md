# Parallax Background (`daveplatt71.parallax-background`)

Cursor-driven parallax and multi-layer depth backgrounds for [Omarchy](https://omarchy.org/) on Hyprland. This plugin is a drop-in replacement for the built-in `omarchy.background` service (`"clonedFrom": "omarchy.background"`), adding smooth single-image cover panning and optional `.layers.json` multi-layer WebP/PNG depth scenes.

![Parallax Background Preview](preview.gif)

## Features

- **Zero-fork-per-tick cursor tracking**: A single persistent `python3` stdlib helper reads `cursorpos` directly over Hyprland's UNIX `.socket.sock`, emits coordinates only when they change, and backs off automatically when idle (`90ms -> 250ms -> 400ms`) with zero `journald` socket-error noise and automatic `hyprctl cursorpos` fallback.
- **Reactive multi-monitor bounds**: Computes logical workspace bounds directly from `Hyprland.monitors`, handling fractional scaling, negative coordinates, and rotated displays without polling `hyprctl monitors`.
- **Single-image pan & `.layers.json` depth stacks**: Standard wallpapers pan smoothly; wallpapers with a matching `backgrounds/layers/<stem>.layers.json` render up to 8 independent depth layers (`fill` viewport cover + `bottom`-anchored foreground strips with dynamic bleed).
- **Performance & desktop integration**: GPU transform-only movement, per-layer `sourceSize` decode clamping, base decode cleared once layers are ready (preventing double VRAM usage and switch flash), pauses cleanly on `Style.reduceMotion` (`omarchy toggle animations`) or suspend, and preserves lock-screen `stillCacheEntry` / `stillPending` cache sharing.
- **Strict sidecar validation**: Treats `.layers.json` sidecars as untrusted input (`<= 64 KiB`, `1..8` layers, safe relative ASCII image paths, clamped factors `[-2.0, 2.0]` and dimensions `<= 16384`).

## Installation

```bash
omarchy plugin add https://github.com/daveplatt71/omarchy-parallax-background --enable
```

Because `manifest.json` declares `"clonedFrom": "omarchy.background"`, enabling `daveplatt71.parallax-background` automatically disables the stock `omarchy.background` service without manual `shell.json` edits.

If you installed the plugin without `--enable`, enable it with:

```bash
omarchy plugin enable daveplatt71.parallax-background
```

## Runtime Controls

Toggle parallax at runtime without editing QML:

```bash
omarchy-shell background setParallax toggle
omarchy-shell background setParallax false
omarchy-shell background setParallax true
omarchy-shell background getParallax
```

## Removal

Disable the plugin first so Omarchy automatically restores the stock `omarchy.background` service, then remove it:

```bash
omarchy plugin disable daveplatt71.parallax-background
omarchy plugin remove daveplatt71.parallax-background
```

## External Dependencies

All runtime helpers are standard user-space system tools on Omarchy — zero third-party packages, unprivileged user-session execution only, and no network calls:

- `python3` (standard library only, persistent Hyprland UNIX socket cursor helper)
- `hyprctl` (`cursorpos` fallback if `.socket.sock` is unavailable)
- ImageMagick (`magick identify`, used to probe wallpaper pixel dimensions)
- Standard shell/coreutils (`bash`, `readlink`, `stat`, `find`)

## Layered Wallpapers (`.layers.json`)

For any wallpaper at `backgrounds/<stem>.<ext>`, place an optional sidecar at `backgrounds/layers/<stem>.layers.json`:

```json
{
  "layers": [
    { "file": "earth-stars.webp", "geometry": "fill", "factor": 0.15, "naturalW": 4096, "naturalH": 1152 },
    { "file": "earth-planet.webp", "geometry": "fill", "factor": 0.45, "naturalW": 3834, "naturalH": 1078 },
    { "file": "earth-surface.webp", "geometry": "bottom", "factor": 1.0, "naturalW": 4600, "naturalH": 624 }
  ]
}
```

- `file`: Relative ASCII image path (`<= 256` chars) inside the sidecar directory (`png`, `jpg`, `jpeg`, `webp`; no leading `/`, `~`, or `..`).
- `geometry`: `"fill"` (viewport cover) or `"bottom"` (bottom-anchored foreground strip).
- `factor`: Parallax multiplier clamped to `[-2.0, 2.0]` (1 to 8 layers per sidecar).
- `naturalW`, `naturalH`: Native pixel dimensions (`1..16384`) used for aspect ratio and decode-size clamping.

## Companion Theme & Full Suite

- **Theme**: [`omarchy-lunar-ultrawide-theme`](https://github.com/daveplatt71/omarchy-lunar-ultrawide-theme) — the dark space-slate palette and Apollo Earthrise wallpaper.
- **Full suite & 3-layer assets**: [`omarchy-parallax`](https://github.com/daveplatt71/omarchy-parallax) — includes the 3-layer WebP Apollo Earthrise depth assets (`earth-stars.webp`, `earth-planet.webp`, `earth-surface.webp`), an optional `post-boot.d` restore hook for `owed.service` handoffs, and the `omarchy-make-parallax-theme` authoring skill.

## License

MIT License — see [LICENSE](LICENSE). `Background.qml` is derived from Omarchy's built-in `omarchy.background` service plugin (MIT License, Copyright (c) David Heinemeier Hansson).
