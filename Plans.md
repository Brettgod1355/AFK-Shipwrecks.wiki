# Plans

What's coming, what I'm thinking about, and what I've decided against. Plans change; nothing here is a
promise until it's in a release. Got an idea? [Open an issue](https://github.com/Brettgod1355/AFK-Shipwrecks/issues)
or ask on [Discord](https://discord.gg/c85DK83jWx).

## Planned

- **Crystal extractor**: a timer, overlay and a ready alert. - I have not unlocked this yet.


## Working on

**2.3.2**, being tested now:

- **The count on the hold sits in the middle of the hold,** not floating above it, with its own **Cargo hold** settings:
  what it reads, its size, and its colors (neon green to yellow to red as it fills, steps at your warning, or one color).
- **If you also use the Sailing plugin,** once each login at a salvaging spot one chat line says which of its settings
  show the same things as AFK Shipwrecks (the hold count, the wreck outlines) and where to turn them off. It's the new
  **Plugin conflicts** setting, in a new **Chat messages** section with Say when updated.

## Thinking about

- Loot stats.
- The value of what's in your hold.

## Decided against

- **Drawing the boxes on the water under the boats and wrecks.** Overlays always draw on top of the game, so it
  means cutting the boats' shapes out of the boxes every frame. The game only gives rough outlines, so it looked
  blocky and cost frames; tried for 2.3 and dropped.
- **Shared "which worlds have wrecks up" data.** It would need a server and information about other players.
