# Plans

What's coming, what I'm thinking about, and what I've decided against. Plans change; nothing here is a
promise until it's in a release. Got an idea? [Open an issue](https://github.com/Brettgod1355/AFK-Shipwrecks/issues)
or ask on [Discord](https://discord.gg/c85DK83jWx).

## Planned

- **Crystal extractor**: a timer, overlay and a ready alert. - I have not unlocked this yet.


## Working on

**2.3.1**, being tested now (2.4 if features join it):

- **No false empty-hook alarm when your wreck sinks:** standing at your own hook when its wreck sinks no longer
  says to assign a crewmate. Nothing is said until a wreck rises; then "Your hook is idle" says to click it.
- **The swap reminder says when you caused it:** take the stronger crewmate's hook while a weaker one works the
  other and it says so, and to take the weaker one's hook next time. It comes back each time it happens instead
  of once per session.
- **The SWAP CREW notice stays steady** instead of flashing; "Swap on screen" chooses On, Flash or Off.

## Thinking about

- Loot stats: what each wreck type gave you, and who hooked it.
- The value of what's in your hold.

## Decided against

- **Drawing the boxes on the water under the boats and wrecks.** Overlays always draw on top of the game, so it
  means cutting the boats' shapes out of the boxes every frame. The game only gives rough outlines, so it looked
  blocky and cost frames; tried for 2.3 and dropped.
- **Shared "which worlds have wrecks up" data.** It would need a server and information about other players.
