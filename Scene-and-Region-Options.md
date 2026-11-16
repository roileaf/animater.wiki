# Scene and region options

Every Animater field on Foundry's own configuration windows, and where a region's settings went.

## Scene configuration → Animater

The Animater tab has three parts: **This place**, the **Sun**, and **Creatures**.

### This place

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Underground** | Tick | Off | A ceiling overhead everywhere. Cave or hall acoustics count too. Each level can say otherwise. See [[Caves and Underground]]. |
| **Acoustics** | From the walls, Open air, Hall or temple, Cave or dungeon | From the walls | How Animater's sounds ring here. |
| **Climate** | From the weather and floor, Cold, Warm | From the weather and floor | Whether creatures' breath shows. |
| **Breakable props** | Tick | Off | *Not yet released (in the changelog's Unreleased section).* Prop tiles break and leave wreckage, and so can doors, windows, marked walls and decorations. See [Breakable Props](Breakable-Props). |
| **Chance a miss breaks a prop (%)** | 0 to 100 | 25 | *Not yet released (in the changelog's Unreleased section).* For a plain miss beside a prop or window. A critical failure always breaks it. |
| **Doors and windows break** | Tick | **On** | *Not yet released (in the changelog's Unreleased section).* With Breakable props on, doors and breakable windows can be smashed, and walls marked breakable can be breached. See [Breakable Props](Breakable-Props). |
| **Rubble is difficult terrain** | Tick | Off | *Not yet released (in the changelog's Unreleased section).* A toppled statue's rubble costs double to cross. Each tile can override it. |
| **Repair** | **Repair broken props** button | | *Not yet released (in the changelog's Unreleased section).* GM only. Asks first, then puts every broken prop, door, window, breached wall, light and decoration back, and removes rubble. |
| **Doors and windows** | **Make all doors and windows breakable**, **Make none breakable** buttons | | *Not yet released (in the changelog's Unreleased section).* GM only. Asks first, naming the counts, then sets every door to Automatic or Never and every window (Foundry's own and Animater's) to Yes or No. Plain walls and broken doors or windows are left alone. |
| **Wind** | How hard: From the weather, Sheltered, Calm, Breeze, Windy, Gale. Where from: From the weather's direction, or a compass point | From the weather | Sheltered is half the weather's. North is up the map. |
| **No weather on this scene** | Tick | Off | Whatever the calendar says, no weather here. |
| **Storms leave the darkness alone** | Tick | Off | With real storm darkness on, storms here are only a look. |
| **Rain and snow fall down the map** | As the module's setting, Yes here, No here, Seen from straight above | As the module's setting | Which way they fall. |
| **Sunrise and sunset colour** | As the module's setting, Off here, Subtle here, Strong here | As the module's setting | This scene's say over the setting. |
| **Floor** | From the scene (auto), or a floor | From the scene (auto) | What tokens walk on. See [[Movement Effects]]. |
| **Arriving on this scene** | From the module, Off, Settle, Sweep, Dawn, Tremor, Storm, Wide | From the module | *New in 4.4.3.* What the party sees in the first seconds when you pull them here. **Settle**: a breath of dark, then the map eases into place. **Sweep**: in close and off to one side, drifting out. **Dawn**: barely moves, and the light comes up instead. **Tremor**: the ground is still shaking as they get there. **Storm**: a flash of lightning shows them where they are. **Wide**: starts back from the map and pushes in on it. A beat that suits a reveal is tiresome on a corridor the party crosses four times a session, so most maps are best left alone. A click or a key ends one early. |
| **Name the place** | Name it as they arrive, Say nothing | Name it as they arrive | *New in 4.4.3.* The scene's name as the map arrives, with the hour from the calendar and the weather Animater is drawing under it. |
| **Say instead** | Any line | Empty | *New in 4.4.3.* Your own line under the name, on this map only. Left empty, the hour and the weather are used. |

![Scene configuration, part of the This place section](images/scene-weather-options.png)

### Sun

The sun dial, with World default, Time of day, Fixed or No sun, and **Shadow strength**. See [[Sun Moon and Shadows]].

| Field | Choices | Default | What it does |
|---|---|---|---|
| **No shadows on this map** | Tick | Off | *New in 3.7.0.* The sun and moon still light the map, but walls, roofs, trees, creatures and animals cast no shadow from them. For a map that paints its own shadows. Shadows from lamps and a raised floor's own stay. **No sun** takes the light away as well. |

### Creatures

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Animals** | A note | | How many of each animal and how big are set in the Animals panel (the paw button in the scene controls). See [[Wildlife and Town Life]]. |
| **Eyes in the dark** | Now and then, Often, Never | Now and then | Underground. |
| **Night sounds** | On, Off | On | The crickets out of doors after dark. |
| **Reflections on still water** | On, Off | On | For a map that paints its own water. |
| **Season colours on the ground** | On, Off | On | *New in 3.8.5.* The season's colour over the map's grass, and fallen leaves in autumn. Off keeps the map as painted, which matters when the scene's floor is Grass and the colour would cover its paths and trees too. |
| **Region floor textures** | Off, On | **Off** | Regions paint their floors, for a bare map. See [[Region Steps and Painted Floors]]. |
| **Old tracks** | Off, The GM sees them, Everyone sees them, plus game hours and a Clear button | **Off** | Prints that age by the clock. |

**Gone from Scene configuration:**

- **Moving water** (3.8.0). All water regions move now. See [[Water]].
- **Outdoor life** and **Town life** (3.8.6). The Animals panel switches each scene's animals.
- **The animal rows** (3.8.11): how many of each kind and how big, and **All animals on this map**. They're in the Animals panel only.

## Level configuration

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Underground (Animater)** | As the scene, Underground, Above ground | As the scene | *New in 3.7.0.* This level underground or not, whatever the scene says: a cellar under a farmyard, or an upper floor over a dungeon. **As the scene** names what the scene is. See [[Caves and Underground]]. |

## Region configuration → Animater

*Changed in 3.8.0.* A region's Animater settings are now in the [[region panel|Region Steps and Painted Floors]]: as GM, quickly right-click the region on the map, on the Tokens or Regions layer.

The **Animater** tab in Foundry's region window only says so. For a GM, on the scene being viewed, it has an **Open its panel** button, which closes the window and opens the panel at the region's centre.

**Where the old fields went:**

| Old field | In the panel now |
|---|---|
| **Animater floor** | The kind row, then **Floor** in the Ground section |
| **Stands over water** | **Over water** in the Ground section |
| **Casts a shadow**, **Its shadow**, **Built as**, **Posts** | The Ground section. See [[Region Steps and Painted Floors]]. |
| **Never freezes**, **Reflections**, **Flows toward**, **This is the sea**, **This is a waterfall** | The Water section. See [[Water]]. |
| **This is a tavern** | **Tavern murmur** in the Air section |
| **Drips from the ceiling**, **Drip pace**, **Pool depth** | The Drips section, or the Water section's **More** line |
| **Cavern** | The Cavern section of a Cave region, or **Room dressing** in the Air section. See [[Caves and Underground]]. |
| **Open to the sky**, **Opens to the outside** | The Air section |
| **Window in it** (3.7.0) | **Window** and **Pane size** in the Air section, shown with Open to the sky. See [[Windows and Doors]]. |
| **Edge softness** (3.7.0) | **Weather edge** in the Air section |
| **Weather and climate** (3.7.0) | **Weather** and **Climate** in the Air section |
| **Keep out** | The Animals section. See [[Wildlife and Town Life]]. |
| **Animater look** | **Creatures inside** in the Look section |
| **Edit steps…** | The Steps section |
| **Cave-in** | Gone from the region. **Cave-in** and **Clear rubble** are in the Animater controls. |

New since 3.5.0, and only in the panel: **Roof** in the Air section and **Texture opacity** (both *not yet released*), the region's animals with their counts and size, and **Decorations**, with **Decorations can break**, its six break options and **Repair decorations**. See [[Decorations]].

## Wall configuration

| Section | Field | Choices |
|---|---|---|
| Animater shadow | **Casts no shadow** | Tick |
| Animater shadow | **Shadow top**, **Shadow bottom** | Numbers. Hidden with the Wall Height module. |
| Animater wildlife | **Wildlife passes through** | Tick |
| Animater door | **Bursting through** | What, when and how many. See [[Windows and Doors]]. |
| Breakable | **Breakable door**, **Material** (Wood, Reinforced wood, Metal, Stone), **Can be forced open**, **Force open DC**, and in PF2e **AC**, **Hardness**, **HP**, **Broken Threshold** | On a door. *Not yet released (in the changelog's Unreleased section).* See [Breakable Props](Breakable-Props). |
| Breakable | **Window** (Automatic, Yes, No), **Material** (Glass, Won't break) | On a wall that isn't a door. *Not yet released (in the changelog's Unreleased section).* Whether it's a window that can break. Automatic: yes when its Animater window is glass, leaded, mosaic, rose or frosted. See [Breakable Props](Breakable-Props). |
| Breakable | **Breakable wall** (No, Yes), **Material** (Wood, Brick, Stone, Metal) | On a plain wall that isn't a window. *Not yet released (in the changelog's Unreleased section).* Lets it be breached. See [Breakable Props](Breakable-Props#breakable-walls). |
| Animater window | **Window** | Auto, then windows that open and close: Wooden window, Wooden shutters, Glass, Curtains, Mosaic or stained glass, Leaded diamonds, Rose window, Frosted glass or oiled paper. Then ones always open: Empty frame, Curtained, Wooden lattice, Iron bars, Arrow slit. See [Windows and Doors](Windows-and-Doors). |
| Animater window | **Pattern size** | 0.5 to 2. How big the panes, diamonds, squares or bars are in its light. |
| Animater window | **Can be climbed through when open** | Tick. Only for a window that opens and closes. |

*New in 3.7.0:* Curtains, Mosaic or stained glass, Leaded diamonds, Rose window, Frosted glass or oiled paper, Wooden lattice, Iron bars, Arrow slit, **Pattern size** and **Can be climbed through when open**.

The Breakable box shows its door fields while **Door Type** is Door or Secret, and its window fields otherwise. The breakable wall fields show only on a plain wall that isn't a window of any kind.

![Wall configuration, Animater sections](images/wall-window-setting.png)

## Ambient Light configuration → Light Animation

An **Animater** section of button rows. *Changed in 3.8.7:* buttons in place of drop-downs, and the light's preview follows each click.

| Row | Buttons |
|---|---|
| **Flame** | Auto, On, Off |
| **Fire** | Auto, Torch, Lantern, Brazier, Campfire, Cooking pot. *Cooking pot is new in 3.8.9.* |
| **Flame size** | 40%, 60%, 80%, 100%, 125%, 150%, 200% |
| **Moths**, **Soot**, **Smoke**, **Heat haze** | Auto, On, Off |
| **Sparks** | Auto, On, Off. *New in 3.8.7:* sparks and embers apart from the heat haze. |
| **Sound** | Auto, On, Off. *New in 3.8.9:* the fire heard close by, by its Fire kind. |
| **Chimney smoke** | Auto, On, Off |

Each row is its own switch. See [[Fire and Lights]].

## Tile configuration

**Appearance tab:**

| Field | Choices | What it does |
|---|---|---|
| **Animater: waves break on it** | Tick | *Not yet released (in the changelog's Unreleased section).* The sea's waves break along this tile's picture on the side they come from. For a ship or a rock in moving sea. See [[Water]]. |

**Overhead tab, Animater:**

| Field | Choices | What it does |
|---|---|---|
| **Sunlight** | Auto, Tree, Roof, None | How the sun passes the tile. See [[Sun Moon and Shadows]]. |
| **Leaves** | Auto, Sparse, Medium, Dense | How thick a tree's crown is. |
| **Tree type** | Auto (by its name), Broadleaf (oak, maple, elm), Pine, Spruce, fir or cypress, Palm, Birch, aspen or olive, Blossom or fruit tree, Bare or winter tree, Willow | *New in 3.7.0.* The pattern of its shade. Auto goes by the name, else a broadleaf. Spruce and Blossom are *not yet released (in the changelog's Unreleased section)*. |
| **Height** | A number, or Auto | How tall it stands, so how far its shade reaches. |

**Overhead tab, Breakable prop:** *Not yet released (in the changelog's Unreleased section).* See [Breakable Props](Breakable-Props).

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
| **Animater light shown as** | Light | Auto, torch, lantern or orb. |
| **Animater blood colour** | Appearance | Creature type, No blood or a colour. Splatter decides when active. |
| **Animater creature voice** | Appearance | See [[Sounds and Voices]]. |
| **Animater movement sounds** | Appearance | See [[Movement Effects]]. |

![Animater fields on Token configuration](images/token-config-animater.png)

These work on a placed token and on its actor's prototype token.
