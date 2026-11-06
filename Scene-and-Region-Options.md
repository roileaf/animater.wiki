# Scene and region options

Every Animater field on Foundry's own configuration windows.

## Scene configuration → Animater

### This place

| Field | Choices | Default | What it does |
|---|---|---|---|
| **Underground** | Tick | Off | A ceiling overhead everywhere. Cave or hall acoustics count too. |
| **Acoustics** | From the walls, Open air, Hall or temple, Cave or dungeon | From the walls | How Animater's sounds ring here. |
| **Climate** | From the weather and floor, Cold, Warm | From the weather and floor | Whether creatures' breath shows. |
| **Wind** | How hard: From the weather, Sheltered, Calm, Breeze, Windy, Gale. Where from: From the weather's direction, or a compass point | From the weather | Sheltered is half the weather's. North is up the map. |
| **No weather on this scene** | Tick | Off | Whatever the calendar says, no weather here. |
| **Storms leave the darkness alone** | Tick | Off | With real storm darkness on, storms here are only a look. |
| **Rain and snow fall down the map** | As the module's setting, Yes here, No here, Seen from straight above | As the module's setting | Which way they fall. |
| **Sunrise and sunset colour** | As the module's setting, Off here, Subtle here, Strong here | As the module's setting | This scene's say over the setting. |
| **Floor** | From the scene (auto), or a floor | From the scene | What tokens walk on. See [[Movement Effects]]. |

![Scene configuration, part of the This place section](images/scene-weather-options.png)

### Sun

The sun dial, with World default, Time of day, Fixed or No sun, and **Shadow strength**. See [[Sun Moon and Shadows]].

### Creatures

| Field | Choices | Default | What it does |
|---|---|---|---|
| **All animals on this map** | 10% to 300% | 100% | *New in 3.4.1, not yet on the Foundry listing.* Multiplies every size below, for a map drawn at a different scale. See [[Wildlife and Town Life]]. |
| **Rats, Bats, Moths, Crawlers, Rabbits, Birds, Fish, Water birds, Frogs, Deer, Foxes, Insects, Owls** | How many: None, Few, Usual number, More, Many. How big: 10% to 300% | Usual number, 100% | See [[Wildlife and Town Life]]. |
| **Wolves** | How many: None, Few, Usual number, More, Many. How big: 10% to 300% | **None**, 100% | *New in 3.3.0.* See [[Wildlife and Town Life]]. |
| **Squirrels, Snakes** | How many: None, Few, Usual number, More, Many. How big: 10% to 300% | Usual number, 100% | *New in 3.3.0.* See [[Wildlife and Town Life]]. |
| **Eyes in the dark** | Now and then, Often, Never | Now and then | Underground. |
| **Night sounds** | On, Off | On | The crickets out of doors after dark. |
| **Reflections on still water** | On, Off | On | For a map that paints its own water. |
| **Moving water** | Off, On | **Off** | Waves on this map's water regions. See [[Water]]. |
| **Region floor textures** | Off, On | **Off** | Regions paint their floors, for a bare map. |
| **Outdoor life** | Off, On | **Off** | Animals, their calls, crickets and the dawn chorus. |
| **Town life** | Off, Quiet, Busy | **Off** | Pigeons, chickens, a cat, a stray dog. |
| **Old tracks** | Off, The GM sees them, Everyone sees them, plus game hours and a Clear button | **Off** | Prints that age by the clock. |

## Region configuration → Animater

### Floor and water

| Field | Choices | What it does |
|---|---|---|
| **Animater floor** | From the name, or a floor | What's walked on inside. |
| **Stands over water** | Tick | *New in 3.3.3, not yet on the Foundry listing:* for a dock, bridge or raft. Moving water runs under it and its floor is walked on. See [[Water]]. |
| **Casts a shadow** | Tick | *New in 3.4.0, not yet on the Foundry listing.* For a region with a floor other than water. On by default with **Stands over water**. See [[Region Steps and Painted Floors]]. |
| **Its shadow** | The floor's shadows | *New in 3.4.0, not yet on the Foundry listing.* Which shadow it throws. |
| **Built as** | Plain, Old boards, Railed pier | *New in 3.4.0, not yet on the Foundry listing.* Wood, stone and metal floors. See [[Region Steps and Painted Floors]]. |
| **Posts** | Tick | *New in 3.4.0, not yet on the Foundry listing.* Old boards and Railed pier. On unless you untick it. |
| **Never freezes** | Tick | Stays open in a hard frost. |
| **This is the sea** | Tick | Waves, tide and crabs. See [[Water]]. |
| **This is a tavern** | Tick | Murmur of a crowd, on any floor. |
| **This is a waterfall** | Tick | Falls the way **Flows toward** points. |
| **Flows toward** | Still, Follows the wind, a compass point; Very slow, Slow, Gentle, Swift | Direction and speed. |
| **Reflections** | On, Off | For this region. |

![Region configuration, Floor and water section](images/region-floor-and-water.png)

### Dripping water

| Field | Choices |
|---|---|
| **Drips from the ceiling** | Tick. Shows the next two. |
| **Drip pace** | Slow, Steady (default), Fast, Very fast |
| **Pool depth** | A puddle (default), A pool, Deep water |

### Underground

| Field | Choices | What it does |
|---|---|---|
| **Cavern** | None, Mist, Glowing fungus (3), Crystals (3), Lava, Cobwebs, Wet walls, Steam vents, Bad air | See [[Caves and Underground]]. |
| **Open to the sky** | Tick | Weather and daylight reach the floor here. |
| **Opens to the outside** | Tick | The air flows toward it. |
| **Keep out** | Ticks for each kind of animal. *New in 3.3.1:* **All animals** and a box per animal. See [[Wildlife and Town Life]] | Those never come in. High fliers go round, and gulls only stop fishing there. |
| **Cave-in** | Buttons, GM | Bring the ceiling down, or clear all rubble. |

### Creatures inside

**Animater look:** a Tokenshade look on every creature inside.

### Steps

**Edit steps…** See [[Region Steps and Painted Floors]].

![Region configuration, lower part](images/region-keep-out-and-steps.png)

## Region right-click menu

As GM with tokens selectable, a quick right-click on a region with a floor. *New in 3.3.3, not yet on the Foundry listing:* a tab for each region with a floor at that spot. See [[Region Steps and Painted Floors]] and [[Water]].

## Wall configuration

| Section | Field | Choices |
|---|---|---|
| Animater window | **Window** | Auto, Wooden window, Wooden shutters, Glass, Empty frame, Curtained |
| Animater door | **Bursting through** | What, when and how many. See [[Windows and Doors]]. |
| Animater shadow | **Casts no shadow** | Tick |
| Animater shadow | **Shadow top**, **Shadow bottom** | Numbers. Hidden with the Wall Height module. |
| Animater wildlife | **Wildlife passes through** | Tick |

![Wall configuration, Animater sections](images/wall-window-setting.png)

## Light configuration → Light Animation

**Flame, Fire, Flame size, Moths, Soot, Smoke, Heat haze, Chimney smoke.** See [[Fire and Lights]].

![Animater section of Light configuration](images/light-config-animater.png)

## Tile configuration

**Sunlight, Leaves, Height.** See [[Sun Moon and Shadows]].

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
