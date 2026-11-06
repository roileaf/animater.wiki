# Blood and aftermath

A fight leaves its mark on the floor. Turn most of this off for a gentler game. **Choose your immersion** has a single "Blood and impact" switch for it.

## Blood on the floor

A hit throws blood on the floor, away from the attacker and shaped by the wound, and a killing blow leaves a pool. It darkens as it dries, in under a minute of game time. Constructs, elementals, oozes and incorporeal creatures never bleed.

**It goes by the game clock**, so it waits while the clock stands still and is gone after a long rest.

| You want | Use |
|---|---|
| Blood to stay on the scene | **Blood stays until cleared** |
| To wipe it now | The **Clear blood** button |
| Old blood as set dressing | The **Splat blood** button: blood on the ground around the selected tokens, kept with the scene |
| To make it permanent | The **Bake blood** button: turns the blood into a tile the scene keeps, saved in the world's files |

All three buttons are in the Animater controls. Splat and Bake are GM only.

![A patch of red blood and small drops on grass](images/demo-blood.jpg)

*Blood from a hit, on grass. This is an on-screen example from Choose your immersion.*

## Blood and the world

- **Rain washes it away:** about three minutes of game time in hard rain, far longer in a drizzle. Never under a roof.
- **In water** it clouds out and dissolves, carried along by any current. Frozen water holds it like any floor.
- **Bloody footprints:** a creature stepping in wet blood prints it for its next few strides. Drops are too small to step in, and dried blood leaves nothing.
- **Wounded creatures drip**, more as they get hurt. One that's prone and moving drags a trail.

## Blood on tokens

**Wounded looks** builds blood on a creature's art in stages from four fifths of its HP down, in its own blood's colour. At a quarter or less it stands hunched and limps. Healing takes it back. **Blood on tokens** sets how much.

## Blood colours

**Combat drama → Blood colours** (GM) sets what each creature type bleeds on the lens, on the ground and in the damage showcase: its colour, or no blood at all.

Token configuration → **Animater blood colour** overrides one token: Use creature type, No blood, or This colour.

**With Splatter active, Splatter decides the colours instead.** Its Blood Sheet takes over the creature types, and **Splatter: blood follows the damage** hands the floor's blood to Splatter. See [[Integrations]].

![Blood colours window listing creature types with colours](images/blood-colours.png)

*The Blood colours window. Struck-out types, such as Construct and Ooze, are set to No blood.*

![Animater blood colour field on Token configuration](images/token-config-animater.png)

*Animater blood colour on Token configuration.*

## Ground marks

Fire, frost, acid and other elemental hits leave a fading mark on the floor. A new mark on an older one can react: fire on frost puffs steam, lightning on acid arcs to the creatures in it.

**Spells change the floor** makes marks change what creatures walk on: frost is ice underfoot, acid a sludge, fire melts snow and burns grass bare.

To wipe them, use the **Clear ground marks** button in the Animater controls (GM). You can also bind **Clear ground marks** under Configure Controls, where it has no key by default, or use this in a macro:

```js
game.modules.get("animater").api.clearGroundMarks()
```

## What stays after a fight

- **Shots stick where they land:** arrows and bolts stay in walls and floors until the scene changes.
- **Bodies draw flies and crows:** after a while a body on the map draws flies, and out of doors by day crows come down (a vulture for a big one). They scatter when anyone comes near. Not for bloodless creatures.

Neither is saved.

![A crow beside dark dried blood, with an arrow in the floor at lower right](images/demo-aftermath.jpg)

*A crow by dried blood, with an arrow in the floor at lower right. This is an on-screen example from Choose your immersion, and it's fast-forwarded: in play the flies take half a minute and the crows a few.*

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Blood on the floor** | On | — | — | A hit throws blood on the floor, away from the attacker and shaped by the wound; a killing blow leaves a pool. A wounded creature can drip blood too (Wounded creatures drip blood). It darkens as it dries. Each screen draws it, and only what a scene is told to keep is saved (Blood stays until cleared, the Splat blood button). Constructs, elementals, oozes and incorporeal creatures never bleed. With Splatter painting the blood (Splatter: blood follows the damage), Splatter's blood is used instead. Off turns off all of it. |
| **Wounded creatures drip blood** | Always | — | Always / Only in combat / Never | A wounded creature drops blood, standing or walking: a little from any wound, more from half its HP, freely from a quarter. One that is prone and moving drags a trail. Only in combat keeps the floor clean while no combat has started on the scene. Hits still leave their blood (Blood on the floor). |
| **How long blood stays on the floor** | 300 | — | 20 to 600 | In seconds of game time, so it waits while the clock stands still; it fades over the last quarter of that. It darkens as it dries, in under a minute of game time. |
| **Blood stays until cleared** | Off | — | — | Blood never fades, and comes back with the scene, saved in it now and then by the GM's screen. Rain and water can still take it until the scene reloads; after that it is old blood they leave alone. Clear blood wipes it all; Bake blood turns it into a tile. |
| **Blood from hits** | 1 | — | 0 to 2 | How much blood hits, kills and Splat blood leave on the floor, against the usual: lower for less, 0 for none, up to twice as much. |
| **Blood drips** | 1 | — | 0 to 2 | How much wounded creatures drip and trail, against the usual: lower for less, 0 for none, up to twice as much. |
| **Blood on tokens** | 1 | — | 0 to 2 | How big the blood on a wounded creature's art grows, against the usual: lower for less, 0 for no wounded look on the art, up to twice as much. |
| **Rain washes blood away** | On | — | — | Rain thins the blood it falls on until it is gone, by the game clock: about three minutes of game time in hard rain, far longer in a drizzle. Never under a roof, or a region that suppresses weather. |
| **Blood in water** | On | — | — | Blood landing in a water region clouds out and dissolves, carried along where the water has a way to flow (Region configuration → Flows toward). Frozen water holds it like any floor. |
| **Bloody footprints** | On | — | — | A creature stepping in wet blood prints it, in that blood's colour, for its next few strides. Drops are too small to step in, and dried blood leaves nothing. |
| **Wounded looks** | All creatures | On | All creatures / Player characters only / Off | Creatures show how hurt they are. Blood builds on their art in stages from four fifths of their HP down, in their own blood's colour (none on a creature that does not bleed, whose colour only lowers); at a quarter or less they stand hunched and limp as they move. Healing takes it back the same way, and a defeated creature shows the defeated look instead. Blood on tokens sets how much. Choose whether every creature shows it or only player characters. |
| **Ground marks** | On | On | — | Fire, frost, acid and other elemental hits leave a fading mark on the floor where they landed. Marks are drawn on each screen and never saved. |
| **Ground mark lifetime (minutes)** | 5 | — | 0 to 60 | How long a ground mark stays before it is gone: fully visible for the first 40%, then fading. 0 keeps marks until the scene changes or the page reloads. |
| **Element reactions** | On | On | — | A new ground mark that lands on an older one can react: fire on frost puffs steam and melts it, frost on a scorch hisses out in smoke, fire on poison flares, lightning on acid arcs to the creatures standing in it, and acid on frost sizzles. Drawn on each screen that shows ground marks. |
| **Spells change the floor** | On | — | — | Marks spells leave on the ground change what creatures walk on: frost is ice underfoot, acid a sludge, fire melts snow to water and burns grass bare, a blast leaves cracked stone. Footsteps and footprints follow. Needs Ground marks on. |
| **Shots stick where they land** | On | On | — | Arrows and bolts that hit a wall stay stuck in it, and those that miss stay in the floor, until the scene changes. Never saved. Drawn at Balanced quality or better. |
| **Bodies draw flies and crows** | On | On | — | After a while a body on the map draws flies, and out of doors by day crows come down to it (a vulture for a big one). They scatter when anyone comes near. Not for bloodless creatures. Never saved. Drawn at Balanced quality or better. |

## See also

[[Combat Drama]] · [[Movement Effects]] · [[Water]]
