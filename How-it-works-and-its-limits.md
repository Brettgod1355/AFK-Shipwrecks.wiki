# How it works and its limits

Here's the honest version, because a countdown invites more trust than a counter. Everything comes from game
state your client already has: no web requests other than RuneLite's own world list, no accounts, nothing
sent anywhere, and it never clicks anything for you.

## 1. The hold count

The game only sends the hold's contents while the hold interface is open. Between openings the plugin keeps a
tally:
- one for each crewmate line *"Managed to hook some salvage!"*;
- one for each Sailing XP drop that matches a crewmate's share (a crewmate earns you 10% of the wreck's XP
  per point of deckhandiness, so the size of the drop says who earned it; this is how Cabin Boy Jenkins, who
  only says "Wooo", is counted);
- your own deposits and withdrawals, from your inventory changing.

The tally is remembered per boat, and from 2.2 the hold's size too, so the counter has its total as soon as you
log in.
Opening the hold resyncs it instantly. If the tally ever says full but the crew keep bringing salvage in, the
overlay says the tally has drifted and asks you to open the hold.

While a window is open (the cargo hold, the bank, a level-up message you haven't closed), the game holds the
crew's XP back and pays it in one lump when you close it ("You gain some experience by watching your crew
work."). **(2.2)** The lump no longer counts again the salvage already counted from crew lines while it was
held back, and a sort at the station that happens to land on the ghost's wail is no longer taken for his
salvage. Both used to leave the count one or a few high until you opened the hold. Opening the hold in the very
second a salvage lands can still show it one higher than the count for a moment; the hold's own number wins.

## 2. The rate

It starts from the wiki's success tables for your wreck, hook and Sailing level and learns a correction from
what actually arrives, remembered per wreck between sessions. Expect the first countdown to be within about
20%; it tightens over the next quarter hour.

## 3. Wreck timers are ceilings

A wreck's clock starts when *any* player first salvages it, which your client can't see. "Sinks in ≤ 2:40"
means no later than that, counted from the moment the plugin first saw it worked.

## 4. Respawns

When a wreck sinks the next one rises somewhere in the area, not necessarily next to you. The plugin can't
predict when your site refills; it measures how often a wreck has been up and shows how long you've waited.
That's why the salvaging worlds are worth it.

## 5. Your own hook stops

When the wreck you're on sinks, you stop and don't restart, unlike your crew. The plugin tells you; it can't
click for you.

## 6. Crewmate stats

From the game's crew table, with the wiki's figures as a fallback and a middling guess for anyone it can't
place. A keg of whirlpool surprise is taken into account.

## 7. Only your own boat

On someone else's boat you get one notification when their crew say the hold is full, and nothing else: no
timer, no counter, no reminders. Barracuda Trials, trawling and courier cargo aren't tracked.

## 8. Fully AFK still means touching the client

The game logs you out for idling. The overlay warns when the hold will outlast that, and a notification comes
a minute before.

## 9. Things that need confirming in game

The player animations for salvaging and sorting, the crew assignment values for the two sloop hooks, and the
hook's reach (taken as 8 tiles, which the double spot boxes rest on) come from other plugins' observations
and the wiki rather than the game's code. If you find a case where the plugin is consistently wrong,
[tell me](https://github.com/Brettgod1355/AFK-Shipwrecks/issues) what you were doing and I'll chase it.

## Settings and marks across characters

Favorites, dropdown choices, folded sidebar blocks and the Auto spot are kept per character, filed against
the id Jagex gives the account rather than its name, so a name change keeps them. Your Keep, Deposit, Alch
and Drop marks are shared across your characters; each character's marks are kept under their own id and the
lists show them all together, so two clients open at once never overwrite each other.

One catch with two clients open: RuneLite only downloads settings when a client starts, so the other client
shows a new mark after a restart. If you unmark an item on one client, then mark something into the same list
on the other before restarting it, the item comes back. Restart the other client after unmarking to avoid it.
