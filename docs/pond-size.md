# How big the ponds are, and what that rests on

A grown neighbourhood gives each lot a pond of **5 to 10% of the ground whose rain reaches it, or of the lot itself if that is larger**. The generator uses this range as a starting assumption. It has not been checked against local runoff or storage needs. Nothing here shows that the ponds prevent flooding.

| | |
|---|---|
| Set in | `WETLAND` in `app/engine/plan/lotnature.ts` |
| Where in the range | 5%, rising to 10% with how much rain or monsoon matters at the site |
| Measured against | The larger of the lot and the ground draining to it. Each piece of ground counts for the first lot its rain reaches |
| Held to | The open ground left once the lot's programme has what it needs |
| Not covered | A sewage plant's lot, whose spare ground is all wetland. The one-plot page, where the share is 0 to 15% of the plot and the search chooses it |

## What the sources say

Opened on 30 December 2026.

| Source | Cited before for | What it says | Now |
|---|---|---|---|
| WEF Stormwater, 2014 | Peaks clearly drop at 5 to 10% wetland | Nothing of the kind. A model of one prairie basin: wetland back to its old extent lowers the 2011 peak by nearly a third | Kept, for that |
| Landscape Architect, 1997 | 7% of the upper Mississippi basin, Hey and Philippi 1995 | Neither the figure nor the authors. It gives other shares, credited to a third party | Removed |
| Hey and Philippi 1995, abstract | (not cited) | Asks for at least 13 million acres of wetland. No share is given in the abstract | Not used |
| Walters and Babbar-Sebens 2016, abstract | 1.5% of the land cuts peaks by 15 to 20% | Yes: up to that much, in a model of one farm basin, where those wetlands take runoff from 29% of the land | Kept |
| EGU26-20280 | Gains small until wetland nears 5 to 10% | **Couldn't be opened**: the publisher's system was offline | Removed until read |
| Georgia Tech guide, reporting Novitzki 1979 | 40% lakes and wetland, much lower flood flows | Yes, by as much as 80%, as the guide reports it. **The 1979 paper wasn't opened** | Kept, as a report |

All of these are about river basins. None is about a pond on one lot.

## For a hydrologist, before the method changes

For the storm a place designs for, how much must one lot hold back, given the runoff of the ground draining to it, its soil, a safe depth and where the pond empties? And does holding it there lower the peak downstream, or delay it into a later one?

Changing the method would redraw neighbourhoods, so it needs a version number of its own. Saved designs should keep the rule they were grown with.
