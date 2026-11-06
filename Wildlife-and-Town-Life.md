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
- **How big:** a slider from 10% to 300% of the usual size, in 5% steps. *New in 3.4.1, not yet on the Foundry listing.* It replaces Small, Big and Huge, and a scene that chose those keeps them as 70%, 140% and 180%.

The rows are Rabbits, Birds, Fish, Water birds, Frogs, Deer, Foxes, Insects and Owls, plus Rats, Bats, Moths and Crawlers for underground. *New in 3.3.0:* **Squirrels** and **Snakes** rows, a **Wolves** row, which starts at None, and open ground has a limit however high these are set. See below. Bats round lamps out of doors go by **Bats**, for how many and how big.

**All animals on this map** is a slider above the rows, with the same range, for a map drawn at a different scale. *New in 3.4.1, not yet on the Foundry listing.* It multiplies every size, and the combined size is limited to 5% to 400%.

- **Size only.** Speed and behaviour don't change. Frogs' lily pads scale with the frogs.
- **Placed animals** follow the same sizes, and wolves have their own slider.
- **No slider:** pigeons, hens, cats, dogs and crabs have no size, so **All animals on this map** doesn't change them.

### Keeping them out of one place

Draw a region over it and use Region configuration → Animater → **Keep out**. It has a box per animal, plus **All animals**, which counts as every one of them. *This full set is new in 3.3.1.*

| Group | Boxes |
|---|---|
| Underground | Rats, Bats, Moths, Crawlers, Eyes |
| On the ground | Rabbits, Deer, Foxes, Wolves, Squirrels, Snakes |
| Birds | Songbirds, Crows, Hawk, Owl |
| Water | Fish, Frogs, Ducks, Herons, Gulls |
| Insects | Butterflies, Dragonflies, Fireflies |
| Town | Pigeons, Hens, Cats, Dogs |

Things to know:

- **If you used Foxes or Rabbits to hold these back, tick the new boxes.** In 3.3.0 wolves went by Foxes, and squirrels and snakes by Rabbits. Those boxes no longer hold them.
- **Old boxes are gone but still work.** Water birds became Ducks, Herons and Gulls. Insects became Butterflies, Dragonflies and Fireflies. Town animals became Pigeons, Hens, Cats and Dogs. A region with an old box saved keeps working, and shows those animals ticked.
- **Fliers can't all be stopped at the edge.** Crows and the owl choose a line that misses the region, or skip that pass. The hawk moves its circle away and won't dive at prey inside. Gulls only stop fishing there, and may still glide over.
- **Bats** out of doors skip lamps in a kept-out region.
- **An animal already inside** can't come back once it leaves, but rabbits, deer, foxes, wolves, squirrels and snakes aren't sent out when you tick a box, so one that's resting may stay a while. *Read from the code, not tested.*
- The picture below predates these boxes.

A wall can also tick **Wildlife passes through**, for a thicket animals can cross but characters can't. A region's right-click menu has **Animal sounds** to silence those inside it.

![Region configuration with the Keep out ticks](images/region-keep-out-and-steps.png)

*The Keep out ticks in Region configuration. The animals themselves aren't pictured.*

## Wolves, balance and newcomers

*New in 3.3.0. A wolf bringing down a deer, the haul afterwards and the return for a carcass haven't been seen in Foundry, and the details below are read from the code.*

**Each screen runs its own animals.** So a hunt, a kill and the animal that replaces it aren't shared. One player may see a pack bring down a deer while another doesn't.

### Wolves

**None until you choose an amount for the scene,** in the Animals panel or Scene configuration → Animater → **Wolves**. Quiet, Usual and Lively leave them alone.

- **Out by day and by night.** They need the same Outdoor life switch as the other animals, and room on the map.
- **A pack walks in** from the edge of the map and keeps together behind its leader. It trots about and lies up now and then.
- **They hunt deer.** A hungry pack ranges toward the nearest deer, in no hurry. When the leader is ready and a deer is within 10 squares, the pack gives chase for up to 6 seconds. Each wolf gets one try, with about a 2 in 5 chance of bringing the deer down. Deer are only out by day, so that's when hunts happen. They don't hunt while 3 carcasses lie on the map.
- **Stragglers:** a wolf more than 6 squares behind crosses water to catch up, and any left behind follow the pack off the map.
- **After a kill,** the pack feeds beside the deer for 12 to 20 seconds. Then the wolf that made the kill walks up to the deer and hauls it off the nearest map edge with a clear line, holding it by its mouth at any animal size, and the rest follow. If it can't reach the deer within 12 seconds, it leaves it lying and goes on alone. *That walk is new in 3.5.0 and not yet on the Foundry listing.* It goes round walls, and if it's still at it after 25 seconds it forces a straight way out, even through a wall. That's only the animal's path: nothing about the wall changes. They're gone for 90 to 180 seconds, then walk back in from an edge. The pack leaves deer alone for about four minutes after a kill.
- **If the pack is driven off a carcass,** it comes back for it once things are calm and the leader is trotting again, and then hauls it away. If it can't get there after two tries, it forces a way. So a carcass doesn't lie for good while the pack is on the map, although nothing removes one on a timer.
- **They run** from tokens within 3 squares, from noise, and from lights within 2.5 squares. Only lights out of doors count, not carried ones, and only the 2 nearest the middle of your view. A wolf keeps running only while someone is still close. **Wolves, deer and foxes** all stop after a few seconds, even if they've ended up on ground they'd normally avoid.
- **Howling.** *New in 3.3.1.* The pack's leader howls on coming in from the edge, and otherwise now and then when at ease, more at night, and a pack may join in. They don't howl while hunting, hauling or running. You can hear a howl from up to 45 squares away, and at least 60 to 150 real seconds pass between calls of a kind, so a new scene can stay quiet for over a minute, even when a pack walks in. It follows **Wildlife sounds**. A placed wolf doesn't walk in, so it doesn't howl on arrival.
- **Growling.** *New in 3.3.1.* A wolf growls at a token coming within 5 squares, once, until nobody is within 7 squares of it. It doesn't growl while hunting, walking in or off the map, but nothing stops it while hauling or running. A growl is heard up to 12 squares away and follows **Wildlife sounds**. At least a second or more passes between growls, and one that's cut off isn't tried again, so a pack won't growl all together. There's one recording, credited under CC BY 3.0 in `assets/sounds/wildlife/wolf/License.txt`.
- **Keeping them out:** they have their own **Wolves** box, new in 3.3.1. On a haul, heading to a carcass or wading after the pack, they go round a kept-out region, but one stuck for 25 seconds on a haul forces its way straight out, through the region if need be. After two failed tries at reaching a carcass it forces a way there too.

### Squirrels and snakes

*Both have been seen present and without errors on one scene. A squirrel racing under a tree hasn't been seen live. Neither has any sound.*

Unlike wolves, **both start at the usual amount**, so any scene with Outdoor life on has about 3 squirrels and 1 snake unless you change it. Set them to None in the Animals panel or Scene configuration → Animater → **Creatures**, where each has an amount and a size. Quiet, Usual and Lively do change them. You can also place both by hand.

**Squirrels** forage in quick bursts near a tree, and are out by day. When a token comes within 3 squares, or on a noise, one races to the nearest tree and hides under it for 8 to 25 seconds. It comes back out on a side with nobody within 3 squares, and won't bolt back from a token on the way out, though a noise still sends it racing.

- **Trees have to be tiles.** Only trees drawn as tiles count. On a map whose trees are painted into the picture, a squirrel can't hide, so it bolts about 6 squares away instead.
- A tree inside a region with the **Squirrels** Keep out doesn't count as cover. In 3.3.0 that was the **Rabbits** box.

**Snakes** lie still for long stretches and slide slowly on a little, by day. When a token comes within 2 squares, or on a noise, one goes off quickly the other way.

- **They aren't shown when it's wet or wintry:** while snow lies on the ground, or rain is falling. This goes by the weather and the ground, not the temperature.

**Keeping them out:** each has its own box, new in 3.3.1. **Rabbits** no longer holds them.

### A balanced wild

A map only gets what its open ground has room for, however high the amounts are set. So asking for Many on a small map won't crowd it.

- Room is one animal per 20 open squares, at least 6 and at most 24, shared by rabbits, deer, foxes and wolves.
- Hunters come first: at most 5 wolves and 2 foxes. Rabbits and deer share what's left, with at least one of each you asked for, and at most 8 deer.
- Birds have their own limits: 12 songbirds and 8 crows.
- **Animals you place by hand are extra,** and don't count.
- Squirrels and snakes don't share that room. They have their own limits: 6 squirrels and 3 snakes.
- Fish, water birds, frogs and insects aren't part of this.

### Newcomers

A rabbit or deer that gets caught is replaced in a while by another walking in from the map's edge. For a rabbit it's 45 to 120 seconds. Every rabbit taken is replaced, one at a time, 20 to 60 seconds apart when several are owed. For a deer it's 60 to 150 seconds after the kill. If there's no clear way in, it tries again 20 seconds later.

## The Animals panel

*New in 3.3.0. Adding and removing were tested on PF2e with in-memory values. Clicking the map to place an animal hasn't been tested live, because that saves to the scene.*

**Where:** the **Animals** button in the Animater controls, right after Weather, GM only.

**It isn't a separate set of values.** The panel edits the same scene settings as Scene configuration → Animater → **Creatures** and **Outdoor life**, so changing either place changes both. Changes save to the scene as you click.

| Control | What it does |
|---|---|
| **Outdoor life on this scene** | Off or On, with a count of how many are about on your screen. |
| **Quiet**, **Usual**, **Lively** | Sets every outdoor kind at once: Few, Usual or Many. That's the open ground and water groups. **Dark places** and **Wolves** are left alone, and sizes aren't changed. |
| **Reshuffle** | Scatters the animals afresh, on your own screen only. Each screen scatters its own. |
| **All animals on this map** | *New in 3.4.1, not yet on the Foundry listing.* Multiplies every size below. |
| **Open ground**, **Water**, **Dark places** | A row per kind. How many: None, Few, Usual, More or Many. How big: a slider from 10% to 300%. Letting go of a slider saves it for everyone, and the animals scatter afresh. |

### Placing animals by hand

Under **Place by hand**, pick a **Rabbit**, **Bird**, **Deer**, **Fox**, **Wolf**, **Squirrel** or **Snake**, then click the map as many times as you like. Escape or a right click stops. A click outside the scene does nothing.

- **Saved with the scene:** up to 40. Past that, the oldest goes.
- **A placed wolf** joins any pack on the map, and leads if it's the first.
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

*For developers and the curious. Read from the 3.2.2 code, with the 3.3.0 and 3.3.1 changes added, and not run or measured.*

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

*These are what each kind asks for. Since 3.3.0, `balancedLife` limits the open ground kinds afterwards. See below.*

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

The per-scene choice scales these from 0 to 3 times, and size by `creatureSize` in `vermin.mjs`: `sizePercent` of the kind times `sizePercent` of the scene's `animalScale`, held to 0.05 to 4. `sizePercent` turns the old names into 70, 140 and 180 and clamps a number to 10 to 300. From 3.4.1 the numbers only reach the drawing code and ripple sizes, not the step functions. Since 3.5.0 outdoor bats are drawn with `batSize`, from `many.batsSize`. `town-life.mjs` has no size. Town life, when busy, is 7 to 9 pigeons and 4 to 5 hens per group; when quiet, 4 to 5 and 2 to 3.

### Gates

Wildlife, pond and field life need `outdoorOn("wildlife")` and the scene's `outdoorLife === "on"`. Town life needs `townLife` set to `quiet` or `busy`. `outdoorOn` means world and `...Local` switches on, rank at least 2, and not underground. So Full, Light and Balanced are the same, and Low and Off draw none.

A rebuild happens only when the ground changes enough. Otherwise animals run off or resettle.

### Fish under moving water

Where the water engine draws the surface, fish are hidden here and passed to it as `fishBeneath`, so they draw inside the water shader. See [[Water]].

### Old tracks

Unlike the animals, these are saved. Steps are compact arrays in the scene's `tracks` flag, written only by the active GM on a 30 s timer, with `TRACK_CAP = 1200` and the oldest dropped.

Drawing is one `PIXI.Graphics` on `sortLayer` 644, redrawn whole with two filled shapes per step. On a world-time or scene update it redraws only if the list key changed or 300 game seconds have passed. The first 30 game seconds of a step are skipped. Secret steps are hidden from players at draw time.

### The Animals panel (new in 3.3.0)

*Checked against the 3.3.0 code. The map click path wasn't exercised live.*

**Source:** `scripts/ui/animals-panel.mjs`, with `add` and `removeAdded` in `wildlife.mjs` and `field-life.mjs`.

No new rendering: a placed animal is pushed into the same arrays as the others, as a sprite and shadow pair, tagged with `placed`. Rabbits and birds go to `wildlife.mjs`, deer and foxes to `field-life.mjs`.

**Data.** `flags.animater.placedAnimals` holds `{ id, kind, x, y }`. `placedList` tidies it and keeps the last `MOST_PLACED = 40`. `withoutPlaced` removes the last of a kind. Writes use `scene.update`, and placing is GM only.

**Each screen.** `placedChanges` compares the ids this screen has added against the list, and `syncPlacedAnimals` adds or removes the difference. It treats the list as empty unless `wildHere()` holds. From there each client's own `Math.random` drives it, so screens diverge.

**Reshuffle** sets `wildKey` to null and calls `lifeSoon`, so only this client rebuilds. A rebuild clears the engines and `placedShown`, so placed animals go back to their saved spots.

**Presets.** `animalPreset` writes every kind outside `Dark places` at one amount, except `wolves`, and no `Size` flags.

*Text and code differ:* the panel's warning calls the setting "Animals in the wild", but the setting's name is **Birds, rabbits and fish**.

### Wolves, balance and newcomers (new in 3.3.0)

*Checked against the 3.3.0 code. A kill wasn't seen live.*

**Rendering.** Nothing new: wolves are CPU-moved sprite and shadow pairs from `wolfArt`, on the same floor layer as deer and foxes in `field-life.mjs`, with frames chosen by gait. There are 3 coats.

**Hauling (changed in 3.5.0).** The puller has `goingTo`, the carcass, and walks to `wolfGrip`, `grid * (0.4 * wolfSize + 0.35 * deerSize)`, before dragging. After 12 s without reaching it, `pulling` goes false and the carcass stays.

**`wolfStep`** is pure, with modes `arrive`, `trot`, `rest`, `hunt`, `drag`, `away` and `flee`. The first in the array leads, and the rest take `leader` from it. Danger is a heard noise, anyone within 3 squares or a light within 2.5. Lights come from `wildLamps`: not carried, not under a ceiling, and at most the 2 nearest the view's middle, so which lights count differs by screen. Keep out and walkable ground use `ok('wolves', x, y)`. In 3.3.0 it was `ok('foxes', x, y)`.

**Hunting.** Only the leader starts one, when its `wait` runs out, `full` is 0 and a deer is within 10 squares. Until then, a hungry leader turns its `want` slowly toward the nearest deer. A hunt ends past 6 s. In the `field-life.mjs` tick each wolf gets one try per hunt within 1 square, with `Math.random() < 0.4`. On a kill the deer's mode is `dead`, the wolf that made it moves to the front of the array and so becomes the leader, and every wolf gets `mode: 'rest'`, `wait: 45` and `full: 240`. `prey2` is empty unless deer are showing (`alpha > 0.01`) and fewer than 3 carcasses lie, so wolves can't hunt or range otherwise.

**Running.** Past 3.2 s of `flee`, a wolf keeps going only while there's danger, and on ground it would avoid for up to 3 more turns, counted by `ranOn`. `deerStep` and `foxStep` use the same count, at 3.8 s and 2.6 s. Followers set `wading` past 6 squares from their place, which skips the ground check but not walls.

**The drag.** `packFeeds` is 12 to 20 s. When it runs out with the leader still resting, `edgeExit` in `wildlife.mjs` looks for a point `grid * 1.2` past the nearest edge with a clear line, trying edges nearest first, else the nearest edge anyway. Every wolf gets `mode: 'drag'`, `pulling` on the first only, and a shared `back` of 90 to 180 s. `round` steers round walls, keeping to one side. Past 25 s, `forcing` ignores `blocked`. The carcass follows the puller each frame, about 0.75 squares ahead of it, and is removed when the puller reaches `away`. If the puller stops dragging, `kill` clears and the carcass stays, with no timer on it. A drag gives up at 120 s. Followers whose leader leaves the drag go back to trotting, and any whose leader is `away` follow it out. Past `back`, `edgeArrival` brings them in again.

**Going back for a carcass.** Every 8 to 20 s (`fetchIn`), with no feeding due and the leader in `trot`, it picks a carcass. Within 1.5 squares the pack rests and `packFeeds` is 3 to 6 s, leading to another haul. Otherwise the leader walks there as `arrive`, and `left.tries` above 2 sets `clear: Infinity`, which ignores walls.

**`balancedLife`** in `wildlife.mjs`: `room` is `Math.round(squares / 20)`, clamped to 6 to 24. It caps wolves at 5, foxes at 2, deer at 8, songbirds at 12 and crows at 8. When rabbits and deer exceed what's left, both scale down, keeping at least 1 of each asked for. `left` never goes below 2. Before the caps, `wildNumbers` in `main.mjs` asks for `Math.round(3 * many.wolves)` wolves, with at least 25 open spots. The panel's amounts use `creatureAmount`, whose hint gives few as half, more as twice and many as three times.

**`edgeArrival`** tries 12 random open spots, and keeps the one nearest an edge with no wall on the way. It starts `grid * 0.6` off the map. It checks the line from just inside the edge, and returns a small `clear` distance so a newcomer can cross the map's boundary. It returns null if there's no way, and the caller retries after 20 s. A pack with no way in starts near one spot on the map instead.

**Replacements.** `spareIn` is 45 to 120 s for a rabbit, and `spareOwed` counts each one taken, so further ones follow 20 to 60 s apart. For a deer, `deerIn` is 60 to 150 s from the kill. Nothing is saved or sent: this all runs on each client.

**Placed wolves** come through `add` with `newWolf`, at the end of the array, and start trotting, not walking in. They skip `balancedLife`.

### Squirrels and snakes (new in 3.3.0)

*Checked against the 3.3.0 code. Racing under a tree wasn't seen live.*

**Rendering.** Nothing new: CPU-moved sprite and shadow pairs from canvas art painted once, on the same floor layer as deer and foxes in `field-life.mjs`. Squirrels have 2 coats, snakes 2. A hiding squirrel or an unshown snake is hidden, but keeps stepping.

**`squirrelStep`** is pure, with modes `forage`, `dash`, `race` and `hide`. Danger is a heard noise or anyone within 3 squares, though `emerging` ignores a nearby token until it's out. On leaving `hide` it picks a random side, and tries again after 1.5 to 4 s if anyone is within 3 squares of that spot. `trees` comes from `sunlitTiles().tree` in `main.mjs`, each `{ x, y, r }`, without those kept out by the Rabbits tick. With no trees, the target is 6 squares away from the danger. A placed squirrel takes the nearest tree.

**`snakeStep`** is pure, with modes `lie`, `slide` and `flee`. Danger is a heard noise or anyone within 2 squares. It flees for at least 2.5 s.

**Shown when.** Both sit inside the `alpha > 0.01` branch, so they're out by day only. Snakes also need `warm`, which `main.mjs` sets as `!(groundOf().now.snow > 0) && !(skyFalling.rain > 0.15)`.

**Numbers.** `wildNumbers` asks for `Math.round(3 * many.squirrels)` with any open spots, and `Math.round(many.snakes)` with at least 25. `creatureAmount` gives 1 for an unset amount, so they're on by default where Outdoor life is on. `balancedLife` caps them at 6 and 3, outside the room shared by the others. `animalPreset` includes them.

**Keep out and walkable ground** use `ok('squirrels', x, y)` and `ok('snakes', x, y)`. In 3.3.0 it was `ok('rabbits', x, y)`.

### Keep out (new in 3.3.1)

*Read from the 3.3.1 code, and not run.*

`KEEP_OUT` in `main.mjs` lists the kinds. `keepsOut` in `wildlife.mjs` is true for `own.all`, the kind's own box, or its old group through `KEEP_GROUPS`, which is how an old saved box keeps working and shows ticked. `fieldHomes` gives wolves, squirrels and snakes their own open spots, and `wildTrees` filters by the squirrels' box.

**Wolf routes.** `wolfStep` takes `kept`, which has no water in it. `walk` and `wades` refuse a step into a kept-out region unless the wolf is already in one, so `round` steers past it. On a haul, `open` is true within `grid * 1.8` of the target or once `forcing`, and that skips the check. Heading to a carcass, `clear: left.tries > 2 ? Infinity : 0` skips it too.

**Fliers.** `crossesKept` samples a path at 24 points, or 16 for the hawk. A crow flock gets 8 tries at a line and the owl 8, and a pass with none is skipped. The hawk checks its ring every 3 s and drifts to a clear one, with 12 tries. `preyFor` skips rabbits inside its region. Gulls lose only the fish inside as prey. `wantBats` filters lamps by the bats' box.

**Noticing a change.** The `regions` part of `wildKeyOf` lists the outdoor kinds, so ticking one of their boxes refreshes `homes` at once, and `ok` and `kept` read the region straight away.

*In `wildlife.mjs` and `field-life.mjs`, `runOff` only moves an animal where `bad` holds, and that's `flooded`: bad floors, not kept-out regions. So one already inside isn't sent out directly. It isn't held in, because `free` lets it move when its own spot isn't `ok`, and it can't step back in. The form no longer says one inside runs out. Read from the code, not tested.*

### Wolf howls and growls (new in 3.3.1)

*Read from the 3.3.1 code, and not run.*

`wolfCallNow` in `field-life.mjs` is pure and returns null, `wolfHowl` or `wolfPack`. Only the first wolf in the array calls. Going from `arrive` to `trot` always asks for a call, and in `trot` or `rest` the chance per second is `0.005 + 0.012 * night`. A pack of more than one calls `wolfPack` half the time, and on arrival always.

`wildVoice` in `main.mjs` then applies the region's **Animal sounds**, `bothSettingsOn("wildlifeSounds")`, and `wildCalls.wanted`, with `WILD_GAPS` of 60 to 150 s per kind, so even an arrival's call can be dropped. `WILD_SOUND` gives both kinds `reach: 45`. There are 3 howl files and 2 pack files under `assets/sounds/wildlife/wolf/`.

**Growls.** `wolfGrowlNow` in `field-life.mjs` is pure and runs for every wolf, each remembering `warned`. It's true from a growl until no one in `near` is within 7 squares. Only `hunt`, `arrive` and `away` block a growl, so `drag` and `flee` don't. `near` is `creaturesNow`, the tokens with an actor visible on that screen, with no wall test.

The call is `sound('wolfGrowl', w, true)`. `WILD_GAPS` gives `wolfGrowl` 4 to 10 s, and `urgent` lets it through up to 3 s early, so 1 to 7 s pass between growls. `warned` is set either way, so a dropped growl isn't retried. `WILD_SOUND` gives `reach: 12`. The one file, `growl-260776-0.ogg`, is cut from a recording titled as a dog's snarl, and `License.txt` credits it under CC BY 3.0. The rest of that folder is CC0.
