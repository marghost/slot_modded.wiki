## Controls on the shelf

| Button | Action |
|---|---|
| Left / Right | Browse. Hold 2 s on a shelf of 60+ games: 3 carts a step |
| Up / Down | Jump to the next letter (not on Recents) |
| L1 / R1 | Switch shelf: GBA → GB → GBC → Favorites → Recents (empty shelves are skipped) |
| Y | Add or remove the selected game from Favorites (a heart marks it) |
| A (tap / hold) | Resume / start fresh |
| START | Pick the emulator (GBA) |
| MENU | Settings |

## Controls in game

| Button | Action |
|---|---|
| MENU twice | Save state switcher. **START** there opens the Button Cheat Sheet |
| L1 / R1 (GB, GBC) | Stretch / 1:1. Stretch turns the bezel off |

Everything else is the original slot's; the full list is in Settings → Button Cheat Sheet.

## Settings rows added or changed

| Page | Row | Values | Default |
|---|---|---|---|
| Main | Startup Screen | GBA, GB, GBC, Favorites, Recents | GBA |
| Main | Button Cheat Sheet | 4 pages of shortcuts | – |
| Screen | GB / GBC Bezels → GB, GBC | the PNGs in the bezel folder, or None | the shipped bezel for the screen |
| Gameplay | Keep FF Pitch | On / Off (needs Fast Forward Sound On) | Off |
| Gameplay | Run-Ahead (original slot, not yet released there) | Off / 1 Frame (GBA on mGBA) | Off |

Pages longer than six rows scroll; ▲ and ▼ show there is more. Settings are saved in `Config/slot.state`.

## Behaviour without a setting

- **Shelf memory**: GBA, GB, GBC and Favorites open on the game you left them on, also after a restart. Saved when you leave a shelf, start a game, open a menu, shut the lid or power off, never on each step.
- **Recents**: the last 10 games started, newest first.
- **Startup Screen + resume**: a game left in the slot still resumes at boot; ejecting it lands on the Startup Screen shelf when the game is there.
- **Battery**: banner at 15% and 10% (once per discharge); battery % in the bottom-right corner in game on 4:3 screens.
- **Standby**: lid shut or a short press of POWER stops drawing until you wake it; after 3 minutes it powers off and resumes next time.
