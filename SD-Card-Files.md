All paths are from the root of slot's SD card. Nothing here is required: `slot` works with none of these files.

| Path | What it does |
|---|---|
| `Config/favorites.txt` | Favorites (original slot format), one `platform/rom name` per line, e.g. `gba/Metroid Fusion`. An old `Config/favourites.txt` (fork up to v1.6.0-mod.3.1, slot.advance) is moved in once and then removed |
| `Config/recents.txt` | Recents (original slot format), same line format, newest first. Recents saved by v1.6.0-mod.3.1 as `recent=` lines in `slot.state` are moved here on the first save |
| `Config/slot.state` | All settings (`show_recents`, `show_titles` from the original slot). Fork keys: `show_favorites`, `ff_pitch`, `startup_screen`, `shelf_gba`, `shelf_gb`, `shelf_gbc`, `shelf_favorites`, `bezel_gb`, `bezel_gbc`. Unknown keys are ignored by the original slot |
| `Config/bootlogo.bmp` | Your own boot logo (24-bit BMP). Replaces the built-in one. `System/bootlogo.bmp` is ignored |
| `System/favorite.png` | Your own favorite sticker, any size; it is fitted into a square. Without it, the built-in heart is used |
| `bezels/GB/`, `bezels/GBC/` | GB / GBC bezels for 720×480 screens (RG SP, RG34XX…) |
| `bezels 640/GB/`, `bezels 640/GBC/` | GB / GBC bezels for 640×480 screens (RG35XXSP) |
| `Logs/` | `slot.log`, `slot-session.log` and other logs, with the original slot's newest `System/launch_frontend.sh` (full install). See [Troubleshooting](Troubleshooting) |
| `System/gpsp_libretro.so` | The gpSP core. Release zips carry the original author's latest fix; see the README |

## Bezels

- slot creates the four bezel folders on first start and copies the shipped frames into them **only when a file of that name is missing**, so a frame you replace is never overwritten. Delete a shipped file to get the newest version back.
- Your own bezel: a PNG the size of the screen (720×480 or 640×480) whose screen window is **fully transparent**. slot finds the window from the transparent pixels; every PNG in the folder appears in Settings → Screen → GB / GBC Bezels.
- On the RG35XXSP, a frame's window should be x 107–533, y 22–405 to touch the game picture (see [RG35XXSP](RG35XXSP)).
