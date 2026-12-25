# Buildings

Animater can draw buildings straight onto the map, and it can lay out a whole map for you. A building drawn this way is not a picture: its walls are real Foundry walls, its doors open, its windows let the sun in, and its roof takes the weather and fades when you look inside.

This page covers the **Buildings** tab of the Map painting bar, **House styles**, how those buildings behave in the world, covering them with your own pictures, the scene tick for maps whose roofs are part of the picture, **Build a map**, and the **Plan view**, which shows a map as rooms you can move. The bar itself, its tabs and the controls they share are on [[Map Painting]].

*New in 4.7.0, with additions up to 4.8.0. House styles, the Plan view, and upstairs and cellars are new in 4.23.0.* All of it is for the GM.

## The Buildings tab

Open the Map painting bar (Animater controls → **Map painting**) and pick the house tab, **Buildings**, or press **4**. The changelog calls this tab Structures; the bar now labels it **Buildings**.

![Map painting bar on the Buildings tool, with Draw, Add and Change modes, wall materials and the Yours row](images/map-painting-buildings.png)

*The Buildings tool on Wall, with the empty **Yours** row and its **From a file** button. Taken on Animater 4.26.0.*

The tab's modes come in three groups. Each button has a short name, and its full name shows when the pointer rests on it.

| Group | Button | Full name | What it does |
|---|---|---|---|
| Draw | **House** | Whole building | Drag a box: walls, a door, windows, a floor and a roof in one go. *New in 4.8.0.* |
| Draw | **Room** | Rectangle room | Drag corner to corner: four closed walls. |
| Draw | **Round** | Round room | Drag out from the middle: a ring of walls. |
| Draw | **Wall** | Wall | Drag along the map to lay a wall. |
| Add | **Door** | Doorway | Click a wall to cut a doorway and hang a door. |
| Add | **Window** | Window | Click a wall to cut an opening and set a window in it. |
| Add | **Roof** | Roof | Click inside a room to roof it, or click a roof to take it off. |
| Add | **Furnish** | Furnish | Click inside a room to fill it with furniture. *New in 4.8.0.* |
| Change | **Style** | House styles | Click inside a building to give it a whole look at once. *New in 4.23.0.* See [House styles](#house-styles). |
| Change | **Move** | Move building | Drag a whole building somewhere else. |
| Change | **Region** | Region | Click inside a room to make a region in its shape. *New in 4.7.3.* |
| Change | **Erase** | Erase | Click or drag over a painted wall to remove it. |

A line of hints under the bar says what a click or drag does in the mode you're in.

There is no brush on this tab, so the mouse wheel changes the number the mode is mostly about:

- **Ctrl+wheel:** how thick a wall is (Wall, Room, Round, House), how wide a doorway or window is, or the years on a roof.
- **Shift+wheel:** the years on a wall (Wall, Room, Round, House).

**Ctrl+Z** takes back what you laid, and **Ctrl+Shift+Z** lays it again, as on the other tabs.

### Walls

Drag along the map and a wall is laid behind the pointer. It turns where you turn. Drag back over a corner to take that leg off again. Hold **Shift** to rub out instead.

The row of tiles shows each material painted as it will look:

| Material | What it is |
|---|---|
| **Dressed stone** | Long squared blocks in two courses. |
| **Fieldstone** | Unsquared rubble, packed rather than coursed. |
| **Brick** | Three tight courses of muted clay. |
| **Timber** | Planking with the grain along the wall, and iron straps. |
| **Palisade** | Log tops, rings and all. |
| **Adobe** | Rendered mud with no courses. |
| **Hewn rock** | Cut from the rock, showing only chisel marks. |
| **Living rock** | Never cut: rock that was always this shape. |

Under the tiles:

- **Thick:** from 0.08 to 0.4 of a square.
- **Years on it:** from new to ruined. The label reads *kept*, *lived in*, *abandoned* or *ruined* as you slide it. Older walls get moss, soot and crumbling tops.
- **Curved:** the wall bends smoothly through the corners you drag instead of turning sharply. Good for a round tower, an apse or a cave mouth. The wall is made of short straight pieces along the curve, so sight and movement follow it exactly.
- **Colour** (under More): a colour mixed into the material itself, such as whitewash or red sandstone. It's still stone, grain and all. Walls already up keep the colour they were drawn in. **None** turns it off.

**They are real Foundry walls.** Each one stops movement, sight and light exactly where it is painted. It carries its material, age, thickness and colour with it, and that is what Animater paints. Animater only paints walls that have a material. A wall gets one by being laid here, or in its own Wall configuration. Walls without a material, such as the ones the map came with, stay as Foundry draws them.

**Where an inside wall meets an outside one** *(4.7.0)*, the wall that carries straight on stays one wall, with one ragged edge and one ink line. Only the wall built against it starts a new stretch. A corner is always one wall, however sharp it is.

**Partitions.** A wall with rooms on both sides is recognised as an inside wall and drawn as one. It is thinner (about 0.62 of the thickness), stands lower, passes under the outer walls, and throws a shorter shadow.

### Rectangle room and Round room

**Room** (Rectangle room): drag from one corner of the room to the opposite one. Four walls close on the grid, never smaller than one square each way. The corner you started from stays where it is, so the room doesn't flip under the pointer.

**Round** (Round room): drag from the middle outwards, and further out for a wider ring. The middle snaps to the grid but the ring doesn't, which is what keeps it round. A round room is the one kind of room that takes a conical roof.

Both use the wall material, thickness, age and colour picked in Wall mode.

### Doors

Click a painted wall and a doorway is cut there with a door hung in it. Click an opening that's already there to swap in the door you've picked.

| Door | What it is |
|---|---|
| **To match** | Whatever the wall would have: planked in timber, banded oak in stone, a slab in hewn rock. |
| **Planked** | Boards and two iron bands: a room door. |
| **Banded oak** | Heavy boards, three bands and studs: a strong door. |
| **Stone slab** | Cut from the same rock, and pivoting: a tomb or a vault. |
| **Iron** | Plates and rivets: a cell or a strongroom. |
| **Portcullis** | Bars: you can see through it, but nothing gets past. |
| **Hide** | Hung, not hinged: a hut, a cave mouth or a tent. |

- **Wide:** from half a square to three squares, in quarter steps.
- **Opens:** **Inside** or **Outside**.
- **Double doors:** two leaves meeting in the middle. *Since 4.7.0* a pair is one Foundry door with one door control. Both leaves swing apart together, hung at opposite ends of the opening. The tick's own tooltip still says each half opens on its own, which is no longer true.
- **Hinge the far end:** hang the door on the other end of the opening. Which end it hangs on and which way it opens are separate choices. It changes nothing for a pair.

Doors swing open rather than snapping. Seen from above, a door shows a small dark handle on each face at the end it opens from. The bolts, rivets, bands and hinge pins are kept small *(4.7.0)*.

For what a door can do beyond this (breaking, bats bursting through), see [[Windows and Doors]].

### Windows

Click a painted wall and an opening is cut there with a window set in it. Click an opening that's already there to swap in the window you've picked.

The kinds: **To match** (whatever the wall would have), **Wooden**, **Shutters**, **Glass**, **Curtains**, **Mosaic**, **Leaded**, **Rose**, **Frosted**, **Open sill**, **Barred**, **Arrow slit** and **Broken out**. The first eight open and shut. The last four are fixed openings.

- **Wide:** half a square to three squares.
- **Opens:** **Inside** or **Outside**.
- **Can be climbed through:** when the window is open, creatures can climb through it. A shut window stops everyone.

A window laid here is a full Animater window, with the same open and shut control and the same rules for light, sight and sound as one set in Wall configuration. See [[Windows and Doors]]. An open window lets the sun lie in a shaft on the floor inside (see [[Sun Moon and Shadows]]).

### Roofs

Click inside a room the walls close in and a roof goes over it. **Shift-click** puts one roof over the whole building, straight across its inside walls. Click a roof to take it off again *(taking a roof off is new in 4.8.0)*. Putting a roof on or taking one off can be undone with Ctrl+Z.

**Covering:** **To match** (the roof that room's walls would carry), **Thatch**, **Clay tile**, **Slate**, **Shingle**, **Planks**, **Lead**, **Turf** or **Canvas**.

- **Shape:** **To fit**, **Hipped**, **Gabled**, **Lean-to**, **Pyramid** or **Conical**. A conical roof only fits a round room. On any other room it takes the shape that fits, and Animater tells you so.
- **Years on it:** *new*, *weathered*, *old* or *falling in*.
- **Chimney** (under More): **None**, **Brick** or **Stone**. *Read from the code:* the chimney is painted on the roof. I found no chimney smoke tied to these painted chimneys.
- **Colour** (under More): a colour mixed into the covering, for red pantiles or green copper.
- **Dressed for holidays** and **Hangs out**: see Feast days below.

A roof keeps its own shape, chimney, colour and holiday choice once it is laid. Changing the bar afterwards only affects the next roof.

### Feast days

Tick **Dressed for holidays** before you lay a roof and that building dresses up on a feast day. **Hangs out** chooses **Garlands** (a scalloped rope of lanterns along the eaves), **Banners** (cloth hung from the eaves) or **Both**.

On a feast day the decorations hang off the eaves in the day's own colours and swing in the wind the [[Weather Panel]] is blowing. At dusk the lanterns light up and cast their own light. The eave stops that light, so it lights the street and not the roof above.

Where the day comes from:

- **Calendaria:** its current festival. When several festivals fall on the same day, a building wears all their colours together.
- **By hand:** in Roof mode, under More, the box marked **This scene** has a **Holiday today** tick, with one to three colours. It's saved on the scene, not on the bar, and it wins over the calendar. It works without any calendar module.

### House in one drag

*New in 4.8.0.* In **House** mode, drag a box at least one square each way. You get a whole building at once: four walls of the material picked in Wall mode, a door, windows, a floor and a roof.

- Drag down the map and the door faces south. Drag up and it faces north.
- The door, window and roof are the ones picked in Door, Window and Roof modes.
- The house is your own work, not marked as built, so **Build a map** never clears it. **Ctrl+Z** takes the whole house back in one step.

### Furnish

*New in 4.8.0.* Pick what the room is under **Furnish as**, then click inside a room the walls close in. It is filled with what such a room holds, kept clear of its doors and only where the room really is (a round tower is furnished along its walls and in the middle, not in the corners of its box). Click again for a different arrangement. Ctrl+Z takes it back. Afterwards, the **Select** tab moves any single piece.

The seventeen kinds: **Home**, **Bedroom**, **Kitchen**, **Tavern**, **Shop**, **Smithy**, **Library**, **Shrine**, **Guardroom**, **Storeroom**, **Prison**, **Crypt**, **Great hall**, **Treasury**, **Lair**, **Barn** and **Stable**.

The furniture is laid as a decorations region of its own, named after the room kind (such as "Tavern furnishings"). Furnishing the same room again replaces only that region. Anything else in the room is left alone. A room smaller than two squares each way is too small to furnish.

### Move building

Drag from inside a building and the whole of it goes together: its walls, doorways, windows and roof. *Since 4.7.0* it moves the whole building straight through its inside walls, not just the room you clicked. Drag a wall itself to move only that wall. Everything lands on the grid, and Ctrl+Z puts it back.

### Region mode

*New in 4.7.3.* Click inside a room and a Foundry region is drawn around it, following the inside faces of the walls. **Shift-click** draws one around the whole building, straight through its inside walls. A room built around a courtyard gets the courtyard as a hole. The region is named "Room" or "Building" and is undone with Ctrl+Z like any other stroke.

The region is worked out square by square. A wall that doesn't sit on a grid line costs the region a square on that side, so a round tower comes out as a blocky ring.

### Erase

Click or drag over a painted wall to remove it. Only walls painted with this bar are removed, never the map's own. Hold **Shift** to draw instead.

## House styles

*New in 4.23.0.* A house style is one look for a whole building: its walls, roof, door, windows and floor, the roads that go with it, and what its furniture is made of.

![The House styles window beside the Plan view panel, with styles as pictures and a row for each part](images/house-styles.jpg)

*House styles, opened from Plan view with **Every building**. Taken on Animater 4.26.0.*

On the Buildings tab, pick **Style**. The **House styles** window opens, and stays open while Style is the mode in hand.

- **Click inside a building** and its painted walls, doors, windows, roof and floor take the style picked. A building with no roof gets one. A style with no roof takes the roof off.
- **Shift-click** changes one room's floor and nothing else.
- **Dress the whole map**, in the window, dresses every painted building on this level and every road drawn with the **Paths** tab.

Dressing moves nothing: the walls and openings stay where they are. Ctrl+Z takes it back in one step. It works on walls painted with Animater, and a building whose walls aren't painted is left alone, with a message saying so.

### Picking a style

The window has three tabs:

| Tab | What it holds |
|---|---|
| **Ours** | Eight styles: **Village cottage**, **Stone keep**, **Brick town**, **Frontier fort**, **Desert town**, **Old ruin**, **Cave hold** (no roof) and **Chapel**. |
| **Mine** | Styles you saved, up to 24. They are kept with you (your own user in this world), so they are there on every scene. |
| **In this map** | The styles already on this level, each with how many buildings wear it. |

Under the styles you can change any part of the one picked:

- **Walls**, **Roof** (or **No roof**), **Door**, **Window**, **Floor** and **Road**.
- **Years on it:** *new*, *weathered*, *old* or *falling in*.
- **Furniture:** the look of the Forgotten Adventures pieces the Plan view furnishes with. **Wood** (Dark, Light, Red, Walnut, Ashen), **Stone** (Slate, Earthy, Redrock, Sandstone, Volcanic, Marble), **Metal** (Iron, Rusty, Brass, Gold) and **Upkeep** (Kept, Worn).

Walls, roof, door and window also take a picture of your own (see [Buildings in your own stone](#buildings-in-your-own-stone)). With the FA Nexus module on, the walls, door and window rows offer Forgotten Adventures' free ones too. A piece is downloaded into your world when you pick it. One that couldn't be fetched isn't used, and the window says to click it to try again.

**Save as mine** keeps the look under a name, and **Reset** goes back to the style as it was. Under Mine, **Save to file** and **Load file** take your styles to another world. A style that uses a picture of yours keeps only the path to it, so the other world needs the same file.

## Buildings in the world

**Painted in the sun.** Every wall, door leaf, window pane and roof is painted lit from where the sun actually stands. It is painted again as the sun moves (about every 12 degrees), so a building's shading turns through the day. The walls throw their shadows away from the sun, and sun through a window or an open door lies on the floor inside. See [[Sun Moon and Shadows]].

**Weather and seasons.** Snow lying on the ground builds up on the roofs, and rain darkens them, taken from the same ground snow and wetness as the rest of the map (see [[Snow and Wet Ground]]). The season colours the walls and roofs, so a house looks different in spring and in autumn.

**A roof keeps the room dry.** The floor under a painted roof counts as indoors: rain and snow don't fall there and creatures standing there stay dry. Under a conical roof that floor is round *(4.7.4)*.

**Lamps don't light the roof** *(4.7.0)*. A lantern in a room no longer lights the roof above it. Roofs take the sky's light instead: as dark as the scene, gold at dawn and dusk, and silver under the moon.

**Roofs drawn above the lighting** *(4.7.2)*. 4.7.0's first attempt left roofs looking see-through. Since 4.7.2 they are drawn above the lighting but solid: over the creatures, under the walls, templates and door controls, so the GM can still see and reach those.

### When a roof opens

A roof fades over a creature you're holding that stands under it, so you can see the room. It also opens where your creatures can actually see. That opening reaches a little past the walls so someone inside sees the stone of their own room.

- **Who counts:** the creatures you have selected. A player with none selected counts their own creatures that have vision. A GM with none selected uses the pointer instead (below).
- **Seeing in first** *(4.7.2)*: each creature must be able to see some of the room itself before its view may open the roof. Walk up to an open door and you see in. Stand outside a shut one and the roof stays. This replaced 4.7.1's rule, which only let creatures standing under the roof open it.
- **The GM's pointer** *(4.8.0)*: for a GM, the roof under the pointer fades and comes back when the pointer leaves, on the GM's own screen only.
- **While placing things** *(4.7.0)*: with the lighting, sounds, templates, tiles, walls, regions, notes or drawings layer active, every roof fades for the GM. *Read from the code:* the same happens while the Map painting bar is open on any tab except Buildings, or on the Buildings tab's Door, Window and Furnish modes. The other Buildings modes keep roofs showing so you can see what you're building.

Fading is always on your own screen only.

### One shadow in the roof's shape

*New in 4.7.4.* With **Walls cast shadows in sunlight** on, a roofed building throws one shadow, shaped like its roof, and the short shadow painted into the roof's picture is left off. With that setting off, the painted shadow is still there.

The shadow is the outline around the shadows of the roof's corners: the eaves cast from the height of the walls, the ridge or the peak from their own height. So a gable pushes a point out past its end wall, a lean-to throws further from its high side, a hipped roof narrows to its ridge, and a pyramid or a cone comes to a point. Under a high sun a hipped roof and a pyramid still end square, because the peak's shadow really does fall short of the eaves then.

- **Pitch:** roofs are as steep as they are wide. Their shape shows in the shadow whenever the sun is below 45 degrees.
- **Eaves on the walls:** a roof's eaves stand at the top of the tallest wall in its own room. On a map with levels that is the level's ceiling.
- **Round towers:** a cone's shadow is round, with no corners missing.

## Buildings are roofed

*New in 4.7.0.* Some maps have their roofs painted into the picture. Animater can see the walls of such a map but not the roofs, so a tavern's tables threw sun shadows as if there were no ceiling.

Scene configuration → **Animater** → **The place** → **Buildings are roofed** (off by default). *Changed in 4.16.0:* the tab was sorted into groups, and the tick's label lost its "here". With it on, every room the walls close in counts as under cover, for the sun and the weather alike. Furniture and creatures inside stop casting sun shadows. Light still comes in through windows, open doors and anything open to the sky, and lamps light the room as before.

Leave it off for walled yards, pens or cloisters that really are open to the sky.

## Buildings in your own stone

*New in 4.8.0.* A wall, door, window or roof can be covered with a picture you own instead of the painted one. It still behaves as an Animater building in every other way, and moss, snow, soot and age are still painted over it.

On the Wall, Door, Window and Roof modes, your own pictures follow the painted materials in the same row, under **Yours**:

- **Pick in Nexus** (when you have the FA Nexus asset browser): opens it on the right tab. Click a picture there and it joins the row. **Esc** cancels.
- **From a file:** Foundry's file browser, for any other pack.
- Right-click one of your tiles to take it off the row. What is already on maps keeps it. Each row holds up to 16 pictures.

A picture can't say what it's made of or how it behaves, so one choice beside it does. Animater guesses it from the picture's name:

- Wall: **Weathers as** (the wall material it weathers like).
- Roof: **Weathers as** (the covering).
- Window: **Opens as** (which of our windows it acts like; fixed ones are marked).

A picture that can't work is refused with the reason, for example a wall's corner piece instead of its long strip, a door's frame instead of its leaf, or a strip offered as roofing.

How each piece wears the picture:

- **Wall:** the strip is laid along the wall, scaled to the wall's thickness so doorways still fit. It is cut to a mitre wherever two stretches meet, at any angle.
- **Roof:** the roof keeps its shape, ridge and chimney. Each slope is laid with your roofing running down to its own eave and lit or shaded by where the sun stands.
- **Door:** your door leaf, hung on the same hinge and swinging with the real door.
- **Window:** the picture's frame stays in the wall and its pane becomes the leaves (split in two for a pair), opening and shutting with it.

Nothing of your art is shipped or stored by Animater. Each picture is read from where you keep it.

## Build a map

*New in 4.8.0.* **Build a map** lays out a whole map on an empty scene, worked out on your own computer. Nothing is sent anywhere.

![The Build a map window with What to build, Trees, Upstairs, Cellars and Seed](images/build-a-map.png)

*The Build a map window. Taken on Animater 4.26.0.*

![A village seen from above: tiled, slate and thatched roofs beside a dirt road with a well](images/built-village.jpg)

*A **Village** it built, in Animater's own painting. Taken on Animater 4.26.0.*

**Where:** the **Build a map** button in the Animater controls, beside Map painting, or **Build a whole map** at the top of the Map painting bar. Both show when the Map painting button is shown and **Map making tools** is on. Open the scene you want to build on first.

The window:

- **What to build:** **Village** (a road through a few houses, a well, perhaps a pond), **Roadside inn** (an inn with its stable and yard), **Forest camp** (a clearing with a fire and tents), **Farm** (farmhouse, barn, fenced fields, orchard), **Graveyard** (a fenced churchyard with a chapel), **Harbour** (a cobbled quay with piers, boats and warehouses), **Ruin** (roofless stone buildings round an old court), **Dungeon** (rooms cut from rock, a door in every wall between them) or **Cave** (a cavern with a ragged rock wall, pillars and a pool).
- **Trees:** **None**, **A few**, **The usual** or **Thick**.
- **Upstairs** and **Cellars:** **None**, **Some buildings** or **Most buildings**. *New in 4.23.0.* Inns get bedrooms upstairs and houses a loft. A cellar is a wine cellar or a storeroom. Each storey goes on its own Level of the scene, with stairs between them (see [Upstairs and cellars](#upstairs-and-cellars)).
- **Seed:** leave it empty for a new map each time, or type a whole number. The same seed always builds the same map on a scene of the same size. The box shows the last seed used here.
- **Things can break:** *New in 4.23.0.* On, the doors, glass windows, furniture and decorations it lays can be smashed, and the scene's **Breakable props** is turned on with it. Off, nothing it lays breaks. See [[Breakable Props]].
- **Dress it with your pictures:** see below.

**What it writes** is an ordinary painted map: floor regions, painted walls with their doors and windows, roofs, decorations regions and fires as lights. The Map painting bar and the region panel edit it afterwards like anything else, and the [Plan view](#plan-view) shows its rooms as boxes to move about.

**Fires are real lights** *(4.23.0)*. Each hearth, brazier, street lamp and set of candles it lays gets a real Foundry light with a flame, which goes out when the thing is broken.

**Building again or clearing takes only its own.** Everything it makes is marked as built. Once something has been built, the button reads **Build again**, which replaces what was built before, and **Clear what was built** appears, which removes only that. Clearing also takes away the Plan view's plan, and the Upstairs and Cellar Levels it made, once nothing else is on them. Your own walls, regions, roofs and lights are never touched. If the scene already has a picture, walls or regions of its own, the window says so and builds over the top of them. After building, a message gives the seed and how many buildings and things were made.

### Dress it with your pictures

The pictures are the ones in your **Yours** rows on the Map painting bar. *Changed in 4.23.0:* this part always shows, and you can add pictures to it here. What you choose is remembered for next time.

- **How much:** how much of the map wears your pictures (its buildings, water and decorations), from none to all of it, in steps of ten. It starts at 70%. The rest is painted.
- **Walls**, **Roofs**, **Doors**, **Windows**, **Room floors**, **Ground**, **Water**, **Decorations:** one tick per picture of yours, to allow or leave it out, plus **Ours too** to keep the painted ones in the mix for that row. **+ Add** at the end of a row adds another picture. A row with none of yours says "None of yours yet: ours is used." *Room floors, Water and Decorations are new in 4.23.0.*
- **Dealt out:** **Whole map alike** (the same picture for the same kind everywhere), **Each building its own**, or **Every piece** (each door and window dealt separately).
- **Only where it suits** (on by default): a picture only goes where the painted kind it stands for would have been, such as brick on a house that would have been brick. What each picture stands for is its **Weathers as** on the bar.
- **All yours or none** (on by default): a building wears your walls and your roofing together, or neither.

The pictures are dealt by the map's seed, so the same seed and the same ticks build the same map. Raising **How much** never reshuffles buildings that were already dressed. A round tower always keeps the painted conical roof. Ground only takes a picture laid as the same kind of floor. A water picture is laid as the water's bed.

**Decorations** swaps some of the things standing about the map for pictures of yours. With **Only where it suits** on, each is one that stands about as tall. Trees, lights and pools, the things inside buildings, and anything on the water are never swapped.

If **All yours or none** kept some buildings painted, because you have a wall picture for them and no roof picture or the other way round, the message at the end says how many.

## Plan view

*New in 4.23.0.* The **Plan view** shows a map as a plan: each room a box with its name, its doors and windows in the walls, and the things in it drawn where they stand. Move the boxes about, then have the plan painted as a real map again.

![A village shown as a plan, each room labelled with the furniture in it](images/plan-view.jpg)

*A built village in Plan view: every room and what stands in it. Taken on Animater 4.26.0.*

**Where:** the **Plan view** button in the Animater controls, beside Build a map. It shows when the Map painting button does. Click it again to close it.

It opens on:

- **A map Build a map made.** Its buildings are already rooms. Round towers, ruins open to the sky and buildings in your own pictures aren't in the plan, and stay as they were built.
- **Walls you painted yourself**, once you say so (see [Hand-painted maps](#hand-painted-maps)).
- **An empty scene.** You get an empty plan, in the Cave hold style until you pick another. Drag out the first room.

### Drawing rooms

| Do this | To |
|---|---|
| Drag a room | Move it, with everything in it |
| Drag a room's side | Make it bigger or smaller |
| Drag over bare ground | Make a new room, at least two squares each way. **New rooms** picks its kind. |
| Click the wall between two rooms | Change it from a wall to a door, then an open archway, then a wall again |
| Click a picked room's outside wall | Set a window there. Click it again for a door, and again to take it away. |
| Drag a door or window | Slide it along its wall |

A room shows red where it won't fit: over another room, or off the map.

The twenty kinds of room: **Entrance**, **Corridor**, **Guardroom**, **Prison**, **Shrine**, **Crypt**, **Storeroom**, **Library**, **Great hall**, **Treasury**, **Lair**, **Kitchen**, **Bedroom**, **Home**, **Tavern**, **Shop**, **Smithy**, **Study**, **Barn** and **Stable**. The kind decides the furniture. An entrance and a corridor stand empty.

Click a room to pick it. Its panel has its kind, **Furnish afresh** (a new arrangement), a bin, and **Floor**: as its building, any painted floor, or a ground picture of yours.

### Things in rooms

The picked room's panel lists its things. Beside each: **⟳** turns it, **✕** takes it out, and on a Forgotten Adventures piece **◐** offers its other looks. **Add to this room** adds more. On the plan, drag a thing to move it inside its room.

- **Piles.** Drop a thing on another and it lies on top, up to 12 high. **+ One on top** adds another of the same, and **▲ ▼** move a thing up or down its pile.
- **Groups.** Shift-click picks several things, and **Group** keeps them together: they are dragged and turned as one. Double-click picks one thing out of a group. **Ungroup** lets them go.
- **Delete** or Backspace takes away what is picked. **Esc** lets go of it, and pressed again closes the view.

**Forgotten Adventures pieces.** With the FA Nexus module on, **FA pieces** can be ticked, and rooms are then furnished with Forgotten Adventures' pieces, chosen to suit each room and made of the wood, stone and metal the house style names. **Add to this room** suggests some and searches the rest. Only its free pieces are offered. The first time, fetching the list takes about half a minute. The pieces used are downloaded into your world, so the map doesn't depend on another site afterwards. *Changed in 4.23.1:* that now holds whatever FA Nexus's own direct cloud URL setting says. Without FA Nexus, rooms get Animater's own painted decorations.

### Upstairs and cellars

**Storey** picks the floor you are drawing on: **Cellar**, **Ground** or **Upstairs**. On the other two, the ground rooms show dashed beneath. A room upstairs or in a cellar has to stand over ground rooms all the way through. If you move the ground out from under one, it is washed red.

- **+ Stairs up** and **+ Stairs down** set stairs where both storeys have a room. **⟳ Turn** turns them, and they are **1 square** or **2 squares** long. A two-square flight needs both squares inside one room on both storeys. A plan holds up to 24.
- **In play**, a token that walks onto the stairs is asked whether to change level.
- **Each storey is painted on a Level of the scene**, made for you if there isn't one.
- **Roofs** go over each building's top storey, and a lower wing keeps its own. The ground's floors show dimly from upstairs. Down in a cellar the roofs aren't seen at all.
- **Cellars** always have dressed stone walls and a stone floor, whatever the building is made of above, and no windows.

### Painting the plan

**Plan** and **Painted** switch between the plan and the real map. **Paint it** paints the plan, and only what differs from last time is painted again. A roof you changed or took off by hand since then is left as you made it.

- **The style button** opens [House styles](#house-styles). It dresses the picked room's building, or every building when no room is picked.
- **Can break** makes the plan's doors, glass windows and things breakable, and turns on the scene's **Breakable props**. Off, nothing it paints breaks.
- **Undo** or Ctrl+Z takes back your changes to the plan, the last 60.
- Close the view with changes not painted yet and the plan keeps them for next time.

A painted plan is an ordinary painted map: walls with real doors and windows, a floor region for each room, roofs, decorations, and tiles for the Forgotten Adventures pieces. Fires among them get real lights, as in Build a map.

### Hand-painted maps

On a scene whose walls you painted yourself, the Plan view says how many rooms and buildings they close off. **Read them as the plan** makes them rooms, each building in the style nearest to what you painted, with what you brushed inside as its things. Painting the plan then puts it in the place of your walls.

**Give back my painted walls**, after asking, takes away what the plan painted and puts your walls, roofs and brushed things back as they were. Changes made in the Plan view since then go too.

- Only walls that run along the grid's lines are read. An L-shaped room becomes two joined by an archway. A slanted wall, a round room, or a space with a gap in its walls stays as you painted it.
- On a scene with several Levels, the ground, the Level just above it and the one just below are read as storeys.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Map making tools** | On | — | — | The Map painting brush in the Animater controls. Off, its button is gone; everything already painted stays. A world that has built a map with it keeps it on. |
| **Map painting** (in **Buttons in the Animater controls**) | — | On | — | Shows the Map painting button in the Animater controls (and, with it, Build a map and Plan view). |
| **Painted walls** | On | On | — | Animater paints the walls that have a material (laid on the Buildings tab, or given one in their own configuration), with moss, snow, soot and crumbling tops as they age; walls that meet are painted as one run. |
| **Walls cast shadows in sunlight** | On | On | — | Walls throw shadows away from the sun; with it on, a roofed building's one shadow is its roof's. Drawn at Balanced quality or better. |
| **Wall height (squares)** | 2 | — | 0.5 to 10 | How tall walls stand for their shadows when neither the Wall Height module nor the scene's level gives a height. |

In Animater settings, **Map making tools** and **Painted walls** are under **Scenes & map making**, **Map painting** (in **Buttons in the Animater controls**) under **Interface & performance**, and **Walls cast shadows in sunlight** with its **Wall height** under **Light & shadow**. *Changed in 4.16.0.*

See also **Light through windows** on [[Windows and Doors]].

## Limits

- Region mode works square by square, so walls off the grid lines give a blocky region.
- A conical roof only fits a round room.
- Furnish needs a room at least two squares each way.
- Erase and Move only work on walls painted with the bar. A map's own walls are left alone.
- House styles only dress painted walls.
- The Plan view's rooms are boxes on the grid. Round and slanted rooms aren't part of it.
- **Buildings are roofed** can't tell a courtyard from a room. Leave it off on maps with open, walled spaces.

## See also

[[Map Painting]] · [[Windows and Doors]] · [[Sun Moon and Shadows]] · [[Snow and Wet Ground]] · [[Decorations]] · [[Weather Panel]] · [[Fire and Smoke]]

## Technical details

*For developers and the curious. Read from the 4.9.0 code, not run. House styles, the Plan view, storeys and the Build a map window were read from the 4.26.0 code.*

**Source:** the bar is `scripts/ui/decor-brush-bar.mjs` (modes `WALL_MODES`, wheel steps `WALL_WHEEL`). The strokes are in `scripts/shell/map-painting.mjs`: walls, `roofLay`, `roomFurnish`, `roomRegion`, `houseLay` and Move building. Painting, fading and feast days are in `scripts/shell/painted-buildings.mjs`. Build a map is `scripts/shell/map-builder.mjs`, with layouts in `engines/mapbuild/map-presets.mjs`, documents in `map-plan.mjs`, furniture in `furnish.mjs` and dressing in `map-dress.mjs`. Your own pictures are `engines/mapbuild/own-art.mjs` and `engines/motion/roof-cover.mjs`.

**Where things are kept.** A drawn wall is a Foundry Wall with `flags.animater.material`, `age`, `thick` and an optional `tint` (and a cover picture). Only walls with a known material are painted (`wall-looks.mjs` `wallPainted`). A door is a Foundry door with `flags.animater.door` (kind), `hinge`, `swing` and `pair`. A window is a wall with `flags.animater.window`. Roofs are not documents: they are a list in the scene flag `flags.animater.roofs`, each `{ id, x, y, w, h, kind, form, age, chimney, dressed, tint, hangs, material, round, cover }`. A hand-called feast day is `flags.animater.holiday` on the scene. **Buildings are roofed** is the scene flag `roofedBuildings`.

**House styles.** The styles and their parts are `engines/mapbuild/house-styles.mjs`, the window `ui/house-styles-panel.mjs`. Your own are in your user flag `animater.houseStyles`, read and written by `shell/house-styles-store.mjs`.

**Plan view.** `ui/plan-view-panel.mjs` draws it, `shell/plan-view.mjs` reads and writes the scene, and `engines/mapbuild/room-plan.mjs` holds the plan as pure data: rooms in grid squares, doors keyed by the two rooms they join, openings by a room's side. Walls are not kept: they are worked out from where rooms meet. `plan-read.mjs` reads hand-painted walls as a plan. What a plan paints is flagged `built` and `fromPlan`. A plan's roof carries a signature, so one changed by hand is told apart and left. Storeys are 0, 1 and -1, each on a scene Level, and stairs are regions with Foundry's own Change level behaviour. The Forgotten Adventures pieces come through `shell/fa-bridge.mjs`, and the fires' lights from `engines/mapbuild/fire-lights.mjs`.

**Roof layer.** Roofs are drawn in a container at zIndex 250 in `canvas.interface`. They are lit by a `ColorMatrixFilter` from the scene darkness and the sky's colour, not by Foundry's lighting.

**Roof opening.** `roof-sight.mjs` `roofOpenings` clips each viewer's sight polygon to the room first. Only if enough of the room is seen does it clip to the inset box that reaches past the walls.

**Partitions.** A wall with rooms on both sides (`building-plan.mjs` `partition`) is drawn at `PARTITION_THIN` (0.62) of its thickness and height.

**Build a map.** It writes regions (on the current level), walls, ambient lights and roofs, then records `{ preset, seed, trees }` in `flags.animater.builtMap`. `builtOf` finds the builder's own documents for clearing. Dressing uses its own seeded generator, and every building draws a number whether it is dressed or not, so changing **How much** doesn't reshuffle the others. A house from House mode goes through the same `planDocuments` with `mark: false`, so it isn't treated as built.
