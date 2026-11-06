# Wildlife and town life

Animals live on your scenes, react to your creatures, and go quiet when they should. **Both are off on every scene until you turn them on for that scene**, because not every map wants them. Everything is drawn on each screen and never saved.

## Outdoor life

**Turn it on:** Scene configuration → Animater → **Outdoor life** → On. The world settings below must also be on, as they are by default.

| Who | Where and when | What they do |
|---|---|---|
| Hawk, crows, songbirds, rabbits | Open ground by day | The hawk circles and stoops on rabbits. Songbirds peck and burst into the air. Rabbits bolt from anyone near. |
| Deer, foxes | Open ground by day | Deer graze and bound away. A fox stalks the rabbits. |
| Butterflies, dragonflies | By day | Fly by. |
| Fish | In water | Drift and dart away. Can leave and return where water reaches the map's edge. |
| Ducks, heron, frogs on lily pads | Fresh water | Ducks paddle and clatter up, a heron stands in the shallows, frogs croak and leap in. |
| **Gulls** | **Only over water marked as sea** | Glide, hang on the wind and dive for fish. Never on rivers or ponds, however wide. |
| Crabs | The shore of water with **This is the sea** ticked | Walk along the shore. Comes with **The coast** setting. |
| Fireflies, owl, bats | At night | Fireflies blink, an owl glides over, bats hunt round the lamps. |

They live only out of doors, on grass, dirt, sand, mud or snow, and in water.

They react to the world:

- They run from noise and from your creatures.
- Rabbits, songbirds, deer and foxes bolt when heavy rain or snow comes on.
- They stay off ground a [region step](Region-Steps-and-Painted-Floors) has made dangerous or foul.
- Water birds and fish leave water that freezes, and come back when it thaws.
- Nothing lives on rapids or waterfalls.

**Sounds:** **Wildlife sounds** plays their calls, a few at a time and only near enough to hear. **Dawn chorus and night shift** has birds sing at first light and go quiet at sunset, then crickets after a hush. Scene configuration → **Night sounds** → Off leaves one map's nights quiet.

### How many, and how big

Scene configuration → Animater → **Creatures** has a row for each kind, with two choices:

- **How many:** None, Few (half the usual), Usual number, More (twice), Many (three times)
- **How big:** Small, Usual size, Big, Huge

The rows are Rabbits, Birds, Fish, Water birds, Frogs, Deer, Foxes, Insects and Owls, plus Rats, Bats, Moths and Crawlers for underground. Bats round lamps out of doors go by **Bats**.

### Keeping them out of one place

Draw a region over it and use Region configuration → Animater → **Keep out**. Tick any of Rats, Bats, Moths, Crawlers, Eyes, Rabbits, Songbirds, Fish, Water birds, Frogs, Deer, Foxes, Insects or Town animals. One already inside runs out.

A wall can also tick **Wildlife passes through**, for a thicket animals can cross but characters can't. A region's right-click menu has **Animal sounds** to silence those inside it.

![Region configuration with the Keep out ticks](images/region-keep-out-and-steps.png)

*The Keep out ticks in Region configuration. The animals themselves aren't pictured.*

## The Animals panel

*New in 3.2.3, which isn't released yet. Adding and removing were tested on PF2e with in-memory values. Clicking the map to place an animal hasn't been tested live, because that saves to the scene.*

**Where:** the **Animals** button in the Animater controls, right after Weather, GM only.

**It isn't a separate set of values.** The panel edits the same scene settings as Scene configuration → Animater → **Creatures** and **Outdoor life**, so changing either place changes both. Changes save to the scene as you click.

| Control | What it does |
|---|---|
| **Outdoor life on this scene** | Off or On, with a count of how many are about on your screen. |
| **Quiet**, **Usual**, **Lively** | Sets every outdoor kind at once: Few, Usual or Many. That's the open ground and water groups. **Dark places** are left alone, and sizes aren't changed. |
| **Reshuffle** | Scatters the animals afresh, on your own screen only. Each screen scatters its own. |
| **Open ground**, **Water**, **Dark places** | A row per kind. How many: None, Few, Usual, More or Many. How big: S, M, L or XL. |

### Placing animals by hand

Under **Place by hand**, pick a **Rabbit**, **Bird**, **Deer** or **Fox**, then click the map as many times as you like. Escape or a right click stops. A click outside the scene does nothing.

- **Saved with the scene:** up to 40. Past that, the oldest goes.
- **Same start, different paths:** each one starts at that spot on every screen, then wanders separately on each screen, because each screen simulates its own animals.
- **Taking one away:** the **−** button removes the last one of that kind. The number beside it shows how many there are.
- **Only with Outdoor life on:** with it off for the scene, or **Birds, rabbits and fish** off, they don't show, though the list stays saved.

To keep animals out of an area, use the region's **Keep out**, as below.

## Town life

**Turn it on:** Scene configuration → Animater → **Town life**.

| Choice | What you get |
|---|---|
| **Off** | Default. |
| **Quiet** | A village or back street: pigeons and chickens by day, and a cat on the walls. |
| **Busy** | A market town: the same, plus a stray dog day and night. A big map has several flocks. |

They run from noise and from your creatures. Nothing shows in a scene marked underground or with cave or hall acoustics, because town life needs open ground.

## Old tracks

Prints that stay and age by the game's clock, so someone can read who passed and how long ago. Mud and dirt keep them longest, stone hardly at all.

**Turn it on:** Scene configuration → Animater → **Old tracks**.

| Choice | Who sees them |
|---|---|
| **Off** | Keeps none. Default. |
| **The GM sees them** | For you to describe, or to switch on for everyone when a character finds the trail. |
| **Everyone sees them** | Everyone, except tracks of creatures that were hidden or sneaking, which only the GM sees. |

The field beside it sets how many game hours they last, and **Clear** wipes this scene's tracks at once.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Birds, rabbits and fish** | On | On | — | Only in scenes with Outdoor life on (Scene configuration → Animater). On open ground by day, a hawk circles overhead and now and then stoops on a rabbit, crows pass, songbirds peck about and burst into the air, and rabbits sit, hop and bolt from anyone who comes near; fish drift in the water and dart away; ducks paddle and clatter up, a heron stands in the shallows, gulls wheel over the sea, frogs on lily pads croak and leap in, deer graze and bound away, a fox stalks the rabbits, and butterflies and dragonflies fly by day. At night, fireflies blink, an owl glides over and bats hunt round the lamps. Only out of doors, on grass, dirt, sand, mud or snow, and in water. Each scene sets how many (Scene configuration → Animater → Creatures), and regions can keep them out. Drawn at Balanced quality or better. |
| **Wildlife sounds** | On | On | — | The hawk's cry, crows passing, songbirds chirping and their wings as they burst up, a rabbit's thump when it bolts, a fish's splash as it darts, ducks quacking, gulls crying, frogs croaking and plopping in, a fox's bark, dragonflies, and by night an owl and a constant bed of crickets. A few at a time, only near enough to be heard. With Birds, rabbits and fish on. |
| **Fireflies** | On | On | — | On warm summer evenings fireflies glow over the grass and by the water from sunset into the first hours of the night (none in winter, autumn or under 15 °C). Drawn at Balanced quality or better. |
| **Dawn chorus and night shift** | On | On | — | Birds sing all around at first light and go quiet as the sun sets; a hush falls, and the crickets take over once it is dark. Needs Wildlife sounds on. Drawn at Balanced quality or better. |
| **Town life** | On | On | — | Where a scene asks for it (Scene configuration → Animater → Town life; off otherwise): pigeons, chickens, a cat on the walls and a stray dog, who run from noise and from your creatures. Drawn at Balanced quality or better. |
| **Old tracks** | On | On | — | Where a scene asks for it (Scene configuration → Animater → Old tracks; off otherwise), prints stay and age by the game's clock, softer and fainter the older they are, so you can read who passed and how long ago. Mud and dirt keep them longest, stone hardly at all. The GM chooses for each scene whether only the GM or everyone sees them, and how long they last. Drawn at Balanced quality or better. |
| **Show the Animals button** | — | On | — | In the Animater controls: choose how many of each animal a scene has, and put them down by hand. |

## Limits

- Drawn at Balanced quality or better. See [[Performance and Quality]].
- Calls and birdsong need **Wildlife sounds** on as well as the scene's Outdoor life.

## See also

[[Water]] · [[Caves and Underground]] · [[Scene and Region Options]]

## Technical details

*For developers and the curious. Read from the 3.2.2 code and not run or measured.*

**Source:** `scripts/engines/motion/` `wildlife.mjs`, `field-life.mjs`, `pond-life.mjs`, `town-life.mjs` and `old-tracks.mjs`. Wiring is in `scripts/main.mjs`.

### How they're drawn

None of these uses a custom shader. They are CPU-moved sprites whose pictures are painted once to a canvas, and the files say "nothing here is saved or shared": every screen has its own animals. A shadow is the same texture tinted black on a floor layer. Visibility is asked every 0.2 s. Outdoor wildlife takes 0.05 s substeps, for up to 0.25 s a frame.

| `sortLayer` | What |
|---|---|
| 659 | Town life on the ground |
| 660 | Deer, foxes |
| 661 | Rabbits, songbirds, fish |
| 662 | Ducks, herons, frogs |
| 663 | High fliers' shadows |
| 750 | Low birds, butterflies, dragonflies |
| 1100 | High birds, above the highest tile |

Fireflies are ADD sprites on the glow layer in `canvas.effects`.

### Counts before the per-scene scale

| Kind | Count |
|---|---|
| Fish | `min(14, max(3, spots/4))`, with at least 2 water spots |
| Rabbits | `min(10, max(3, squares/80))` |
| Songbirds | 9 |
| Crows | 6 per flock |
| Deer | 4 |
| Butterflies, dragonflies, fireflies | at most 8, 6, 30 |
| Ducks, frogs | at most 10, 9 |
| Gulls | 3, over the sea only |

The per-scene choice scales these from 0 to 3 times, and size from 0.7 to 1.8. Town life, when busy, is 7 to 9 pigeons and 4 to 5 hens per group; when quiet, 4 to 5 and 2 to 3.

### Gates

Wildlife, pond and field life need `outdoorOn("wildlife")` and the scene's `outdoorLife === "on"`. Town life needs `townLife` set to `quiet` or `busy`. `outdoorOn` means world and `...Local` switches on, rank at least 2, and not underground. So Full, Light and Balanced are the same, and Low and Off draw none.

A rebuild happens only when the ground changes enough. Otherwise animals run off or resettle.

### Fish under moving water

Where the water engine draws the surface, fish are hidden here and passed to it as `fishBeneath`, so they draw inside the water shader. See [[Water]].

### Old tracks

Unlike the animals, these are saved. Steps are compact arrays in the scene's `tracks` flag, written only by the active GM on a 30 s timer, with `TRACK_CAP = 1200` and the oldest dropped.

Drawing is one `PIXI.Graphics` on `sortLayer` 644, redrawn whole with two filled shapes per step. On a world-time or scene update it redraws only if the list key changed or 300 game seconds have passed. The first 30 game seconds of a step are skipped. Secret steps are hidden from players at draw time.

### The Animals panel (3.2.3, unreleased)

*Read from the uncommitted working tree, so it may change before release. The map click path wasn't exercised live.*

**Source:** `scripts/ui/animals-panel.mjs`, with `add` and `removeAdded` in `wildlife.mjs` and `field-life.mjs`.

No new rendering: a placed animal is pushed into the same arrays as the others, as a sprite and shadow pair, tagged with `placed`. Rabbits and birds go to `wildlife.mjs`, deer and foxes to `field-life.mjs`.

**Data.** `flags.animater.placedAnimals` holds `{ id, kind, x, y }`. `placedList` tidies it and keeps the last `MOST_PLACED = 40`. `withoutPlaced` removes the last of a kind. Writes use `scene.update`, and placing is GM only.

**Each screen.** `placedChanges` compares the ids this screen has added against the list, and `syncPlacedAnimals` adds or removes the difference. It treats the list as empty unless `wildHere()` holds. From there each client's own `Math.random` drives it, so screens diverge.

**Reshuffle** sets `wildKey` to null and calls `lifeSoon`, so only this client rebuilds. A rebuild clears the engines and `placedShown`, so placed animals go back to their saved spots.

**Presets.** `animalPreset` writes every kind outside `Dark places` at one amount, and no `Size` flags.

*Text and code differ:* the panel's warning calls the setting "Animals in the wild", but the setting's name is **Birds, rabbits and fish**.
