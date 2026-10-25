# Using it with other plugins

AFK Shipwrecks works fine next to other Sailing plugins, and it needs none of them. A few features overlap,
though, and two plugins drawing the same thing in the same place just means clutter. Here's what overlaps,
how ours approaches it, and which setting to turn off on either side if you'd rather see only one.

## The Sailing plugin

Most players have the Sailing plugin installed, and it does a lot that AFK Shipwrecks doesn't (crew,
cargo crates, the crystal extractor and more). Keep it on. Two things overlap while salvaging:

### The count on the cargo hold

Both plugins can write the hold's count on the cargo hold itself.

How AFK Shipwrecks keeps count between hold openings: crewmate salvage lines, the Sailing XP each crewmate
earns (which is how Cabin Boy Jenkins, who only says "Wooo", gets counted), your own deposits and withdrawals
including Quick-deposit on the hold itself, the crew banking the hold at a dock, and the "cargo hold is full"
line. The count and the hold's size are remembered per boat across logins, and opening the hold resyncs it.
I've spent a lot of time testing this against the real hold; see [How it works and its
limits](How-it-works-and-its-limits#1-the-hold-count).

**(2.3.2)** Once each login, the first time you're on your boat at a salvaging spot with both plugins on, AFK
Shipwrecks says in chat (Chat messages > **Plugin conflicts**, on by default) which of the
Sailing plugin's settings overlap (this count and the wreck outlines below) and where to turn them off.

**To show only one count:**
- Only AFK Shipwrecks': in the Sailing plugin, *Cargo Hold Tracking* → turn off **Item Count**.
- Only the Sailing plugin's: in AFK Shipwrecks, *Cargo hold* (*Overlay* in 2.3.1) → turn off **Count on the hold**.

AFK Shipwrecks' timer and alerts use its own count either way.

### Wreck highlights

Both plugins outline the wrecks.

AFK Shipwrecks puts a small box on the tiles of each wreck within your level, cyan while it's up and gray once
it has sunk, with its timer above it. It also boxes the water each wreck can be reached from, plus green boxes
for double spots that change color and say "Parked" once every hook is in. Once you're parked, the bigger
boxes clear themselves away and only the small tile boxes and timers stay. See
[Parking and double spots](Parking-and-double-spots).

**To show only one set of outlines:**
- Only AFK Shipwrecks': in the Sailing plugin, *Salvaging* → turn off **Highlight Active Locations** and
  **Highlight Inactive Locations**.
- Only the Sailing plugin's: in AFK Shipwrecks, *Wrecks* (*Wrecks and parking* in 2.2) → set **Mark wrecks** to *Area* (keeps
  the reach boxes and double spots) or *Off*.

Fewer things drawn on the water also means less for your client to draw every frame.

## Shortest Path

Not an overlap: AFK Shipwrecks uses it. The sidebar panel's **Route** button and **Auto** spots hand the spot
to Shortest Path, which draws the way there. Without it, everything else still works.

## Idle Notifier

RuneLite's own Idle Notifier doesn't always notice when your crew stop while you're at sea. AFK Shipwrecks
has its own reminders for empty hooks and stopped crew; see [Alerts and reminders](Alerts-and-reminders).

---

*Setting names are as of the versions I checked (Sailing plugin, June 2026). If another plugin renames
something, [let me know](https://github.com/Brettgod1355/AFK-Shipwrecks/issues).*
