# Decorations

*New in 4.0.0. Read from the code, not tested live.*

Decorations are painted rocks, trees, bushes, puddles, furniture and the like, drawn over a region in an inked, painted style. They are procedurally generated: Animater's own code draws each one, leaf by leaf and stone by stone, from a seed as the scene loads. There are no image files behind them and no AI art. Nothing is added to the scene as tiles or drawings. Each region keeps its decorations in its own flags, and every screen works out the same layout from them.

You can add them in two ways. Both are for the GM.

- **Paint** them with **Map painting**, with its **Decorate** tool (see [[Map Painting]]).
- **Scatter** a set over a region from the region's **Decorations** section.

You can use both on the same region. The scatter keeps clear of what you painted.

## The region's Decorations section

Open the region's right-click panel (see [[Region Steps and Painted Floors]]). A region of the **Ground** or **Cave** kind has a **Decorations** section, and any region that already has decorations shows it too. Its heading sums it up, for example "Outdoors, 13 kinds, 40 by hand".

| Control | What it does |
|---|---|
| **Decorations** | Turns them on. The first time, it scatters the usual kinds for the place (below), each at its usual size and amount. |
| **Where** | **Outdoors** or **Underground**: which kinds it scatters. |
| **How dense** | How many decorations it scatters, all kinds together. 0 to 2, usually 0.6. At 0 the region holds only what was painted. |
| **Size** | Every decoration larger or smaller, painted ones too. 0.3 to 3, usually 1. |
| **Height** | How tall every decoration here stands against its size, 30% to 300%, usually 100%. It multiplies each one's own **Decoration height** from the brush. Taller ones throw longer shadows. It never moves them or changes their breaks. |
| **Kinds** | *New in 4.15.1.* A chip for each kind that fits the place, lit while the region scatters it. Click one to leave that kind out, and again to bring it back. While it is left out, what you painted of it by hand here is hidden too. |
| **Paint or rub out here** | *New in 4.15.1.* Opens the decorations brush on this region only. Drag to paint one of its lit kinds. Shift-drag rubs out single decorations, scattered ones too. Ctrl+Z takes a stroke back, and Esc or a right-click stops. |
| **Decorations can break** | Off by default, for each region. With the scene's **Breakable props** on, this region's breakable decorations break like props. The panel says so when the scene's switch is off. See [Breaking decorations](#breaking-decorations). |
| **Material**, **Breaks as**, **Contents**, **Burst (squares)**, **Light prop**, **Tips over instead of breaking** | Show under **Decorations can break** while it's on, each on **Automatic (by kind)**. Burst shows only while Contents is Black powder. See [Their options](#their-options). |
| **Repair decorations** | GM. After asking, puts back every broken decoration in this region and removes their rubble. |

The usual kinds it scatters:

- **Outdoors:** Rocks, Boulders, Bushes, Oaks, Birches, Stumps, Fallen logs, Mushrooms, Ferns, Spiky plants, Grass tufts, Wildflowers, Leaf litter.
- **Underground:** Rocks, Boulders, Pebbles, Stalagmites, Rubble, Cave pools, Glowing mushrooms, Lichen, Fissures, Bones.

To lay other kinds, paint them with the brush.

**Not the same as floor cover.** *New in 4.20.0.* **Floor cover** fills a floor with small plants, leaves and pebbles that part as creatures walk through. It is set in the panel's **Look** section, or for the whole scene, and it isn't kept as decorations: you can't pick up, rub out or break a piece of it. See [[Region Steps and Painted Floors]].

**Same on every screen.** The layout comes from the region and its saved settings. It is never random per player.

**Limit.** A region holds at most 600 decorations, scatter and painted together. Painted ones come first, and the scatter fills what is left.

**Older regions.** Earlier test builds could wall tree trunks from this section. A region set up that way keeps its trunk walls.

## Painting by hand

Open the brush with the **Map painting** button in Animater's controls (a paintbrush) and pick its **Decorate** tool (or press **5**). Click the button again to put the brush away. The world's **Map making tools** switch and your own **Map painting** (in **Buttons in the Animater controls**) decide whether the button is there. The same bar paints the ground, lays paths, draws buildings and raises heights: the bar's header, its undo and redo, and the brush it shares with the other tools are on [[Map Painting]].

Decorate has two modes. **Lay decorations** is the brush described here. **Lift from map** cuts a thing out of the map's own picture and stands it on the map as a tile (see [Lifted from the map](#lifted-from-the-map)).

### The brush bar

With **Lay decorations** picked, the bar shows:

- **Place:** a drop-down beside the search: **Outdoors**, **Town**, **Indoors**, **Waterside** and **Underground**. Each offers its own kinds (see [the kinds](#the-kinds)). The Water place became **Waterside** in 4.1.0.
- **Kinds:** a small picture of each kind. A click picks one kind and puts out the one that was lit. **Ctrl-click or Shift-click** adds a kind to those picked, or takes it out again, and the brush then lays a mix of them: a wood of oak and birch, a market's crates and barrels. Up to 8 kinds, and one is always left picked. *New in 4.8.0.*
- **Yours:** after our kinds, pictures of your own you have picked to lay as decorations, with **Pick in Nexus** and **From a file** to add another (see [Your own pictures](#your-own-pictures)).
- **Search kinds…:** typing hides the kinds that don't match. It looks at the name and also at what sort of thing a kind is, so "tree" finds every tree, and "water", "glow", "cave" or "underground" find theirs. Enter picks the first one left. Esc clears the search.
- **Brush:** the brush's width, a quarter of a square to 6 squares, usually 1.5. *Changed in 4.5.7:* it went down to half a square before.
- **Density:** how many decorations each dab lays, 0.2 to 2, usually 0.8.

**More ▾** at the end of that row opens the rest:

- **Decoration size:** how big they are against each kind's usual size, 0.3 to 3, usually 1. A bigger decoration also stands taller, so its shadows reach further.
- **Decoration height:** how tall they stand against their size, 0.3 to 3, usually 1, for squat crates or tall pillars. Each decoration keeps the height it was painted with, and its shadows reach as far as it stands tall. *New in 4.1.0.*
- **Rotation:** ⟲ and ⟳ turn the brush 15° at a time, and the angle shows in degrees. **Random** (the default) lets each decoration lie its own way again.
- **Break options:** for a kind that can break (with a mix, the first kind picked), the same options a prop tile has, only those that apply to it: **Material**, **Breaks as**, **Contents** (for the things that hold something), **Burst (squares)** (for Black powder), **Light prop** and **Tips over instead of breaking** (for braziers and street lamps). Each **Automatic** names the kind's own default, such as "Automatic (water)" for a barrel. Each decoration you paint keeps the choices it was painted with, and the bar remembers them for each kind. See [Their options](#their-options).

The mouse wheel over a slider moves it one step.

When rotation is random, solid things such as crates turn only a little, so they stay nearly square to the map. Plants, crowns and round things turn any way. With a set angle, everything turns to it.

### The ghost and where a stroke goes

A white ring shows the brush. Inside it a faint ghost shows what the next click will lay. It changes as you change the kind or the sliders. A click lays exactly what the ghost showed, then a new ghost is dealt. The ghost hides while you drag or rub out.

Each dab lays a few decorations within the ring, kept off standing things already there. Dragging lays a dab each time the brush moves about a third of its width.

Where a stroke paints:

1. Into the region the stroke starts in, if that region has decorations on.
2. Otherwise, on open ground, a new region is drawn round the stroke as you paint, named "Decorations", with no scatter. The **Underground** place makes it an underground region. The other places make it outdoors.

Painting into a region stops at its edge. What a stroke paints shows at once and is saved when you let go.

### Rubbing out, undo and redo

**Shift-drag** rubs out. The ring turns red. It removes hand-painted decorations inside the ring. In a region with a scatter, it also leaves the scatter bare there.

**Ctrl+Z** takes back the last stroke. **Ctrl+Shift+Z** or **Ctrl+Y** puts it back. Taking back a stroke that made a new region deletes that region, and putting it back makes it again. The history is shared with Map painting's other tools: the last 30 strokes on your screen in this scene, forgotten when the scene changes. While the brush is out, Foundry's own undo waits.

To move, turn, size, mirror, copy or remove decorations you already painted, use Map painting's **Select** tool, which can also keep a group as a prefab (see [[Map Painting]]).

### Shortcuts

| Input | What it does | Step |
|---|---|---|
| Click or drag | Paint | |
| Shift-drag | Rub out | |
| Wheel | Zoom the map, as usual | |
| Ctrl+wheel, or [ and ] | Brush size | 0.25 square |
| Shift+wheel | Turn what it lays | 15° |
| Ctrl+Shift+wheel | Density | 0.1 |
| Alt+wheel | Decoration size | 0.1 |
| Ctrl+Z | Undo the last stroke | |
| Ctrl+Shift+Z or Ctrl+Y | Redo | |
| Esc, the bar's ×, or the button again | Stop | |
| Right-drag | Pan the map, as usual | |
| 1 to 6 | Map painting's tools: Select, Ground, Paths, Buildings, Decorate, Heights | |

A right-click no longer puts the brush away. Keys typed into the search box go to the search, not the brush. On a Mac, Cmd works in place of Ctrl.

### Other ways decorations are laid

- **Paths.** Map painting's **Paths** tool lays fences, stake fences, cart rails, piers, hedges, stepping stones, rows of rocks and paving piece by piece along a line, as decorations in a region of their own. See [[Map Painting]].
- **Buildings and Build a map.** Furnishing a room, building a whole map and painting a plan from the **Plan view** lay decorations too. In a built map or a painted plan, the ones that burn (street lamps, braziers, hearths and candles) get a light saved on the scene in place of the one described under [Lights](#lights). See [[Buildings]].

### Your own pictures

*New in 4.8.0.* After our kinds, a **Yours** row holds pictures of your own (from an asset pack, say), added with **Pick in Nexus** (when the FA Nexus module is active) or **From a file**. Pick one and the brush lays it like any other decoration, at the size it was painted for, with shadows, glints, snow, rain and the season. **Stands** (**Flat**, **Low**, **Waist** or **Tall**) says how long its shadow is. Nothing of your art is shipped or copied: it is read from where you keep it. See [[Map Painting]].

### Lifted from the map

*New in 4.8.4.* **Lift from map**, Decorate's other mode, is not a decoration at all: a click on a bush, rock or barrel painted into the map's picture cuts it out and stands it on the map as a tile, over where it was painted. As a tile it takes shadows, snow and rain and can break as a prop, and a bush or a tree becomes a tree tile with dappled, swaying shade. Its options are tile options (Tile configuration), not the ones on this page. See [[Map Painting]].

## The kinds

These are the names as they appear on the brush bar's chips. Each tab offers its own kinds.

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
| Bird nests, Burrows, Anthills, Carcasses, Feathers, Tracks, Old bloodstains | Offered since 4.8.0 |
| Golden grass, Buttercups, Forget-me-nots, Poppies, Tiny flowers, Fallen twigs | *New in 4.20.0* |
| Seashells, Dune grass, Wood shavings, Rust flakes, Nuts and bolts, Broken glass, Ice chips, Clods of earth | *New in 4.20.0.* The pieces floor cover lays on the other floors. |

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
| Carts, Signposts, Hitching posts, Water pumps, Kennels, Firewood stacks, Chopping blocks, Beehives, Rubbish heaps, Weapon racks | Offered since 4.8.0 |
| Washing lines | Ripples. Offered since 4.8.0. |

### Indoors

| Kind | Note |
|---|---|
| Beds, Rugs, Bookshelves, Chests | |
| Hearths | Light |
| Desks, Thrones, Altars, Statues, Potted plants, Bathtubs, Kitchen counters, Broken furniture | |
| Crates, Barrels, Sacks, Tables, Benches, Washtubs, Urns, Anvils, Cages | |
| Scattered papers | Flutters |
| Candles | Light. Offered since 4.8.0. |
| Chains, Weapon racks, Firewood stacks, Old bloodstains | Offered since 4.8.0 |

### Waterside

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
| Candles | Light. Offered since 4.8.0. |
| Firewood stacks, Rubbish heaps, Carcasses, Tracks, Mine carts, Ore veins, Chains, Hanging roots, Drip spots, Old bloodstains, Weapon racks | Offered since 4.8.0 |

Underground, nothing sways, ripples or flutters.

## In the world

### Shadows

Each standing decoration has a soft dark patch at its foot whatever the light.

**Sun and moon.** It also casts a shadow away from the sun or moon. The shadow is longer when the sun is low and the thing is tall. It is fainter under cloud. There are no cast shadows where shadows are off for the scene. See [[Sun Moon and Shadows]].

**Nearby lights.** A torch, a lantern, a Light spell or a decoration's own lamp also throws shadows of the decorations near it, from the two strongest lights for each one. A light's shadow is as strong as the light is against the sky there. By day, a torch outdoors is too weak beside the sun to throw one. Under a roof, it always counts in full. These shadows follow lights carried by tokens, updating several times a second. See [[Fire and Lights]].

### Lights

**Street lamps**, **Braziers**, **Hearths** and **Candles** each give a real Foundry light. It lights the map, shows what is round it in the dark, and other things throw shadows from it. It flickers like a flame. Larger decorations give a larger light.

| Kind | Bright | Dim | Colour |
|---|---|---|---|
| Street lamps | 2 squares | 5 squares | warm yellow |
| Braziers | 2 squares | 4.5 squares | orange |
| Hearths | 1.5 squares | 4 squares | orange |
| Candles | 0.7 squares | 2 squares | pale yellow |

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

*New in 4.0.0.*

A region's painted decorations can break, the same way prop tiles do (see [[Breakable Props]]). Where the scene lets fire spread, a fire area sets burnable decorations alight instead (see [[Fire and Smoke]]).

**Turning it on:**

1. Scene configuration → Animater → **Breaking, fire and ice** → tick **Breakable props**. *Changed in 4.16.0:* it was under **This place**.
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
| Carts, Kennels, Firewood stacks | Wood | As crates. Carts and kennels break like boxes. |
| Signposts | Wood | Topple, as a log mooring post does. |
| Candles | Wood | Almost any damage, or any shove. |
| Beehives, Bird nests | Plant | Fire only: burns away. |
| Oaks, Maples, Birches, Willows, Fruit trees, Blossom trees, Pines, Spruces, Palms | Plant | Fire only: burns away, crown and trunk together. |
| Dead trees | Wood | As crates. |

A toppled stalagmite, rock column, gravestone or statue leaves rubble. With the scene's **Rubble is difficult terrain** on, the fallen strip is difficult terrain, and the GM is whispered the names of any tokens under it. A broken or tipped brazier and a fallen street lamp put their light out until they're repaired.

Every other kind never breaks: rocks, boulders, stumps, logs, mushrooms, bones, bones in rubble, broken pillars, mine timbers, wells, paving, anvils, treasure, hearths, dock sections, broken furniture, lily pads, stepping stones, stream rocks, floating debris, the small plants and pieces new in 4.20.0, and the rest.

**Underground**, cobwebs and crystals are drawn by the cave's own webs and crystals. A cobweb breaks only where the cave hangs a web (in a corner against walls, on floor the scene's placed lights reach). Crystals break only while the world's **Crystals** setting (Animater settings → **Caves & indoors**) is on. Every screen agrees on this: a player's own Quality and their own cave and lamp switches never change what can break. A screen that doesn't draw a web or crystal shows no wreck for it either.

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

- **Moving a region** carries what was painted into it, and the rubbed-out spots, along with it. This only happens when the region is moved without being resized or reshaped. Otherwise the painted decorations stay where they were.
- **Size** scales the painted decorations too, not only the scatter. **Height** makes them all taller or shorter.

**Broken decorations.** A scattered decoration is known by where it stands. Editing the region so its scatter moves (its shape, **Where**, **How dense**, **Size**, or rubbing out with the brush) brings the scattered ones back whole, and a toppled one's rubble goes with it. Painted decorations keep their breaks for as long as they stay, and dragging the region carries them and their breaks with it. A toppled one with rubble stands up again.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Map painting** (in **Buttons in the Animater controls**) | — | On | — | In the Animater controls: a brush for painting floors (water, grass, stone…) and decorations (rocks, trees, crates…) onto the map. A region's Decorations section can still scatter decorations. |
| **Light through trees** | On | On | — | Overhead tree tiles cast their shade on the ground away from the sun, broken by sun flecks that drift and wink as the leaves move: short at noon, long and golden at dawn and dusk, silver under a bright moon, faint under clouds. A tile counts as a tree when its file name says so (tree, oak, pine, canopy, foliage…); Tile configuration → Animater → Sunlight decides for one tile. Drawn at Balanced quality or better. |
