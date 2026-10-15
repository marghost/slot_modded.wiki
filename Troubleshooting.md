## Logs

In the card's `Logs` folder: `slot.log` (last run), `slot.log.1` (the run before), `slot-session.log`, `slot-card.log` (card errors). Base OS's `baseos-boot.log` stays on the card's root. Put the card in a PC and read them after a problem.

The `Logs` folder comes with the original slot's newest launch script (`System/launch_frontend.sh`, part of a full install). A card updated by only swapping `System/slot` keeps its logs on the root.

## Usual surprises

| You see | Why |
|---|---|
| No bezel on a GB/GBC game | Stretch is on (press R1 for 1:1), or GB / GBC Bezels is set to None |
| The original bezel with a black gap | The original 640 frame is selected; pick the RG35XXSP one in GB / GBC Bezels |
| A favorite disappeared | The ROM file was renamed or removed. It comes back when the file returns under the same name |
| No Recents shelf | It is hidden: MENU → General → Recents → Show. It also needs at least one game played |
| The wallpaper stops above the bottom strip | The original slot draws its menus in a 720×480 area; on 640×480 the strip below shows the SP frame. Reported upstream ([#91](https://github.com/BrandonKowalski/slot/issues/91)) |
| Y does nothing (the shelf shakes) | `Config/favourites.txt` could not be read or written; slot does not overwrite a file it could not read |

## Going back to the original slot

Delete `System/slot` and rename `System/slot.orig` back to `slot`. The fork's extra files and settings are ignored by the original.
