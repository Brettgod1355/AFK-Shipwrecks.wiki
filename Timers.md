# Timers

AFK Shipwrecks keeps several clocks running while you salvage. All of them are forecasts or upper limits,
never promises; [How it works and its limits](How-it-works-and-its-limits) explains why.

## Countdown to a full hold

"Hold full in about 52 min", with the time of day it'll be full if you like ("at 2:32 PM"). Under ten
minutes it counts in seconds.

It's built from the game's published salvage chances for your wreck, your hooks and your Sailing level, then
corrected by what your crew actually bring in. So it shows a number from the first tick and gets better as
it goes: expect the first countdown to be within about 20%, tightening over the next quarter hour. What it
learns about your crew's speed is remembered per wreck between sessions; **Forget rates** in the sidebar
panel's tools throws that away.

It only counts what's in the hold:
- Salvage you hook yourself counts once you deposit it, and never if you sort it at the station.
- Salvage you withdraw to sort is never counted; sorting shows its own little countdown.

When no wreck is up, the countdown pauses and says so rather than guessing: you'll see "Waiting for a
wreck" with how long you've waited, and "Left to salvage" with what remains once one rises.

**Settings:** Overlay → Show timer, Show clock time, Clock format, Countdown infobox.

## Wreck timers

A wreck lasts about a fixed time once anyone starts salvaging it, from one minute for a small wreck to four
for a merchant (the OSRS Wiki's figures). Each wreck in view gets its time written on it:

- **"Sinks in ≤ 1:20"** (cyan) while it's up.
- **"Sunk - next ≤ 0:45"** (gray) on a sunk one: the latest the next wreck can rise there. It says "maybe
  next" when another sunk site in view could take the rise instead.
- **"no clock yet"** for a wreck nobody has been seen working. A wreck's clock starts when the plugin first
  sees a boat beside it, or when your own hook rolls on it.

The ≤ matters: the clock starts when *anyone* first salvages the wreck, which your client can't see, so the
real time is never later than shown and often sooner.

The overlay's wrecks line shows how many wrecks are in reach and how long the longest has left.

**Settings:** Wrecks → Timers on wrecks, Show what the plugin sees; Overlay → Show wrecks line. **(2.3)** In 2.2
the first two are under Wreck tracking.

## The next wreck at your spot

The wrecks of an area share one pool: one rises the moment another sinks. While you wait, the overlay says
when the next one can rise at your spot, for example "Next wreck here in ≤ 3:20". "likely" is added when
another empty site in the area could take the rise instead. Lifetimes are the wiki's averages, so a wreck can
outlive its clock: the line then says "any moment", and a minute later the plugin drops it until the wreck
is seen worked again. Where nobody is working the other wrecks there's nothing to go by, so there's no line.

## Salvaging worlds

On the official salvaging worlds (596 and 597, plus any you add) every wreck site is being worked, so a sunk
wreck near you is replaced quickly. Elsewhere your crew can sit idle a long time. The plugin measures how
much of the time a wreck has been up and folds that into the countdown.

If you've been waiting a while on an ordinary world it mentions the salvaging worlds once in chat. With
**Salvaging world alert** on, a flashing notice also sits in the middle of the screen until a wreck is up or you
hop (on by default before 2.3; off for new installs from **(2.3)**).

**Settings:** Salvaging worlds → Salvaging worlds, Salvaging world tip, Salvaging world alert.

## Idle logout

If the hold will take longer to fill than you have left before the game logs you out for idling, the
overlay shows that too. A minute before the logout it sends a notification while you're on your own boat,
once per idle stretch. It can't press a key for you.

**Settings:** Reminders → Idle logout coming, Warn before logout.

## The countdown infobox

Optionally, the time to a full hold as one of RuneLite's small infoboxes, with AFK written above the time
and the detail on hover. It stays in view with the overlay hidden. Off by default.

**Setting:** Overlay → Countdown infobox.
