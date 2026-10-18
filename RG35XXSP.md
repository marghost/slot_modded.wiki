## Screen layout (640×480)

slot uses two layouts on the RG35XXSP:

- **Full screen (640×480)**: the shelves, Settings, About, Date & Time, the Button Cheat Sheet and the in-game menu are drawn at the screen's own size, with no strip.
- **Framed**, while a game plays and in the save state switcher: the game is drawn on a 720×480 canvas, the RG SP's own size, scaled to 640×427 (×0.889).
  - With the **AGS-102** bezel (the GBA default) the canvas sits **at the top** and the **53 px strip below** shows the GBA SP frame (`System/bezels/640x480.png`) with the battery % badge in its right corner. The frame slides in when a game starts and out when it is ejected.
  - With any **GB/GBC bezel** the canvas is **centred (y 27–454)** and the bezel covers the whole 640×480 screen, the 27 px above and 26 px below included.
- A GB/GBC game at 1:1 is drawn at 3× on the canvas (480×432). With a GB/GBC bezel it lands at **x 106.7–533.3, y 48.3–432.3** on the screen, so 2.67× on the panel.
- **Integer Scale** (MENU → Screen → Game Boy / Game Boy Color): the GB/GBC game skips the canvas scaling and is drawn at exactly **3× on the panel, x 80–560, y 24–456**, so every game pixel is 3×3 screen pixels. The HUD and banners stay on the canvas. The Classic bezel switches to a version with its window there; the other bezels are hidden.

## What is tuned for it

| Item | Detail |
|---|---|
| Classic GB/GBC bezels | Built into `slot`, 640×480, window x 107–533, y 49–432 (it sits on the game picture). Adapted from mugwomp93's Knulli "Perfect DMG-EX" and "Perfect GBC" (CC BY-SA 4.0). The default for GB and GBC |
| Other GB/GBC bezels | The original's Default bezel and your own PNGs are 3:2: slot draws them on the canvas and extends their top and bottom edges into the 27 / 26 px bars, so no black bars show |
| HUD and banners | Drawn over the bezel, so volume, fast-forward and banners stay visible |
| Battery badge | Bottom-right with every bezel (AGS-102, Classic, Default, your own). None means no badge |
| Boot logo | Built into `slot`, sized to fit 640×480, 720×480 and portrait 480×640 |
| Standby | No drawing with the lid shut (black frames, then rest) |

## Notes from testing

- The game picture is never resized or reshaped by a bezel; only the bezel artwork was adjusted to fit it.
- Stretch (L1; R1 goes back to 1:1) turns the GB/GBC bezel off.
- The bezel and badge step aside in the save state switcher, the link menu and the in-game menu.
- Classic is offered only on 4:3 screens; picked on another screen size it reads as None.
