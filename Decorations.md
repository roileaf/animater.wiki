# Decorations

*Not yet released (in the changelog's Unreleased section). Read from the code, not tested live.*

Decorations are painted rocks, trees, bushes, puddles, furniture and the like, drawn over a region in an inked, painted style. They are procedurally generated: Animater's own code draws each one, leaf by leaf and stone by stone, from a seed as the scene loads. There are no image files behind them and no AI art. Nothing is added to the scene as tiles or drawings. Each region keeps its decorations in its own flags, and every screen works out the same layout from them.

You can add them in two ways. Both are for the GM.

- **Scatter** them over a region from the region's **Decorations** section.
- **Paint** them by hand with the **Decorations** brush.

You can use both on the same region. The scatter keeps clear of what you painted by hand.

## Scattering over a region

Open the region's right-click panel (see [[Region Steps and Painted Floors]]). A region of the **Ground** or **Cave** kind has a **Decorations** section. Any region that already has decorations shows it too. Its heading sums it up, for example "Outdoors, 13 kinds, 40 by hand".

| Control | What it does |
|---|---|
| **Decorations** | Turns them on. The first time, it ticks the usual kinds for the place (below), each at its usual size and amount. |
| **Where** | **Outdoors** or **Underground**. This decides which kinds the list offers. Switching ticks the other place's usual kinds as well. |
| **How dense** | How many decorations the region holds, all kinds together. 0 to 2, usually 0.6. |
| **Size** | Every decoration larger or smaller. 0.3 to 3, usually 1. |
| **Trunks block movement, sight and light** | Puts a small ring of walls round each tree trunk and stump. Off by default. See below. |
| **Reshuffle** | Scatters them again in another layout. |
| **Brush** | Opens the brush for this region only. See [Painting by hand](#painting-by-hand). |
| **Clear by hand** | Removes what was painted by hand, and lets the scatter fill the rubbed-out places again. |
| **Decorations can break** | Off by default, for each region. With the scene's **Breakable props** on, this region's breakable decorations break like props. The panel says so when the scene's switch is off. See [Breaking decorations](#breaking-decorations). |
| **Material**, **Breaks as**, **Contents**, **Burst (squares)**, **Light prop**, **Tips over instead of breaking** | Show under **Decorations can break** while it's on, each on **Automatic (by kind)**. Burst shows only while Contents is Black powder. See [Their options](#their-options). |
| **Repair decorations** | GM. After asking, puts back every broken decoration in this region and removes their rubble. |

Below the buttons is a list of kinds with three columns: **Kind**, **Size** and **How many**. Tick a kind to use it. Its **Size** (0.3 to 3) and **How many** (0 to 3) both start at 1. An unticked kind keeps its two values for when you tick it again.

The usual kinds when you turn decorations on:

- **Outdoors:** Rocks, Boulders, Bushes, Oaks, Birches, Stumps, Fallen logs, Mushrooms, Ferns, Spiky plants, Grass tufts, Wildflowers, Leaf litter.
- **Underground:** Rocks, Boulders, Pebbles, Stalagmites, Rubble, Cave pools, Glowing mushrooms, Lichen, Fissures, Bones.

Some things go together when scattered, if the second kind is also ticked:

- Reeds and moss gather at the edge of puddles.
- Trees (not palms) drop leaf litter and roots round them.
- Spiky plants and ferns grow by boulders.

Large kinds are placed first, and smaller ones fill in round them. Standing things keep a little apart. Flat things such as moss and rugs can lie under anything.

**Same on every screen.** The layout comes from the region and a number that **Reshuffle** changes. It is never random per player.

**Limit.** A region holds at most 600 decorations, scatter and hand-painted together. Hand-painted ones come first, and the scatter fills what is left.

### Trunks block movement, sight and light

This puts a ring of 8 real walls round each tree's trunk and each stump. The crown is never walled. The ring is as wide as the drawn trunk, with a radius of at least a tenth of a square. The walls block movement, sight and light, but not sound.

The walls change as the trees do: after a reshuffle, a brush stroke, rubbing out, or turning the option off. They are removed with their region. The GM who changed the region builds them, and the lead GM checks them when a scene opens. Each wall is marked as belonging to its region, so no other wall is touched. They are real walls, so a dense forest adds a lot of them.

## Painting by hand

There are two ways to open the brush:

- **The Decorations button** in Animater's controls (a tree icon). Click it again to put the brush away. **Show the Decorations button** hides it on your screen. A region's own **Brush** still works when it's hidden.
- **Brush** in a region's Decorations section. This paints only into that region, using only its ticked kinds (or all its place's kinds if none are ticked).

### The brush bar

A bar along the bottom of the map holds the brush's choices. They are kept between uses until the page reloads.

- **Tabs:** **Outdoors**, **Town**, **Indoors**, **Water** and **Underground**. Each offers its own kinds (see [the kinds](#the-kinds)). A region's own brush has no tabs.
- **Kind chips:** the brush paints **one kind at a time**. Picking a chip puts out the one that was lit.
- **Search kinds…:** typing hides the chips that don't match. It looks at the name and also at what sort of thing a kind is, so "tree" finds every tree, and "water", "glow", "cave" or "underground" find theirs. Enter picks the first chip left. Esc clears the search.
- **Brush:** the brush's width, 0.5 to 6 squares, usually 1.5.
- **Density:** how many decorations each dab lays, 0.2 to 2, usually 0.8.
- **Decoration size:** how big they are against each kind's usual size, 0.3 to 3, usually 1.
- **Rotation:** ⟲ and ⟳ turn the brush 15° at a time, and the angle shows in degrees. **Random** (the default) lets each decoration lie its own way again.
- **Break options:** under the chips, for a kind that can break, the same options a prop tile has, only those that apply to it: **Material**, **Breaks as**, **Contents** (for the things that hold something), **Burst (squares)** (for Black powder), **Light prop** and **Tips over instead of breaking** (for braziers and street lamps). Each **Automatic** names the kind's own default, such as "Automatic (water)" for a barrel. Each decoration you paint keeps the choices it was painted with, and the bar remembers them for each kind. See [Their options](#their-options).

The mouse wheel over a slider moves it one step.

When rotation is random, solid things such as crates turn only a little, so they stay nearly square to the map. Plants, crowns and round things turn any way. With a set angle, everything turns to it.

### The ghost and where a stroke goes

A white ring shows the brush. Inside it a faint ghost shows what the next click will lay. It changes as you change the kind or the sliders. A click lays exactly what the ghost showed, then a new ghost is dealt. The ghost hides while you drag or rub out.

Each dab lays a few decorations within the ring, kept off standing things already there. Dragging lays a dab each time the brush moves about a third of its width.

Where a stroke paints:

1. With a region's own **Brush**: into that region.
2. Otherwise, into the region the stroke starts in, if that region has decorations on.
3. Otherwise, on open ground, a new region is drawn round the stroke as you paint. It is named "Decorations", has no scatter, and has the kind you painted ticked. The **Underground** tab makes it an underground region. The other tabs make it outdoors.

Painting into a region stops at its edge. What a stroke paints shows at once and is saved when you let go.

### Rubbing out, undo and redo

**Shift-drag** rubs out. The ring turns red. It removes hand-painted decorations inside the ring. In a region it also marks the spot, so the scatter leaves it bare until **Clear by hand**.

**Ctrl+Z** takes back the last stroke. **Ctrl+Shift+Z** or **Ctrl+Y** puts it back. Taking back a stroke that made a new region deletes that region, and putting it back makes it again. The brush remembers the last 30 strokes on your screen in this scene, and forgets them when the scene changes. While the brush is out, Foundry's own undo waits.

### Shortcuts

| Input | What it does | Step |
|---|---|---|
| Click or drag | Paint | |
| Shift-drag | Rub out | |
| Wheel | Zoom the map, as usual | |
| Ctrl+wheel, or [ and ] | Brush size | 0.5 square |
| Shift+wheel | Turn what it lays | 15° |
| Ctrl+Shift+wheel | Density | 0.1 |
| Alt+wheel | Decoration size | 0.1 |
| Ctrl+Z | Undo the last stroke | |
| Ctrl+Shift+Z or Ctrl+Y | Redo | |
| Right-click, Esc, the bar's ×, or the button again | Stop | |
| Right-drag | Pan the map, as usual | |

A right-click that moves more than a few pixels counts as a pan and doesn't stop the brush. Keys typed into the search box go to the search, not the brush. On a Mac, Cmd works in place of Ctrl.

## The kinds

These are the names as they appear on the chips and in the region's list. A region set to **Outdoors** lists the outdoor kinds and those found both above and below ground. One set to **Underground** lists the underground kinds and the shared ones.

Notes in the tables:

- **Light**: a real light on the map (see [Lights](#lights)).
- **Sways**: moves in the wind from its roots out. Tree crowns sway too, more slowly.
- **Ripples**: its cloth moves in the wind.
- **Flutters**: loose papers lifting in the wind.
- **Water**: holds still water (see [Puddles and pools](#puddles-and-pools)).
- **Cavern**: drawn underground by the cave effects instead (see [Underground](#underground)).

### Outdoors

| Kind | Note |
|---|---|
| Rocks, Boulders, Pebbles | |
| Bushes | Sways |
| Oaks, Maples, Birches, Willows, Fruit trees, Blossom trees, Pines, Spruces, Palms, Dead trees | Trees (see [Trees](#trees)) |
| Stumps, Fallen logs | |
| Puddles | Water |
| Mushrooms, Mushroom rings, Moss | |
| Ferns, Spiky plants, Reeds | Sways |
| Wildflowers, Grass tufts | Sways. Wildflowers are gone in winter. |
| Leaf litter, Bones, Crates, Barrels, Old campfires, Roots | |
| Crystals | Cavern, when underground |
| Rubble, Lichen, Fissures | |
| Mine rails, Dropped tools, Broken pillars, Collapsed timbers, Stake fences, Straw beds, Bones in rubble, Bedrolls | |
| Tents | Ripples |

### Town

| Kind | Note |
|---|---|
| Street lamps | Light |
| Braziers | Light |
| Wells, Hay bales, Fences, Sacks, Paving, Gravestones, Coffins | |
| Market stalls | Ripples (the awning only) |
| Tables, Benches, Water troughs, Planters, Washtubs, Produce crates, Anvils, Crates, Barrels, Old campfires, Dropped tools | |
| Scattered papers | Flutters |
| Puddles | Water |
| Pebbles, Rubble, Leaf litter, Moss | |
| Grass tufts, Wildflowers | Sways |

### Indoors

| Kind | Note |
|---|---|
| Beds, Rugs, Bookshelves, Chests | |
| Hearths | Light |
| Desks, Thrones, Altars, Statues, Potted plants, Bathtubs, Kitchen counters, Broken furniture | |
| Crates, Barrels, Sacks, Tables, Benches, Washtubs, Urns, Anvils, Cages | |
| Scattered papers | Flutters |

### Water

| Kind | Note |
|---|---|
| Lily pads, Cattails, Stream rocks, Stepping stones, Rowboats, Dock sections, Mooring posts, Floating debris | |
| Reeds | Sways |
| Puddles | Water |
| Fallen logs, Rocks, Boulders, Pebbles, Moss | |

### Underground

| Kind | Note |
|---|---|
| Rocks, Boulders, Pebbles, Mushrooms, Bones, Crates, Barrels, Old campfires, Roots, Rubble, Lichen, Fissures | |
| Stalagmites, Rock columns, Mine timbers | |
| Cave pools | Water |
| Glowing mushrooms, Crystals, Glowing cracks, Cobwebs | Cavern |
| Braziers, Hearths | Light |
| Sacks, Sarcophagi, Coffins, Mine rails, Dropped tools, Treasure, Cages, Broken pillars, Anvils, Urns, Collapsed timbers, Stake fences, Straw beds, Bones in rubble, Produce crates, Bedrolls | |
| Beds, Rugs, Bookshelves, Chests, Desks, Thrones, Altars, Statues, Potted plants, Bathtubs, Kitchen counters, Broken furniture, Stream rocks, Stepping stones | |
| Scattered papers | Flutters only above ground |

Underground, nothing sways, ripples or flutters.

## In the world

### Shadows

Each standing decoration has a soft dark patch at its foot whatever the light.

**Sun and moon.** It also casts a shadow away from the sun or moon. The shadow is longer when the sun is low and the thing is tall. It is fainter under cloud. There are no cast shadows where shadows are off for the scene. See [[Sun Moon and Shadows]].

**Nearby lights.** A torch, a lantern, a Light spell or a decoration's own lamp also throws shadows of the decorations near it, from the two strongest lights for each one. A light's shadow is as strong as the light is against the sky there. By day, a torch outdoors is too weak beside the sun to throw one. Under a roof, it always counts in full. These shadows follow lights carried by tokens, updating several times a second. See [[Fire and Lights]].

### Lights

**Street lamps**, **Braziers** and **Hearths** each give a real Foundry light. It lights the map, shows what is round it in the dark, and other things throw shadows from it. It flickers like a flame. Larger decorations give a larger light.

| Kind | Bright | Dim | Colour |
|---|---|---|---|
| Street lamps | 2 squares | 5 squares | warm yellow |
| Braziers | 2 squares | 4.5 squares | orange |
| Hearths | 1.5 squares | 4 squares | orange |

These lights are made on each screen from the region's decorations. They are not saved as light documents. Each screen keeps at most 48 of them at once, the ones nearest the middle of the view.

### Trees

A tree's trunk is drawn under the tokens and its crown over them. When a token walks under a tree, the crown fades so you can see the trunk and the token. It eases in and out over about a third of a second.

**Canopy shade.** With **Light through trees** on, decoration trees join the canopy's shade, sun flecks and falling leaves, like tree tiles do. The canopy then draws their shadows. Each tree kind becomes a canopy kind:

| Tree | Canopy kind |
|---|---|
| Oaks, Maples | Broadleaf |
| Fruit trees, Blossom trees | Blossom in spring (dropping petals). Broadleaf the rest of the year. |
| Birches | Birch |
| Willows | Willow |
| Pines | Pine |
| Spruces | Spruce |
| Palms | Palm |
| Dead trees | Bare |

**Seasons.** Leaves change colour with the season. In winter every tree except Pines, Spruces and Palms is drawn bare, and its canopy shade goes thin. Dead trees are bare in every season. Fruit trees carry fruit in summer and autumn. Blossom trees drop petals round them in spring.

### Snow and rain

With **Snow cover** on, snow lies on the decorations as it lies on the ground round them, and follows it as it builds up and melts. Light snow catches only on their tops. Deep snow caps them white. Tree crowns are drawn with their own snow. Street lamps, braziers and hearths stay clear. There is no snow on decorations underground.

With **Wet ground after rain** on, wood, cloth and stone look darker while the ground is wet, and dry back after. Trees, bushes and puddles handle wet weather their own way. See [[Snow and Wet Ground]].

### Wind

Above ground, decorations move with the scene's wind. Bushes, ferns, spiky plants, grass tufts, reeds and wildflowers sway from their roots out. Tree crowns sway too, more slowly. A stronger wind moves them further, not faster.

A tent's canvas and a market stall's awning ripple. Their poles, frames and wares stay still. Scattered papers flutter. In a near calm, the cloth hangs still.

### Puddles and pools

**Puddles** and **Cave pools** hold still water inside their painted rims. Where moving water is on, they are part of it. A cave pool looks deeper than a puddle. See [[Water]].

### Underground

In a region set to **Underground**, four kinds are drawn by Animater's cave effects instead of as paintings:

- **Glowing mushrooms** become the cavern's glowing fungus (green, blue or violet).
- **Crystals** become its crystals (amethyst, quartz or rose).
- **Glowing cracks** become lava.
- **Cobwebs** become hanging webs.

See [[Caves and Underground]].

## Breaking decorations

A region's painted decorations can break, the same way prop tiles do (see [[Breakable Props]]).

**Turning it on:**

1. Scene configuration → Animater → **This place** → tick **Breakable props**.
2. Right-click the region → **Decorations** → tick **Decorations can break**. It's off by default, for each region.

They break from the same things as props: an area spell when its animation lands (with animations off, when its damage is rolled), a melee strike that misses beside its target (never on the attacker's side), a creature shoved, blasted or charging into one, and a powder keg's burst. An Energy blast only shoves creatures into them while **Force and sonic blasts really push** is on. A missed ranged Strike never breaks a decoration. On a scene with levels, only a decoration on the cause's level breaks.

### Which kinds break

| Kind | Made of | Breaks from, and how |
|---|---|---|
| Crates, Barrels | Wood | Bludgeoning, slashing, fire, electricity or force, or any creature shoved into it. Shatters into pieces where it stands. A crate spills loose goods, a barrel water. |
| Coffins, Produce crates, Water troughs, Cages, Planters, Chests | Wood | As crates, breaking like boxes. Washtubs break round. Produce spills its goods, troughs and washtubs their water. |
| Fences, Benches, Market stalls, Stake fences | Wood | As crates, collapsing into their boards. |
| Tables | Wood | As crates, collapsing into their boards with the leg stubs left standing. |
| Bookshelves, Beds, Desks, Kitchen counters | Wood | As crates, collapsing into their boards. A bed or desk keeps its leg stubs, and a bookshelf scatters its books. |
| Rowboats | Wood | As crates, bursting into thrown planks. |
| Crystals | Glass | Almost any damage, or any shove. Shatters. |
| Urns, Potted plants | Clay | Almost any damage, or any shove. Urns spill their grain. |
| Bushes, Ferns, Spiky plants, Reeds | Plant | Fire only: burns away. A creature shoved through a bush leaves it standing. |
| Hay bales, Tents, Bedrolls, Straw beds, Rugs, Cattails | Plant | Fire only: burns away. |
| Cobwebs | Plant (web) | Fire burns them, and a slashing hit cuts them apart. |
| Sacks | Cloth | A slashing or piercing hit tears them open and spills their grain. Fire burns them. A club or a shove only thumps them. |
| Stalagmites, Rock columns, Gravestones, Statues | Stone | Force, or a Large or bigger creature slammed into one, topples it along the hit. |
| Sarcophagi, Altars | Stone | Too heavy to shove over: only force breaks one. |
| Braziers | Metal | Any shove tips one over, spilling its coals. Bludgeoning, force or acid breaks it. |
| Street lamps | Metal | Force, or a Large or bigger creature slammed into one, topples it. A club or a small shove does not. |
| Mooring posts | As painted | Topple. A log post from anything that breaks wood, an iron bollard only from force or a Large or bigger creature. |
| Thrones, Bathtubs | As painted | A wooden throne collapses and a wooden tub breaks like a barrel; a stone one needs force. A bathtub spills its water. |

A toppled stalagmite, rock column, gravestone or statue leaves rubble. With the scene's **Rubble is difficult terrain** on, the fallen strip is difficult terrain, and the GM is whispered the names of any tokens under it. A broken or tipped brazier and a fallen street lamp put their light out until they're repaired.

Every other kind never breaks: rocks, boulders, trees, stumps, logs, mushrooms, bones, bones in rubble, broken pillars, mine timbers, wells, paving, anvils, treasure, hearths, dock sections, broken furniture, lily pads, stepping stones, stream rocks, floating debris and the rest.

**Underground**, cobwebs and crystals are drawn by the cave's own webs and crystals. A cobweb breaks only where the cave hangs a web (in a corner against walls, on floor the scene's placed lights reach). Crystals break only while the world's **Cave crystals** setting is on. Every screen agrees on this: a player's own Quality and their own cave and lamp switches never change what can break. A screen that doesn't draw a web or crystal shows no wreck for it either.

### Their options

Breakable decorations take every option a prop tile has: **Material**, **Breaks as** (Shatter, Collapse, Topple, Burn away), **Contents** (Nothing, Water, Wine, Oil, Grain, Loose goods, Books, Potions, Lamp oil, Black powder), **Burst (squares)** (for Black powder), **Light prop** and **Tips over instead of breaking**. They mean what they mean on a tile (see [[Breakable Props]]). You set them in two places:

- **For the whole region:** right-click the region → **Decorations**. With **Decorations can break** on, the six options show under it, each on **Automatic (by kind)**. A choice here applies to every breakable decoration in the region whose own choice is Automatic: set Contents to **Wine** and the region's barrels spill wine, set Breaks as to **Burn away** and its crates burn from fire. Contents only reaches the things that hold something (barrels, crates, produce, sacks, urns, chests, troughs, washtubs, bathtubs, bookshelves, coffins, cages, planters, carts, sarcophagi, counters, desks, market stalls). Tips over only reaches braziers, street lamps and candles.
- **For what you paint:** the **Decorations** brush bar shows the options for the kind picked (see [The brush bar](#the-brush-bar)). Each decoration keeps the choices it was painted with.

**Which wins:** a painted decoration's own choice, then the region's, then the kind's default. Automatic never guesses from a name.

| Kind | Default |
|---|---|
| Barrels, Water troughs, Washtubs, Bathtubs | Contents: Water |
| Crates, Produce crates | Contents: Loose goods |
| Urns, Sacks | Contents: Grain |
| Bookshelves | Contents: Books |
| Everything else | Contents: Nothing |
| Street lamps, Braziers | Light prop: Yes |
| Braziers | Tips over: Yes |

The tile rules hold: Topple needs force or a heavy slam, Burn away needs fire, and a plant only burns. A decoration set to another material breaks by that material's rules, so a wooden street lamp breaks like wood. A decoration set as a light prop puts out its own light and the lights standing on it when it breaks. One set to No keeps its light.

The contents behave exactly as on tiles: they spill, books and potions scatter, and lamp oil catches fire. **Black powder** explodes from fire, electricity or a blast, breaking everything in its burst and setting off the powder next to it, decoration or keg. An axe or a club spills it instead, and a later fire area over the spill sets it off once.

Changing an option never moves a decoration and never brings a broken one back. The GM works every option out from the region's saved settings and painted decorations, never from a player's screen.

### Wrecks and repair

The wreck is cut from the decoration's own painting, and every screen sees the same one. After a reload it lies there settled and silent. Breaks are stored on the region.

Turning **Decorations can break** off stops new breaks, but the ones already made stay. **Repair decorations** in the region's panel (GM) puts back every broken decoration in that region and removes their rubble. **Repair broken props**, in the scene configuration or the hammer in the Animater controls, puts back every region's decorations along with everything else. **Repair** lights the lights that went out again.

## When the region changes

- **Moving a region** carries what was painted into it by hand, and the rubbed-out spots, along with it. This only happens when the region is moved without being resized or reshaped. Otherwise the hand-painted decorations stay where they were.
- **Size** and each kind's **Size** scale the hand-painted decorations too, not only the scatter.
- **Unticking a kind** hides what was painted of it by hand. Ticking it again brings it back.
- **Reshuffle** only changes the scatter. Hand-painted decorations stay put.
- **Clear by hand** removes the hand-painted decorations.

**Broken decorations.** A scattered decoration is known by where it stands. Editing the region so its decorations move (its shape, **How dense**, **Size**, a kind's size or how many, ticking kinds, **Reshuffle**, or rubbing out with the brush) brings them back whole, and a toppled one's rubble goes with it. Undoing that edit brings the other breaks back. Decorations painted by hand keep their breaks for as long as they stay, and dragging the region carries them and their breaks with it. A toppled one with rubble stands up again.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Show the Decorations button** | — | On | — | In the Animater controls: a brush for painting rocks, trees, bushes and more onto the map. Hidden, a region's Decorations section still has its own Brush. |
| **Light through trees** | On | On | — | Overhead tree tiles cast their shade on the ground away from the sun, broken by sun flecks that drift and wink as the leaves move: short at noon, long and golden at dawn and dusk, silver under a bright moon, faint under clouds. A tile counts as a tree when its file name says so (tree, oak, pine, canopy, foliage…); Tile configuration → Animater → Sunlight decides for one tile. Drawn at Balanced quality or better. |
