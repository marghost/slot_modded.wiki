## Controls on the shelf

| Button | Action |
|---|---|
| Left / Right | Browse. Hold 2 s on a shelf of 60+ games: 3 carts a step |
| Up / Down | Jump to the next letter (not on Recents) |
| L1 / R1 | Switch shelf: Recents → Favorites → GBA → GB → GBC (empty or hidden shelves are skipped) |
| Y | Add or remove the selected game from Favorites (a heart marks it) |
| A (tap / hold) | Resume / start fresh |
| START | Pick the emulator (GBA) |
| MENU | Settings |

## Controls in game

| Button | Action |
|---|---|
| MENU (tap) | In-game menu (original slot): Resume, States, Settings, **Button Cheat Sheet** (fork), Exit Game. The game pauses behind it |
| MENU twice | Save state switcher. **START** there opens the Button Cheat Sheet |
| L1 / R1 (GB, GBC) | Stretch / 1:1. Stretch turns the bezel off |

Everything else is the original slot's; the full list is in Settings → Button Cheat Sheet.

## Settings rows added or changed

| Page | Row | Values | Default |
|---|---|---|---|
| General | Startup Screen | Recents, Favorites, GBA, GB, GBC | GBA |
| General | Recents (original slot) | Show / Hide | Hide |
| General | Favorites | Show / Hide the Favorites shelf (hearts are kept) | Show |
| General | Show Titles (original slot) | Show / Hide: the shelf name fades into the selected game's name | Hide |
| Main | Button Cheat Sheet | 4 pages of shortcuts, B closes it. Also in the in-game menu | – |
| Screen | GB / GBC Bezels → GB, GBC | the PNGs in the bezel folder, or None | the shipped bezel for the screen |
| Gameplay | Keep FF Pitch | On / Off (needs Fast Forward Sound On). Also in game: MENU → Settings → Gameplay | Off |
| Gameplay | Run-Ahead (original slot, not yet released there) | Off / 1 Frame (GBA on mGBA) | Off |

The main page is General, Screen, Gameplay, Button Cheat Sheet, About. Settings are saved in `Config/slot.state`.

## Behaviour without a setting

- **Shelf memory**: Favorites, GBA, GB and GBC open on the game you left them on, also after a restart. Saved when you leave a shelf, start a game, open a menu, shut the lid or power off, never on each step.
- **Recents**: the original slot's Recents shelf, the last 10 games started, newest first. Shown or hidden from General.
- **Startup Screen + resume**: a game left in the slot still resumes at boot; ejecting it lands on the Startup Screen shelf when the game is there.
- **Battery**: banner at 15% and 10% (once per discharge); battery % in the bottom-right corner in game on 4:3 screens.
- **Standby**: lid shut or a short press of POWER stops drawing until you wake it; after 3 minutes it powers off and resumes next time.
