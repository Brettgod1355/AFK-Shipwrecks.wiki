# Sorting and your next step

Salvaging fills your inventory with salvage and junk. AFK Shipwrecks boxes each item by what to do with it,
and outlines where to go next on deck. It never drops, alchs or moves anything for you.

## The four boxes

| Box | Color | Means |
|---|---|---|
| Deposit | cyan | Put it in the cargo hold |
| Alch | green | High-alch it |
| Drop | red | Drop it |
| Keep | sage (outline only) | Leave it; off unless you turn on **Box kept items** |

**(2.5)** With **Box the last alch** on, the last copy of each alch item is boxed yellow instead of green, so you
can see which one to alch. With **Only the last alch** on, the earlier copies get no box at all, so only the yellow
ones show.

## What gets a box by itself

With nothing marked, only two kinds of item get a box:
- **Cannonballs**, plain bronze to dragon, are Deposit. Never noted ones: the hold refuses them.
- Items that **alch for 1,000 gp or more** are Alch. Change the amount with **Alch from**.

Everything else gets no box, and nothing is ever Drop until you mark it. Repair kits, fish and the other
things the hold takes are never called an alch either: the plugin knows them from the wiki's list and learns
the game's own answer every time you open the hold.

## Marking items yourself

- **Shift-right-click** an item: its AFK Shipwrecks entry opens to Keep, Deposit, Alch, Drop and Unmark.
  Only on your own boat (anywhere, if the boxes are set to show everywhere). These menu entries send nothing
  to the game.
- Or add an item by name in the sidebar panel's **Sorting** tab, and take marks off there with the ×.
- Marking an item Alch yourself boxes it whatever its alch value; the threshold only decides for items you
  haven't marked.
- **Add suggested drops** in the Sorting tab adds 74 items most players drop (logs, planks, nails, bars, low
  runes, raw fish, fishing gear, seeds, uncut gems, seaweed, rings and the like; none alchs for 1,000 gp or
  more) as your own marks, after asking. Anything you already put in a list is left alone.
- The default cannonballs are listed under Deposit with an × too; remove one and marking it Deposit again
  brings it back.

Your marks are shared across your characters.

![Shift-right-click on a plank: the AFK Shipwrecks entry opens to Keep, Deposit, Alch and Drop in their box colors; Drop puts a red box on both planks](https://raw.githubusercontent.com/wiki/Brettgod1355/AFK-Shipwrecks/images/mark-to-drop.webp)

## While the cargo hold is open

Only the Deposit boxes show, in the inventory panel beside the hold, so what to deposit stands out right
where you deposit it. The salvage inside the hold gets a box too, so it's easy to find among the cannonballs
and kits. Take salvage out and the salvaging station lights up straight away, so you can click it to
sort without closing the hold first.

## Your next step on deck

On your own boat, the plugin outlines where to go next:

1. **Carrying salvage:** the salvaging station gets an amber outline (the cargo hold, if your boat has no
   station yet). It gets brighter once your inventory is full off the hook, since hooked salvage is being
   lost. Nothing lights while you're still hooking with room left.
2. **After sorting:** drop your Drop items and alch your Alch items first. Nothing lights until you have.
3. **Then:** the cargo hold lights up in the Deposit color for anything to deposit.
4. **Nothing left to do:** with a wreck in reach, it lights the cargo hold if it holds enough salvage to fill
   your free inventory, otherwise a hook in green, so you know whether to go again from the hold or get on a
   hook yourself. It picks a free hook, or else the one your weakest crewmate is on (clicking a hook a
   crewmate is working sends them off to rest). It counts the hold's salvage from the last time you opened it
   plus what your crew have brought in since, and remembers it for each boat when you log out; on a boat
   whose hold it has never seen open, both light until you open it. With no
   wreck in reach, the hold lights if there's salvage in it.
5. Open the hold and close it without taking anything, and only the hook stays lit, unless the hold
   could fill your free inventory: then a look inside (to check the count) keeps the hold lit. Once you're
   hooking at a wreck, nothing is lit until your inventory needs emptying.
6. While the hold is open, only the station shows, as soon as you take salvage out, so you can click it to
   sort without closing the hold first.

Keep boxes never hold a step back. It's all just outlines; you do every click.

![Dropping and alching, the cargo hold lighting up, withdrawing, then the salvaging station lighting up](https://raw.githubusercontent.com/wiki/Brettgod1355/AFK-Shipwrecks/images/next-step-hold-station.webp)

![Dropping, alching and depositing, then a hook lighting up in green because the hold hasn't enough salvage to fill your inventory](https://raw.githubusercontent.com/wiki/Brettgod1355/AFK-Shipwrecks/images/next-step-hook.webp)

## Settings

Inventory sorting: Box inventory items; Show boxes (where); Alch from; GE beats alch by;
Shift-right-click to mark; Box kept items; Box the last alch, Only the last alch and Last alch color (2.5);
Box salvage in the hold; the four colors. See
[Settings](Settings#inventory-sorting).

Next step highlights: Salvage highlight; Hook highlight; Empty hook crew highlight. Set
the first two to Off and switch the third off to turn every highlight off. See
[Settings](Settings#next-step-highlights).
