# Collapsible Classic

**A collapsible Resizable Classic layout.**

Looks like Resizable Classic, but the side panel collapses like Resizable Modern.

<p align="center"><img src="https://raw.githubusercontent.com/SplatterFan/collapsible-classic/master/Media/open-vs-collapsed.png" alt="The classic side panel open on the left and collapsed on the right"></p>

## Getting Started

1. In the game settings, set **Game client layout** to **Resizable – Modern layout**.
2. Turn on Collapsible Classic.

The plugin only does anything in Resizable – Modern. Fixed and Resizable – Classic aren't touched.

## The Side Panel

Click the tab you have open and the panel collapses. The stones stack into two rows in the bottom right corner, and clicking any tab opens it back up.

<p align="center"><a href="https://github.com/SplatterFan/collapsible-classic/blob/master/Media/collapse.gif"><img src="https://raw.githubusercontent.com/SplatterFan/collapsible-classic/master/Media/collapse.png" alt="Collapsing and reopening the side panel"></a></p>

What's included:

- The Classic stone rows, pillars and background around Modern's panel
- Classic tab highlights, including the tapered ones on the corner stones
- A logout stone in the bottom row, with Modern's logout X by the minimap hidden
- The frame stays around the inventory in banks, shops and trades
- Works with the game's **Transparent side panel** setting
- Uses the game's own sprites, so resource packs change the frame too

You can also move the whole panel. Hold **Alt** and drag the bottom row of stones. It still collapses wherever you put it, and **Alt + right-click** on that row puts it back in the corner.

### Pinning Boxes To The Panel

RuneLite lets you pin boxes like Boosts, or one of your orbs, to the side panel so they move with it when it collapses:

1. Hold **Alt** and drag the box next to the panel.
2. Let go of Alt, hold **Shift**, right-click the box and pick **Overlay Origin → Sidepanel**.

If you'd rather pinned boxes stay where they are, turn off **Pinned boxes follow collapse**.

<p align="center"><a href="https://github.com/SplatterFan/collapsible-classic/blob/master/Media/pinned-follow.gif"><img src="https://raw.githubusercontent.com/SplatterFan/collapsible-classic/master/Media/pinned-follow.png" alt="A pinned box staying put, then following the panel after the setting is turned on"></a></p>

## Orbs

The orb features are **off by default**, so turn on **Orb features** to use them. They're meant for keeping your screen clean, not for replacing a full orb plugin. If you want more out of your orbs, [Compact Orbs](https://github.com/its-cue/compact-orbs) works alongside this one.

### Hide What You Don't Need

Every orb, the XP button, the wiki banner, the compass, the multi-combat icon and the minimap can be hidden. You can hide each one in the normal layout, in your moved layout, or in both, so your collapsed screen can be as empty as you want and everything comes back when you switch.

### Move The Rest

Hold **Alt** and a yellow box shows up around each orb, the compass and the minimap. Drag them anywhere. **Alt + right-click** puts one back where it started.

<p align="center"><a href="https://github.com/SplatterFan/collapsible-classic/blob/master/Media/move-orbs.gif"><img src="https://raw.githubusercontent.com/SplatterFan/collapsible-classic/master/Media/move-orbs.png" alt="Hiding some orbs and dragging the rest into a new layout"></a></p>

### Switch Back Any Time

Set a **Default positions hotkey**, or turn on **On-screen toggle** to get a small eye button. Either one flips between your layout and the normal one, and your positions are saved.

<p align="center"><a href="https://github.com/SplatterFan/collapsible-classic/blob/master/Media/hotkey.gif"><img src="https://raw.githubusercontent.com/SplatterFan/collapsible-classic/master/Media/hotkey.png" alt="Switching between the normal orb layout and a moved one"></a></p>

### Only When Collapsed

Turn on **Moved layout only when collapsed** and the orbs stay in their normal spots while the panel is open, then switch to your layout when you collapse it.

<p align="center"><a href="https://github.com/SplatterFan/collapsible-classic/blob/master/Media/moved-when-collapsed.gif"><img src="https://raw.githubusercontent.com/SplatterFan/collapsible-classic/master/Media/moved-when-collapsed.png" alt="The orbs switching to the moved layout as the panel collapses"></a></p>

## Status Bars

There are also optional Hitpoints and Prayer bars that sit over the pillars. They show the skill icon, your current Hitpoints or Prayer points, colours for poison, venom and other effects, and how much the food or potion you're hovering over will heal or restore. You can set them to hide a few ticks after combat ends. If you turn these on, turn off RuneLite's Status Bars plugin so you don't end up with two sets.

## All Settings

### Collapsible Side Panel

| Setting | What it does |
|---|---|
| Fill collapsed gaps | Fills the small gaps between the collapsed stones with the inventory background. With the Transparent side panel on, unfilled gaps show the see-through background instead. |
| Hide Modern logout X | Hides the logout X by the minimap, since the panel has its own logout stone. On by default. |
| Pinned boxes follow collapse | Boxes pinned to the side panel move with it when it collapses. On by default. |

### Orbs

| Setting | What it does |
|---|---|
| Orb features | Turns on everything below and in Orb visibility. Off by default. |
| Prevent orb click-through | Clicking an orb won't also click the game world behind it. |
| Moved layout only when collapsed | Normal orb positions while the panel is open, your layout while it's collapsed. |
| On-screen toggle | A small eye button that switches between your layout and the normal one. You can Alt-drag it anywhere. |
| Default positions hotkey | A key that does the same thing as the eye button. |
| Lock layout | Stops anything from being dragged, so holding Alt for something else won't move your orbs. Pinned pieces still follow the panel. |
| Reset all positions | Puts every orb, the compass, the minimap and the side panel back where they started. |

You can also right-click the world map orb and pick **Minimise minimap** to hide the minimap in the layout you're in. **Restore minimap** brings it back.

### Orb Visibility

There's a dropdown for the activity adviser, compass, Hitpoints orb, minimap, multi-combat icon, Prayer orb, run orb, special attack orb, store orb, wiki banner, world map orb and XP button. Each one can be set to **Show**, **Hide in default layout**, **Hide in moved layout** or **Hide in both**.

### Status Bars

| Setting | What it does |
|---|---|
| Show status bars | Draws the Hitpoints and Prayer bars over the pillars. Off by default. |
| Hide after combat | How many ticks the bars stay up after combat. Set it to 0 to keep them up all the time. |

## Other Plugins

With Orb features off, this plugin only changes the side panel, so it runs fine with Compact Orbs. If Compact Orbs is on, the orb features and Hide Modern logout X turn themselves off.

Turn off any other plugin that changes the side panel or its stones. RuneLite will offer to turn off Menu Stones Hider and Custom Game Tabs for you. **Interface Layout** and **Fixed Resizable Hybrid** also clash, but I can't mark them as conflicts without blocking Compact Orbs too, so you'll need to turn those off yourself.

If you find a bug or have an idea, [open an issue](https://github.com/SplatterFan/collapsible-classic/issues).

## Credits

- The widget handling is adapted from [Interface Layout](https://github.com/wukuna/interface-layout) by wukuna and contributors.
- The orb movement follows the approach used in [Compact Orbs](https://github.com/its-cue/compact-orbs) by its-cue.
- The status bars are adapted from RuneLite's [Status Bars](https://github.com/runelite/runelite) plugin by Jos and Rheon.

All three are BSD 2-Clause licensed, and so is this plugin (see `LICENSE`). Full credits are in `THIRD_PARTY_NOTICES`, and every source file with adapted code keeps its original copyright header.
