# Water

Water in Animater is a **region** you draw over the map. You give it a water floor and then decide what kind of water it is.

There are two parts that work independently:

- **Water effects** are always available on water regions: splashes, wakes, reflections, river sounds, fish.
- **Moving water** is the live surface, with waves and a bending map under them. It's **off until you turn it on for a scene**.

## Making a water region

1. Draw a region over the water.
2. In Region configuration → Animater → **Floor and water**, set the floor to **Water**, or name the region for water (river, lake, pond, sea, stream, swamp), which counts as water when the floor is left on auto.
3. With tokens selectable (the Token or Animater controls), **quickly right-click the region** on the map as GM. A hold or drag pans as usual, and a token keeps its own right-click.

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
| **Depth** | Shallow, Medium, Deep or Very deep. Changes the look only. Not on a waterfall. |
| **Moving water** | Lets one region opt out of a scene that has it on. |
| **Water sound**, **Animal sounds** | Turn those off for this region. |
| **Turn reflections off** | Reflections, for this region. |
| **Speed, this step** | Very slow, Slow, Gentle or Swift, where a [[step|Region Steps and Painted Floors]] sets it. |

![Region configuration, Floor and water section](images/region-floor-and-water.png)

*The Floor and water section of Region configuration.*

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
