## Screen layout (640×480)

slot uses two layouts on the RG35XXSP:

- **Full screen (640×480)**: the shelves, Settings, About, Date & Time, the Button Cheat Sheet and the in-game menu are drawn at the screen's own size, with no strip.
- **Framed**, while a game plays and in the save state switcher: the game is drawn on a 720×480 canvas, the RG SP's own size, scaled to **640×427 at the top** of the screen (×0.889). The **53 px strip below** shows the GBA SP frame (`System/bezels/640x480.png`) with the battery % badge in its right corner. The frame slides in when a game starts and out when it is ejected.
- A GB/GBC game at 1:1 is drawn at 3× on the canvas (480×432), which lands at **x 106.7–533.3, y 21.4–405.7** on the screen.

## What is tuned for it

| Item | Detail |
|---|---|
| GB/GBC bezels | `bezel_gb_rg35xxsp.png` and `bezel_gbc_rg35xxsp.png`: window x 107–533, y 22–405, a 6 px black ring. Default on 640-wide screens. The original 640 frames (window centred on 480 px, so a gap shows) stay selectable |
| SP frame | Not drawn under a full-screen GB/GBC bezel; shown again in Stretch and for GBA |
| HUD and banners | Drawn inside the bezel window while a bezel shows, so they are not hidden by the frame |
| Battery badge | Bottom-right, drawn last so it stays on top of any bezel |
| Boot logo | Built into `slot`, sized to fit 640×480, 720×480 and portrait 480×640 |
| Standby | No drawing with the lid shut (black frames, then rest) |

## Notes from testing

- The game picture is never resized or reshaped by a bezel; only the bezel artwork was adjusted to fit it.
- Stretch fills the 640×427 area like a GBA game, so the bezel steps aside and the SP frame shows.
- A bezel picked on another screen size (for example while testing on a PC) falls back to the shipped bezel for this screen.
