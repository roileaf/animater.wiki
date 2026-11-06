# Weather panel

The Weather panel builds a scene's weather. Start from any weather, or from your calendar's, change what falls, add effects, and save the result as a preset.

**Where:** the **Weather** button (a cloud with sun and rain) in the Animater controls, GM only. If you don't see it, check **Show the Weather button** in Configure Settings. It's the one button switch not in the Animater settings window.

**How changes reach players:** a slider previews on your own screen as you drag it, and reaches everyone when you let go. Anything else, such as a button, is saved to the scene at once.

If the panel shows a warning at the top, the weather won't appear yet. It warns when **Weather on the map** is off, or when the scene is underground with no region marked **Open to the sky**.

Calendaria isn't required. Without a calendar weather, the panel starts from clear skies and you choose from there.

## What's active on this scene

*New in 3.2.3, which isn't released yet.* The picture further down predates this list. The list has been seen working in Foundry on PF2e.

The top of the panel lists what's at work on this scene and where it comes from. It keeps up as things change, except while you're dragging a slider.

| Row | Source shown | Can you turn it off from the row? |
|---|---|---|
| **No weather on this scene** | Animater | Yes |
| The scene's own weather | Animater, or Foundry if it isn't one of Animater's | Yes |
| The calendar's weather | Calendaria | No, change it in Calendaria |
| What you set falling, and any **Cloud cover**, **Storm darkness**, **Fog**, **Lightning**, wind **Strength** or **Temperature** you set | Animater | Yes |
| Any effect you turned on | Animater | Yes |
| **Storm darkness**, while a storm is raising the scene's real darkness | Animater | No, this row has no off button. See [[Storm Darkness]] |
| FXMaster's effects and filters | FXMaster | No, turn them off in FXMaster |

With nothing active it says "No weather or effects on this scene."

![Weather panel: Start from, Precipitation, Direction and Sky](images/weather-panel-top.png)

## Start from

The top row sets the base weather.

| Button | What it does |
|---|---|
| **No weather** | None on this scene, whatever the calendar says. No rain, snow, clouds, wind sounds or lightning, and what lay on the ground goes. The sun still follows the time of day. Also in Scene configuration as **No weather on this scene**. |
| **Calendar** | Your calendar's weather, or none. |
| **Clear** | Clear, Partly Cloudy, Cloudy, Overcast, Windy, Heat Wave |
| **Rain** | Drizzle, Rain, Sunshower, Monsoon, Sleet, Hail |
| **Snow** | Snow, Blizzard, Ice Storm, Permafrost Surge |
| **Storms** | Thunderstorm, Tornado, Hurricane, Sandstorm, Dust Devil |
| **Fog** | Fog, Mist, Rolling Fog, Ashfall, Wildfire Smoke |
| **Seasons** | Sakura Bloom, Autumn Leaves, Spore Cloud |
| **Strange** | Everything else: Luminous Sky, Black Sun, Ley Surge, Aether Haze, Nullfront, Gravewind, Veilfall, Arcane Winds, Acid Rain, Blood Rain, Meteor Shower, Divine Light, Plague Miasma |

![Weather panel with the Storms family open](images/weather-panel-storms.png)

*Choosing a family shows its weathers.*

## Precipitation

**What falls:** Auto (what this weather has falling), Nothing, or Rain, Snow, Hail, Ash, Petals, Leaves, Spores, Sand, Embers, Wind gusts, Debris.

**Add something else falling** gives you a second kind, with its own amount and colour. Two kinds at most.

| Control | Range | What it does |
|---|---|---|
| **Amount** | 0% to 200% of the weather's own | How much falls. Also how wet the ground gets, how fast snow lies, how loud the rain is and how fast it washes blood away. |
| **Size** | 40% to 200% | How big the drops and flakes are. |
| **Speed** | 25% to 300% | How fast it falls. |
| **Colour** | Any | Red for blood rain, grey for ash. Only the look: it wets the ground as before. |

**Direction** decides which way it falls:

| Choice | What it does |
|---|---|
| **Auto** | As the module's **Rain and snow fall down the map** setting. |
| **With wind** | The wind takes it whichever way it blows. |
| **Down map** | Always down the map, and the wind only leans it. |
| **From above** | For top-down maps: rain and snow stream in toward the point under the camera, and rain lands in ripples. |

Choosing snow means it's cold enough to lie, whatever the calendar's temperature says.

## Sky

| Control | Range | What it does |
|---|---|---|
| **Temperature** | −30 °C to 45 °C | How cold or hot it is here. Snow lies or melts by it and water freezes or thaws, by the game clock. Breath shows in the cold, and the air shimmers in great heat. Works in any weather, so you can have a cold, sunny day. |
| **Cloud cover** | 0% to 100% | How much of the sky is cloud. Less sun reaches the ground under more. At full, the sky shuts and [[Storm Darkness]] applies. |
| **Storm darkness** | 0% to 100% | This scene's own value. See [[Storm Darkness]]. |
| **Fog** | 0% to 100% | How thick the fog is, in any weather. |
| **Fog colour** | Any | The fog, where there is some. |
| **Lightning** | 0% to 100% | How fierce the storm is: how often lightning strikes and lands on the map, with its thunder. At full, a bolt every few seconds. |

## Effects

Each is a button you turn on and off, and an effect that's on gets a strength slider. An effect your weather already has starts on.

Low mist, Rain sheets, Spiral clouds, Tornado, Dust devil, Smoke, Heat haze, Frost, Ice glaze, Sun rays, Glow, Rainbow, Aurora, Sparks, Wisps, Meteors, Static.

- **Glow, Aurora, Sparks and Wisps** also have a colour.
- **Rainbow** also has **Rotation** (0° is up the map, turning clockwise; Auto is away from the sun) and **Size**. It comes and goes over some seconds.

![Weather panel: Sky, Effects, Wind and My presets](images/weather-panel-effects.png)

## Wind

**Strength** sets how hard it blows, for the clouds, the grass, the leaves and the water too. **Blows from** is a compass, with north up the map. The middle button is the weather's own direction.

## My presets

Name the weather and press **Save**. Presets belong to the world, so you can pick one on any scene. **×** deletes one.

**Clear all** puts everything back to Auto, the calendar's weather and the weather's own direction. Your presets stay.

## Where weather comes from

Without the panel, weather comes from these sources:

- **Calendaria:** its weather, wind and temperature, which Animater draws itself. FXMaster's effects for Calendaria's weather are hidden on your screen while **Weather on the map** is on, and FXMaster's settings are never changed. See [[Integrations]] for what happens to Calendaria's own colouring.
- **Scene configuration → Weather Effect:** Animater adds its weathers to Foundry's list, as *Animater: Rain* and so on. The panel's Start from buttons set this same field.
- **Foundry's scene weather** or **FXMaster's rain and snow:** several features read these too, such as **Weather on the ground** and **Weather on creatures**.

## Lightning and thunder

- In a storm a bolt lands somewhere on the scene now and then. Its flash throws shadows from where it struck, sparks fly from the spot, and a wide pool of light shows round it, stopped by walls that block light.
- Thunder follows the strike. The closer it lands, the sooner and louder the thunder, up to a boom right beside a token. Under a roof it's muffled as well as quieter.
- Windows and open doors facing a strike are the ones that light up.

**Thunder from the side it struck** pans thunder left or right of your selected token, or of the middle of your view with none selected. Volume always follows distance. **Lightning flash strength** lets each player turn the flashes down.

## Fog

Fog and mist creep indoors through open doors and walls that let light through, as far as the room's walls allow. They go further with the wind blowing in and hardly at all against it, and linger after the door shuts. An open window lets fog through too. See [[Windows and Doors]].

## What it looks like

These are on-screen previews on a small test map, from one GM's screen. They show what's falling and the colour of the light, and nothing more: no lightning strike, lying snow, wet ground, puddles or storm darkness is in these pictures.

![A hut seen from above in falling rain](images/weather-rain.jpg)

*Rain.*

![The same hut in heavier rain under a thunderstorm](images/weather-thunderstorm.jpg)

*Thunderstorm, with no strike in frame.*

![The same hut with snow falling](images/weather-snow.jpg)

*Falling snow, before any has settled.*

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Weather on the map** | On | On | — | Animater draws Calendaria’s weather itself: clouds seen from above with their shadows where the sun throws them, rain, drizzle, hail, snow and sleet blowing with the wind, fog, sand, ash, embers, petals and leaves, and the fantasy weathers (blood and acid rain, aurora, ley sparks, divine light, a black sun, static, spectral wisps, meteors, a tornado). All in one pass on the graphics card, whatever the weather. FXMaster’s effects for Calendaria’s weather are hidden on your screen while this is on (its settings are never changed). Drawn at Balanced quality or better. |
| **Rain and snow fall down the map** | Off | — | — | They always come down the map, the wind only leaning them over a little, so they never go sideways or upward. Off: the wind takes them whichever way it blows, and a strong one can. Each scene can say otherwise in its own configuration. |
| **Clouds over the map** | On | On | — | The clouds' shade moving over the map with the wind, and how they dull the day. They show on the ground, with the sun out, not as shapes in the air (only smoke and ash do). Turn off for the weather without them; what falls, the fog and the rest stay. Drawn at Balanced quality or better. |
| **Cloud shadows** | On | On | — | On a cloudy day, the clouds' shadows drift over the open ground with the wind: a few under scattered clouds, more as it clouds over. From Calendaria's weather, else the scene's. Drawn at Balanced quality or better. |
| **Weather light** | On | On | — | The weather lights the outdoors its own way: a grey sky's flat, cool light, rain's grey-blue, a thunderstorm's dark green-grey (deeper the fiercer), falling snow's pale cold, a sandstorm's dusty amber; over the roofs too, while a room you look into keeps its own light. Stands in for Calendaria's “Sync Scene Ambience with Weather”, which colours the whole scene one hue (turned off while this is on). Drawn at Balanced quality or better. |
| **Weather sounds** | On | On | — | Rain, wind and hail you can hear, growing and fading with the weather and the scene's wind and muffled under a roof, and thunder after each lightning flash. Calendaria's own weather sound stands down on this screen for the weathers sounded here; its fantasy weathers keep theirs. |
| **Thunder from the side it struck** | — | On | — | Thunder plays to the left or right of your selected token, or of the middle of your view with none selected, as it struck. Off: in both ears alike. Either way, how far off it struck says how loud it is. |
| **Lightning flashes** | On | On | — | In a thunderstorm (Calendaria's weather, the scene's storm, or FXMaster's lightning), lightning flashes over the map now and then, throwing the creatures' shadows hard for a moment. Drawn at Balanced quality or better. |
| **Lightning flash strength** | — | 1 | 0 to 1 | How bright lightning flashes are on your screen: 0 none, 1 as they come. A repeating bright flash can be hard on the eyes: this is yours to turn down. |
| **Weather on creatures** | Off | — | — | In rain every creature on the scene is soaked (darker, bluer, wet), in snow dusted with snow, from Foundry’s scene weather or FXMaster’s rain and snow. A creature under a roof (a Suppress Weather region) stays dry. Needs Tokenshade token filters on. |
| **Weather on the ground** | On | — | — | When it rains on the scene (Foundry's scene weather or FXMaster), every step splashes, dirt turns to mud (its sound and prints), stone, wood, grass and sand get puddles under each step, and prints on sand, dirt and mud look wet; when it snows, every step kicks up a light dusting. Never under a region that suppresses weather. |
| **Rainbows** | On | On | — | When the rain stops and the sun comes out under a clearing sky, a soft rainbow arcs over the map away from the sun, fading as the ground dries. Drawn at Balanced quality or better. |
| **Flames in the wind** | On | On | — | Out of doors, flames, torches and their smoke lean with the wind, swelling in the gusts and pressed low by the strongest. Under a roof or in a room they feel none of it. Never changes the light itself. Drawn at Balanced quality or better. |

## Limits

- Falling rain and snow, fog and cloud don't show inside rooms. A region that suppresses weather acts as a roof, and a region marked **Open to the sky** lets the weather reach the floor there as wet ground, puddles and snow. See [[Scene and Region Options]].
- On an underground scene, weather only shows in regions marked **Open to the sky**.
- Moving a slider doesn't write to the scene until you let go, so players won't see a drag in progress.

## See also

[[Storm Darkness]] · [[Snow and Wet Ground]] · [[Sun Moon and Shadows]]

## Technical details

*For developers and the curious. Read from the 3.2.2 code and not run or measured.*

**Source:** `scripts/engines/motion/sky-light.mjs`, with the weather data in `sky-weather.mjs`, `weather-tune.mjs` and `cloud-deck.mjs`, the bolts in `lightning-bolt.mjs` and the indoor fog in `air-seep.mjs`. Wiring is in `scripts/main.mjs`.

### The surface light engine

`createSurfaceLight` draws almost all the weather with one vertex and fragment shader pair on seven `PIXI.Mesh` quads covering the scene. They share a geometry and differ by the `uMode` uniform:

| Mode | Name | Blend | Parent | What it draws |
|---|---|---|---|---|
| 0 | shade | Normal | `skyRoot` | Wet ground, season colour, fallen leaves |
| 1 | light | ADD | `skyRoot` | Sun sheen, glints, sparkle, puddle sheen, rain rings, moonlight, fireflies |
| 2 | pale | Normal | `skyRoot` | Ice, lying snow, rainbow, morning mist |
| 3 | flock | Normal | `birdRoot` | Bird silhouettes. No caller found in 3.2.2, so it looks unused |
| 4 | veil | Normal | `birdRoot` | Weather light, cloud shadow, storm gloom, fog, mist, what falls, curtains, bands, frost, haze, smoke, glow, wisps, static, tornado |
| 5 | glow | ADD | `glowRoot` | Rays, aurora, sparks, embers, meteors |
| 6 | air | MULTIPLY | `birdRoot` | The colour of the open air at this time of day |

**Layers.** `skyRoot` is on `canvas.primary` at `sortLayer` 643. `birdRoot` is at 1100, just above the highest tile, so the veil falls over roofs. `glowRoot` is a child of `canvas.effects` at `zIndex` 99985.

**What's baked and what's live.** `build()` bakes the masks. `look()` only sets uniforms and mesh visibility, and `tick()` advances `uTime` and `uFallTime`. Meshes start hidden and show only when a pass has work. A changed scene weather needs no rebuild, because `skyNeedsBuilding` ignores `weather`, `darknessLevel` and the look-only flags.

**Rebuilds.** `rebuildSky` is debounced by 250 ms and runs on `canvasReady`, region changes, setting changes, `updateWorldTime` and Calendaria or Simple Calendar time and weather hooks. It runs on world time, so the masks are rebaked as the clock moves. A rebuild also resets `uTime` and `uFallTime`.

**Samplers.** The shader uses 16, and a comment calls that the number "a card takes for sure". To stay within it, some masks pack several meanings into their channels.

**Masks.** Scale is `min(0.25, 2048 / longest side)`. Roof picture, FXMaster cloud shadow and lamp reach use half of that.

**Shader limits.**

- At most 2 falling kinds at once, from 11 kinds. `sky-weather.mjs` holds 42 weather recipes.
- Rain and snow draw 4 depths, or 3 and 4 seen from above. Sand and gusts draw 2, and ember, spore, ash and the generic layer draw 3.
- `fbm` runs 5 octaves. Meteors loop 6 times, aurora curtains 2.
- The veil's falling amount is capped at `MOST_FALLING = 1.5`.

**Quality.** The gate is `bothSettingsOn`: world setting on, `...Local` on and rank at least 2. So Full, Light and Balanced build the same passes, and the sky shader has no quality uniform. The only differences are lamp counts on snow, ice and puddles (3, 3 and 2, because `floorDetail` lights are capped at 3) and heat shimmer, which is Full only.

*Comment and code differ:*

- The setting text says everything is drawn "in one pass", and a comment says a blizzard costs what a drizzle does. The effects actually span modes 4 and 5, and a blizzard runs more falling layers than a drizzle. The cost claim isn't shown by the code and wasn't measured.
- A comment says "Foundry's canvas layer draws its children blended normally", yet mode 6 is set to `MULTIPLY` in that same container. *Which one holds at runtime wasn't confirmed.*
- **Clouds over the map** gates ash and smoke clouds and storm gloom. The cloud shade itself is gated by **Cloud shadows**.

### Weather panel data

Everything but a slider being dragged is saved with `scene.update`: `weather`, plus `flags.animater` `weatherTune`, `weatherOff`, `fallsDown` and `windFrom`. `cleanTune` sanitises the tune and always writes every key. While dragging, the tune is held in `tuneDragged` on that GM's screen only.

### Lightning

**Flash.** An ADD object in `canvas.effects` at `zIndex` 99995. With rooms in the scene it's a mesh with a baked mask, otherwise a plain white sprite. The mask scale is `min(0.25, 2048 / longest side)`, with rooms held down to `BOUNCED = 0.12` and window patches added in 10 strips. It's rebaked at each strike so the windows facing it light up.

**Bolt.** A `PIXI.Graphics` of strokes plus glow sprites and sparks, all ADD, on `boltRoot` at `zIndex` 99996. It's drawn once per strike and animated by alpha. `BOLT_SECONDS = 0.42`, the light spot's radius is `STRIKE_LIGHT_SQUARES = 9`, and sparks number 15 to 24. Glow and sparks are masked by a light polygon from Foundry's backend, while the bolt itself isn't masked.

**Timing.** `nextStrikeMs` gives 15 to 35 s in a mild storm and 3 to 10 s at the worst. *Strikes come from each client's own `Math.random`, with no socket in the callers read, so screens probably don't flash together. Not confirmed by running it.*

**Lightning flash strength** scales only the flash mask. The bolt, its glow and its sparks use the strike level, so they still draw at 0.

**FXMaster and Calendaria.** FXMaster's Lightning filter is stopped once a second while Animater's is on, and Calendaria's `hudEffect` is swapped in memory.

### Fog indoors

`air-seep.mjs` finds openings: open doors, opened windows and walls with `light === 0`, on a room boundary. `surfaceLight.seep` rebakes the `uFreeze` mask, adding 4 rings per opening to its green channel from Foundry light polygons. `SEEP_IN_SECONDS = 7`, `SEEP_OUT_SECONDS = 10`. It checks at most every 250 ms, and only while fog or mist is drawn or air is still inside.

### What's active (3.2.3, unreleased)

*Read from the uncommitted working tree, so it may change before release.*

`activeWeather` in `scripts/ui/weather-panel.mjs` is pure and returns one row each: `{ key, icon, name, detail, source, action, data }`. A row with no `action` has no off button. `main.mjs` passes the calendar's weather from `getCurrentWeather`, the scene's `stormDark` flag, and FXMaster's `effects` and `filters` scene flags.

The panel rerenders 400 ms after an `updateScene` touching `weather`, `flags.fxmaster` or Animater's flags, or an `updateSetting` of `calendaria.currentWeather`, and not while `tuneDragged` is set.
