# Movement effects

Tokens leave traces as they move. They kick up dust, print the ground, ripple water, and burrow in and out of the earth. It's all drawn on each screen and never saved.

## The floor

What a token walks on decides everything else.

**For a scene:** Scene configuration → Animater → **Floor**. **For part of a scene:** Region configuration → Animater → **Animater floor**.

The choices are Stone, Pebbles, Wood, Dirt, Grass, Sand, Snow, Water, Ice, Mud, Glass, Metal, and **None** (no step sounds, no marks).

Left on auto:

- **A scene** is dirt when it has global illumination or its name or background sounds outdoors, otherwise stone.
- **A region** named for water (river, lake, pond, sea, stream, swamp) is water. Otherwise it uses the scene's floor.

A [region step](Region-Steps-and-Painted-Floors) can change what a floor walks as during play.

## What creatures leave behind

- **Dust and scuffs:** dust on dirt, grass, sand and snow, ripples on water, a faint scuff on stone and wood.
- **Footprints:** fade by floor. Each floor has its own lifetime setting, where 0 keeps the natural time (sand 6 seconds, mud 12, snow 20).
- **Carried prints:** a creature that walked through water, mud or snow leaves wet, muddy or snowy prints on the next floor for a few strides.
- **Rain and snow:** in rain every step splashes and dirt turns to mud. In snow every step kicks up a dusting.
- **Fliers:** a soft shadow on the ground, and dust blown out when they take off and land.

## Swimming and burrowing

- **Submerged creatures** fade to a blue silhouette. This changes the artwork only, not Foundry's visibility or detection.
- **Dripping:** a creature climbing out of deep water drips as it walks.
- **Burrowing** leaves a hole where the creature goes under and a wider one where it comes up.
- **Sinking out of sight:** a creature below the floor vanishes for players who don't own it. They still see the ground churn and hear it dig. Its owner and the GM see a faint ghost.

## Idle life

Living creatures breathe and fliers bob. Constructs, undead, objects and creatures that are down stay still. In the cold, breath shows as a faint white cloud.

Scene configuration → **Climate** can force this: From the weather and floor (default), Cold, or Warm. Token configuration → **Animater breath from** sets where the breath leaves a token's art, for one whose head isn't in the middle.

## Stealth

**Movement respects stealth** means players only see and hear what their characters could. An undetected or unnoticed creature moves in silence and leaves no tracks, and a hidden one is heard but leaves nothing to see. It uses PF2e Visioner when active, judged from each player's own tokens, and the creature's conditions otherwise. Tokens the GM hid never give anything away.

**GM perceives movement** sets what the GM gets: everything, or only what the selected token could perceive.

**Sneaking is quiet** covers PF2e's Avoid Notice or a Sneak effect, PF2e Visioner's sneaking, and D&D 5e's Hiding status.

## The token's own movement sounds

Token configuration → Appearance → **Animater movement sounds** offers per-token gait, body and flight overrides, or silent movement. Contact and body volume and pitch, weight and bass volume, and camera tremor strength are independent (1 is the default, 0 off, up to 2). **Play four steps** previews your choices on any floor. It plays only on your device and moves no token. Save Token Configuration to apply them.

![Animater fields on Token configuration, ending in Animater movement sounds](images/token-config-animater.png)

*The Animater fields on Token configuration's Appearance tab, with **Animater movement sounds** collapsed at the bottom.*

## The ruler

Foundry highlights every square a token moves through, which hides what it leaves behind. **Walked path highlight** fades the squares already walked. Set it to *As Foundry draws it* to leave Foundry's highlight alone.

![Animater settings, Floor and world tab, showing Movement effects](images/settings-floor-and-world.png)

*A test world's window: values shown may differ from the defaults.*

## Settings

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
| **Burrow path lifetime (seconds)** | 0 | — | 0 to 3600 | Time until fully faded. 0 keeps natural fading (8 seconds). Applies to existing and new effects. Burrow holes keep their own lifetime. |
| **Hide burrow paths at relative elevation** | -10 | — | -1000 to 0 | Burrowing at or below this elevation relative to the viewed level’s floor leaves no visible path. -10 hides paths 10 scene units below that floor; 0 hides every underground path. Entrance and exit holes still appear when the creature crosses the surface. Existing shallow trails fade normally. |
| **Burrow holes** | On | — | — | A burrowing creature leaves a hole where it goes under and a wider one where it comes up, with earth thrown out, lingering about 20 seconds. |
| **Burrowed creatures sink out of sight** | On | — | — | A creature below the floor sinks into its hole and vanishes for players who don't own it (they still see the ground churn and hear it dig); its owner and the GM see a faint ghost. It rises back out where it surfaces. |
| **Movement respects stealth** | On | — | — | Players only see and hear what their characters could: an undetected or unnoticed creature moves in silence and leaves no tracks, and a hidden one is heard but leaves nothing to see (PF2e Visioner, judged from each player's own tokens, else the creature's conditions). Off: everyone sees and hears every movement drawn on their screen. Tokens the GM hid never give anything away either way. |
| **GM perceives movement** | — | As my selected token | Everything / As my selected token | As my selected token: with a token selected, you see and hear only what it could, as its player would (a creature PF2e Visioner says it has not detected leaves no tracks and makes no sound); with none selected, everything. Everything: you always see and hear every creature move (except tokens hidden in Foundry). *(GMs only.)* |
| **Sneaking is quiet** | On | — | — | A creature moving stealthily steps softer, slower and duller, and only a Huge or bigger one still thuds: PF2e's Avoid Notice exploration activity or a Sneak effect, PF2e Visioner's sneaking, D&D 5e's Hiding status. |
| **How much a step kicks up** | 1 | — | 0 to 1.5 | The chips, dust, splinters, blades and spray thrown up at each step, on every floor, against the usual: lower for less (fainter too), 0 for none. Footprints and trampled grass stay. |
| **Feet carry mud, water and snow** | On | — | — | A creature that walked through water, mud or snow leaves wet, muddy or snowy prints in its own tracks on the next floor for a few strides, fainter each stride. Creatures that slither, ooze or leave no prints carry nothing. |
| **Weather on the ground** | On | — | — | When it rains on the scene (Foundry's scene weather or FXMaster), every step splashes, dirt turns to mud (its sound and prints), stone, wood, grass and sand get puddles under each step, and prints on sand, dirt and mud look wet; when it snows, every step kicks up a light dusting. Never under a region that suppresses weather. |
| **Walked path highlight** | — | Faded | Faded / Hidden / As Foundry draws it | Foundry highlights every square a token moves through, which hides the dust, prints and splashes it leaves. Faded: the squares already walked show at a quarter strength (the way ahead stays as it is). Hidden: walked squares are not highlighted. As Foundry draws it: unchanged. |
| **Dust when fliers take off and land** | On | — | — | A creature that starts or stops flying blows the floor out to both sides: dust off dirt, grit off stone, spray off water, a flurry off snow, and a ring pressed flat as it lands. |
| **Creatures drip out of the water** | On | — | — | A creature that climbs out of deep water drips as it walks for a few seconds, fewer drops as it dries; one that waded through water (a water floor or region) drips more lightly, for less time. Its wet footprints are the floor’s own. |
| **Idle life** | On | On | — | Creatures on screen idle subtly: living creatures breathe and fliers bob in the air. Constructs, undead, objects and creatures that are down or defeated stay still, and any condition's movement takes over. Drawn on each screen at Balanced quality or better. |
| **Idle life strength** | — | 1 | 0.5 to 2 | How much creatures breathe and fliers bob on this screen: 1 is a visible but calm breath, 2 twice as much, 0.5 half. |
| **Idle breathing** | On | On | — | Living creatures on screen breathe, a slow rise and fall. Off: they stand still (fliers can still hover). |
| **Fliers hover** | On | On | — | Flying creatures bob gently in the air, so they stand out from those on the ground. Off: they hold still (others can still breathe). |
| **Breath shows in the cold** | On | — | — | In the cold (snow falling, a snow or ice floor underfoot, or a scene flagged cold), breathing creatures on screen puff a faint white cloud with each breath out. Constructs and undead do not. Drawn on each screen at Balanced quality or better, and not where idle life is off on that screen. |

## See also

[[Sounds and Voices]] · [[Blood and Aftermath]] · [[Water]] · [[Scene and Region Options]]
