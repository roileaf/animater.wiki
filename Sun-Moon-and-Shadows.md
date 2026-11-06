# Sun, moon and shadows

Animater works out where the sun and moon are and casts shadows from them. All of it is drawn separately on each screen.

## Setting the sun

- **For the world:** Animater settings → Floor & world → **Sun and time of day** (GM).
- **For one scene:** Scene configuration → Animater, on the sun dial.

| Mode | What it does |
|---|---|
| **World default** | Scenes only: uses the world's sun. |
| **Time of day** | Follows the clock: long shadows at dawn and dusk, short at noon, none at night. Drag the dial to set where east lies on this map. The sun rises there, crosses the south at noon and sets in the west. Scrub the day ruler to preview an hour, which doesn't change the game's clock. |
| **Fixed** | Stays where you put it. Drag the sun round the dial for its direction, and toward the middle for a higher sun. By night, the moon shines from the same spot if a calendar gives its phase. The world's default is Fixed. |
| **No sun** | Only lights cast shadows here. For caves, dungeons and some overcast scenes. |

**Shadow strength** (0% to 100%) sets how dark the shadows are.

![Sun window with a dial, day ruler, Shadow strength and Time of day from](images/sun-dial.png)

*The world's Sun window, set to Time of day in a test world. A scene's own version adds a World default button.*

### Which calendar tells the time

The **Sun and time of day** window chooses the clock: **Automatic** (Calendaria, else Simple Calendar Reborn, else Foundry's clock), Calendaria, Simple Calendar Reborn, or Foundry's own clock. With no clock, sunrise is 06:00 and sunset 18:00.

### The moon

**Moonlight** tints the map silver-blue at night and casts faint shadows, by how much of the moon is lit: bright at full, nothing at new. It needs Calendaria or Simple Calendar Reborn for the phase.

![Sun and shadows row open in the Choose your immersion window](images/immersion-sun-row.png)

*To see shadows on your own scene, click **Sun and shadows** in Choose your immersion. This picture shows only the window, not the shadows.*

## Colour at dawn and dusk

**Sunrise and sunset colour** turns everything outdoors golden, then deep orange at the horizon, with a rose afterglow. The scene's lighting and darkness aren't changed. Roofs and tokens take the colour, and a room seen under a faded roof keeps its own.

It only shows where the sun follows the time of day. With it on, Calendaria's own **Sync Scene Ambience with Time of Day** is turned off so the map isn't coloured twice. A scene can choose its own (as the module's setting, off, subtle or strong) in Scene configuration.

## Shadows from creatures

- **Shadows under every token** is **off by default**. Without it, only fliers cast shadows.
- **Shadows in creatures' shapes** uses each creature's outline. Art with no outline of its own, like an opaque square portrait, always casts a round shadow.
- **A shadow for each light** lets a creature lit by both the sun and a lamp cast one from each.
- **Flier shadows fall on creatures** also darkens the creatures a flier passes over.

A token can opt out with Token configuration → **Animater casts no shadow**, for a ghost, a marker or art with its own shadow drawn in.

## Shadows from walls

**Walls cast shadows in sunlight** is **off by default**. Each wall that stops light throws a shadow away from the sun. Windows and foliage cast half, open doors none. There are none at night, in a scene with no sun, or under a roof.

**A wall's height** comes from, in order:

1. The Wall Height module's top and bottom, if it's active
2. The wall's own **Shadow top** and **Shadow bottom** fields
3. The level's ceiling
4. The **Wall height (squares)** setting

A wall can also tick **Casts no shadow**, for one round the map's edge or one that only stops movement.

## Light through windows and trees

- **Light through windows** shines through windows and open doors onto the floor inside. It shows only under a roof, a region that keeps the weather out. Shutters with their slats open give bands of light. See [[Windows and Doors]].
- **Warm light from windows** spills a lit room's light outside at night, in the light's colour. A room is a region that keeps the weather out.
- **Light through trees** casts shade from overhead tree tiles, broken by sun flecks.
- **Roof shadows** casts a building's shadow from overhead roof tiles, and lets the sun in through their holes.

### Which tiles count

Tile configuration → Animater decides for one tile.

| Field | Choices | Auto does |
|---|---|---|
| **Sunlight** | Auto, Tree, Roof, None | A tile named as a tree (tree, oak, pine, canopy, foliage…) is a tree. One named as a building (roof, house, tower, tent…) or drawn solid is a roof. A tile that restricts light or weather is a roof. Anything else lets the sun be. |
| **Leaves** | Auto, Sparse, Medium, Dense | By its name (a birch, willow or palm is sparse; an oak, pine or fir dense), else by the gaps in its picture. |
| **Height** | A number, or Auto | A roof is as tall as its level's storey. A tree goes by its name: an oak or pine 30 ft, a bush or hedge 6 ft, other trees 25 ft. |

![Animater section of Tile configuration: Sunlight, Leaves and Height](images/tile-config-animater.png)

*The Animater section of Tile configuration, on a tile set to Roof.*

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Sunrise and sunset colour** | On | On | — | In scenes whose sun follows the time of day, the low sun turns everything outdoors golden, then deep orange at the horizon, with a rose afterglow just after sunset and before sunrise (and moonlight by night, below). Roofs and tokens take it too; a room seen under a faded roof keeps its own colour. Drawn on each screen: the scene's own lighting and darkness are not changed. A scene can say otherwise in its configuration. On, it turns off Calendaria's own “Sync Scene Ambience with Time of Day”, so the map is not coloured twice. |
| **Colour strength** | 0.6 | — | 0.1 to 1 | How strongly dawn and dusk colour the map. |
| **Moonlight** | On | — | — | By night the moon tints the map silver-blue and casts faint shadows from creatures and walls, by how much of it is lit: bright at full moon, nothing at new moon. Needs Calendaria or Simple Calendar Reborn for the moon's phase. |
| **Shadows under every token** | Off | On | — | Every creature standing on the ground casts its shadows too, not only fliers, so tokens sit on the map instead of floating over it, and taking off reads at a glance. Needs Movement effects on. |
| **Flier shadows fall on creatures** | On | On | — | A flying creature’s shadow darkens the creatures it passes over, not only the floor between them; so does a large or bigger creature’s standing between a light and smaller creatures. |
| **Shadows in creatures' shapes** | On | On | — | Each creature's shadow is its own outline (wings, tail and all), laid on the floor and stretched along the light. Off: the round shadows. Art with no outline of its own (an opaque square portrait) always casts a round one. |
| **A shadow for each light** | On | On | — | A creature lit by both the sun and a lamp (a torch, a lantern, a Light orb, a placed light) casts a shadow from each, as dark as that light's share: in full day the torch's is faint, at dusk both show, at night only the torch's. Off: one shadow, from the stronger light. |
| **Walls cast shadows in sunlight** | Off | On | — | Each wall that stops light throws its shadow on the floor away from the sun, longer as the sun sinks, and a creature standing in one casts no sun shadow of its own. Windows and foliage cast half, open doors none. None at night, in a scene with no sun, or inside a region that suppresses weather (a roof). Lights already stop at walls. Drawn at Balanced quality or better. |
| **Wall height (squares)** | 2 | — | 0.5 to 10 | How tall walls stand for their shadows, when neither the Wall Height module nor the scene's level gives a height. |
| **Light through windows** | On | On | — | The sun shines through windows and open doors onto the floor inside, in from where it stands: short shafts at noon, long golden ones at dawn and dusk, silver under a bright moon. Shows only under a roof, a region that keeps the weather out (as for snow and rain). Drawn at Balanced quality or better. |
| **Warm light from windows** | On | On | — | At night a lit room's light spills out of its windows and open doors onto the ground outside, in the light's colour, further the brighter the room. A room is a region that keeps the weather out; any light inside it that reaches the window lights it. Drawn at Balanced quality or better. |
| **Light through trees** | On | On | — | Overhead tree tiles cast their shade on the ground away from the sun, broken by sun flecks that drift and wink as the leaves move: short at noon, long and golden at dawn and dusk, silver under a bright moon, faint under clouds. A tile counts as a tree when its file name says so (tree, oak, pine, canopy, foliage…); Tile configuration → Animater → Sunlight decides for one tile. Drawn at Balanced quality or better. |
| **Roof shadows** | On | On | — | Overhead roof tiles cast a building's shadow on the open ground away from the sun, and let the sun in through their holes onto the floor inside (a ruin, a broken roof). A tile counts as a roof when its file name says so (roof, house, tower, tent…) or its picture is solid; Tile configuration → Animater → Sunlight decides for one tile. Drawn at Balanced quality or better. |
| **Sun on water, snow and ice** | On | On | — | Small glints of sun and a faint drifting sheen on water, more in a wind; snow and ice sparkle. Golden at dusk, silver under the moon. Water, snow and ice are the regions with that floor (or named as water), and the scene's own floor. Drawn at Balanced quality or better. |
| **Creatures lit by their surroundings** | On | On | — | A creature near a light (a torch, a brazier, a glowing spell) takes on its colour and catches a rim of it on the side facing it. Strongest in the dark. Needs Tokenshade token filters on. |

## Limits

- Most of these are drawn at Balanced quality or better. See [[Performance and Quality]].
- They only change what's drawn. Vision and the rules aren't affected.

## See also

[[Windows and Doors]] · [[Fire and Lights]] · [[Storm Darkness]]

## Technical details

*For developers and the curious. Read from the 3.2.2 code, with 3.3.0's changes added, and not run or measured.*

**Source:** `scripts/engines/motion/` `sun.mjs`, `wall-shadows.mjs`, `canopy-light.mjs` and `flier-silhouette.mjs`. Wiring is in `scripts/main.mjs`.

**Quality.** All of these use the same gate: world setting on, `...Local` on and rank at least 2. Full, Light and Balanced draw them the same, and Low and Off drop them whole. No simplified variants were found.

### The sun and moon

`sun.mjs` is pure maths and draws nothing. It outputs `{ angle, height, strength, moon? }`. Noon height is `NOON = 60` degrees, and strength is `height / 8`, clamped. The moon uses `MOON_NOON = 45` and `MOON_SHADOW = 0.35`, and needs at least 0.1 of it lit. `sunReach` is `up / tan(height)`, with height clamped to 3 to 89 degrees.

The result is cached per client and refreshed on hooks, not per frame. Saved data is the scene's `flags.animater.sun` and two hidden world settings.

### Wall shadows

`createWallShadows` draws one `PIXI.Graphics` of black polygons, one quad per wall pushed away from the sun, with a `BlurFilter`, into a `RenderTexture`. That shows as one `PIXI.Sprite` with no custom shader. No blend mode is set.

- **Layer:** `canvas.primary`, `sortLayer` 640.
- **Resolution:** `RESOLUTION = 0.25`, capped at `MAX_TEXTURE = 4096` per side. Blur is `SOFTNESS = 2`.
- **Reach:** capped at `WALL_SHADOW_CAP = 12` squares.
- **Alpha:** `0.35 * sun`, times `max(0, 1 - darkness * 1.2)` unless it's the moon.
- **Roofs:** polygons of regions with an enabled `suppressWeather` behaviour are erased with `BLEND_MODES.ERASE`.
- **Sunlit mask:** a second bake, never drawn itself. It masks creatures' sun shadows and feeds floors and water as `uSunlit`.
- **Per frame:** nothing.

*Comment and code differ:* the header says it's kept "until the sun, the walls or the scene change". `rebuildWallShadows` has no change key, and it runs debounced by 150 ms on `updateWorldTime` and setting changes, so those rebake it even if nothing moved.

*Not confirmed:* a comment says overlapping shadows are never darker, and that wasn't checked by running it.

### Window light

`createWindowShafts` bakes one `PIXI.Graphics`, drawn in `SLICES = 6` from the opening out, or one band per slat. It's masked to the roof polygons and blurred, at the same 0.25 and 4096 rule. It shows as an ADD sprite tinted with the sun or moon colour, plus a `PIXI.Mesh` with `MOTES_FRAG` (ADD) for dust.

It sits on `canvas.primary` at `sortLayer` 645, clipped to what's in sight by `keepToSight`. Per frame only `uTime` moves. `WINDOW_SHAFT_CAP = 8` squares. Alpha by kind is glass 0.8, open 1, curtained 0.4, shuttered 0.55.

### Warm light from windows

`createWindowGlow` bakes the glow in 6 slices with a blur of `SOFTNESS * 2`, masked by an outdoor reach polygon from Foundry's light backend, with tree and roof pictures erased. It shows as a `PIXI.Mesh` with `GLOW_FRAG` (ADD) and two samplers, `uGlow` and `uShade`. It sits in `canvas.effects` at `zIndex` 99985.

**Creature shadows in the glow** are a second render texture, redrawn only when tokens change. Each glow uses `WINDOW_SAMPLES = 4` points across the opening. Each lamp's shadow takes `LAMP_SHARE = 0.7` of the darkness, with silhouettes stretched at most `SHAPE_STRETCH = 2.5`.

**Rebake.** Debounced by 300 ms, and a JSON key skips it when nothing visible changed. It's on when `(darkness - 0.25) / 0.45` or the storm gloom is past 0.02.

**Lights.** It takes all active light sources except the global one. Each opening keeps its brightest light inside the room that reaches it, so one lamp per opening colours and casts.

### Trees and roofs

`createCanopyLight` bakes seven masks: `uTrees`, `uTreesAt`, `uRoofCast`, `uRoofs`, `uRoofArea`, `uIndoor`, `uWater`, at `RESOLUTION = 0.25` and `MAX_TEXTURE = 2048`. Three `PIXI.Mesh` quads share one shader, chosen by `uMode`: 0 shade (Normal), 1 flecks and light through roof holes (ADD), 2 falling leaves. They sit on `canvas.primary` at `sortLayer` 642.

Flecks scan 3×3 cells and leaves 5×5. The cloud check is the same `CLOUD_DECK` GLSL as the sky, so shade and flecks agree. Each tile's shade offset is baked into the mask, so a rebuild follows when the sun moves one rounded degree in angle or half a degree in height. Reach is capped at 6 squares.

**Which tile counts:** own `sunlight` flag first, then non-overhead tiles are ignored, then a tree name unless the picture is at least 0.95 solid, then a roof if it restricts light or weather, has a building name or is at least 0.85 solid. `solidShare` reads the picture once at 32×32 and caches it.

### Trees in the wind

`createTreeSway` adds one `PIXI.Filter` per tree tile mesh, offsetting texture lookups by noise. Amplitude is `(0.01 + 0.05 * wind) * grid`. It's not in the shader warm-up list.

### Creature shadows

`flier-silhouette.mjs` is a texture factory using a 2D canvas: art shrunk once, drawn with `ctx.filter = blur(...)`, then filled black by `source-in`. Longer side is 128, 256 or 512. Art over `SOLID_COVERAGE = 0.82` solid gives no silhouette, so a round shadow is used. At most one is made per 16 ms, and results are cached. See [[Movement Effects]].
