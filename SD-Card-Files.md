All paths are from the root of slot's SD card. Nothing here is required: `slot` works with none of these files.

| Path | What it does |
|---|---|
| `Config/favorites.txt` | Favorites (original slot format), one `platform/rom name` per line, e.g. `gba/Metroid Fusion`. An old `Config/favourites.txt` (fork up to v1.6.0-mod.3.1, slot.advance) is moved in once and then removed |
| `Config/recents.txt` | Recents (original slot format), same line format, newest first. Recents saved by v1.6.0-mod.3.1 as `recent=` lines in `slot.state` are moved here on the first save |
| `Config/slot.state` | All settings (`show_recents`, `show_titles` from the original slot). Fork keys: `show_favorites`, `ff_pitch`, `startup_screen`, `shelf_gba`, `shelf_gb`, `shelf_gbc`, `shelf_favorites`. `bezel_gb` / `bezel_gbc` (original slot) also take the fork's `classic`; `integer_gb`, `integer_gbc` (Integer Scale). Unknown keys are ignored by the original slot |
| `Config/bootlogo.bmp` | Your own boot logo (24-bit BMP). Replaces the built-in one. `System/bootlogo.bmp` is ignored |
| `System/favorite.png` | Your own favorite sticker, any size; it is fitted into a square. Without it, the built-in heart is used |
| `Bezels/GB/`, `Bezels/GBC/` | Your own GB / GBC bezels (original slot), one PNG each |
| `Logs/` | `slot.log`, `slot-session.log` and other logs, with the original slot's newest `System/launch_frontend.sh` (full install). See [Troubleshooting](Troubleshooting) |
| `System/gpsp_libretro.so` | The gpSP core. Release zips carry the original author's latest fix; see the README |

## Bezels

- The Classic, Default and AGS-102 bezels are built into `slot`; nothing needs to be on the card. Old `bezels/` and `bezels 640/` folders from earlier fork versions are no longer used and can be deleted.
- Your own bezel (original slot): a 720×480 PNG whose screen window is transparent, in `Bezels/GB` or `Bezels/GBC`. It appears in MENU → Screen → Game Boy / Game Boy Color → Bezel.
- On 4:3 screens such as the RG35XXSP, slot extends your PNG's top and bottom edges to fill the screen, so keep the art at its edges plain (no logo touching the top or bottom).
