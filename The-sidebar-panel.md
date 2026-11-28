# The sidebar panel

AFK Shipwrecks adds its own panel to RuneLite's sidebar, with four tabs. Turn it off with **Show sidebar**.

## Spots

At the top, three blocks you can fold away (each remembers whether it's folded, per character):

- **Tools:** Test alert (fires the full-hold notification and banner, so you can check your setup), Forget
  rates (throws away what the timer has learned about your crew's speed), and Clear route.
- **Docks:** the nearest dock you can use, and the nearest where your crew bank the hold. See below.
- **Session:** how much has been salvaged, the Sailing XP, holds filled, and time spent waiting for wrecks at
  a spot since the client started.

Then the list of all 29 salvaging hotspots:

- **Filter** by wreck, down to the ones your level allows, or to your favorites.
- **Sort** by wreck or nearest first.
- Each spot shows the Sailing level it needs, where it sits from the nearest port ("Barracuda salvage, 25
  tiles south-west of Ruins of Unkah") and how far it is from you **by sea**: the plugin carries a small map
  of the water and measures the voyage round headlands rather than the straight line across. It's a few tiles
  out at most, and only shows once you're on the water or at a dock.
- **Map** centers the world map on the spot. The map can only be moved while it's open, so if it's closed the
  plugin remembers the spot and jumps there the moment you open the map.
- **Route** hands the spot to the Shortest Path plugin to draw the way there. Without Shortest Path installed
  and switched on, the panel says so in red, and so does your chat.
- **The star** pins a spot to the top.
- **Auto** marks the one spot to route to by itself whenever you step from a dock onto your own boat. Logging
  in aboard, hopping and leaving the boat at sea don't count as boarding.

A route is cleared once you pull up to one of the spot's wrecks or step off your boat. The dropdowns,
favorites and the Auto spot are remembered per character.

The list uses the same hotspots RuneLite's own World Map plugin draws its salvaging icons from, so it agrees
with your map. Hovering those icons already names the salvage and its level, so the plugin adds no map
markers of its own.

## Docks

The Docks block names two:
- **The nearest dock you can use:** each of the 61 docks carries the Sailing level (not boostable) and quest it
  needs, from the wiki. A nearer dock you don't qualify for yet is named with what it needs.
- **The nearest where your crew bank the hold:** one with a bank deposit box, where your first crewmate banks
  the hold's contents as you step off (21 of the 61). Left out when the dock you can use is itself one of these.
  **(2.5.1)** The bank boat in the Barracuda Belt is no longer named here: it banks your own items, not the
  hold (in 2.5 it was listed by mistake).

Each has its distance and its own Map and Route buttons. Afloat, distances are by sea; ashore, as the crow
flies, since you'd walk. Some things the client can't see (a first visit to Kourend or Varlamore, the items
worn for Entrana, the raft for Wyrmscraig Cavern) are shown rather than checked.

## Sorting

Each inventory sorting list (Keep, Deposit, Alch, Drop) with what you've marked, each with an × to remove
it, plus **Add suggested drops**. See [Sorting and your next step](Sorting-and-your-next-step).

## Tips

At the top, **Full guide on the wiki** opens this wiki in your browser.

Then **Find a setting**: type a word and it lists the matching settings and which section each is in. It
forgives wording: "highlighting" finds "highlight", "turn off the highlights" finds the same as "highlight", and
highlight, outline and box find each other.
Then short explanations of the boxes, the buttons and the rest.

## Feedback

Big buttons to the [GitHub issues](https://github.com/Brettgod1355/AFK-Shipwrecks/issues) and the
[Discord](https://discord.gg/c85DK83jWx). They only open your browser; the plugin itself sends nothing.

## Settings

Sidebar: Show sidebar; Show nearest docks; Only docks I can use; Auto route when boarding. See
[Settings](Settings#sidebar).
