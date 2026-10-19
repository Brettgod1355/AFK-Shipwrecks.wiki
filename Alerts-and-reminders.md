# Alerts and reminders

Every alert in AFK Shipwrecks is a normal RuneLite notification, so it can play a sound, show a tray popup,
flash the screen or bring the client to the front: whatever you set. The **Default notification** setting at
the top of the plugin's settings decides how they're all sent, unless an alert's own setting is off or set to
custom with its cog. Leave it plain and RuneLite's own notification settings apply; make it custom once and
every alert follows it.

## Full hold

When the hold is completely full: a notification and a big red banner at the top of the game.

- **Early warning:** with 5 slots left (your number; 0 turns it off), an orange banner and a notification,
  with or without a sound.
- **Repeat:** off by default. Set it and the alert repeats while the hold stays full. Repeats wait
  while your boat is moving, so sailing a full hold to the bank is quiet; they pick up a full interval after you stop.

**Settings:** Full hold (all four); Banner (show, flash, size, how long, colors).

![The orange CARGO HOLD NEARLY FULL banner and a screen flash as the count reaches 200/210](https://raw.githubusercontent.com/wiki/Brettgod1355/AFK-Shipwrecks/images/hold-nearly-full.webp)

![The nearly-full banner counting down the last seconds, then the red CARGO HOLD FULL banner at 210/210 and its flash](https://raw.githubusercontent.com/wiki/Brettgod1355/AFK-Shipwrecks/images/hold-full.webp)

Both alerts can play a sound as well, your own if you like: the cog on the full alert's
**Full-hold notification** setting (**(2.3)**; "Notification" in 2.2) picks it, and the early warning has its own **Play sound** switch (see
[Settings](Settings#full-hold)).

## Hook reminders

- **Hook empty, crewmate free.** You stepped off a hook to sort and didn't hand it over. After the grace
  period (10 seconds by default; using the cargo hold buys a little more): "A salvaging hook is empty. Assign a
  crewmate to it." Repeats every 60 seconds until you do. The grace is always the one you set, sorting or not.
- **Where to click.** With that reminder, a flashing green box marks each click in turn: the Sailing tab,
  Facilities, the empty hook's Assign button, then the free crewmate with the most deckhandiness for that
  hook (and the scrollbar or Back when that's in the way). Boxes only; every click is yours. The boxes
  start as soon as you've left the hook and started sorting, without waiting for the reminder; the reminder
  itself still waits the grace, in case you forget.
- **Your hook is idle.** A wreck is up, a hook is empty and only you can take it (no crewmate aboard has
  enough deckhandiness), for example after the wreck you were on sank. Unlike your crew, you don't start
  again by yourself. **(2.3.1)** Standing at your own hook after its wreck sank always gets this one, never "assign a
  crewmate", even with a spare crewmate aboard; before a wreck rises, nothing is said.

These only fire at a salvaging spot, with a wreck site, up or sunk, within reach of your hooks. An empty hook
on the way there, or at a dock beside the spots, is your business.

**Settings:** Crew and hooks → Hook empty, crewmate free; Your hook is idle; Grace period; Remind again
every. Next step highlights → Empty hook crew highlight. **(2.3)** In 2.2 all of these are under
Reminders, the repeat is called "Repeat every" and the highlight "Show where to click for an empty hook".

![The HOOK EMPTY banner and a screen flash, then green boxes leading to Cabin Boy Jenkins until he's back on the hook](https://raw.githubusercontent.com/wiki/Brettgod1355/AFK-Shipwrecks/images/hook-empty.webp)

![Leaving the hook to sort: green boxes on the Sailing tab, Facilities, the Assign button and the best free crewmate](https://raw.githubusercontent.com/wiki/Brettgod1355/AFK-Shipwrecks/images/where-to-click.webp)

## Crew reminders

- **Better crewmate free.** A crewmate with more deckhandiness is idle while a weaker one works a hook. Once
  the pair has stood ten seconds it says who to swap, and a Swap line on the overlay stays until you do. With
  **Flash the swap on screen** on, a flashing "SWAP CREW" notice stays too (on by default before 2.3; off for new
  installs from **(2.3)**). Only when every hook is manned; an empty hook comes first.
- **Crew stopped: level too low.** Your Sailing level, boosted or not, dropped below what the wreck needs.
- **Boost warning.** Before a boost wears off below the wreck's level, after the crew stop, or both (both by
  default). Sent the same way as "Crew stopped: level too low".
- **Crew stopped at a wreck.** The crew stopped bringing salvage in although a wreck they can work is
  right there. The game shows nothing for this; nudging the boat or assigning them again usually starts them.

**Settings:** Crew and hooks → Better crewmate free, Flash the swap on screen, Crew stopped: level too low, Boost
warning, Crew stopped at a wreck. **(2.3)** Under Reminders in 2.2, the last one called "Crew stopped, wreck in
reach".

## Wrecks

- **Waiting for a wreck** (off by default): once every wreck in reach has been down ten seconds, with the
  latest the next can rise when that's known.
- **A wreck rose** (off by default): a wreck came up in reach after you waited. Your crew start on it by
  themselves; your own hook doesn't.
- **Salvaging world alert:** see [Timers](Timers#salvaging-worlds).

![Waiting over three minutes for a wreck on an ordinary world: the orange NOT A SALVAGING WORLD notice, and the overlay's Tip line naming worlds 596 and 597](https://raw.githubusercontent.com/wiki/Brettgod1355/AFK-Shipwrecks/images/not-a-salvaging-world.webp)

## Everything else

- **Danger** (on, always with a sound): while you're parked at a salvaging spot on your own boat, the boat
  taking damage, you being hit, or poison. At most once every 30 seconds. A red DANGER notice flashes
  mid-screen too, for ten seconds after the last hit or until a poison is cured.
- **Done sorting at the station** (off by default): five seconds after the game says you've no more salvage to
  sort, unless you've clicked anything since. For when you've wandered off.
- **Idle logout coming:** see [Timers](Timers#idle-logout).
- **On someone else's boat** you get one notification when their crew say the hold is full, and nothing else.

## Keeping the chat and the screen tidy

**Hide crew text** (Salvage spots) **(2.3)**: hides the text over every crewmate's head, yours and other
boats' ("Managed to hook some salvage! I'll put it in the cargo hold.", "Wooo wooo."), players' orders to their crew
over their heads ("Jenkins, take a rest!", "..., take control of the helm!"), and your own orders in the chat box,
so a busy spot stays readable; the hold count still reads every line. Everything else players say stays. Choose
**Salvage spots** (crews talk as normal anywhere else), **Everywhere**, or **Off**. Before 2.3 this was the
switch "Hide crew orders in chat", which kept your own orders out of the chat box at a spot; if you had it off, it
stays off.

## Testing your setup

The sidebar panel's **Test alert** button fires the full-hold notification and banner, so you can check the
sound and popup without waiting for a full hold.
