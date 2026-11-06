# Water

Water in Animater is a **region** you draw over the map. You give it a water floor and then decide what kind of water it is.

There are two parts that work independently:

- **Water effects** are always available on water regions: splashes, wakes, reflections, river sounds, fish.
- **Moving water** is the live surface, with waves and a bending map under them. It's **off until you turn it on for a scene**.

## Making a water region

1. Draw a region over the water.
2. In Region configuration → Animater → **Floor and water**, set the floor to **Water**, or name the region for water (river, lake, pond, sea, stream, swamp), which counts as water when the floor is left on auto.
3. With tokens selectable (the Token or Animater controls), **quickly right-click the region** on the map as GM. A hold or drag pans as usual, and a token keeps its own right-click, as does a window's or door's icon.

To see waves, set Scene configuration → Animater → **Moving water** to On as well. It works on any scene, including one with no map image, where the water brings its own colour.

## The kinds of water

Pick these from the region's right-click menu, under **Water**.

| Kind | What it's for | Flow |
|---|---|---|
| **Still pool** | Lakes and ponds. The default when nothing says it flows. | None |
| **River** | A river's current follows its banks, so the direction mostly picks which way along them it goes. | **Flows toward** |
| **Rapids** | Fast water. Set to Swift. Nothing lives on it. | **Flows toward** |
| **Waterfall** | Water drops into a pool, with foam and rings where it lands. It's as loud as its stream is strong. Set to Swift. Nothing lives on it. | **Flows toward**. With the wind, it takes the nearest compass direction and turns only when the wind really turns. |
| **Sea** | Waves swing round to the shore, crowd in the shallows and arrive in sets. | **Waves toward**: a compass direction, or With the wind |

![Right-click menu on a water region, set to River](images/region-steps-menu.png)

*The right-click menu on a test region set to River. The water itself isn't pictured.*

Choices in the right-click menu for a water region:

| Choice | What it does |
|---|---|
| **Flows toward** | A compass direction, or Follows the wind. Rivers, rapids and waterfalls. |
| **Waves toward** and **Beach along the shore** | Sea only. With the beach on, Animater's own sand runs up to a wandering waterline. With it off, the map's own ground shows through the shallows and the water fills its region to the edge. |
| **Depth** | Shallow, Medium, Deep or Very deep. Changes the look only. Not on a waterfall. *New in 3.5.0, not yet on the Foundry listing:* **Clear turquoise** uses the water's own colours, not the map's, from pale turquoise to deep blue. |
| **Moving water** | Lets one region opt out of a scene that has it on. |
| **Water sound**, **Animal sounds** | Turn those off for this region. |
| **Turn reflections off** | Reflections, for this region. |
| **Speed, this step** | Very slow, Slow, Gentle or Swift, where a [step](Region-Steps-and-Painted-Floors) sets it. |

![Region configuration, Floor and water section](images/region-floor-and-water.png)

*The Floor and water section of Region configuration.*

## Keeping to the region

*New in 3.3.2, which is on GitHub but not yet on the Foundry listing. Read from the code, not tested live.*

- **Soft edge,** *new in 3.3.3 and not yet on the Foundry listing,* can be turned off for a hard edge along the region's own line. See [[Region Steps and Painted Floors]]. A sea with a beach still has its wandering waterline.
- **Moving water with a floor texture** stops at the region's edge and leaves holes clear, such as one left for a pier or boats. It used to spill past the edge and cover them, and **Edge softness** can no longer carry it out.
- **Painted water that isn't moving** reaches nearer its edge.
- **Narrow holes** stay clear in every painted region look, not only water. See [[Region Steps and Painted Floors]].
- **Waves** are cut off at a small hole and carry on past it, as if running under it. A hole only makes a shore when it's several squares across.

## Small seas

*New in 3.3.3, which is on GitHub but not yet on the Foundry listing. Read from the code, not tested live.*

- **Without a beach,** a sea's waterline runs along the region's edge rather than a rounded line inside it. This holds for a sea of any size.
- **Narrow water,** up to about a dozen squares across, has its shore and shallows scaled to the distance from its middle to its nearest shore, so its middle no longer reads as shallows. A side along the map's edge doesn't count as a shore. Its waves cross it one way, as below.
- **Wider seas with a beach** look as they did.

## Waves that break

*New in 3.5.0, which is on GitHub but not yet on the Foundry listing. Read from the code, not tested live.*

On a small sea, or a sea with **Waves toward** set to a compass direction, waves cross one way and break on a shore ahead of them. The shore they left stays calm. A small sea here is one narrower than about a dozen squares, as above.

**To see breakers, raise the wind.** With no wind there are none. The wind is the **Strength** in the [[Weather Panel]], or the weather's own.

- **What a breaker looks like:** a sharp bright front, foam behind it that ages into lace, a dark band ahead of the crest and pale water behind.
- **Timing follows the wind,** as on the Beaufort scale: a wave about every 2.5 seconds in a light air, up to about every 8 seconds in a gale. They cross at a steady pace of about 0.9 squares a second, a little slower on very small water. A change of wind takes about 20 seconds to come through.
- **In a light air** there are no foam lines, only ripples, soft bands and drifting gusts, and a lip of foam if there's a drawn beach.
- **A large sea following the wind,** with no compass direction in **Waves toward**, keeps its older foam on every shore.

## Docks, bridges and rafts

*New in 3.3.3, which is on GitHub but not yet on the Foundry listing. Read from the code, not tested live.*

Tick **Stands over water** on a region for a dock, a bridge or a raft. It's in Region configuration → Animater → **Floor and water**, and in the right-click menu of a region whose floor isn't water. It's off by default, and should stay off for a beach or sandbar laid over a sea.

- **It hides moving water from view,** sharply, wherever the two overlap, even if the region reaches past the water. The water, its waves, shores and depth run on unbroken beneath it as if it weren't there, at any width, so it never makes a shore.
- **Give it a floor.** Its floor wins for footsteps whichever region is listed first, so set **Animater floor** on it. Left on auto, it has no floor to win with, so the water stays underfoot. A name with a water word in it, such as "River dock", makes it water.
- **Both can be reached from the map.** The right-click menu has a tab for the region and one for the water under it. See [[Region Steps and Painted Floors]].
- **Below it, only a swimmer is in the water.** A creature below the region's elevation counts as on it unless it's using the Swim movement action. Above the region's top, it no longer counts as on it. A region without the box keeps the plain elevation rule. The water is drawn under the region at every elevation.
- **It only affects moving water.** A painted look on a water region whose water isn't moving still shows over it.
- **Swimmers keep out from under it** at any elevation: ducks, fish and frogs. Ticking the box is noticed at once. Birds in flight can still pass over it.

### Shadows on the water

*New in 3.4.0, which is on GitHub but not yet on the Foundry listing. Read from the code, not tested live.*

A region with **Casts a shadow** on throws a shadow on moving water under it. That's on by default for a region with **Stands over water**. See [[Region Steps and Painted Floors]] for the box, the types and where to set them.

- **On moving water,** the water draws the shadow, deep blue with the waves still showing. It trembles with the waves and the sun's glitter stops in it. With little sun it's fainter.
- **Length** comes from the region's bottom elevation minus the water's bottom elevation, and with several regions on one water, all use the highest. A shadow only separates from the deck once its offset is more than the deck's width.
- **Several regions over one water** each keep their own type, softness of edge and darkness. Soft patterns inside the shadows are shared, at the softest of them.
- **Casts a shadow without Stands over water** shades the water but doesn't hide it.
- **A painted dock:** the water runs a little under its edge, so no gap shows.
- **Old boards and Railed pier** can stand posts in moving water, with ripples. See [[Region Steps and Painted Floors]].

## The older checkboxes: "This is the sea" and "This is a waterfall"

Region configuration → Animater → **Floor and water** has two ticks that draw **their own effects, separately** from the moving-water kinds above. Choosing the Sea or Waterfall kind doesn't tick them, and ticking them doesn't choose a kind.

| Tick | What it adds | Controlled by |
|---|---|---|
| **This is the sea** | Waves washing in and drawing back, wet sand that moves with the tide over the game's day, and crabs on the shore. | **The coast** setting |
| **This is a waterfall** | Falls the way **Flows toward** points, with foam at its foot, mist on the wind and a rainbow in the spray when the sun is out. | **Waterfalls** setting |

Use whichever gives the look you want, or both.

Region configuration also sets **Flows toward** with a speed: Very slow, Slow, Gentle or Swift. There, the first choice is **Still (lake, pond)**, and north is up the map.

## Which water has which animals

- **Gulls** live only over water marked as sea, by either the **This is the sea** tick or the **Sea** kind. They're never on rivers or ponds, however wide.
- **Ducks, herons, frogs and lily pads** keep to fresh water.
- **Fish** swim in water, and can leave and return where water reaches the map's edge.
- **Nothing** lives on rapids or a waterfall.
- Animals need **Outdoor life** on for the scene. See [[Wildlife and Town Life]].

## What water reacts to

- Swimmers, footsteps and animals send out rings. Swimmers leave a wake.
- Submerged creatures fade to a blue silhouette (**Submerged token appearance**). See [[Movement Effects]].
- Blood clouds out and dissolves, carried along by any current. See [[Blood and Aftermath]].
- Water freezes in a hard frost. See [[Snow and Wet Ground]].
- Region steps can turn it bloody, oily, boiling or poisoned. See [[Region Steps and Painted Floors]].
- The sun, moon and flames glint on it. Under a roof it gets no sun or moon and barely stirs.

## Reflections

**Reflections on still water** mirrors creatures and tiles on the bank, throws long lights from nearby fires, and lays the moon's path across the water. Swift water shows none. Turn them off per scene or per region, for a map that paints its own water.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Moving water** | On | On | — | Water that moves: waves run along a river's current and before the wind, the map seen through them bends, and the sun, the moon and flames glint on them. Only on scenes that ask for it (Scene configuration → Animater → Moving water), and any water region can opt out in its right-click menu. Each screen's Animation quality sets how much is drawn: Full and Light in full, Balanced simpler, Low not at all. |
| **The coast** | On | On | — | A water region marked as the sea (Region configuration → Floor and water) gets waves washing in and drawing back, wet sand that moves with the tide over the game's day, and crabs on the shore. Drawn at Balanced quality or better. |
| **Waterfalls** | On | On | — | A water region marked as a waterfall (Region configuration → Floor and water) falls the way it flows, with foam at its foot, mist on the wind and a rainbow in the spray when the sun is out. Drawn at Balanced quality or better. |
| **Waterfall volume** | — | 1 | 0 to 2 | How loud waterfalls are for you: 0 silent, 1 as recorded, 2 twice as loud. Heard while River sounds are on; with Waterfalls off, a fall sounds as a river and River volume applies. |
| **River sounds** | On | On | — | Running water, gentle or swift, from any water region with a way to flow (Region configuration → Flows toward): loudest at the bank, fading with distance, silent while frozen. |
| **River volume** | — | 1 | 0 to 2 | How loud running water is for you: 0 silent, 1 as recorded, 2 twice as loud. |
| **Reflections on still water** | On | On | — | Creatures and tiles (trees, statues, walls of a ruin) on the bank mirror in still water and dripping pools, falling out across it from the nearest bank; nearby fires throw long lights across it, and the moon lays a broken path on it. Swift water shows none. Drawn at Balanced quality or better. |
| **Sun on water, snow and ice** | On | On | — | Small glints of sun and a faint drifting sheen on water, more in a wind; snow and ice sparkle. Golden at dusk, silver under the moon. Water, snow and ice are the regions with that floor (or named as water), and the scene's own floor. Drawn at Balanced quality or better. |

## Scene and region fields

| Field | Where | Choices |
|---|---|---|
| **Moving water** | Scene configuration → Animater | Off (default), On |
| **Reflections on still water** | Scene configuration → Animater | On (default), Off |
| **Reflections** | Region configuration → Floor and water | On (default), Off |
| **Never freezes** | Region configuration → Floor and water | Tick |

## Limits

- **Moving water draws according to each screen's Animation quality:** Full and Light in full, Balanced simpler, Low not at all.
- A map with waves or foam painted on its water may look better without Moving water.
- Reflections need still water. Swift water shows none.

## See also

[[Region Steps and Painted Floors]] · [[Wildlife and Town Life]] · [[Scene and Region Options]]

## Technical details

*For developers and the curious. Read from the 3.2.2 code, with the 3.3.0, 3.3.2, 3.3.3, 3.4.0 and 3.5.0 changes added, and not run or measured.*

**Source:** `scripts/engines/motion/` `water-engine.mjs`, `water-mirror.mjs`, `waterfall.mjs`, `coast.mjs`, `wake-ripples.mjs`, `step-ripples.mjs` and `drips.mjs`. Wiring is in `scripts/main.mjs`.

**Shared.** Every shader engine here builds `new PIXI.Mesh(geometry, PIXI.Shader.from(...))` with a pass-through vertex shader and premultiplied output. None sets a blend mode, so *PIXI's default applies (inferred, not checked)*. Water, ripples and drips sample the map picture from `canvas.primary.background`, not a capture of the rendered scene, so tiles and tokens aren't in what they refract.

| `sortLayer` | Layer |
|---|---|
| 395 | Moving water engine |
| 643 | Coast |
| 645 | Waterfall bodies |
| 646 | Drips, wake ripples |
| 647 | Step ripples, water mirror |
| 649 | Beach crabs |
| 760 | Waterfall mist |

**Quality.** Coast, waterfalls, mirror and drips need rank at least 2 and have no internal simplification. Moving water reads `floorDetail`'s `water` value instead: `full` on Full and Light, `simple` on Balanced, none on Low and Off.

### Moving water

One quad mesh per region with a custom fragment shader. Nothing is rebaked per frame.

**Baked on the CPU** from 2D canvases when a region is built:

- `uMask`, at `min(0.25, 1024 / longest side)`: red is the region's shape, green the distance from the bank, and blue, for a sea, the distance from shore.
- `uFlow`, at `min(0.05, 256 / longest side)`: direction, smoothed over 3 passes.
- `uWaves`: a procedural 512×512 tiling sheet, one per engine, with repeat wrap and mipmaps.

**Edges and holes (new in 3.3.2).** A blur spreads past a region's edge and over any hole narrower than itself. So with a floor texture (`spec.bed`), `heldInside` gives each point of the mask's red the lesser of the blurred shape and one blurred by 1 px, and returns `peak`, the most any point holds. Without a texture the two shapes are the same. The output alpha is now `smoothstep(uPeak * 0.4, uPeak * 0.7, mask.r)`, where it was `smoothstep(0.0, 0.5, mask.r)`, for all moving water, so a narrow stream that never reaches full still shows.

Only red is held. Green and the sea's blue are still blurred, by 0.36 and at most 1.5 squares, so a hole narrower than those blurs barely changes them. That's why waves run on as if under a small hole, and a hole needs several squares to make a shore. *The module gives no exact width, and this wasn't run.*

**Soft edge off (new in 3.3.3).** *Read from the 3.3.3 code, and not run.* `stepEdge` returning 0 sets `hard`, and the mask's red and the sharp shape are drawn with no blur. The mask's scale still limits how fine the line is. A beach's `seaEdge` reads `mask.b`, which isn't changed, and `uSoft` at 0 only leaves the base width of its fade, so that waterline stays uneven.

**Small seas (new in 3.3.3).** *Read from the 3.3.3 code, and not run.* `shoreFits` draws the sea at `min(0.05, 256 / longest side)` and `deepestInside` runs a two-pass distance transform over it, giving the distance from its middle to its nearest shore, at least 0.3 squares. Sides on the map's edge aren't shore, and regions standing over the water don't change it.

`seaBlurs` turns that `middle` into `shore: min(1.5 squares, middle * 0.5)` and `deep: min(3.5 squares, middle * 0.6)`. Worked out from those numbers, for an even strip of water, everything is full size from about 11.7 squares across. In 3.5.0 `uFronts` is gone, and `deep` below 3.5 squares makes the sea `uAimed` instead.

Without a beach, the waterline reads `mask.g`, blurred by 0.36 squares, instead of `mask.b`. `seaShore`, which painted looks use for the sea clip, takes the same blurs.

**Waves that break (new in 3.5.0).** *Read from the 3.5.0 code, and not run.* `uAimed` is 1 when `spec.waves` is a number, from a compass **Waves toward**, or `deep` is under 3.5 squares. `wavePeriod` is `2.5 + 5.5 * wind`, and `waveGap` is `max(1.5, min(0.9 * period, wide * 0.55))`, so the pace is 0.9 squares a second until the water's width shortens the gap. `uSeaState` is the wind, eased over about 20 s as is the direction (`turnedToward`). `breaker` works out `dense`, `line`, `dark` and `milk`, with its breaking scaled by `smoothstep(0.03, 0.3, uSeaState)`, and the Full shader runs a second, slanted set. Foam is a Voronoi tile from `foamCells`, in `uCells`. `facing` keeps it to shores ahead of the waves, and `shoreLip` needs `uBeach`. With `uAimed` 0 the older `bore`, `spray` and shore-wave loop stay.

**Clear turquoise (new in 3.5.0).** `waterDepthLook` gives `tint`, and `uDepthTint` mixes the colour 92% toward a ramp from `vec3(0.42, 0.78, 0.76)` to `vec3(0.025, 0.25, 0.37)` by depth. It's in the moving water shader only.

**Stands over water (new in 3.3.3).** *Read from the 3.3.3 code, and not run.* `movingWaterList` in `main.mjs` passes each water region `cuts`, the areas of the other regions with the `overWater` flag. Only the sharp shape takes them: `shapeOf` erases them with `destination-out` at a 1 px blur, and `heldInside` carries that into the mask's red, which decides what shows. The bank and shore channels, the flow and the sea's depth are drawn without them, and so are `shoreFits` and `seaShore`, so nothing about the water's motion changes. Unlike a hole in the water's own region, it never makes a shore. The elevation isn't looked at, and the cuts are part of the rebuild key.

The menu's tick is in `ui/region-steps-ui.mjs`, shown when `menu.reflections` is null, which is when the region's floor isn't wet.

`movementFeelFloor` sorts `overWater` regions last, because `floorAt` takes the last match with a floor, and tests each region at the token's elevation. For an `overWater` region, `onWhatStandsOver` in `movement-feel.mjs` is true when the token is below the region's `bottom` and its `movementAction` isn't `swim`, and the test then uses `bottom` instead. A call with no token skips this. Footsteps, prints and water ripples read that floor. `regionFloor` is null for a region with no floor flag and no water word in its name, so such a region can't win. The animals' `wildGround` sorts its list the same way for `floorHere`, and adds `overDock`, a test of the regions' areas with no elevation, which takes those points out of `waters` and `inWater`. The flag is also in `wildKeyOf`'s floors key, so ticking the box rebuilds the map at once. The coast, reflections and painted looks don't read it.

**Samplers:** 8, `uSand`, `uMap`, `uMask`, `uFlow`, `uWaves`, `uBed`, `uSunlit` and `uTreeShade`, from 3.4.0 a ninth, `uOver`, and from 3.5.0 a tenth, `uCells`. With no map picture, a 1×1 deep-water colour stands in.

**Shadows on the water (new in 3.4.0).** *Read from the 3.4.0 code, and not run.* `movingWaterList` passes `over`, the regions with `overWater` or `castsShadow` whose bounding boxes meet the water's, each with `overShadowOf` from `region-steps.mjs`, `cut` for `overWater`, `casts` for `castsShadow`, and `painted`. This replaces `cuts`: `takenOut` erases each `cut` region from the mask's red, 2 cells short of its edge when it's painted, so the water runs under it whatever Soft edge says. A dock's boards follow one another along its longer side, so they lie across it (`across`). `make` bakes them into `uOver`, at the mask's scale, only when there are some: red is the shape times darkness, blurred by `0.05 + soft * 0.5` squares, green is unused while `contact` is false, and blue which shadow it is and which way its boards go.

The shader samples it at `vWorld + uToSun * uOverLift * (1 + 1.6 * clamp((0.62 - uSunColor.b) / 0.45, 0, 1))` plus a wave wobble, so a low, warm sun makes it up to 2.6 times as long. Here the colour of the sun decides that, while on the ground its height does. `overPattern` picks the shadow's pattern, `uOverSoft` is the softest dock's softness times 0.3, and the result is scaled by `0.25 + 0.75 * uSun`. It cuts `sunHere`, which the glitter reads. `movingWaterList` always sets `watery`, so the colour mixes toward `col * vec3(0.3, 0.4, 0.48)` by `overShade * 2.1`, which keeps the waves in it. It also passes `contact: false`, so the green channel stays empty and `overUnder` is 0 on moving water. Coloured light adds a per-pane hue.

`overLiftOf` in `water-engine.mjs` is pure. A bottom that isn't finite counts as 0, so a dock and water with no bottom elevation get the shortest length, 0.15 squares. Under a roof `uSun` is 0.

**Limits:** `MOST_FISH = 14`, `MOST_LIGHTS = 6`, `MOST_RINGS = 16`, `RING_LIFE = 3`. Sea uses three sine swells and three shore-wave iterations.

**Updates.** `visible` comes from a box test against the view. Sky values update every 0.5 s (`SKY_EVERY`), or every frame during a lightning flash, and lights every 0.2 s (`LIGHTS_EVERY`). Time and wind update per frame on visible meshes only.

**Rebuild.** A JSON key of areas, holes, angle, current, kind, wind following, wave direction, map, beach, sand, edge, depth, bed and quality. A changed key drops and remakes the mesh and its textures.

**`#define FULL` adds:** the third wave size, rings across a fall's pool, step rings, a third bubble size in sea foam, a second speck size in fall foam, and lapping at the bank.

**Data.** The scene's `movingWater` flag must equal `"on"`. Region flags include `waterKind`, `flowTo`, `current`, `waterDepth`, `waveTo` and `seaBeach`. A region whose water moves shows its painted floor as `uBed`.

### Reflections

`createWaterMirror` uses a holder container masked by a `PIXI.Graphics` of the calm water. Inside are flipped sprites of each token's or tile's own texture, tinted, and one light mesh for lamp columns and the moon path, with no samplers.

**Limits:** `MAX_MIRRORS = 12`, `MAX_COLUMNS = 8`, `MAX_TILES = 16`, `BIGGEST_TILE = 12` squares, `LAMP_REACH = 4` squares. The nearest to the view's centre win. Selection runs every 0.25 s, token positions are fed every 50 ms and tiles every 1000 ms.

### Waterfalls

Two meshes per fall, with no baking and no samplers: the body, the region polygon triangulated with `PIXI.utils.earcut`, and mist, a quad past the foot. Strands are noise on a coordinate using `sqrt(a)`, so they speed up as they fall. Only uniforms update. A rainbow needs sun height at least 15 degrees and strength at least 0.3.

*Comment and code differ:* the header says mist is "over everything". It's at `sortLayer` 760, and some layers sit higher.

### The coast

One quad over the shore field's rectangle, plus sprite crabs. `shoreField` computes signed distance to shore on the CPU, held to `FIELD_RANGE = 5` squares and stored as a byte texture with finer steps near the waterline. One sampler, `uField`, and `uWaves[MAX_WAVES]`, with `MAX_WAVES = 4`.

Wave state is stepped on the CPU per frame while in view, after 40 steps at `dt: 0.75` before the first draw. Tide comes from `game.time.worldTime` and the scene id, with `TIDE_HOURS = 12.4`, while swell uses `Math.random` per client. *So the tide should match between screens and individual waves shouldn't. Inferred, not tested.*

### Wakes and step rings

**Wakes.** Two meshes. Rings are one quad with `uRings[MAX_WAKE_RINGS]`, where `MAX_WAKE_RINGS = 32`. Arms are a strip of up to 480 quads (`MAX_QUADS`, three per point) from `MAX_POINTS = 160`, whose buffers are rewritten per frame while trails exist. The angle each side is `asin(1/3)`, about 19.5 degrees. A water shape is baked into a `RenderTexture` at `min(1, 1024 / longest side)`.

*Comment and code differ:* a comment in `main.mjs` says rings open into a V by themselves. The module builds arm strips, and uses rings only when staying put.

**Step ripples.** One mesh, ring-buffered at `MAX_RIPPLES = 24`, `LIFE = 2.2` s, sampling `uFloor`. Buffers update on `add`, and a frame only moves `uTime`.

### Dripping pools

One quad mesh per area with a per-pixel pool shader, one sampler, `uFloor`. `MAX_DROPS = 16`, `MAX_POINTS = 32`, `MAX_STEPS = 6`. The fragment shader runs a point-in-polygon loop over up to 32 corners, 2 rings and a 7-droplet crown per drop, and a 9-droplet splash per step. No view culling was found. A rebuild resets each pool's `uTime`.

### Shader warm-up

`scene-shaders.mjs` lists the water programs for background compile, except drips. *`fullWater` is passed only when quality is exactly `full`, though Light also draws the full shader, so a Light client would compile it at first draw. Inferred, not tested.*
