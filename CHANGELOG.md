# What's New

English | [简体中文](CHANGELOG.zh-CN.md)

## Version 1.0.1 — July 2026

### Browse & preview
- **Docked preview pane** — single-click any card to preview it right inside the main window (drag the splitter to resize); double-click opens a separate window. Switch between the two modes with one click; your preference is remembered.
- **Separate preview window** stays above the main window while you work (and steps aside when you switch to another app), syncs with the grid highlight, and remembers the size you set — width adapts to each clip's aspect ratio automatically.
- **Keyboard navigation** — move through the grid with ↑↓←→ (rows are crossed geometrically, so mixed portrait/landscape cards behave correctly).
- **Folder tabs** — recently opened folders appear as browser-style tabs: click to switch, hover for the full path, ✕ to close, right-click for more actions.
- Faster preview loading, especially for footage on external drives or NAS.
- **No more flashing when switching photos** — the cached thumbnail appears instantly and is seamlessly replaced by the full-resolution image; toggling LOG restore keeps your zoom and pan.

### Log restoration
- Full LUT visibility: the player shows the active LUT's name, the LOG badge tooltip shows the auto-match result, and the LUT manager marks which LUT is in use for each camera.

## Version 1.0.0 — July 2026

The first release of MediaSift:

- Library browsing with quality scoring (0–100 + 1–5 stars), filtering, sorting and search.
- Per-camera automatic LUT matching with built-in **Neutral Restore** presets (DJI D-Log / D-Log M → Rec.709), plus import of any standard `.cube` LUT.
- Pro timeline with in/out select ranges, Smart Pick auto-culling.
- Export sub-clips (with or without baked LUT) and FCPXML / EDL / CSV marker lists.
- Incremental `.mediasift` cache stored inside your footage folder — reopening is instant.
- 12 languages · 100% on-device · free tier + one-time purchase (no subscription).

---

Questions or feedback? See the [support page](README.md) or open an [issue](../../issues).
