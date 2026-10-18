# Parking and double spots

A hook works any wreck within its reach. Park so a hook reaches two wrecks at once and it works both: that's
a **double spot**. AFK Shipwrecks draws where those are, so you don't have to guess.

## The boxes

![Sailing into a double spot: the reach boxes, one hook in, then both, and Parked](https://raw.githubusercontent.com/wiki/Brettgod1355/AFK-Shipwrecks/images/parking.webp)

- **Yellow box round a wreck:** the water a hook can reach it from. It turns gray once the wreck has sunk.
- **Green box:** where two yellow boxes overlap, so a hook parked there works both wrecks. It's labeled
  "Double spot", with how many of your hooks are in it.
- **Parked:** once every hook on your boat is inside the green box (both on a sloop, the one on a raft or
  skiff), the box changes color and says "Parked". With only one of two hooks in, the label says so and the
  color stays. Nudge the boat until it changes.

The game measures reach from the hook, not the boat, so the boxes are about where a hook has to sit, not
the whole boat.

## Once you're parked

- The yellow boxes go, to clear the view. They come back the moment you drift out.
- 20 seconds after the boat stops, the green boxes go too (at login as well), and come back the moment the
  boat moves.
- The words "Parked in double spot" stay in the middle of your boat while every hook is in it.

## A double spot is a place, not a moment

The green box shows whenever its two wreck sites are in view, whether both wrecks are up, only one, or
neither, since the next wreck rises on the same tile. So you can park and wait.

## Wreck markers

Wrecks within your level get a small box on the tiles they stand on: cyan while the wreck is up, gray once
it has sunk. With the timer written above each one, you can tell at a glance which wrecks are up and how long
they have, without a big outline in the way. **Mark wrecks** chooses:

| Choice | Draws |
|---|---|
| **Tile and area** (default) | The tile box, plus the yellow reach box until you're parked |
| Tile | Only the tile box |
| Hull and area | An outline round the wreck's hull, like the game's own hover outline, plus the reach box |
| Hull | Only the hull outline |
| Area | Only the reach box |
| Off | Nothing; the timers still show up or sunk |

The tile box is much lighter for your client to draw than the hull outline, which traces the wreck's whole
model.

## Only where it's useful

The outlines, boxes and wreck timers only show on your own boat, and only when it has a salvaging hook, so a
boat set up for something else keeps a clear view.

## The honest caveat

The reach is taken as 8 tiles, from other plugins' observations; it hasn't been confirmed from the game's own
code, so a box edge may be a tile off. If your hook sits in a green box and only one wreck is being worked,
please [tell me](https://github.com/Brettgod1355/AFK-Shipwrecks/issues) and I'll fix the number.

## Settings

Wrecks and parking: Mark wrecks; Wreck reach color; Hide reach boxes once parked; Double spot boxes; Double
spot color; Parked color; Label double spots; Hide double spot boxes after; Say "Parked" after hiding; Fill
the boxes; Draw markers under objects **(2.3)**, which puts the boxes under the boats, wrecks and people instead of
over them. See [Settings](Settings#wrecks-and-parking).
