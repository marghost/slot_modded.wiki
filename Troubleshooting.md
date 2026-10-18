## Logs

In the card's `Logs` folder: `slot.log` (last run), `slot.log.1` (the run before), `slot-session.log`, `slot-card.log` (card errors). Base OS's `baseos-boot.log` stays on the card's root. Put the card in a PC and read them after a problem.

The `Logs` folder comes with the original slot's newest launch script (`System/launch_frontend.sh`, part of a full install). A card updated by only swapping `System/slot` keeps its logs on the root.

## Usual surprises

| You see | Why |
|---|---|
| No bezel on a GB/GBC game | Stretch is on (press R1 for 1:1), the Bezel row is set to None, or Integer Scale is on with a bezel other than Classic |
| The SP frame on a GB/GBC game after updating | The card kept the old `ags-102` choice: MENU → Screen → Game Boy / Game Boy Color → Bezel → Classic |
| No battery % in game | The bezel is set to None, or the in-game menu or save state switcher is open |
| A favorite disappeared | The ROM file was renamed or removed. It comes back when the file returns under the same name |
| No Favorites shelf | It is hidden (MENU → General → Favorites → Show), or no game is a favorite yet: press Y on a game |
| No Recents shelf | It is hidden: MENU → General → Recents → Show. It also needs at least one game played |
| Old favorites missing after updating | `Config/favourites.txt` could not be read, so it was kept and not moved into `Config/favorites.txt`. Check it is plain text, one `platform/rom name` per line |

## Going back to the original slot

Delete `System/slot` and rename `System/slot.orig` back to `slot`. The fork's extra files and settings are ignored by the original.
