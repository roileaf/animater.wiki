# Region steps and painted floors

Change the ground during play without opening a window. Fresh grass burns, clear water turns bloody, stone floods. Each step has its own look, footsteps and sounds, and can switch on an effect such as mist or lava.

## Using steps

**As GM, with tokens selectable (the Token or Animater controls), quickly right-click a region that has a floor.** A hold or drag pans as usual, and a token keeps its own right-click, as does a window's or door's icon.

The menu lists the region's steps. Click one and the floor changes, spreading from where you clicked (or from upstream on a river).

Every floor starts with a ready-made list. For example:

| Floor | Some of its steps |
|---|---|
| Grass | Fresh, Rain-soaked, Bloodied, Trampled, Flowering, Withered, Blighted, Burning, Burnt |
| Water | Clear, Murky, Bloody, Frozen over, Oil slick, Burning oil, Boiling, Glowing, Poisoned, Drained to mud |
| Stone | Dry, Rain-wet, Dripping, Steam vents, Lava, Bloodied, Crystals, Webbed, Flooded, Rubble, Runes glowing |
| Snow | Fresh, Churned to slush, Bloodied, Melted, Blizzard-drifted, Crusted ice, Scorched |

After its own list, each floor adds what any floor can become, such as Bloodied, Frozen over, Flooded or Scorched, where that makes sense.

## The right-click menu

![Right-click menu on a water region, listing steps and water options](images/region-steps-menu.png)

*The menu on a water region. It scrolls: the rest of the list, and **Edit steps…** below, are out of view.*

| Choice | What it does |
|---|---|
| **The steps** | Click to move to one. The menu shows where you are, and "Walks as…" when a step changes what the floor walks as. |
| **Hide this step** | Hides the current look without leaving the step. |
| **Show floor texture** or **Hide floor texture** | Paints the region's floor over the map, or stops. |
| **Texture style** | Choose among the floor's styles while it's painted. |
| **Look strength** | 10% to 200%. How strong the look is, such as how much blood. |
| **Pattern size** | 25% to 300%. Bigger or smaller, such as more panes of glass. *New in 3.3.3, not yet on the Foundry listing:* it moves in 5% steps and can be exactly 100%. |
| **Soft edge** | *New in 3.3.3, not yet on the Foundry listing.* Off gives a hard edge along the region's own line, for painted looks and moving water, and hides **Edge softness**. On restores the softness you had. Also in the steps editor. *New in 3.4.0, not yet on the Foundry listing:* a painted floor meets its region's line. |
| **Edge softness** | How far the edge fades, in about squares (0.1 to 3). |
| **Affected by season** | Grassy floors: whether the season colours it. |
| **Animal sounds** | Sounds of animals inside this region. |
| **Dripping sound** | A dripping region that isn't water. |
| **Stands over water** | *New in 3.3.3, not yet on the Foundry listing.* A region whose floor isn't water: a dock, a bridge or a raft. See [[Water]]. |
| **Casts a shadow**, **Its shadow**, **Shadow softness**, **Shadow darkness**, **Built as**, **Posts** | *New in 3.4.0, not yet on the Foundry listing.* A region whose floor isn't water. See [Casting a shadow](#casting-a-shadow). |
| **Edit steps…** | Opens the editor below. |

Water regions have more. See [[Water]].

**Overlapping regions.** *New in 3.3.3, which is on GitHub but not yet on the Foundry listing. Read from the code, not tested live.* Where two or more regions with a floor overlap at the click, the menu shows a tab for each, at any elevation, so an elevated dock and the water under it can both be reached.

- **It opens on** the region it always chose: the last listed with a floor at the level's base elevation. If none matches there, it's the last listed at that spot, which also makes a region reachable when it's only at another elevation.
- **Tabs use the region's name,** adding its floor where two read alike.
- **Regions with no floor get no tab,** and with one region there are no tabs at all.

*New in 3.3.2, which is on GitHub but not yet on the Foundry listing. Read from the code, not tested live.* Narrow holes cut in a region stay clear in every painted look.

## Casting a shadow

*New in 3.4.0, which is on GitHub but not yet on the Foundry listing. Read from the code, not tested live.*

Tick **Casts a shadow** on any region with a floor other than water, in Region configuration → Animater → **Floor and water** or in the right-click menu. It's off by default, except on a region with **Stands over water**, where it's on unless you turn it off. In the menu, the type, softness, darkness and **Built as** show once it's on.

- **Where it falls:** on the ground, lower floors and moving water. Never on the region itself, or on floors at the same height or higher.
- **How it falls:** away from the sun, longer as the sun gets low. It's fainter with less light, and there's none with no light, where walls or trees already keep the light off, or from a region under a roof.
- **Length:** the region's bottom elevation minus the highest floor below it, or the level's base: 0.45 of a square per square of height, between 0.15 and 3 squares. A region with no bottom elevation counts as at the level's base, so give it an elevation for more than a short shadow.
- **It needs** what painted floors need: region steps on, and a quality that shows them.
- **On moving water,** see [[Water]].

**Type.** Each floor has its own set, the usual one first:

| Floor | Shadows |
|---|---|
| Wood | Planks, Slats, Beams, Solid |
| Stone | Solid, Arches |
| Metal | Solid, Grate, Beams |
| Glass | Coloured light, Frosted, Leaded |
| Ice | Faint, Cracked |
| Grass, Dirt, Mud | Dappled, Solid |
| Sand, Pebbles, Snow | Solid, Dappled |

Any other floor is Solid. A region keeps one choice per floor, so changing its floor and back finds your choice again.

**Where to set it.**

- **Type** is **Its shadow**, in the right-click menu and in Region configuration.
- **Shadow softness** (0% to 100%, usually 0%) and **Shadow darkness** (10% to 90%, usually 45%) are in the right-click menu only. A region has one of each, whichever floor it's on.

### Built as

*New in 3.4.0, which is on GitHub but not yet on the Foundry listing. Read from the code, not tested live.*

A wood, stone or metal floor with **Casts a shadow** on has **Built as**, in the right-click menu and in Region configuration.

| Choice | What it shows |
|---|---|
| **Plain** (the default) | Just the floor and its shadow. |
| **Old boards** | Edge boards, plank gaps and bolts on wood, thick posts and beam ends. |
| **Railed pier** | Slim posts, rails and a ladder-shaped rail shadow. |

- **By floor:** wood has round posts. Stone has square pillars, with no beams or bolts. Metal has thin struts.
- **Painting:** edge boards, plank gaps and bolts only show while the region paints its texture. Posts and rails don't need it.
- **Its shadow:** a built floor throws **Solid** until you choose another type.
- **Separating:** a shadow only separates from the deck once its offset is more than the deck's width. Then thin post shadows join the two.

**Posts** is a tick shown only for Old boards and Railed pier, and it's on unless you untick it. Off removes the posts, beam ends and post shadows. A railed pier keeps its rails.

- **Where they go:** along the region's long edges, just outside them, across from one another. Wood is about 1.1 squares apart, metal 1.7 and stone 2.6.
- **What they stand on:** moving water, or lower ground if the region is raised. A region at the level's base on dry ground shows none.
- **In moving water** they make ripples, a few at a time.

## The steps editor

**Edit steps…** in the menu, or Region configuration → Animater → **Steps**. Every change saves at once.

For each step you set its name, its **look on the floor**, what it **walks as** (its footsteps, sounds and prints), and the **effect it switches on**.

![Steps editor listing steps with look, walks as and effect](images/region-steps-editor.png)

*The steps editor for a water region.*

| Field | Choices |
|---|---|
| **Look on the floor** | As painted; weather and wear (Wet, Frozen solid, Snowed over, Frost, Slush, Flooded and more); Blood, Dried blood, Bones; Moss, Vines, Flowers, Blight; Arcane glow, Consecrated, Cursed, Dead magic, Electrified; Burnt, Burning, Ash, Oil, Acid, Poison, Boiling, Red-hot, Lava cracks |
| **Walks as** | Stone, Wood, Dirt, Grass, Sand, Snow, Water, Ice, Mud, Pebbles, Glass, Metal |
| **Effect it switches on** | None, Mist on the floor, Dripping water, Steam vents, Lava, Wet walls, Cobwebs, Glowing fungus (3 colours), Crystals (3 colours), Bad air |
| **How it changes** | Spreads from where you click (or from upstream), or Fades everywhere |
| **Takes** | At once, 3, 6 or 12 seconds |
| **Floor texture** | As the scene says, Paint it, Don't paint it |

**Back to the … list** restores the floor's ready-made steps. Changing a region to another floor gives it that floor's list until you set it back.

![Region configuration with the Edit steps button](images/region-keep-out-and-steps.png)

*The Edit steps button in Region configuration. The floor looks themselves aren't pictured.*

## Painted floors

For a bare or blank map, a region can paint its floor, including grass blades that respond to wind, sun and whatever walks through them.

- **For a whole scene:** Scene configuration → Animater → **Region floor textures**, default **Off** because the map is usually painted already.
- **For one region:** its right-click menu or its steps.

Painted floors, shiny looks and moving water respond to the world around them: the sun and moon, nearby lights, clouds, rain, wind, lightning and wall shadows.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Region steps** | On | On | — | The GM right-clicks a region with a floor on the map to move it through its steps: grass goes from fresh to bloodied to burnt, a cave from dry to steam to lava. A region can also paint its floor for a bare map (Scene configuration, or its menu). A step can draw blood, wet or burnt on the floor, change what the floor walks as (its footsteps, sounds and prints), switch on a region effect such as mist or steam, and set a river's speed. The steps are set in Region configuration → Animater. Off stops the menu and the looks; steps already chosen keep their floor and effects. Each screen's Animation quality sets how much it draws: Full and Light keep grass blades, moving flames and bubbles and shine on every look, Light with fewer torches; Balanced keeps floors catching the sun, moon and two lights; Low draws them still. Drawn at Balanced quality or better. |

**Off** stops the menu and the looks. Steps already chosen keep their floor and effects.

## Limits

- GM only.
- The region must have a floor, or a water name. Without one, Region configuration says so.
- Animals stay off ground a step has made dangerous or foul, such as burning, lava, acid, poison, cursed, burnt or freshly bloodied ground. Snow, frost, mist, bones and dried blood don't bother them.

## See also

[[Water]] · [[Movement Effects]] · [[Caves and Underground]]

## Technical details

*For developers and the curious. Read from the 3.2.2 code, with the 3.3.0, 3.3.2, 3.3.3 and 3.4.0 changes added, and not run or measured.*

**Source:** `scripts/engines/motion/floor-looks.mjs`, `floor-motion.mjs` and `region-steps.mjs`. `FLOOR_DETAIL` is in `scripts/core/quality.mjs`.

### Region steps

`region-steps.mjs` isn't a renderer. It's pure data and flag helpers: `stepFlags` overlays the active step on the region's flags, and `stepLook` produces the look layer's inputs. A step reaches every screen because it lives on the region's flags, and each screen draws it at its own quality. A step change is saved with `render: false`.

### Quality

| Level | Motion | Blades | Shine | Sheen | Lights | Tile px |
|---|---|---|---|---|---|---|
| Full | Yes | Yes | Yes | Yes | 6 | 2048 |
| Light | Yes | Yes | Yes | Yes | 3 | 2048 |
| Balanced | No | No | Yes | No | 2 | 1024 |
| Low | No | No | No | No | 0 | 1024 |
| Off | Nothing shows | | | | 0 | 1024 |

*A tile already made seems to keep its size if quality changes in that session, because the tile map is keyed by floor and style only. Inferred, not tested.*

### Floor textures

**Tile pass (bake).** Each floor and style is one tile from a generated fragment shader. There are 63 styles across 12 floors. Shaders compile off the main path with `KHR_parallel_shader_compile` where available, and one tile is drawn per frame. It's drawn with raw GL into a framebuffer, read back with `readPixels` and uploaded through `BaseTexture.fromBuffer`, with repeat wrap, mipmaps and anisotropy 8. The picture tile follows the table above, and the "surface" tile (normal and gloss) is always 1024.

**Menu tabs (new in 3.3.3).** *Read from the 3.3.3 code, and not run.* `floorRegionsAt` in `main.mjs` lists the regions with a plain floor whose polygons hold the point, using `pointInPolygon`, so elevation is ignored and a hole counts as outside. `stepMenuClick` opens on `floorRegionAt`, which uses `testPoint` at the level's base elevation, or else the last of that list. `stepTabs` in `ui/region-steps-ui.mjs` puts that region first, then the rest in list order. A region with no name is called "Floor region", and names that match get their floor in brackets. With tabs showing, the menu's title is the floor, not the name. A tab's floor is the region's plain floor, not one from its current step.

**Cast shadows (new in 3.4.0).** *Read from the 3.4.0 code, and not run.* `floor-shadows.mjs` draws one quad per casting region, on `sortLayer` 405, built by `syncFloorShadows` in `main.mjs`. A region is left out with a water floor, with `castsShadow` false, or under a ceiling (`roofedRegion`). `uShape` holds the shape in red, and in green `blockers`: itself, floors with a bottom at or above its own, and moving water, which draws its own. The shader samples the shape at `vWorld + uToSun * uLift * (1 + 1.6 * uLow)`, where `uLow` is `(45 - height) / 45`, up to 2.6 times as long. It multiplies by `overPattern`, shared with the water, by `uSun` and by `sunReach`, and is culled by its box. Coloured light adds a tint at 0.26 alpha. `overLiftOf` takes the bottom and `max(base, floors below)`, using floors whose boxes meet it.

**Built as (new in 3.4.0).** *Read from the 3.4.0 code, and not run.* `dockStyleOf` in `region-steps.mjs` gives `''`, `old` or `railed`, for floors `floorBody` gives a post. With `''` only the shadow mesh exists. Otherwise `dockPieces` is pure and returns `strips` and `pieces`, all small quads on `sortLayer` 406, so the cost per pixel doesn't rise with the number of posts. `PIECE_FRAG` draws beams, posts, boards, rails, uprights and bolts from the tile. `STRIP_VERT` throws thin shadows by `uAway` times a share of `uReach` and `uRailH`, so the sun moves them with no rebuild. `DECK_FRAG` draws wood's plank gaps and tones. `FLOOR_BODIES` holds post size, slim size, spacing and beam reach, and stone's beam is 0. Boards, planks and bolts need `painted`. `MOST_POSTS = 160` and `MOST_BOLTS = 400`.

`showsPosts` is `overPosts !== false`, and with it off the `posts` list is empty, which removes beam ends too. Rails and uprights come from `edges`, so a railed pier keeps them. `overShadowOf` falls back to `solid` for a built floor. `shadowStretch` makes thin shadows over water read the sun's colour, to meet the shadow the water draws. `ripples` runs every 1.4 s, for posts in water and in view, at `min(0.45, 5 / count)`.

**Hard edges (new in 3.4.0).** `uTight` of 2, when `edge` is 0, makes `inside` a `smoothstep(uPeak * 0.25, uPeak * 0.5, ...)` with no wobble, in the show pass and the look images, so the floor meets the line.

**Soft edge and Pattern size (new in 3.3.3).** *Read from the 3.3.3 code, and not run.* The `stepEdgeOff` flag makes `stepEdge` return 0, and `stepEdge` itself stays saved, which is how the softness comes back. At 0, `maskOf` adds no `BlurFilter`. The line is still as fine as the mask, at `min(0.25, 512 / longest side)`. The Pattern size slider's step is 0.05, where it was 0.1, and from a minimum of 0.25 only the smaller step lands on 1.

**Edges and holes (new in 3.3.2).** `maskOf` blurs the region's shape, then erases each hole again, sharp, with `BLEND_MODES.ERASE`, because the blur runs over a hole narrower than itself. The show pass and the look images both use it, so every painted look gets this. `inside` now ends its fade at `uPeak * (0.97 - 0.27 * uTight)`. `uTight` is 1 only for the `water` floor in the show pass, so painted water is full at 0.70 of the peak and everything else at 0.97. The look images don't set it.

**Show pass.** One quad mesh per region with `SHOW_FRAG`, on `sortLayer` 400, with 5 samplers: `uTile`, `uShape`, `uMask`, `uSunlit`, `uTreeShade`. The tile covers 4 squares times `scale` and is sampled twice with a turned UV to hide repeats. Its light loop is `MOST_FLOOR_LIGHTS = 6`.

**Mask.** A `RenderTexture` at `min(0.25, 512 / longest side)`, drawn with `Graphics` and `BlurFilter`.

**Updates.** Uniforms only. Sky updates every 0.5 s and lights every 0.2 s. No tick runs when nothing is fading, shine is off and the floor isn't grass.

*Comment and code differ:* the setting says "Low draws them still". On grass, `swaysInWind` keeps `uTime` and `uWind` running and `uSway` drives a gust brightness shift regardless of shine, so painted grass keeps a moving band of light on Low.

### Grass blades

One shared geometry with two meshes, blades then shadows, as children of the floor mesh. Each blade has 8 vertices and 18 indices, with `MOST_BLADES = 14000` per region. All bending is in the vertex shader, which holds `uLights[6]`, `uLightColors[6]` and `uPress[16]`. Fragment samplers: 3. Presses update at most 30 times a second. Full and Light only.

### Looks

Each look is painted once, then shown as a plain sprite.

1. **Paint:** raw GL into a `RenderTexture` at `min(1, 2048 / longest side)` with a per-look shader. There are 43 painters. Time is fixed at 0, and shaders compile in the background, so the existing image stays until ready.
2. **Finish:** a mesh with `FINISH_FRAG` renders into a second texture, adding relief, the mask edge and an optional sea clip.
3. **Spread:** only during a change, a mesh with `SPREAD_FRAG` blends old and new, with a burning edge for some looks. Default time is `STEP_SECONDS = 6`.
4. **At rest:** a `PIXI.Sprite` on `sortLayer` 410. `BREATHING` varies the alpha of 9 looks by a sine.
5. **Sheen:** Full and Light only, a separate mesh with `SHEEN_FRAG`, 3 samplers and a 6-light loop, hidden with no sun and no lights.

**Rebuild.** Compares scale, clip, look, shape, cover, edge, strength and sheen. Only a new look on the same shape and edge animates. The sync is debounced by 50 ms.

*Comment and code differ:* a comment says a look "is drawn live only while it changes" and that a finished one "costs no more than a tile". On Full and Light, a finished look with sheen also keeps a per-frame mesh.

### Floor motion

Plain `PIXI.Sprite`s on `sortLayer` 420, recycled through a `spare` list. This is the only engine in this group that sets a blend mode, ADD or Normal per particle. Textures are painted once to canvases. `MOST_PER_REGION = 100`, `MOST_ANYWHERE = 320`, with 26 looks in `MOTIONS`. It moves on the CPU per frame and spawns only for regions in view. Full and Light only.
