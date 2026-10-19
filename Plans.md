# Plans

What's coming, what I'm thinking about, and what I've decided against. Plans change; nothing here is a
promise until it's in a release. Got an idea? [Open an issue](https://github.com/Brettgod1355/AFK-Shipwrecks/issues)
or ask on [Discord](https://discord.gg/c85DK83jWx).

## Planned

- **Crystal extractor**: a timer, overlay and a ready alert. - I have not unlocked this yet.


## Working on

**2.3**, being tested now:

- **Hide crew text** (the setting that was "Hide crew orders in chat"): at a salvaging spot, no text over any
  crewmate's head, yours or other boats', and no crew orders over other players, so it stays readable; or
  everywhere you sail, or off. If you had the old setting off, it stays off.
- **A more accurate hold count:** a Deposit-all you click away from, or drop or pick something up on the way
  to, is counted right.
- **Where to click:** the green box lands on the crewmate or Assign button that's mostly in view, not on the
  scrollbar beside it.
- **Double spot boxes hide sooner:** 10 seconds after you stop instead of 20, for new installs; if you already
  have the plugin, your setting stays as it is.
- **Tidier settings:** the hook and crew reminders get their own **Crew and hooks** section, the wreck timers join
  **Wrecks** (was Wrecks and parking), and the station, hold and hook outlines get a **Next step highlights**
  section, so they're easy to find and turn off. Look-alike names are clearer ("Repeat alert every",
  "Remind again every", "Full-hold notification"), and every name fits beside its box (the long ones are
  shorter: "Salvage highlight", "Hook highlight", "Empty hook crew highlight", "Crew stopped at a wreck",
  "Hide doubles after", "GE beats alch by"). Hover text wraps instead of running off the screen. Nothing you've
  set changes.
- **Quieter for new installs:** the clock time and hooks line start off, the text starts at 100% (was 150%), and
  the flashing SWAP CREW and salvaging world notices start off (their notification and chat tip stay). If you
  already have the plugin, your settings stay as they are.
- **A look in the hold keeps it lit:** opening the cargo hold just to check the count no longer switches the
  highlight to a hook while the hold could fill your inventory.
- **Find a setting understands more ways of asking:** "highlighting", "boxes" or "turn off the highlights" now find
  the right settings.
- **New videos on the plugin's page**, already in the [Gallery](Gallery).

**2.3.1**, a fix after 2.3 (2.4 if features join it):

- **No false empty-hook alarm when your wreck sinks:** standing at your own hook when its wreck sinks no longer
  says to assign a crewmate. Nothing is said until a wreck rises; then "Your hook is idle" says to click it.

## Thinking about

- Loot stats: what each wreck type gave you, and who hooked it.
- The value of what's in your hold.

## Decided against

- **Drawing the boxes on the water under the boats and wrecks.** Overlays always draw on top of the game, so it
  means cutting the boats' shapes out of the boxes every frame. The game only gives rough outlines, so it looked
  blocky and cost frames; tried for 2.3 and dropped.
- **Shared "which worlds have wrecks up" data.** It would need a server and information about other players.
- **Its own world map markers.** RuneLite's World Map plugin already shows every salvaging spot and its
  level.
