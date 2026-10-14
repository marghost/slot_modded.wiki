## Logs

On the card's root: `slot.log` (last run), `slot-session.log`, and Base OS's `baseos-boot.log`. Put the card in a PC and read them after a problem.

## Usual surprises

| You see | Why |
|---|---|
| No bezel on a GB/GBC game | Stretch is on (press R1 for 1:1), or GB / GBC Bezels is set to None |
| The original bezel with a black gap | The original 640 frame is selected; pick the RG35XXSP one in GB / GBC Bezels |
| A favorite disappeared | The ROM file was renamed or removed. It comes back when the file returns under the same name |
| Y does nothing (the shelf shakes) | `Config/favourites.txt` could not be read or written; slot does not overwrite a file it could not read |

## Going back to the original slot

Delete `System/slot` and rename `System/slot.orig` back to `slot`. The fork's extra files and settings are ignored by the original.
