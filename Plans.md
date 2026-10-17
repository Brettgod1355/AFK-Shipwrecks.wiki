# Plans

What's coming, what I'm thinking about, and what I've decided against. Plans change; nothing here is a
promise until it's in a release. Got an idea? [Open an issue](https://github.com/Brettgod1355/AFK-Shipwrecks/issues)
or ask on [Discord](https://discord.gg/c85DK83jWx).

## Working on

- **2.2**: your next step lights up on deck (the salvaging station or hold while you carry salvage, then
  the hold or a hook, and the station as soon as you take salvage out of the hold), a small tile box under
  each wreck instead of the hull outline, no repeat full-hold alerts while you sail to the bank, each boat's
  hold size remembered at login, a more accurate count right after you close the hold, and less work every
  frame.
  Being tested now.
- **Crystal extractor**: a timer and a ready alert. Waiting until I've unlocked it myself, so I can test it
  properly.

## Thinking about

- Loot stats: what each wreck type gave you, and who hooked it.
- The value of what's in your hold.
- Showing which hook reaches which wreck.

## Decided against

- **Anything that clicks or swaps menus for you.** The plugin points; you click. That keeps it within
  Jagex's rules for third-party clients.
- **Shared "which worlds have wrecks up" data.** It would need a server and information about other players.
- **Its own world map markers.** RuneLite's World Map plugin already shows every salvaging spot and its
  level.
