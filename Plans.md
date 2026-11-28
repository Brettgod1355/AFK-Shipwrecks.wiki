# Plans

What's coming, what I'm thinking about, and what I've decided against. Plans change; nothing here is a
promise until it's in a release. Got an idea? [Open an issue](https://github.com/Brettgod1355/AFK-Shipwrecks/issues)
or ask on [Discord](https://discord.gg/c85DK83jWx).

## Planned

- **Crystal extractor**: a timer, overlay and a ready alert. - I have not unlocked this yet.


## Working on

**2.5.1**, being tested now:

- **The bank boat is no longer named as a place to bank the hold.** It banks your own items, not the hold, so
  near it the sidebar now names the nearest dock where your crew bank the hold, such as Deepfin Point.

## Thinking about

- Loot stats.
- The value of what's in your hold.

## Decided against

- **Drawing the boxes on the water under the boats and wrecks.** Overlays always draw on top of the game, so it
  means cutting the boats' shapes out of the boxes every frame. The game only gives rough outlines, so it looked
  blocky and cost frames; tried for 2.3 and dropped.
- **Shared "which worlds have wrecks up" data.** It would need a server and information about other players.
