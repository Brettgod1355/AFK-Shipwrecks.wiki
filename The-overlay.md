# The overlay

A small panel at the top of the game while you're on your own boat and a wreck site is in view (or whenever
you're aboard, if **Show overlay** is set to always). Alerts and banners show either way.

```
Hold full in about   52 min
                  at 2:32 PM
Cargo hold          188/240
Hooks    Jenkins, Jolly Jim
Wrecks   2 up - last sinks in ≤ 1:20
```

![The overlay appearing at the top of the game as the boat comes into reach of a wreck site](https://raw.githubusercontent.com/wiki/Brettgod1355/AFK-Shipwrecks/images/overlay-appears.webp)

- **Hold full in about:** the [countdown](Timers#countdown-to-a-full-hold). Always a forecast, hence "about".
  Early on it rests mostly on the published tables and firms up after about 25 salvages.
- **at 2:32 PM:** the time of day it'll be full (12-hour or 24-hour).
- **Cargo hold:** used of total, slots left, or percent full, as you choose. The count can also be written on
  the cargo hold itself.
- **Hooks:** who's on each salvaging hook.
- **Wrecks:** how many wrecks are in reach and how long the longest has left at most.

## Other lines you may see

| Line | Means |
|---|---|
| `open the cargo hold once to start` | It needs one real count to work from. |
| `Waiting for a wreck  1:20 so far` | Nobody can salvage until a wreck rises. The clock counts time at the spot, not the voyage there. |
| `Left to salvage  34 min` | What remains once a wreck rises. A "~" means it's still early (fewer than about 25 salvages seen). |
| `no wreck site in reach` | On the way, with nothing in reach. |
| `Next wreck here in ≤ 3:20` | The latest the next wreck can rise at your spot. See [Timers](Timers#the-next-wreck-at-your-spot). |
| `Hooks  Jenkins - 1 empty (no crewmate can use it)` | A hook is standing empty. |
| `Swap ...` | A better crewmate is free. |
| `Crew stopped  Sailing level too low (needs 87)` | Your level, boosted or not, is below the wreck's. |
| `Hold  full by the tally; open it to check` | The running count says full, but nothing has confirmed it. |
| `Hold  tally has drifted; open it to resync` | The crew kept bringing salvage in, so the count was high. It stays until you open the hold or a crewmate says it's full, without alerting again. |
| `Timer  crew do not seem to be salvaging` | Far more salvage was expected than has arrived. Check the hooks are really in range of the wreck. The last countdown stays up meanwhile. |

## When it steps aside

The overlay and the flashing notices hide while a game interface fills the middle of the screen (the cargo
hold, a skill guide, the quest journal, a diary, the collection log, the settings, the world map) and come
back when it closes.

## Settings

Overlay: Show overlay; Show timer; Show clock time; Clock format; Show cargo counter; Counter shows; Count on
the hold; Show hooks line; Show wrecks line; Text size (100% by default; 150% before 2.3); Countdown infobox. See
[Settings](Settings#overlay).
