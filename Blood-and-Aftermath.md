# Blood and aftermath

A fight leaves its mark on the floor. Turn most of this off for a gentler game. **Choose your immersion** has a single "Blood and impact" switch for it, and its **Combat drama** start (*new in 4.6.0*) ticks it along with what a fight leaves behind.

The blood settings are on the settings window's **Blood** tab. *Changed in 4.16.0:* before, they were spread over other tabs. **Wounded looks** is under **Combat**, ground marks under **Ground & tracks**, stuck shots under **Spells & impacts**, and flies and crows under **Life**. Blood on a player's own screen and interface is on [[Combat Drama]].

## Blood on the floor

A hit throws blood on the floor, away from the attacker and shaped by the wound, and a killing blow leaves a pool. It darkens as it dries, in under a minute of game time. Constructs, elementals, oozes and incorporeal creatures never bleed.

**It goes by the game clock**, so it waits while the clock stands still and is gone after a long rest.

| You want | Use |
|---|---|
| Blood to stay on the scene | **Blood stays until cleared** |
| To wipe it now | **Clear blood** |
| Blood as set dressing | **Splat blood**: blood on the ground around the selected tokens, kept with the scene |
| To make it permanent | **Bake into the scene**: turns the blood into a tile the scene keeps, saved in the world's files |

*Changed in 4.6.0:* all three are now under one **Blood** button (a drop) in the Animater controls, which opens a short list with a line on what each does. Each still has its own **Show the … button** setting, which now decides whether it's offered in that list; the Blood button goes when all three are off. The Animater controls are GM only. See [[The Animater Workspace]].

**Blood stays on its level.** *New in 3.5.1.* On a scene with levels, blood shows only on the level where it fell, and **Bake blood** leaves other levels' blood alone. Blood saved in a scene before 3.5.1 has no level, so it still shows on every level until it's cleared.

![A patch of red blood and small drops on grass](images/demo-blood.jpg)

*Blood from a hit, on grass. This is an on-screen example from Choose your immersion.*

## Blood and the world

- **Rain washes it away:** about three minutes of game time in hard rain, far longer in a drizzle. Never under a roof.
- **In water** it clouds out and dissolves, carried along by any current. Frozen water holds it like any floor.
- **Bloody footprints:** a creature stepping in wet blood prints it for its next few strides. Drops are too small to step in, and dried blood leaves nothing.
- **Wounded creatures drip**, more as they get hurt. One that's prone and moving drags a trail.

## Blood on tokens

**Wounded looks** builds blood on a creature's art in stages from four fifths of its HP down, in its own blood's colour. At a quarter or less it stands hunched and limps. Healing takes it back. **Blood on tokens** sets how much.

*Changed in 4.14.2:* each creature has stains of its own, the same on every screen, and they stay where they are as more appear. Before, every wounded creature showed the same stain in the same spot.

## Blood on portraits

*New in 3.7.0. Read from the code, not tested live.*

**Blood on portraits** (GM, off by default) puts blood on a hurt creature's picture: on its character sheet, on PF2e HUD's portrait of the selected creature, and in the Image Hover module's picture when that module is on. None shows at three quarters of its HP or more, and it builds to full once the creature is down, in its own blood colour. A creature set to bleed nothing shows none. It's drawn over the picture on each screen, so only those who can see the sheet or picture see it, and nothing is saved. It isn't the token on the map: blood there is **Wounded looks**.

Its row is on the **Blood** tab of the Animater settings window.

## Blood colours

**Blood → Blood colours** (GM) sets what each creature type bleeds on the lens, on the ground and in the damage showcase: its colour, or no blood at all.

Token configuration → **Animater blood colour** overrides one token: Use creature type, No blood, or This colour.

**With Splatter active, Splatter decides the colours instead.** Its Blood Sheet takes over the creature types, and **Splatter: blood follows the damage** hands the floor's blood to Splatter. See [[Integrations]].

![Blood colours window listing creature types with colours](images/blood-colours.png)

*The Blood colours window. Struck-out types, such as Construct and Ooze, are set to No blood.*

![Animater blood colour field on Token configuration](images/token-config-animater.png)

*Animater blood colour on Token configuration.*

## Ground marks

Fire, frost, acid and other elemental hits leave a fading mark on the floor. A new mark on an older one can react: fire on frost puffs steam, lightning on acid arcs to the creatures in it.

**Spells change the floor** makes marks change what creatures walk on: frost is ice underfoot, acid a sludge, fire melts snow and burns grass bare.

To wipe them, use **Tidy up → Clear ground marks** in the Animater controls (GM). *Changed in 4.6.0:* it used to be a button of its own. You can also bind **Clear ground marks** under Configure Controls, where it has no key by default, or use this in a macro:

```js
game.modules.get("animater").api.clearGroundMarks()
```

## What stays after a fight

- **Shots stick where they land:** arrows and bolts stay in walls and floors until the scene changes.
- **Bodies draw flies and crows:** after a while a body on the map draws flies, and out of doors by day crows come down (a vulture for a big one). They scatter when anyone comes near. Not for bloodless creatures, and not on underground scenes. Since 3.8.4 there is no switch for the whole world: each player turns it off for their own screen with **Bodies draw flies and crows**. *New in 4.25.24:* **Flies and crows wait (game minutes)** (GM) holds them off until that much time has passed on the game clock since the creature fell, however long the fight takes at the table. It counts through reloads and scene changes. At 0, the default, the flies gather after half a minute of real time.

Neither is saved.

![A crow beside dark dried blood, with an arrow in the floor at lower right](images/demo-aftermath.jpg)

*A crow by dried blood, with an arrow in the floor at lower right. This is an on-screen example from Choose your immersion, and it's fast-forwarded: in play the flies take half a minute and the crows a few.*

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Blood on the floor** | On | — | — | A hit throws blood on the floor, away from the attacker and shaped by the wound; a killing blow leaves a pool. A wounded creature can drip blood too (Wounded creatures drip blood). It darkens as it dries. Each screen draws it, and only what a scene is told to keep is saved (Blood stays until cleared, the Splat blood button). Constructs, elementals, oozes and incorporeal creatures never bleed. With Splatter painting the blood (Splatter: blood follows the damage), Splatter's blood is used instead. Off turns off all of it. |
| **Wounded creatures drip blood** | Always | — | Always / Only in combat / Never | A wounded creature drops blood, standing or walking: a little from any wound, more from half its HP, freely from a quarter. One that is prone and moving drags a trail. Only in combat keeps the floor clean while no combat has started on the scene. Hits still leave their blood (Blood on the floor). |
| **How long blood stays on the floor** | 300 | — | 20 to 600 | In seconds of game time, so it waits while the clock stands still; it fades over the last quarter of that. It darkens as it dries, in under a minute of game time. |
| **Blood stays until cleared** | Off | — | — | Blood on the floor never fades, and comes back with the scene, saved in it now and then by the GM's screen. Rain and water can still take it until the scene reloads; after that it is old blood they leave alone. Clear blood wipes it all; Bake blood turns it into a tile. |
| **Blood from hits** | 1 | — | 0 to 2 | How much blood hits, kills and Splat blood leave on the floor, against the usual: lower for less, 0 for none, up to twice as much. |
| **Blood drips** | 1 | — | 0 to 2 | How much wounded creatures drip and trail, against the usual: lower for less, 0 for none, up to twice as much. |
| **Blood on tokens** | 1 | — | 0 to 2 | How big the blood on a wounded creature's art grows, against the usual: lower for less, 0 for no wounded look on the art, up to twice as much. |
| **Rain washes blood away** | On | — | — | Rain thins the blood it falls on until it is gone, by the game clock: about three minutes of game time in hard rain, far longer in a drizzle. Never under a roof, or a region that suppresses weather. |
| **Blood in water** | On | — | — | Blood landing in a water region clouds out and dissolves, carried along where the water has a way to flow (the region's right-click panel → Water → Flows toward). Frozen water holds it like any floor. |
| **Bloody footprints** | On | — | — | A creature stepping in wet blood prints it, in that blood's colour, for its next few strides. Drops are too small to step in, and dried blood leaves nothing. |
| **Wounded looks** | All creatures | On | All creatures / Player characters only / Off | Creatures show how hurt they are. Blood builds on their art in stages from four fifths of their HP down, in their own blood's colour (none on a creature that does not bleed, whose colour only lowers); at a quarter or less they stand hunched and limp as they move. Healing takes it back the same way, and a defeated creature shows the defeated look instead. Blood on tokens sets how much. Choose whether every creature shows it or only player characters. |
| **Ground marks** | On | On | — | Fire, frost, acid and other elemental hits leave a fading mark on the floor where they landed. Marks are drawn on each screen and never saved. |
| **Ground mark lifetime (minutes)** | 5 | — | 0 to 60 | How long a ground mark stays before it is gone: fully visible for the first 40%, then fading. 0 keeps marks until the scene changes or the page reloads. |
| **Element reactions** | On | On | — | A new ground mark that lands on an older one can react: fire on frost puffs steam and melts it, frost on a scorch hisses out in smoke, fire on poison flares, lightning on acid arcs to the creatures standing in it, and acid on frost sizzles. *Since 4.13.0:* water reacts with no older mark needed: a fire area over water steams, and a lightning area over open water sends the charge out across it — forked arcs to the bank and no further, and one that finds each creature standing in that water and crawls over it for a moment (not on ice, not on a creature in the air; looks only, nothing is rolled). Scorch, frost and lightning marks are left off water. Drawn on each screen that shows ground marks. |
| **Spells change the floor** | On | — | — | Marks spells leave on the ground change what creatures walk on: frost is ice underfoot, acid a sludge, fire melts snow to water and burns grass bare, a blast leaves cracked stone. Footsteps and footprints follow. Needs Ground marks on. |
| **Shots stick where they land** | On | On | — | Arrows and bolts that hit a wall stay stuck in it, and those that miss stay in the floor, until the scene changes. Never saved. Drawn at Balanced quality or better. |
| **Bodies draw flies and crows** | — | On | — | After a while a body on the map draws flies, and out of doors by day crows come down to it (a vulture for a big one). They scatter when anyone comes near. Not for bloodless creatures. Never saved. Drawn at Balanced quality or better. Turn off to never show them on this screen. |
| **Flies and crows wait (game minutes)** | 0 | — | 0 to 1440 | *New in 4.25.24.* How long a body lies, by the game clock, before it draws flies and crows. They come once that much world time has passed since it fell, through reloads and scene changes, and not before, however long the fight takes at the table. 0: no wait, the flies gather after half a minute of real time. |
| **Blood on portraits** | Off | — | — | A hurt creature's portrait shows blood, more the more it is hurt and in its own blood colour: on its character sheet, and in the Image Hover module's picture when that is on. Not its token on the map: blood there is Wounded looks. Only those who could see the sheet or picture see it, and nothing is saved. |

## See also

[[Combat Drama]] · [[Boss Fights]] · [[Movement Effects]] · [[Water]]

## Technical details

*For developers and the curious. Read from the 3.2.2 code, with 3.3.0's changes added, and not run or measured.*

**Source:** `scripts/engines/motion/` `floor-blood.mjs`, `blood-art.mjs`, `blood-bake.mjs` and `aftermath.mjs`, and `scripts/engines/marks/` `mark-paint.mjs`, `ground-marks.mjs` and `reaction-fx.mjs`.

### Floor blood

One sprite per mark from shared canvas art, on `sortLayer` 648, Normal blend. Marks have four states:

| State | Update |
|---|---|
| `moving` | In flight (0.24 s) or a spreading pool |
| `lying` | Checked every 0.5 s, not per frame |
| `drifting` | On water, per frame while alive |
| `dressed` | Kept with the scene |

**Time.** Lying blood runs on game time, `game.time.worldTime`. Flight and clouding use the layer's own clock.

**Drying.** Tint only, from white to `DRIED`, over `POOL_DRIES = 45` s or 75% of life if shorter.

**Wet shine.** A second ADD sprite of the stain's own texture on the glow layer, plus a soft "gleam" for pools. Both stop once dry.

**Water.** A per-region container, masked to the region polygons with a `BlurFilter`, existing only while blood is in it. Size is at most `DRIFT_MOST = 2.2` squares. Life is 22 s, or 11 s in swift water.

**Rain.** `WASH_SECONDS = 180`, only under open sky.

**Caps.** 320 marks, or 1500 with **Blood stays until cleared**, oldest dropped. `BLOOD_KEPT_MOST = 1200`, `BLOOD_DRESSED_MOST = 1500`.

**Quality.** *No quality check was found: `floorBloodOn` reads only `bloodTrail` and the Splatter sync. So hits appear to lay blood at Low and Off, although the Off choice says "no Animater visuals or sounds". Read from the code, not tested.*

### How it reaches each screen

- **A hit:** each client reacts to the actor's HP change and draws its own, seeded from the token id and HP values, so every screen draws the same blood. There's no socket, and only tokens this client can see count.
- **Kept:** scene flag `bloodKept`, saved only by the active GM with `render: false`, every 15 s.
- **Splat blood:** scene flag `bloodDressed`.
- **Clear blood:** socket `clear-blood`, accepted from a GM, plus clearing both flags.
- **Splatter:** with it active and sync on, this layer is off.
- **Levels (3.5.1):** marks carry a level, and a screen draws only those of the viewed level. `clear-blood` can name a level. Marks saved before 3.5.1 have none and show on every level.

### Blood on portraits (3.7.0)

`scripts/ui/portrait-blood.mjs`. A DOM overlay on the sheet's picture (a list of selectors, PF2e HUD's portrait included) and on Image Hover's element on `hoverToken`. `portraitBloodLevel` is 0 at 75% HP or more, rising to 1 when down, in eighths. Colour from the token's blood setting, and none for a token set to bleed nothing. World setting `bloodOnPortraits`, a row on the window's Blood tab since 4.16.0. Nothing is saved.

### The Blood button (4.6.0)

`PALETTES.blood` in `main.mjs`: one scene-control tool, `animaterBlood`, visible while any of `toolSplatBlood`, `toolClearBlood` or `toolBakeBlood` is on, opening a `DialogV2` with a button for each one that's on. They call `splatBloodHere`, `clearBloodEverywhere` and `bakeBloodHere`, as the old buttons did. *The list's line for Splat blood says "fresh blood"; the setting's text still says "old blood". It's the same action.*

### Blood art

Canvas, pixel-worked at a small size and upscaled, with fine spray drawn at full size. Cached per family, variant and colour.

| Family | Variants | Final px | Stain px |
|---|---|---|---|
| slash | 3 | 256 | 96 |
| pierce | 2 | 256 | 96 |
| blunt | 2 | 256 | 96 |
| drop | 4 | 40 | 40 |
| drip | 3 | 96 | 56 |
| patch | 4 | 160 | 80 |
| pool | 2 | 192 | 96 |

### Bake blood

Renders the blood layer once to a `RenderTexture` sized to the marks' bounds plus 4 px, with a long side of at most `BAKE_LARGEST = 4096`. It's saved as WebP at quality 0.97 to `worlds/<world>/animater-blood/`, under a name that's never reused. A Tile document is created on the viewed level, one `sort` below the lowest, and then the floor is cleared on every screen. The file and Tile persist with the world.

### Aftermath

Sprites with canvas art painted once. Shots and grounded birds are on `sortLayer` 650, and flies and airborne birds on 750.

`MOST_SPECKS = 36`, `MOST_BIRDS = 9`, `VULTURE_FROM = 3` squares. Since 3.8.4 `carrion` is in `SCREEN_ONLY`: only `carrionLocal` and quality rank 2 or more decide, and bodies aren't looked for on underground scenes. The engine's default `SHOT_CAP = 60` is overridden: `main.mjs` passes `cap: 40`.

Shots arrive by socket `stuck-shots`, at most 12 per message. Bodies are scanned every 2 s on each client. It's seeded by ids "so screens roughly agree", and nothing is saved.

### Ground marks

A container of sprites, one per blotch, from 256 px render textures, 4 variants per mark, made once a session with `PIXI.Graphics` recipes. An optional polygon mask clips to the area. A scorch adds a rim sprite that cools over 10 s. It's on `sortLayer` 650.

**Updates.** Each mark has a `nextAt`, and a holding mark is left alone.

**Caps.** 60 blotches, or 30 on Low, and Off draws none. Up to 12 blotches a mark. Lasting marks are passed over while their area lives.

**Data.** The mark rides on a Sequencer effect's `animaterMark` tag, so every client paints the same blotches and nothing is saved.

### Element reactions

One `PIXI.Graphics` per reaction, cleared and redrawn every frame from a seed, on `sortLayer` 800. `flare` and `arcs` are ADD. `MAX_REACTIONS = 6`. Each client works it out from the marks it holds.
