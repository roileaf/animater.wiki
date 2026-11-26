# Scene and region options

Every Animater field on Foundry's own configuration windows and heads-up displays, as of 4.9.0, and where a region's settings went. Each row is short: the page it links to has the detail.

## Scene configuration → Animater

The Animater tab has three parts: **This place**, the **Sun**, and **Creatures**. The rows below are in the order the tab shows them.

### This place

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Underground** | Tick | Off | A ceiling overhead everywhere. Cave or hall acoustics count too. Each level can say otherwise. See [Caves and Underground](Caves-and-Underground). |
| **Arriving on this scene** | From the module, No arrival, Settle, Sweep, Dawn, Tremor, Storm, Wide | From the module | *New in 4.4.3.* What the party sees in the first seconds when you pull them here. A click or a key ends it early. See **Handouts and Arrivals**. |
| **Name the place** | Name it as they arrive, Say nothing, and a line of your own | Name it as they arrive | *New in 4.4.3.* The scene's name as the map arrives, with the hour and the weather under it. Write a line in the box beside it and that is said instead, on this map only. |
| **Handouts arriving here** | From the module, No arrival, Unfolds, Unrolls, Spread open, Laid down, Held up, Blown in, Pinned up, Lamplight over it, Whichever suits it | From the module | *New in 4.5.0.* How a handout you show reaches the players while they are on this map, lit by this scene. A page or journal can choose for itself. See **Handouts and Arrivals**. |
| **Acoustics** | From the walls, Open air, Hall or temple, Cave or dungeon | From the walls | How Animater's sounds ring here. |
| **Climate** | From the weather and floor, Cold, Warm | From the weather and floor | Whether creatures' breath shows. |
| **Breakable props** | Tick | Off | *New in 4.0.0.* Prop tiles break and leave wreckage, and so can doors, windows, marked walls and decorations. Most of the rows below need it. See [Breakable Props](Breakable-Props). |
| **Fire spreads** | Tick | Off | *New in 4.4.0.* A fire area sets things alight, and a burning prop sets fire to what is next to it, round by round. See **Fire and Smoke**. |
| **Fires fill rooms with smoke** | Tick | Off | *New in 4.4.0.* With Fire spreads on, a fire indoors fills its room with smoke that drains out of open doors and windows. Rooms only. See **Fire and Smoke**. |
| **Fires burn for (rounds)** | Number, 0 to 600 | Empty | *New in 4.12.0.* How many rounds a fire goes on burning, and making smoke, before it chars what it is burning. A round is six seconds out of combat. Left empty, a prop burns 3 rounds and grass 2. See **Fire and Smoke**. |
| **Cold freezes water** | Tick | Off | *New in 4.13.0.* A cold spell's area freezes the part of a still pond or lake it covers: a sheet of thin ice in the shape of the spell, which holds a Medium creature and breaks under a heavier one. Not a river, a waterfall or the sea. Works with Breakable props off too, whatever its hint says. See **Water**. |
| **Chance a miss breaks a prop (%)** | 0 to 100 | 25 | *New in 4.0.0.* For a plain miss beside a prop or window. A critical failure always breaks it. |
| **Doors and windows break** | Tick | **On** | *New in 4.0.0.* With Breakable props on, doors and breakable windows can be smashed, and walls marked breakable can be breached. |
| **Spells wear doors down** | Tick | Off | *New in 4.5.1.* PF2e only. A spell's area waits for its damage roll and takes it off the door's Hardness and HP, instead of breaking the door on its damage type alone. Breakable walls go the same way. |
| **Ask me what a success does** | Tick | Off | *New in 4.5.1.* A won Force Open or lockpicking roll waits for you: break it open, let it hold while you take HP off it, rule that it stays shut, or (critical Force Open only) push it open unbroken. |
| **Rubble is difficult terrain** | Tick | Off | *New in 4.0.0.* A toppled statue's rubble costs double to cross. Each tile can override it. |
| **Repair** | **Repair broken props** button | | *New in 4.0.0.* GM only. Asks first, then puts back every broken prop, door, window, breached wall and decoration, and removes rubble. |
| **Doors and windows** | **Make all doors and windows breakable**, **Make none breakable** buttons | | *New in 4.0.0.* GM only. Asks first, naming the counts, then sets every door to Automatic or Never and every window to Yes or No. Ones already broken are left alone. |
| **Wind** | How hard: From the weather, Sheltered, Calm, Breeze, Windy, Gale. Where from: From the weather's direction, or a compass point | From the weather | Sheltered is half the weather's. North is up the map. |
| **No weather on this scene** | Tick | Off | Whatever the calendar says, no weather here. |
| **Storms leave the darkness alone** | Tick | Off | With real storm darkness on, storms here are only a look. |
| **Rain and snow fall down the map** | As the module's setting, Yes here, No here, Seen from straight above | As the module's setting | Which way they fall. |
| **Sunrise and sunset colour** | As the module's setting, Off here, Subtle here, Strong here | As the module's setting | This scene's say over the setting. |
| **Floor** | From the scene (auto), or a floor | From the scene (auto) | What tokens walk on. See [Movement Effects](Movement-Effects). |

![Scene configuration's Animater tab scrolled to Breakable props, Fire spreads and the door switches](images/scene-this-place.png)

*Part of **This place**, on a test scene. Taken on Animater 4.9.0.*

The hint on **Fires fill rooms with smoke** says thick smoke blocks sight and thin smoke conceals. The 4.4.0 changelog said smoke never blocks sight; the 4.9.0 code fences thick smoke as a sight-blocking wall. See **Fire and Smoke**.

### Sun

The sun dial, with World default, Time of day, Fixed or No sun, and **Shadow strength**. See [[Sun Moon and Shadows]].

| Field | Choices | Default | What it does |
|---|---|---|---|
| **No shadows on this map** | Tick | Off | *New in 3.7.0.* The sun and moon still light the map, but nothing casts a shadow from them. For a map that paints its own shadows. Shadows from lamps and a raised floor's own stay. |
| **Tiles stand as objects** | Tick | **On** | *New in 4.8.0.* Tiles that are things (a barrel, a cart, a bush from an asset pack) get a shadow from the sun, moon and nearby torches, the dark at their foot, and the ground's snow and rain. Floors, rugs, stains, roofs and trees are left alone. One tile can be set either way under its own **Sunlight**. If your placing tool draws its own drop shadow, turn that off. |
| **Object relief** | 0 to 1 | 0 | *New in 4.8.0.* How strongly the light shades the form of tiles that stand as objects. At 0 a tile is drawn as painted and only its metal glints. |
| **Buildings here are roofed** | Tick | Off | *New in 4.7.0.* Every room the walls close in counts as under cover, for the sun and the weather, so furniture indoors stops casting sun shadows. Windows, open doors and lamps still light it. Leave it off for walled yards that are open above. See **Buildings**. |

### Creatures

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Animals** | A note | | How many of each animal and how big are set in the Animals panel (the paw button in the scene controls). See [[Wildlife and Town Life]]. |
| **Eyes in the dark** | Now and then, Often, Never | Now and then | Underground. |
| **Night sounds** | On, Off | On | The crickets out of doors after dark. |
| **Reflections on still water** | On, Off | On | For a map that paints its own water. |
| **Season colours on the ground** | On, Off | On | *New in 3.8.5.* The season's colour over the map's grass, and fallen leaves in autumn. Off keeps the map as painted. |
| **Region floor textures** | Off, On | **Off** | Regions paint their floors, for a bare map. See [Region Steps and Painted Floors](Region-Steps-and-Painted-Floors). |
| **Old tracks** | Off, The GM sees them, Everyone sees them, plus game hours and a Clear button | **Off** | Prints that age by the clock. |

**Gone from Scene configuration:**

- **Moving water** (3.8.0). All water regions move now. See [[Water]].
- **Outdoor life** and **Town life** (3.8.6). The Animals panel switches each scene's animals.
- **The animal rows** (3.8.11): how many of each kind and how big, and **All animals on this map**. They're in the Animals panel only.

## Level configuration

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Underground (Animater)** | As the scene, Underground, Above ground | As the scene | *New in 3.7.0.* This level underground or not, whatever the scene says: a cellar under a farmyard, or an upper floor over a dungeon. See [[Caves and Underground]]. |

## Region configuration → Animater

*Changed in 3.8.0.* A region's Animater settings are in the [[region panel|Region Steps and Painted Floors]], which a GM opens from the map on the Tokens or Regions layer.

The **Animater** tab in Foundry's region window only says how. *Changed in 4.4.2:* its line follows your **A region's panel opens on** setting, such as "Shift + right-click the region on the map to set it up." For a GM, on the scene being viewed, it has an **Open its panel** button, which closes the window and opens the panel at the region's centre. With the setting on **Only the region's sheet**, that button is the only way in.

**Where the old fields went:**

| Old field | In the panel now |
|---|---|
| **Animater floor** | The kind row, then **Floor** in the Ground section |
| **Stands over water** | **Over water** in the Ground section |
| **Casts a shadow**, **Its shadow**, **Built as**, **Posts** | The Ground section. See [Region Steps and Painted Floors](Region-Steps-and-Painted-Floors). |
| **Never freezes**, **Reflections**, **Flows toward**, **This is the sea**, **This is a waterfall** | The Water section. See [Water](Water). |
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

**Only in the panel,** added since 3.5.0: **Roof** and **Open sides** in the Air section, **Texture opacity**, the region's animals with their counts and size, **Decorations** with its **Height**, **Decorations can break**, break options and **Repair decorations** (see [[Decorations]]), **Thin ice** in the Water section (see [[Water]]), **Burns** in the Ground section (see **Fire and Smoke**), and the **Height** section of a raised part or crossing (see **Map Painting**).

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
| All | **Repair** | **Put this one back** button, GM only. Shown only when the door, window or wall is broken, damaged or one piece of a breach. Puts just this one back and closes the window. |

The lock fields show only in systems that have a lockpicking roll here.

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
| **Animater: carrier** | Character | *New in 4.4.0.* Not a carrier, Carries (nothing added), Wagon, Cart (hand cart), Boat, Sled or Mount. See **Carriers**. |
| **Animater: carrier look** | Character | *New in 4.4.0.* The painted vehicle it wears: Automatic (by its kind), Open wagon and horse, Covered wagon and horse, Hand cart, Sled, Rowing boat, Riding horse, or Token picture. |
| **Animater: passenger limit** | Character | *New in 4.4.0.* How many may ride. 0, the default, is off: nothing is refused. |
| **Animater: stow passengers out of sight** | Character | *New in 4.4.0.* Hides everyone aboard, which also puts out their light and vision. Off by default. |

![Animater fields on Token configuration](images/token-config-animater.png)

The first seven work on a placed token and on its actor's prototype token. The four carrier fields are on a placed token's configuration only.

## Heads-up displays

| HUD | Button | What it does |
|---|---|---|
| Token | People button | *New in 4.4.0.* GM, with carriers on. Puts the selected tokens (or, on a carrier with nobody selected, the party) aboard, or puts everyone aboard down beside it. Shows only on a carrier or with tokens selected. See **Carriers**. |
| Token | **Tokenshade** | *New in 4.0.0.* Pick a look for the token. See [[Looks and Tokenshade]]. |
| Tile | **Break it** / **Put it back (Animater)** | *New in 4.5.0.* GM, on a scene with **Breakable props** on. A hammer breaks the prop where it stands; on a broken one an arrow puts it back. Not shown on a tile nothing ordinary can break. See [Breakable Props](Breakable-Props). |
| Tile, Drawing | **Tokenshade** | *New in 4.9.0.* The token's look picker, for a tile or a drawing. See [[Looks and Tokenshade]]. |

## Journals

*New in 4.5.0.* See **Handouts and Arrivals**.

| Where | Field | What it does |
|---|---|---|
| A journal's window header (GM) | **How this arrives (Animater)** button | Opens a dialog with **This page** (the page open) and **This journal, for pages that say nothing**. **Save**, **Preview** (*new in 4.5.1:* plays the arrival on your screen alone, then asks again) and **Cancel**. |
| An image, text, video or PDF page's own configuration | **How this one arrives** | How this page reaches the players when you show it, whatever the journal, scene or module says. |

The order of say is the page, then the journal, then the scene's **Handouts arriving here**, then the module's setting.

## See also

[[Region Steps and Painted Floors]] · [[Breakable Props]] · **Fire and Smoke** · **Buildings** · **Handouts and Arrivals** · **Carriers** · [[Fire and Lights]] · [[Sun Moon and Shadows]]

## Technical details

*For developers and the curious. Read from the 4.9.0 code, and not run.*

**Source.** The Scene, Level, Wall, Ambient Light, Tile, Token, Region and journal hooks are in `scripts/main.mjs` (`renderSceneConfig`, `renderLevelConfig`, `renderWallConfig`, `renderAmbientLightConfig`, `renderTileConfig`, `renderTokenConfig`, `renderRegionConfig`, `renderJournalEntrySheet`). The breakable fields are built in `scripts/ui/prop-config.mjs` (`propSceneFieldsHTML`, `propTileFieldsHTML`, `wallBreakFieldsHTML`, `smokeLightFieldHTML`), and the sun dial in `scripts/ui/scene-sun-config.mjs`.

**Scene tab.** `scenePart` adds one Animater tab with three parts, `place`, `sun` and `life`; the sun part has no legend of its own. Two `renderSceneConfig` hooks fill `place` in turn, which gives the order above.

**Flags.** Scene: `breakableProps`, `fireSpreads`, `smokeFills`, `propMissChance`, `breakWalls`, `wearDoors` (PF2e only, `DOOR_ATTACK_SYSTEMS`), `askSuccess`, `rubbleDifficult`, `arrival`, `arrivalCard`, `arrivalSays`, `handout`, `tileProps` (on unless `false`), `tileRelief`, `roofedBuildings`. A light's room smoke is `smokeSource`, kept apart from the scene's `smokeFills` and the old `roomSmoke` setting. A wall's breakable fields are under `breakWall`. A carrier token carries `carrier`, `carrierLook`, `carrierSeats` and `carrierStow` (`engines/motion/carriers.mjs` and `carrier-look.mjs`). The token HUD's people button needs the world setting `carriers` on.
