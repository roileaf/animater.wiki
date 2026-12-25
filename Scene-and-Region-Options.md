# Scene and region options

Every Animater field on Foundry's own configuration windows and heads-up displays, as of 4.26.0, and where a region's settings went. Each row is short: the page it links to has the detail.

## Scene configuration → Animater

*Changed in 4.16.0.* The Animater tab has six groups: **The place**, **Arriving here**, **Sun and shadows**, **Weather**, **Life and tracks**, and **Breaking, fire and ice**. Each row has a one-line hint, with the full explanation behind its ⓘ. Rows that need another switch hide while that switch is off, and a line under it says how many more there are. A row that follows the world's setting says what that setting is now, such as *World setting (Off)*.

The rows below are in the order the tab shows them.

### The place

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Underground** | Tick | Off | A ceiling overhead everywhere. Cave or hall acoustics count too. Each level can say otherwise. See [Caves and Underground](Caves-and-Underground). |
| ↳ **Eyes in the dark** | Now and then, Often, Never | Now and then | Underground. Also shown with cave or hall acoustics, or on a scene with several levels. |
| **Buildings are roofed** | Tick | Off | *New in 4.7.0, as Buildings here are roofed.* Every room the walls close in counts as under cover, for the sun and the weather, so furniture indoors stops casting sun shadows. Windows, open doors and lamps still light it. Leave it off for walled yards that are open above. See **Buildings**. |
| **Floor** | From the scene (auto), or a floor | From the scene (auto) | What tokens walk on. See [Movement Effects](Movement-Effects). |
| **Regions paint their floors** | No: the map is already painted, Yes: for a bare map | **No** | For a bare map. *Called Region floor textures before 4.16.0.* See [Region Steps and Painted Floors](Region-Steps-and-Painted-Floors). |
| **Floor cover** | Off, Light, Full, Lush | **Off** | *New in 4.20.0.* Small painted pieces over the map's own floors: grass tufts, flowers, reeds, leaves, pebbles. They part as tokens walk through. A region can choose its own amount. |
| **Acoustics** | From the walls, Open air, Hall or temple, Cave or dungeon | From the walls | How Animater's sounds ring here. |
| **Fire lights are seen** | World setting, From above here, From the side here | World setting | *New in 4.18.0.* Which way the flames on this map's fire lights are drawn. See [[Fire and Lights]]. |
| **Lights here are electric** | Tick | Off | *New in 4.24.0.* Flickering lights here are lamps, with no flame, smoke, sparks, heat haze, crackle, moths or soot. A light given a **Fire** of its own still burns, and so do carried torches. |

### Arriving here

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Arrival** | World setting, No arrival, Settle, Sweep, Dawn, Tremor, Storm, Wide | World setting | *New in 4.4.3.* What the party sees in the first seconds when you pull them here. A click or a key ends it early. See **Handouts and Arrivals**. |
| **Name card** | Name it as they arrive, Say nothing, and a line of your own | Name it as they arrive | *New in 4.4.3.* The scene's name as the map arrives, with the hour and the weather under it. Write a line in the box beside it and that is said instead, on this map only. |
| **Handouts** | World setting, No arrival, Unfolds, Unrolls, Spread open, Laid down, Held up, Blown in, Pinned up, Lamplight over it, Whichever suits it | World setting | *New in 4.5.0.* How a handout you show reaches the players while they are on this map, lit by this scene. A page or journal can choose for itself. See **Handouts and Arrivals**. |

### Sun and shadows

The sun dial, with World default, Time of day, Fixed or No sun, and **Shadow strength**. See [[Sun Moon and Shadows]].

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Shadows from sun and moon** | Tick | **On** | *New in 3.7.0, as No shadows on this map.* Off, the sun and moon still light the map, but nothing casts a shadow from them. For a map that paints its own shadows. Shadows from lamps and a raised floor's own stay. |
| **Tiles stand as objects** | Tick | **On** | *New in 4.8.0.* Tiles that are things (a barrel, a cart, a bush from an asset pack) get a shadow from the sun, moon and nearby torches, the dark at their foot, and the ground's snow and rain. Floors, rugs, stains, roofs and trees are left alone. One tile can be set either way under its own **Sunlight**. If your placing tool draws its own drop shadow, turn that off. |
| ↳ **Object relief** | 0 to 1 | 0 | *New in 4.8.0.* How strongly the light shades the form of tiles that stand as objects. At 0 a tile is drawn as painted and only its metal glints. |
| **Sunrise and sunset colour** | World setting, Off here, Subtle here, Strong here | World setting | This scene's say over the setting. |

### Weather

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Weather on this scene** | Tick | **On** | Off, there is no weather here whatever the calendar says. The [[Weather Panel]] sets the same thing. *Before 4.16.0 this was No weather on this scene, ticked the other way round.* |
| **Wind** | How hard: From the weather, Sheltered, Calm, Breeze, Windy, Gale. Where from: From the weather's direction, or a compass point | From the weather | Sheltered is half the weather's. North is up the map. |
| ↳ **Rain and snow fall** | World setting, Straight down the map, With the wind, Seen from straight above | World setting | Which way they fall. Hidden while the scene has no weather. |
| ↳ **Storms darken the scene** | Tick | **On** | Off, storms here are only a look. It does nothing while the world's **Storms change the scene's darkness** is off. *Before 4.16.0 this was Storms leave the darkness alone, ticked the other way round.* See [[Storm Darkness]]. |
| **Climate** | From the weather and floor, Cold, Warm | From the weather and floor | Whether creatures' breath shows. |
| **Season colours on the ground** | World setting, Off here | World setting | *New in 3.8.5.* The season's colour over the map's grass, and fallen leaves in autumn. Off keeps the map as painted. |
| **Reflections on still water** | World setting, Off here | World setting | Turn it off for a map that paints its own water. |

### Life and tracks

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Animals** | **Open the Animals panel** button | | How many of each animal and how big are set in the Animals panel. The button is there only on the scene you are viewing. See [[Wildlife and Town Life]]. |
| **Night sounds** | World setting, Off here | World setting | The crickets out of doors after dark. |
| **Old tracks** | Off, The GM sees them, Everyone sees them | **Off** | Prints that age by the clock. |
| ↳ **Tracks last for** | Game hours, and a **Clear** button | | How long the prints stay, and wiping them now. |

### Breaking, fire and ice

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Breakable props** | Tick | Off | *New in 4.0.0.* Prop tiles break and leave wreckage, and so can doors, windows, marked walls and decorations. The indented rows below need it. See [Breakable Props](Breakable-Props). |
| ↳ **Chance a miss breaks a prop or window** | 0 to 100% | 25 | *New in 4.0.0.* For a plain miss beside a prop or window. A critical failure always breaks it. |
| ↳ **Rubble is difficult terrain** | Tick | Off | *New in 4.0.0.* A toppled statue's rubble costs double to cross. Each tile can override it. |
| ↳ **Doors and windows break** | Tick | **On** | *New in 4.0.0.* Doors and breakable windows can be smashed, and walls marked breakable can be breached. |
| ↳ ↳ **Spells wear doors down** | Tick | Off | *New in 4.5.1.* PF2e only. A spell's area waits for its damage roll and takes it off the door's Hardness and HP, instead of breaking the door on its damage type alone. Breakable walls go the same way. |
| ↳ **Ask me what a success does** | Tick | Off | *New in 4.5.1.* A won Force Open or lockpicking roll waits for you: break it open, let it hold while you take HP off it, rule that it stays shut, or (critical Force Open only) push it open unbroken. |
| ↳ **Fire spreads** | Tick | Off | *New in 4.4.0.* A fire area sets things alight, and a burning prop sets fire to what is next to it, round by round. See **Fire and Smoke**. |
| ↳ ↳ **Fires burn for (rounds)** | Number, 0 to 600 | Empty | *New in 4.12.0.* How many rounds a fire goes on burning, and making smoke, before it chars what it is burning. A round is six seconds out of combat. Left empty, a prop burns 3 rounds and grass 2. See **Fire and Smoke**. |
| ↳ ↳ **Fires fill rooms with smoke** | Tick | Off | *New in 4.4.0.* A fire indoors fills its room with smoke that drains out of open doors and windows. Rooms only. See **Fire and Smoke**. |
| **Cold freezes water** | Tick | Off | *New in 4.13.0.* A cold spell's area freezes the part of a still pond or lake it covers: a sheet of thin ice in the shape of the spell, which holds a Medium creature and breaks under a heavier one. Not a river, a waterfall or the sea. Works with Breakable props off too. See **Water**. |
| **On this scene** | **Repair broken props** button | | *New in 4.0.0.* GM only. Asks first, then puts back every broken prop, door, window, breached wall and decoration, and removes rubble. |
| **On this scene** | **Make all doors and windows breakable**, **Make none breakable** buttons | | *New in 4.0.0.* GM only. Asks first, naming the counts, then sets every door to Automatic or Never and every window to Yes or No. Ones already broken are left alone. |

![Scene configuration's Animater tab scrolled to Life and tracks and Breaking, fire and ice](images/scene-this-place.png)

*Life and tracks, and Breaking, fire and ice. Under **Breakable props** the tab says how many more rows ticking it brings. Taken on Animater 4.26.0.*

![Scene configuration's Animater tab at its top group, The place](images/scene-the-place.png)

*The first group, The place. Taken on Animater 4.26.0.*

**Smoke conceals, and never blocks sight.** The explanation behind **Fires fill rooms with smoke** still says thick smoke blocks sight. The 4.26.0 code no longer does that. See **Fire and Smoke**.

**What was renamed in 4.16.0:**

| Old name | Now |
|---|---|
| **Arriving on this scene**, **Name the place**, **Handouts arriving here** | **Arrival**, **Name card**, **Handouts**, under Arriving here |
| **Buildings here are roofed** | **Buildings are roofed**, under The place |
| **Region floor textures** | **Regions paint their floors**, under The place |
| **No weather on this scene** | **Weather on this scene**, the other way round |
| **Storms leave the darkness alone** | **Storms darken the scene**, the other way round |
| **No shadows on this map** | **Shadows from sun and moon**, the other way round |
| **Rain and snow fall down the map** | **Rain and snow fall**, under Weather |

A scene set up before keeps its choices.

**Gone from Scene configuration:**

- **Moving water** (3.8.0). All water regions move now. See [[Water]].
- **Outdoor life** and **Town life** (3.8.6). The Animals panel switches each scene's animals.
- **The animal rows** (3.8.11): how many of each kind and how big, and **All animals on this map**. They're in the Animals panel only.

## Level configuration

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Underground (Animater)** | As the scene, Underground, Above ground | As the scene | *New in 3.7.0.* This level underground or not, whatever the scene says: a cellar under a farmyard, or an upper floor over a dungeon. See [[Caves and Underground]]. |

## Region configuration → Animater

*Changed in 3.8.0.* A region's Animater settings are in the [[region panel|Region Steps and Painted Floors]], which a GM opens from the map on the Tokens or Regions layer. Its sections are listed [below](#the-region-panel).

The **Animater** tab in Foundry's region window only says how. *Changed in 4.4.2:* its line follows your **A region's panel opens on** setting, such as "Shift + right-click the region on the map to set it up." For a GM, on the scene being viewed, it has an **Open its panel** button, which closes the window and opens the panel at the region's centre. With the setting on **Only the region's sheet**, that button is the only way in.

**Where the old fields went:**

| Old field | In the panel now |
|---|---|
| **Animater floor** | The kind row, then **Floor** in the Ground section |
| **Stands over water** | **Over water** in the Ground section |
| **Casts a shadow**, **Its shadow**, **Built as**, **Posts** | The Ground section. See [Region Steps and Painted Floors](Region-Steps-and-Painted-Floors). |
| **Never freezes**, **Reflections**, **Flows toward**, **This is the sea**, **This is a waterfall** | The Water section, where **Never freezes** is now **Freezes in the cold**, the other way round. See [Water](Water). |
| **This is a tavern** | **Tavern murmur** in the Air section |
| **Drips from the ceiling**, **Drip pace**, **Pool depth** | The Drips section, or the Water section's **More** line |
| **Cavern** | The Cavern section of a Cave region, or **Room dressing** in the Air section. See [Caves and Underground](Caves-and-Underground). |
| **Open to the sky**, **Opens to the outside** | The Air section |
| **Window in it** (3.7.0) | **Window** and **Pane size** in the Air section, shown with Open to the sky. See [Windows and Doors](Windows-and-Doors). |
| **Edge softness** (3.7.0) | **Weather edge** in the Air section |
| **Weather and climate** (3.7.0) | **Weather** and **Climate** in the Air section |
| **Keep out** | The Animals section. See [Wildlife and Town Life](Wildlife-and-Town-Life). |
| **Animater look** | **Creatures inside** in the Look section |
| **Edit steps…** | The Steps section |
| **Cave-in** | Gone from the region. **Cave-in** and **Clear rubble** are in the Animater controls. |

### The region panel

*Read from the 4.26.0 code.* The kind row comes first: **None**, **Water**, **Ground**, **Indoors**, **Cave** or **Lava**. The kind decides which sections show. Each section folds to a one-line summary, and **More sections** adds the rest. Overlapping regions each get a tab.

The buttons in the panel's heading are **Cut a hole in this region** (a ring), **Delete this region** (a trash can), Foundry's own region configuration (a gear) and close. Drag the heading to move the panel. While the panel is open, dragging inside the region moves the region itself; hold Shift to lay it off the grid.

| Section | Fields |
|---|---|
| **Water** | **Kind** (Pond, River, Falls, Sea), **Flows toward**, **Current** (Very slow, Slow, Gentle, Swift, Rapids), **Breaks on rocks painted in the map**, **Reflections**, **Depth**, **Freezes in the cold**, **Thin ice** and what it holds up to, **Water sound**. For the sea: **Waves toward**, **Waves** (With the wind, Calm, Choppy, Rough, Stormy; *new in 4.25.4*), **Waves break on tokens** (off; *new in 4.25.18*) and **Beach along the shore**. See [[Water]]. |
| **Drips** | **Drips from the ceiling**, **Pace**, **Pool**, **Dripping sound** |
| **Ground** | **Floor**, **Over water** with **Built as** and **Posts**, **Changes with the seasons**, **Burns**, **Floor texture** with its style, opacity and pattern size, **Casts a shadow**. See [Region Steps and Painted Floors](Region-Steps-and-Painted-Floors). |
| **Cavern** | What the cave holds, its colour, stage, size and how many. See [[Caves and Underground]]. |
| **Air** | **Roof**, **Weather**, **Climate**, **Tavern murmur**, **Opens to the outside**, **Open to the sky**, **Open sides**, **Window**, **Pane size**, **Weather edge**, **Room dressing** |
| **Steps** | The region's steps, **Current here**, **Strength**, **Hide this step**, **Edit steps…** |
| **Animals** | A count for each animal, **Their size**, **Their pace** (*new in 4.13.0*), **Animal sounds**, **Out in the dark too** (off; *new in 4.13.0*), **Keep out**. See [[Wildlife and Town Life]]. |
| **Look** | **Floor cover** (As the scene, Off, Light, Full, Lush; *new in 4.20.0*), **Creatures inside**, **Soft edge**, and **Floor texture** on a region that isn't ground |
| **Decorations** | **Decorations**, **Where**, **How dense**, **Size**, **Height**, **Kinds** and **Paint or rub out here** (both *new in 4.15.1*), **Decorations can break** with its break options, **Repair decorations**. See [[Decorations]]. |
| **Height** | On a raised part or a crossing: its height, edge, and how the cliff looks and blocks, or what kind of crossing it is and where it runs. See **Map Painting**. |

**Holes in a region.** *New in 4.14.0.* Press **Cut a hole in this region**, then press and drag round the part to leave out: a boat on a lake, a table in a room. The hole is cut when you let go, and Escape gives up. If you have already downloaded the smart selection model (see [[Floor Regions]]), the ring is fitted to the thing you drew round, and a plain click on a thing outlines it. You see that outline first: Enter, or a click inside it, cuts it. Hold **Shift** to keep the ring exactly as you drew it. The fitting needs the level's map at its own place and size, not moved, scaled or turned. A hole in water stays dry: no reflection, and no shore round it.

## Wall configuration

The sections come in this order, after Foundry's own.

| Section | Field | Choices |
|---|---|---|
| Animater painted wall | **Made of** | Not painted, or a Structures wall material. *New in 4.7.0.* What the wall is painted as. See **Buildings**. |
| Animater shadow | **Casts no shadow** | Tick |
| Animater shadow | **Shadow top**, **Shadow bottom** | Numbers. Hidden with the Wall Height module. |
| Animater wildlife | **Wildlife passes through** | Tick |
| Animater door | **Bursting through** | What, when and how many. See [Windows and Doors](Windows-and-Doors). |
| Breakable | Door fields | See below. |
| Breakable | Window fields | See below. |
| Breakable | Wall fields | See below. |
| Animater window | **Window** | Auto, then windows that open and close: Wooden window, Wooden shutters, Glass, Curtains, Mosaic or stained glass, Leaded diamonds, Rose window, Frosted glass or oiled paper. Then ones always open: Empty frame, Curtained, Wooden lattice, Iron bars, Arrow slit. See [Windows and Doors](Windows-and-Doors). |
| Animater window | **Pattern size** | 0.5 to 2. How big the panes, diamonds, squares or bars are in its light. |
| Animater window | **Can be climbed through when open** | Tick. Only for a window that opens and closes. |

*New in 3.7.0:* Curtains, Mosaic or stained glass, Leaded diamonds, Rose window, Frosted glass or oiled paper, Wooden lattice, Iron bars, Arrow slit, **Pattern size** and **Can be climbed through when open**.

### The Breakable box

*New in 4.0.0, with locks in 4.5.0 and the last three rows in 4.5.1.* It shows its door fields while **Door Type** is Door or Secret, its window fields otherwise, and its wall fields only on a plain wall that isn't a window of any kind. Each hint says whether the scene has **Breakable props** on. See [Breakable Props](Breakable-Props).

| Shown on | Field | Choices |
|---|---|---|
| A door | **Breakable door** | Automatic (on when the scene has Breakable props), Never |
| A door | **Material** | Wood, Reinforced wood, Metal, Stone |
| A door | **Can be forced open** | Tick, on by default |
| A door | **Force open DC** | A number, blank for Automatic by material. Named in the system's own words; Draw Steel goes by tier and shows a note instead. Not shown in systems with no Force Open roll. |
| A door, PF2e | **AC**, **Hardness**, **HP**, **Broken Threshold** | Numbers, blank for Automatic by material. For Attack the door. |
| A door or window | **Lock** | Poor, Simple, Average, Good or Superior lock, each with its DC. Average by default. |
| A door or window | **Lock DC** | A number, blank to go by the lock. Draw Steel shows a note instead. |
| A door or window | **Successes to pick** | 1 to 20, blank to go by the lock |
| A window | **Window** | Automatic, Yes, No. Automatic is yes when its Animater window is glass, leaded, mosaic, rose or frosted. |
| A window | **Material** | Glass, Won't break |
| A plain wall | **Breakable wall** | No, Yes. See [Breakable walls](Breakable-Props#breakable-walls). |
| A plain wall | **Material** | Wood (palisade, plank wall), Brick, Stone (masonry), Metal (iron plate). The hint says what breaches it, and in PF2e its Hardness, HP and Broken Threshold. |
| All | **Spells break it** | Yes, No. No keeps a spell's area from breaking it; everything done by hand still does. |
| A door | **Break** | **Break door** button, GM only. *New in 4.19.2.* Breaks this door now, with no roll, and closes the window. Shown on a scene with **Breakable props** on, for a door that isn't set to Never and isn't already broken. |
| All | **Repair** | **Put this one back** button, GM only. Shown only when the door, window or wall is broken, damaged or one piece of a breach. Puts just this one back and closes the window. |

The lock fields show only in systems that have a lockpicking roll here. *Changed in 4.25.11:* they used to be drawn twice, and a lock you chose might not save. If a door's lock isn't what you set, choose it again and save.

## Ambient Light configuration → Light Animation

*New in 4.24.0:* a **Browse** button beside Foundry's Animation Type opens a window of moving previews, for lights and for a token's own light. See [[Fire and Lights]].

Below it is an **Animater** section of button rows. *Changed in 3.8.7:* buttons in place of drop-downs, and the light's preview follows each click.

| Row | Buttons |
|---|---|
| **Reacts to** | Nobody, Characters, Anyone, When I say. *New in 4.24.0.* Who sets the light off as they come near. Only for the looks that can answer someone, and only with the world's **Lights react to creatures** on. |
| **Walk width**, **Pairs of torches**, **Ends in a ring**, **Fit to sconces** | *New in 4.24.0; Fit to sconces in 4.24.1.* Only for the looks that light a walk. **Click two on the map** stands the first pair of torches on two sconces the map already draws. |
| **Players see it** | Yes, No. *New in 4.25.1.* Only for the darkness looks. No leaves players the plain grey Foundry shows for any darkness. |
| **Flame** | Auto, On, Off |
| **Fire** | Auto, Torch, Lantern, Brazier, Campfire, Cooking pot, Electric. *Cooking pot is new in 3.8.9, Electric in 4.24.0:* a lamp, with nothing burning. |
| **Flame size** | A slider, 25% to 400%. *Changed in 4.19.0:* it was a row of fixed sizes, up to 200%. |
| **Moths**, **Soot**, **Smoke**, **Heat haze** | Auto, On, Off. *Changed in 4.24.0:* **Smoke** off also keeps the light out of its room's haze. |
| **Sparks** | Auto, On, Off. *New in 3.8.7:* sparks and embers apart from the heat haze. |
| **Sound** | Auto, On, Off. *New in 3.8.9:* the fire heard close by, by its Fire kind. |
| **Chimney smoke** | Auto, On, Off |
| **Smoke colour** | Grey, White, Black, Brown, Green, Purple, Yellow, Red, Blue. *New in 4.6.1:* the colour of both the room's smoke and the chimney's plume. Grey is what a light with no colour set smokes. |
| **Fills the room with smoke** | Tick, off by default. *New in 4.4.0:* with the scene's **Fires fill rooms with smoke** on, this fire light fills its room. Leave it off for a hearth or brazier. See **Fire and Smoke**. |

Each row is its own switch. See [[Fire and Lights]].

## Tile configuration

**Appearance tab:**

| Field | Choices | What it does |
|---|---|---|
| **Animater: waves break on it** | Tick | *New in 4.0.0.* The sea's waves break along this tile's picture on the side they come from. For a ship or a rock in moving sea. See [Water](Water). |
| **Animater: rocks with the sea** | Tick | For a ship: it rolls with the swell, harder in wind and storm, and what stands on its deck moves with it. Only drawn: the tile, its walls and tokens keep their places. |

**Overhead tab, Animater:**

| Field | Choices | What it does |
|---|---|---|
| **Sunlight** | Auto, Tree, Roof, Object, None | How the sun passes the tile. *Object is new in 4.8.0:* it stands on the ground with its own shadow, snow and rain. Auto treats a tile as an object unless the scene has **Tiles stand as objects** off. See [Sun Moon and Shadows](Sun-Moon-and-Shadows). |
| **Leaves** | Auto, Sparse, Medium, Dense | How thick a tree's crown is. |
| **Tree type** | Auto (by its name), Broadleaf (oak, maple, elm), Pine, Spruce, fir or cypress, Palm, Birch, aspen or olive, Blossom or fruit tree, Bare or winter tree, Willow | *New in 3.7.0.* The pattern of its shade. Auto goes by the name, else a broadleaf. Spruce and Blossom are *new in 4.0.0*. |
| **Height** | A number in the scene's units, or Auto | How tall it stands, so how far its shade or shadow reaches. |

**Overhead tab, Breakable prop:** *New in 4.0.0.* See [Breakable Props](Breakable-Props).

| Field | Choices |
|---|---|
| **Material** | Automatic (by the file name), Wood, Glass, Clay, Metal, Stone, Plant, Won't break |
| **Breaks as** | Automatic, Shatter, Collapse, Topple, Burn away |
| **Rubble is difficult terrain** | Scene default, Yes, No. Only while it breaks as Topple. |
| **Contents** | Automatic, Nothing, Water, Wine, Oil, Grain, Loose goods, Books, Potions, Lamp oil, Black powder |
| **Burst (squares)** | 1 to 4, usually 2. Only with Black powder. |
| **Light prop** | Automatic, Yes, No |
| **Tips over instead of breaking** | Automatic, Yes, No |

![Animater section of Tile configuration](images/tile-config-animater.png)

## Token configuration

| Field | Tab | What it does |
|---|---|---|
| **Animater breath from** | Appearance | Where breath shows on the art. None turns it off. |
| **Animater casts no shadow** | Appearance | Never casts a shadow. |
| **Animater light held on** | Light | Right side, Left side or Nothing drawn. |
| **Animater light shown as** | Light | Auto, a torch, a lantern or a glowing orb. |
| **Animater blood colour** | Appearance | Creature type, No blood or a colour. Splatter decides when active. |
| **Animater creature voice** | Appearance | See [[Sounds and Voices]]. |
| **Animater movement sounds** | Appearance | A folding section. See [[Movement Effects]]. |
| **Animater: waves break on it** | Character | *New in 4.25.4.* For a ship made as a token: the sea's waves break along it. The foam lifts while it moves. See [Water](Water). |
| **Animater: carrier** | Character | *New in 4.4.0.* Not a carrier, Carries (nothing added), Wagon, Cart (hand cart), Boat, Sled or Mount. See **Carriers**. |
| **Animater: carrier look** | Character | *New in 4.4.0.* The painted vehicle it wears: Automatic (by its kind), Open wagon and horse, Covered wagon and horse, Hand cart, Sled, Rowing boat, Riding horse, or Token picture. |
| **Animater: passenger limit** | Character | *New in 4.4.0.* How many may ride. 0, the default, is off: nothing is refused. |
| **Animater: stow passengers out of sight** | Character | *New in 4.4.0.* Hides everyone aboard, which also puts out their light and vision. Off by default. |

![Animater fields on Token configuration](images/token-config-animater.png)

The first seven work on a placed token and on its actor's prototype token. The Character tab's fields are on a placed token's configuration only.

## Heads-up displays

| HUD | Button | What it does |
|---|---|---|
| Token | People button | *New in 4.4.0.* GM, with carriers on. Puts the selected tokens (or, on a carrier with nobody selected, the party) aboard, or puts everyone aboard down beside it. Shows only on a carrier or with tokens selected. See **Carriers**. |
| Token | **Boss entrance** (a crown) | *New in 4.15.0.* GM, on a creature. Opens the boss entrance panel for it. See [[Combat Drama]]. |
| Token | **Tokenshade** | *New in 4.0.0.* Pick a look for the token. See [[Looks and Tokenshade]]. |
| Tile | **Break it** / **Put it back (Animater)** | *New in 4.5.0.* GM, on a scene with **Breakable props** on. A hammer breaks the prop where it stands; on a broken one an arrow puts it back. Not shown on a tile nothing ordinary can break. See [Breakable Props](Breakable-Props). |
| Tile, Drawing | **Tokenshade** | *New in 4.9.0.* The token's look picker, for a tile or a drawing. See [[Looks and Tokenshade]]. |

## Journals

*New in 4.5.0.* See **Handouts and Arrivals**.

| Where | Field | What it does |
|---|---|---|
| A journal's window header (GM) | **How this arrives (Animater)** button | Opens a dialog with **This page** (the page open) and **This journal, for pages that say nothing**. **Save**, **Preview** (*new in 4.5.1:* plays the arrival on your screen alone, then asks again) and **Cancel**. |
| An image, text, video or PDF page's own configuration | **How this one arrives** | How this page reaches the players when you show it, whatever the journal, scene or module says. *Changed in 4.13.0:* the row shows only where arrivals are in use: turned on for the world, the scene you're viewing or a page of this journal. |

The order of say is the page, then the journal, then the scene's **Handouts**, then the module's setting.

*New in 4.19.1.* Writing `@Cutscene[name]` in a journal page makes a link that plays that cutscene.

## See also

[[Region Steps and Painted Floors]] · [[Breakable Props]] · **Fire and Smoke** · **Buildings** · **Handouts and Arrivals** · **Carriers** · [[Fire and Lights]] · [[Sun Moon and Shadows]]

## Technical details

*For developers and the curious. Read from the 4.26.0 code, and not run.*

**Source.** The Scene, Level, Wall, Ambient Light, Tile, Token, Region and journal hooks are in `scripts/main.mjs` (`renderSceneConfig`, `renderLevelConfig`, `renderWallConfig`, `renderAmbientLightConfig`, `renderTileConfig`, `renderTokenConfig`, `renderRegionConfig`, `renderJournalEntrySheet`). The breakable fields are built in `scripts/ui/prop-config.mjs` (`propSceneFieldsHTML`, `propTileFieldsHTML`, `wallBreakFieldsHTML`, `smokeLightFieldHTML`), and the sun dial in `scripts/ui/scene-sun-config.mjs`.

**Scene tab.** *Changed in 4.16.0.* `scripts/ui/scene-tab.mjs` holds the order: `SCENE_TAB_GROUPS` is the six groups and their rows, and `SCENE_TAB_DEPENDS` says which row hides under which switch. The rows are still built by the hooks above, each marked `data-scene-row`, and `arrangeSceneTab` moves them into their groups. A row under a switch is hidden, not disabled, so its value is kept. The three switches shown the other way round (**Weather on this scene**, **Storms darken the scene**, **Shadows from sun and moon**) still save the old flags `weatherOff`, `stormDarkOff` and `noShadows`.

**Region panel.** `scripts/ui/region-panel.mjs`, `region-panel-model.mjs` and `region-panel-sections.mjs`.

**Flags.** Scene: `breakableProps`, `fireSpreads`, `smokeFills`, `propMissChance`, `breakWalls`, `wearDoors` (PF2e only, `DOOR_ATTACK_SYSTEMS`), `askSuccess`, `rubbleDifficult`, `arrival`, `arrivalCard`, `arrivalSays`, `handout`, `tileProps` (on unless `false`), `tileRelief`, `roofedBuildings`. A light's room smoke is `smokeSource`, kept apart from the scene's `smokeFills` and the old `roomSmoke` setting. A wall's breakable fields are under `breakWall`. A carrier token carries `carrier`, `carrierLook`, `carrierSeats` and `carrierStow` (`engines/motion/carriers.mjs` and `carrier-look.mjs`). The token HUD's people button needs the world setting `carriers` on.
