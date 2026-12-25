# Movement effects

Tokens leave traces as they move. They kick up dust, print the ground, ripple water, and burrow in and out of the earth. It's all drawn on each screen and never saved.

## The floor

What a token walks on decides everything else.

**For a scene:** Scene configuration → Animater → **Floor**. **For part of a scene:** the region's panel → **Ground** → **Floor**. A region marked Water or Lava there walks as that.

The choices are Stone, Pebbles, Wood, Dirt, Grass, Sand, Snow, Water, Ice, Mud, Glass, Metal, and **None** (no step sounds, no marks).

Left on auto:

- **A scene** is dirt when it has global illumination or its name or background sounds outdoors, otherwise stone.
- **A region** named for water (river, lake, pond, sea, stream, swamp) is water. Otherwise it uses the scene's floor.

A [region step](Region-Steps-and-Painted-Floors) can change what a floor walks as during play.

**Stacked floors.** *Changed in 4.22.0.* Where floor regions overlap at different heights, such as a stone bridge over a river, footsteps and movement effects take the floor nearest under the creature's feet, whatever order the regions were made in. A deck ticked **Over water** still carries tokens left at the water's height below it, but only up to one square higher.

## What creatures leave behind

- **Dust and scuffs:** dust on dirt, grass, sand and snow, ripples on water, a faint scuff on stone and wood.
- **Footprints:** fade by floor. Each floor has its own lifetime setting, where 0 keeps the natural time (sand 6 seconds, mud 12, snow 20).
- **What the prints look like.** *New in 3.6.0.* Each kind of creature has its own print, drawn after real tracks: long-toed talons, heavy clawed dragon feet, slender lizard feet, dog and cat paws, round and cloven hooves, soled boots and more. Cats and cloven-hoofed animals are recognised by name. Each step turns, lands and presses in a little differently, left and right feet are mirrored, and every player sees the same tracks. Prints in sand are pressed in as they are in snow and mud.
- **Big creatures and tails.** *Changed in 3.5.1, 3.6.0 and 3.7.0.* A large creature such as a dragon leaves one clear print at a time, left then right, spaced for its size. On snow, mud and sand a tail drags a smooth line as broad as the creature is big, and slithering and oozing creatures leave trails rather than prints.
- **Carried prints:** a creature that walked through water, mud or snow leaves wet, muddy or snowy prints on the next floor for a few strides.
- **Rain and snow:** in rain every step splashes and dirt turns to mud. In snow every step kicks up a dusting.
- **Fliers:** a soft shadow on the ground, and dust blown out when they take off and land.
- **Floor cover:** *new in 4.20.0.* On scenes and regions that ask for it, small painted pieces lie over the map's own floor. Grass and flowers lean away from whoever walks through and swing back; leaves and pebbles slide aside and stay moved. Turn it on in Scene configuration → Animater → **Floor cover** (off by default), or for one region in its panel → **Look**. **Floor cover** in Animater's settings switches it for everyone or for your screen.

## Swimming and burrowing

- **Submerged creatures** fade to a blue silhouette. This changes the artwork only, not Foundry's visibility or detection.
- **No shadow from below.** *New in 3.8.11.* A creature swimming under the surface, or burrowing, no longer casts a ground shadow as if it stood on top.
- **Diving and surfacing** each play a splash as the creature crosses the surface. *New in 3.8.11.*
- **Swimmers walk out of the water.** *New in 3.8.11. Read from the code, not tested live.* A creature set to Swim whose move leaves the water, onto land, a bridge or ice, swims to the edge and walks from there, and one under the surface comes up at the edge first. A move made some other way that ends off the water switches it to walking once it stops. Turn this off with **Swimmers walk out of the water** (GM, on by default): the creature's movement action and elevation then stay as you leave them.
- **Dripping:** a creature climbing out of deep water drips as it walks.
- **Burrowing** leaves a hole where the creature goes under and a wider one where it comes up. *Changed in 4.2.1:* the holes are painted in the map's own style, a ragged inked opening whose inner wall is shaded into the dark, with dug earth heaped round it.
- **Holes that stay.** *Read from the code, not tested live.* With **Burrow holes stay until cleared** on (the default), each hole is kept with the scene, on every screen and after a reload, on the level it was dug on, until the GM takes them away with **Tidy up → Clear rubble** in the Animater controls. Off, each fades after about 20 seconds. The active GM's screen saves them.
- **Sinking out of sight:** a creature below the floor vanishes for players who don't own it. They still see the ground churn and hear it dig. Its owner and the GM see a faint ghost.

**On thin ice.** *New in 4.4.0.* A creature too heavy for a water region set to thin ice cracks it as it moves, and goes through where it was already cracked. Inside the hole the floor counts as water, so movement and footsteps treat it as water, and the token is drawn sunk when **Submerged token appearance** is on. Flying, burrowing, swimming and teleporting leave the ice alone. See [[Water]].

**Riding.** *New in 4.4.0.* Tokens loaded on a wagon, cart, boat, sled or mount keep their seats as it moves. *Changed in 4.25.3:* they travel with it the whole way, and make no footsteps or tracks of their own. A sled's runners and its team's paws mark snow, mud and sand, and a boat on water drives the same ripples as the ducks. See [[Carriers]].

## Raised ground

*New in 4.2.0 and 4.2.1. Read from the code, not tested live.*

Map painting's Heights tab raises parts of the map, with cliffs, hills and crossings: ramps, ladders, ropes and bridges. How they're painted is on [[Map Painting]]. For moving tokens:

- **A walker takes the ground's height.** A token standing on the ground, or below it, takes the height of the ground it arrives on, worked out in small steps along its path, so it climbs a ramp, ladder or rope and walks up a hill as it goes. A token already above the ground, such as a flier, keeps its own elevation.
- **Cliffs.** With cliff walls set to **Block**, nothing walks up a cliff or onto its rock face. They stop movement, not sight. Wildlife on foot keeps off cliffs and their faces too.
- **Bridges.** A bridge counts only for a token already about at its height, so a token can walk onto it from either landing, and one walking underneath stays on the ground below it. A token on a crossing keeps to it where crossings overlap, so a ladder under a bridge doesn't take over someone walking down the bridge.
- **Shadows.** A token on a bridge deck or a raised top casts its shadow on that, not on the ground below. Since 4.2.1, a bridge's rope rails shadow its deck, and wall and roof shadows no longer fall on higher ground.
- **Ladders and ropes** reach from the rim to the foot of the face, with a rung every foot.

## Idle life

Living creatures breathe, fliers bob in the air, and creatures set to swim ride a gentle swell (new in 3.7.0). *Changed in 3.7.4:* only a creature set to swim bobs; one standing or wading in water holds still. **Fliers hover and swimmers bob** switches both. Constructs, undead, objects and creatures that are down stay still. In the cold, breath shows as a faint white cloud.

Scene configuration → **Climate** can force this: From the weather and floor (default), Cold, or Warm. Token configuration → **Animater breath from** sets where the breath leaves a token's art, for one whose head isn't in the middle.

## Stealth

**Movement respects stealth** means players only see and hear what their characters could. An undetected or unnoticed creature moves in silence and leaves no tracks, and a hidden one is heard but leaves no tracks. It uses PF2e Visioner when active, judged from each player's own tokens, and the creature's conditions otherwise. Tokens the GM hid never give anything away.

**GM perceives movement** sets what the GM gets: everything, or only what the selected token could perceive.

**Sneaking is quiet** covers PF2e's Avoid Notice or a Sneak effect, PF2e Visioner's sneaking, and D&D 5e's Hiding status.

**Heard footsteps.** *New in 4.13.0. Read from the 4.26.0 code, not tested live.* A creature a player hears but cannot see (hidden or invisible; with PF2e Visioner, also one heard through a wall) has each footstep marked on the floor in a few struck ink strokes, where the foot fell. The mark is wider for a bigger creature and small and faint for one that sneaks, and it is only made within the **Footstep hearing range**, fainter the further off it is. Each mark lasts a little over a second.

*Changed in 4.19.3:* the marks follow the same rule as hearing. A wall that blocks sound stops them, an open door lets them through, and a closed one stops them again. A wall that blocks only sight doesn't stop them.

An undetected or unnoticed creature is never marked. A GM sees the marks when perceiving as a selected token. **Heard footsteps land** chooses between **Exact square** (the default) and **Vague**, which puts each mark up to a square and a half off so a patrol can't be followed square by square. Each player can turn the marks off on their own screen. Turning your footsteps down doesn't hide them.

## Huge creatures

*New in 4.13.0. From the module's own description, not tested live.*

A Huge or bigger creature moves the world around it:

- **On the wing** it drags a gust of wind behind it: the trees it passes bend, flames and torches lean, cloth snaps. This is **Gusts of wind**: a gust at one place that leaves the rest of the map as it was, and doesn't come in under a roof. Trees, flames and cloth each still need their own switch on. Drawn at Balanced quality or better.
- **Animals bolt** from it, ahead of one on the wing and at each heavy footfall of one that walks (**Huge creatures scare animals**). Only on screens that see or hear the creature.
- **Its weight rings the water** (**Giant footfalls ring the water**): one big ripple spreads through a pond from its middle to its banks a moment after the step, fainter the further off the creature is, up to eight squares for a Huge one and twelve for a Gargantuan. A river, a lake or the sea ripples from where the blow reaches it. Water regions only, not rain puddles.

A creature that sneaks does neither of the last two. For a great shadow crossing the map, see **Something flies over** in [[Moments]].

## The token's own movement sounds

Token configuration → Appearance → **Animater movement sounds** offers per-token gait, body and flight overrides, or silent movement. Contact and body volume and pitch, weight and bass volume, and camera tremor strength are independent (1 is the default, 0 off, up to 2). **Play four steps** previews your choices on any floor. It plays only on your device and moves no token. Save Token Configuration to apply them.

![Animater fields on Token configuration, ending in Animater movement sounds](images/token-config-animater.png)

*The Animater fields on Token configuration's Appearance tab, with **Animater movement sounds** collapsed at the bottom.*

## The ruler

Foundry highlights every square a token moves through, which hides what it leaves behind. **Walked path highlight** fades the squares already walked. Set it to *As Foundry draws it* to leave Foundry's highlight alone.

## Settings

*Changed in 4.16.0.* Most of these are in Animater settings → **Ground & tracks**. Under **Movement effects** they fold into four groups: Dust and splashes, Footprints, Swimming, and Burrowing. The rest are elsewhere:

- **Idle life** and its rows, **Breath shows in the cold** and **Giant footfalls ring the water** are in **Motion**.
- **Gusts of wind** is in **Weather & seasons**.
- **Huge creatures scare animals** is in **Life**.

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Movement effects** | On | On | — | Moving tokens kick up dust on dirt, grass, sand and snow, ripple water and faintly scuff stone and wood; fliers cast a soft shadow on the ground. Set each scene's floor in its configuration. Footprint lifetimes below are separate for each ground (0 = natural fading). Drawn on each screen and never saved. |
| **Sand footprint lifetime (seconds)** | 0 | — | 0 to 3600 | Total time until footprints, creature grooves and flattened grass left on sand fully fade, including carried wet/muddy/snowy prints on that ground. 0 keeps their natural lifetime (sand 6 seconds, mud 12, snow 20). Applies to existing and new tracks on every screen. Does not create tracks where none would normally appear. Dust, blood, water ripples and burrow holes keep their own timing; track limits still remove the oldest marks when full. |
| **Mud footprint lifetime (seconds)** | 0 | — | 0 to 3600 | Total time until footprints, creature grooves and flattened grass left on mud fully fade, including carried wet/muddy/snowy prints on that ground. 0 keeps their natural lifetime (sand 6 seconds, mud 12, snow 20). Applies to existing and new tracks on every screen. Does not create tracks where none would normally appear. Dust, blood, water ripples and burrow holes keep their own timing; track limits still remove the oldest marks when full. |
| **Snow footprint lifetime (seconds)** | 0 | — | 0 to 3600 | Total time until footprints, creature grooves and flattened grass left on snow fully fade, including carried wet/muddy/snowy prints on that ground. 0 keeps their natural lifetime (sand 6 seconds, mud 12, snow 20). Applies to existing and new tracks on every screen. Does not create tracks where none would normally appear. Dust, blood, water ripples and burrow holes keep their own timing; track limits still remove the oldest marks when full. |
| **Dirt footprint lifetime (seconds)** | 0 | — | 0 to 3600 | Total time until footprints, creature grooves and flattened grass left on dirt fully fade, including carried wet/muddy/snowy prints on that ground. 0 keeps their natural lifetime (sand 6 seconds, mud 12, snow 20). Applies to existing and new tracks on every screen. Does not create tracks where none would normally appear. Dust, blood, water ripples and burrow holes keep their own timing; track limits still remove the oldest marks when full. |
| **Grass footprint lifetime (seconds)** | 0 | — | 0 to 3600 | Total time until footprints, creature grooves and flattened grass left on grass fully fade, including carried wet/muddy/snowy prints on that ground. 0 keeps their natural lifetime (sand 6 seconds, mud 12, snow 20). Applies to existing and new tracks on every screen. Does not create tracks where none would normally appear. Dust, blood, water ripples and burrow holes keep their own timing; track limits still remove the oldest marks when full. |
| **Stone footprint lifetime (seconds)** | 0 | — | 0 to 3600 | Total time until footprints, creature grooves and flattened grass left on stone fully fade, including carried wet/muddy/snowy prints on that ground. 0 keeps their natural lifetime (sand 6 seconds, mud 12, snow 20). Applies to existing and new tracks on every screen. Does not create tracks where none would normally appear. Dust, blood, water ripples and burrow holes keep their own timing; track limits still remove the oldest marks when full. |
| **Wood footprint lifetime (seconds)** | 0 | — | 0 to 3600 | Total time until footprints, creature grooves and flattened grass left on wood fully fade, including carried wet/muddy/snowy prints on that ground. 0 keeps their natural lifetime (sand 6 seconds, mud 12, snow 20). Applies to existing and new tracks on every screen. Does not create tracks where none would normally appear. Dust, blood, water ripples and burrow holes keep their own timing; track limits still remove the oldest marks when full. |
| **Water footprint lifetime (seconds)** | 0 | — | 0 to 3600 | Total time until footprints, creature grooves and flattened grass left on water fully fade, including carried wet/muddy/snowy prints on that ground. 0 keeps their natural lifetime (sand 6 seconds, mud 12, snow 20). Applies to existing and new tracks on every screen. Does not create tracks where none would normally appear. Dust, blood, water ripples and burrow holes keep their own timing; track limits still remove the oldest marks when full. |
| **Ice footprint lifetime (seconds)** | 0 | — | 0 to 3600 | Total time until footprints, creature grooves and flattened grass left on ice fully fade, including carried wet/muddy/snowy prints on that ground. 0 keeps their natural lifetime (sand 6 seconds, mud 12, snow 20). Applies to existing and new tracks on every screen. Does not create tracks where none would normally appear. Dust, blood, water ripples and burrow holes keep their own timing; track limits still remove the oldest marks when full. |
| **Swimming wake lifetime (seconds)** | 0 | — | 0 to 3600 | Time until fully faded. 0 keeps natural fading (1.6 seconds). Applies to existing and new effects. Burrow holes keep their own lifetime. |
| **Underwater bubble lifetime (seconds)** | 0 | — | 0 to 3600 | Time until fully faded. 0 keeps natural fading (1.8 seconds). Applies to existing and new effects. Burrow holes keep their own lifetime. |
| **Submerged token appearance** | On | — | — | Below the water surface, visible swimmers fade to a blue, translucent silhouette. Surfacing restores their original appearance. This changes artwork only, not Foundry visibility or detection. |
| **Submerged token opacity** | 0.35 | — | 0.1 to 1 | How clearly a submerged creature’s artwork is drawn (0.35 = 35%). Applies equally to GM and player artwork, while Foundry still decides who can see the creature. |
| **Swimmers walk out of the water** | On | — | — | A creature set to swim that ends its move off the water (on land, a bridge or ice) walks again, and one still under the surface comes up first. Off: its movement action and elevation stay as you leave them. |
| **Burrow path lifetime (seconds)** | 0 | — | 0 to 3600 | Time until fully faded. 0 keeps natural fading (8 seconds). Applies to existing and new effects. Burrow holes keep their own lifetime. |
| **Hide burrow paths at relative elevation** | -10 | — | -1000 to 0 | Burrowing at or below this elevation relative to the viewed level’s floor leaves no visible path. -10 hides paths 10 scene units below that floor; 0 hides every underground path. Entrance and exit holes still appear when the creature crosses the surface. Existing shallow trails fade normally. |
| **Burrow holes** | On | — | — | A burrowing creature leaves a hole where it goes under and a wider one where it comes up, with earth thrown out. |
| **Burrow holes stay until cleared** | On | — | — | On: burrow holes stay with the scene, on every screen and after a reload, until the GM takes them away with the Clear rubble button in the Animater controls. Off: each fades after about 20 seconds. |
| **Burrowed creatures sink out of sight** | On | — | — | A creature below the floor sinks into its hole and vanishes for players who don't own it (they still see the ground churn and hear it dig); its owner and the GM see a faint ghost. It rises back out where it surfaces. |
| **Movement respects stealth** | On | — | — | Players only see and hear what their characters could: an undetected or unnoticed creature moves in silence and leaves no tracks, and a hidden one is heard but leaves no tracks (its steps are marked where they are heard, with Heard footsteps on; PF2e Visioner, judged from each player's own tokens, else the creature's conditions). Off: everyone sees and hears every movement drawn on their screen. Tokens the GM hid never give anything away either way. |
| **GM perceives movement** | — | As my selected token | Everything / As my selected token | As my selected token: with a token selected, you see and hear only what it could, as its player would (a creature PF2e Visioner says it has not detected leaves no tracks and makes no sound); with none selected, everything. Everything: you always see and hear every creature move (except tokens hidden in Foundry). *(GMs only.)* |
| **Sneaking is quiet** | On | — | — | A creature moving stealthily steps softer, slower and duller, and only a Huge or bigger one still thuds: PF2e's Avoid Notice exploration activity or a Sneak effect, PF2e Visioner's sneaking, D&D 5e's Hiding status. |
| **Heard footsteps** | On | On | — | *New in 4.13.0.* A creature a player hears but cannot see (hidden or invisible; with PF2e Visioner, also one heard through a wall) has each footstep marked on the floor with a few struck ink strokes: wider for a bigger creature, small and faint for one that sneaks, only within the footstep hearing range and never through a wall that blocks sound (an open door lets it through). An undetected or unnoticed creature is never marked. A GM sees them when perceiving as a selected token. |
| **Heard footsteps land** | Exact square | — | Exact square / Vague | *New in 4.13.0.* Exact square: the mark is struck where the foot fell, as a hidden creature's square is known. Vague: it lands up to a square and a half off, so a patrol cannot be followed square by square. |
| **Gusts of wind** | On | On | — | *New in 4.13.0.* A gust at one place on the map (the air a Huge creature's wings push, or a flyover) bends the trees, leans the flames and torches and snaps the cloth near it, and leaves the rest of the map as it was. It does not come in under a roof. Each of those still needs its own switch on. Drawn at Balanced quality or better. |
| **Huge creatures scare animals** | On | — | — | *New in 4.13.0.* The animals on the map bolt from a Huge or bigger creature: ahead of one on the wing as it comes, and at each heavy footfall of one that walks (not when it sneaks). Only on screens that see or hear the creature. |
| **Giant footfalls ring the water** | On | — | — | *New in 4.13.0.* A Huge or bigger creature's weight shakes the water near where it treads, even from some way off: one big ripple spreads through a pond from its middle to its banks, a moment after the step, fainter the further off the creature is (up to eight squares for a Huge one, twelve for a Gargantuan). A river, a lake or the sea ripples from where the blow reaches it. Not when it sneaks. A flyover that lands shakes it too. Water regions only, not rain puddles. |
| **How much a step kicks up** | 1 | — | 0 to 1.5 | The chips, dust, splinters, blades and spray thrown up at each step, on every floor, against the usual: lower for less (fainter too), 0 for none. Footprints and trampled grass stay. |
| **Feet carry mud, water and snow** | On | — | — | A creature that walked through water, mud or snow leaves wet, muddy or snowy prints in its own tracks on the next floor for a few strides, fainter each stride. Creatures that slither, ooze or leave no prints carry nothing. |
| **Weather on the ground** | On | — | — | When it rains on the scene (Foundry's scene weather), every step splashes, dirt turns to mud (its sound and prints), stone, wood, grass and sand get puddles under each step, and prints on sand, dirt and mud look wet; when it snows, every step kicks up a light dusting. Never under a region that suppresses weather. |
| **Walked path highlight** | — | Faded | Faded / Hidden / As Foundry draws it | Foundry highlights every square a token moves through, which hides the dust, prints and splashes it leaves. Faded: the squares already walked show at a quarter strength (the way ahead stays as it is). Hidden: walked squares are not highlighted. As Foundry draws it: unchanged. |
| **Dust when fliers take off and land** | On | — | — | A creature that starts or stops flying blows the floor out to both sides: dust off dirt, grit off stone, spray off water, a flurry off snow, and a ring pressed flat as it lands. |
| **Creatures drip out of the water** | On | — | — | A creature that climbs out of deep water drips as it walks for a few seconds, fewer drops as it dries; one that waded through water (a water floor or region) drips more lightly, for less time. Its wet footprints are the floor’s own. |
| **Idle life** | On | On | — | Creatures on screen idle subtly: living creatures breathe and fliers bob in the air. Constructs, undead, objects and creatures that are down or defeated stay still, and any condition's movement takes over. Drawn on each screen at Balanced quality or better. |
| **Idle life strength** | — | 1 | 0.5 to 2 | How much creatures breathe and fliers bob on this screen: 1 is a visible but calm breath, 2 twice as much, 0.5 half. |
| **Idle breathing** | On | On | — | Living creatures on screen breathe, a slow rise and fall. Off: they stand still (fliers can still hover). |
| **Fliers hover and swimmers bob** | On | On | — | Flying creatures bob gently in the air, so they stand out from those on the ground, and creatures set to swim ride a gentle swell. Off: they hold still (others can still breathe). |
| **Breath shows in the cold** | On | — | — | In the cold (snow falling, a snow or ice floor underfoot, or a scene flagged cold), breathing creatures on screen puff a faint white cloud with each breath out. Constructs and undead do not. Drawn on each screen at Balanced quality or better, and not where idle life is off on that screen. |

## See also

[[Sounds and Voices]] · [[Blood and Aftermath]] · [[Water]] · [[Map Painting]] · [[Carriers]] · [[Scene and Region Options]]

## Technical details

*For developers and the curious. Read from the 3.2.2 code, with 3.3.0's changes added, and not run or measured.*

**Source:** `scripts/engines/motion/` `movement-feel-render.mjs`, `kick-art.mjs`, `ground-trails.mjs`, `idle-life.mjs`, `breath-vapor.mjs`, `burrow-sink.mjs` and `underwater-appearance.mjs`. Budgets are in `scripts/main.mjs`.

### Quality

Movement doesn't turn off at Low the way most world effects do.

| Level | Particle density | Particles | Prints |
|---|---|---|---|
| Full, Light, Balanced | 1 | 120 | 80 |
| Low | 0.5 | 60 | 40 |
| Off | 0 | | |

Idle life and breath need rank at least 2.

### The particle layer

The file's own description: "Each particle is drawn once at a fixed size and then only moved, scaled, turned and faded."

| Kind | How it's drawn |
|---|---|
| Kicked-up bits | Sprite of a `kick-art.mjs` picture, with an optional soft shadow sprite |
| Breath | Sprite of a 64 px noise puff |
| Pressed prints, wet stains | Sprite of a cached 64 px relief or stain |
| Smoke | Sprite of a 100 px soft disc |
| Others | `PIXI.Graphics`, one shape in a 100 px box |

**Pressed prints.** Used for snow and mud. A print shape is rendered to a `RenderTexture`, read back with `extract.pixels`, blurred on the CPU and lit from the upper left. Results are cached per gait, floor and one of 16 directions.

**Layers.** `feelRoot` on `sortLayer` 650, and the over-token pass at 750. Tokens sort at 700.

**Budget.** New non-print particles are dropped at the cap, and the oldest print is evicted at the print cap. Nothing is saved: it's derived from token movement on each client.

*The code's own claims, not measured here:* sprite smoke lets "hundreds of puffs batch into a single draw", where a vector shape per puff "cost over a millisecond a frame at a busy table".

### Shadows

- **Round:** 14 stacked ellipses.
- **In a creature's shape:** a soft black silhouette, 128 px base, from `flier-silhouette.mjs`. Video art uses its live frames with a `BlurFilter`.
- **Sun shadows** share a container masked by the sunlit floor texture from the wall shadow engine.
- **Lamp shadows** are masked by a polygon, redrawn only when it changes.

See [[Sun Moon and Shadows]].

### Kick art

`kick-art.mjs` paints canvas pictures on first request and holds them in a module-level `Map`: 19 families at 48, 64 or 96 px.

### Trails

`ground-trails.mjs` is pure logic, seeded by token id and stride so it's the same on every screen. Carried prints last water 6 strides, mud 8, snow 4, blood 8. Its header mentions blood drips, but `main.mjs` passes `blood: () => false`, because blood now has its own layer.

### Idle life

No draw of its own. It keeps records in `ConditionBody`, as its two lowest-priority kinds, so any condition's movement takes over. `IDLE_CAP = 40`, nearest the view's middle. Sync is debounced by 150 ms.

*Comment and code differ:* the header says "a ~1% scale pulse". `idle-breathe` applies up to 2.5% on Y at strength 1.

### Breath

A controller over a second particle layer, on `vaporRoot` at `sortLayer` 900. `VAPOR_CAP = 20` tokens, with 1 to 5 puffs a breath by size, timed from each token's breath period.

### Burrowing and swimming

Neither is a draw pass. Both multiply alpha and scale into the token's own mesh without stacking, and read settings only, with no quality check found.

- **Burrow:** non-owners shrink to `SUNK_SCALE = 0.55`, fade out, and the token is then hidden on that client. Owner and GM see `GHOST_ALPHA = 0.3`. Depth runs over 350 ms.
- **Underwater:** alpha from `underwaterOpacity`, clamped to at least 0.1, over 450 ms. The tint multiplies red by up to `1 - 0.42` and green by `1 - 0.2`.

Both are worked out on each client and aren't saved.

**Since 3.8.11:** the ground shadow is skipped while a token is below the floor or submerged (`movement-feel.mjs`). Going under and coming up play `dive` and `surface` splash sounds. **Swimmers walk out of the water** wraps the token document's `_preUpdate` so a swim move that leaves the water is rewritten to swim to the edge and walk on; an `updateToken` hook switches a plain position update that ends off the water, run only by the user who made it. *Read from the code, not tested.*

**Kept burrow holes.** With `burrowHolesStay` on, `keepBurrowHole` in `main.mjs` takes over a hole from `movementFeel`: it's drawn from a list rather than left to fade, and the active GM saves it to the scene flag `burrowHoles` (500 ms debounce, up to `BURROW_HOLES_MOST`), with the level it was dug on. Clearing the flag clears every screen's list.

### Raised ground (4.2.0)

`scripts/engines/regions/heights.mjs`, pure. A raised part is a region with `flags.animater.height`, a crossing one with `flags.animater.ramp` and a `kind` of `ramp`, `ladder`, `rope` or `bridge`. `heightField` gives `groundAt`, `rampAt` and `heightAt`; a bridge counts only within `BRIDGE_REACH = 2.5` units of the walker's height, and `stay` keeps a walker on the crossing it's on. `walkerPath` steps every 10 px between waypoints (up to 400 steps) and rounds to half units; a token more than 0.5 above the ground there is left alone.

### Ripples

Step and wake ripples are on the [[Water]] page.
