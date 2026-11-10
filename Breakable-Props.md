# Breakable props

*Not yet released (in the changelog's Unreleased section). Read from the code, not tested live.*

Prop tiles break in a fight: barrels, crates, pots, bottles, furniture, lanterns, braziers, statues, webs and bushes. Doors and windows can break too. A broken prop's own picture comes apart into pieces that stay on the floor, with a mark for the damage and whatever it held spilled round it.

Nothing breaks until you turn it on for a scene. Animater never damages a creature: when a keg explodes or a statue falls on someone, the GM is told who was there and decides.

## Turning it on

**Where:** Scene configuration → Animater → **This place**.

| Field | Default | What it does |
|---|---|---|
| **Breakable props** | Off | Prop tiles on this scene break from spells, shoves and missed swings, and leave wreckage. |
| **Chance a miss breaks a prop (%)** | 25 | The chance a plain miss breaks the prop or window beside its target. A critical failure always breaks it. |
| **Doors and windows break** | On | With Breakable props on, doors can break, and so can walls marked as breakable windows. |
| **Rubble is difficult terrain** | Off | A toppled statue or pillar leaves rubble that costs double to walk through. Each tile can say otherwise. It's read when the statue falls, so changing it later leaves rubble already there as it is. |
| **Repair** | | The **Repair broken props** button. GM only. See [Repairing](#repairing). |

A GM has to be connected for anything to break. A player's break is asked of the GM's screen, which checks it again before it happens.

## Setting up a prop

**Where:** Tile configuration → **Overhead** tab → **Breakable prop**.

| Field | Choices | What it does |
|---|---|---|
| **Material** | Automatic, Wood, Glass, Clay, Metal, Stone, Plant, Won't break | What it's made of decides what breaks it. Automatic guesses from the file name and shows its guess, such as "Automatic (wood)". |
| **Breaks as** | Automatic, Shatter, Collapse, Topple, Burn away | How it comes apart. Automatic: furniture collapses, stone statues and pillars topple, plants burn away, the rest shatter. |
| **Rubble is difficult terrain** | Scene default, Yes, No | Shows only while it breaks as Topple. |
| **Contents** | Automatic, Nothing, Water, Wine, Oil, Grain, Loose goods, Books, Potions, Lamp oil, Black powder | What spills when it breaks. |
| **Burst (squares)** | 1 to 4, default 2 | Shows only for Black powder. How far its explosion reaches. |
| **Light prop** | Automatic, Yes, No | Whether the lights on it go out when it breaks. |
| **Tips over instead of breaking** | Automatic, Yes, No | A shove knocks it over instead of breaking it, as with a brazier. |

### What the file name tells it

Automatic reads whole words from the file name, so `Old_Barrel.webp` and `OldBarrel.webp` both say "barrel". Folders and the extension are ignored.

| Words in the name | Guess |
|---|---|
| table, chair, bench, stool, shelf, bookshelf, bookcase, desk, bed, cabinet, wardrobe | Wood, and it collapses. A furniture word wins over any other, so "Shelf_Potions" is a wooden shelf. |
| barrel, crate, box, chest, cart, keg, plank, wood, wooden, torch | Wood |
| bottle, glass, jar, vial, potion, flask, window, lantern, lamp | Glass |
| pot, vase, urn, amphora, ceramic, clay, jug | Clay |
| metal, iron, steel, cage, brazier, candle, candelabra, chandelier | Metal |
| stone, rock, statue, pillar, column, obelisk | Stone. A statue, pillar, column or obelisk of stone topples. |
| web, cobweb, spiderweb, vine, ivy, bush, shrub, hedge, thicket, brambles | Plant, and it burns away |

Some words only match in one form. "barrel" matches but "barrels" doesn't, so a tile that shows **Automatic (won't break)** may just need its material picked by hand.

The other guesses:

- **Contents:** Books for book, bookshelf, bookcase or library. Potions for potion, apothecary, alchemy or alchemist. Lamp oil for lantern or lamp. Black powder for powder, gunpowder or explosive.
- **Light prop:** Yes for brazier, lantern, lamp, candle, candelabra, torch or chandelier.
- **Tips over:** Yes for brazier.

### What counts as a prop

With **Material** on Automatic, a tile isn't a prop when:

- nothing in its name gives a material,
- it's more than 3 squares on its longer side (6 for a plant), since that is more likely a floor or roof piece, or
- it's an overhead tile or a roof.

Picking a material by hand makes any of these a prop. A hidden tile never breaks.

## What breaks a prop

| Cause | What happens |
|---|---|
| **An area spell** | Once its damage is rolled, every prop whose middle is inside the placed area breaks, if the damage type breaks its material. The area has to be placed first, and its damage rolled within 10 minutes. It breaks as the spell's animation lands. |
| **A missed melee strike** | The prop beside the target nearest the line of the swing can break, never one on the attacker's side, if the weapon's damage type breaks it. A critical failure always breaks it. A plain miss breaks it by the scene's chance. |
| **A creature forced into it** | A finisher's knockback, a push, or an Energy blast that shoves. The creature smashes through, and the prop's walls don't stop it. |
| **A charge** | An animation's charge, roll, dodge or lunge that carries a token through a prop breaks it as the token gets there. A leap goes over. |
| **A powder keg** | Its blast breaks every prop in its burst, whatever the material. |

A creature only breaks a prop ahead of it. One it starts out standing on, or one beside it that it moves away from, stays whole.

### Which material breaks from what

| Material | Damage that breaks it | A creature forced into it |
|---|---|---|
| **Wood** | Bludgeoning, slashing, fire, electricity, force | Any size |
| **Glass**, **Clay** | Bludgeoning, piercing, slashing, fire, cold, electricity, acid, sonic, force | Any size |
| **Metal** | Bludgeoning, force, acid | Large or bigger |
| **Stone** | Force | Large or bigger |
| **Plant** | Fire. Slashing too, for a web or vine. | Never |
| **Won't break** | Nothing | Never |

A creature's size here is its token's width in squares: 2 or more is Large or bigger.

## How things break

| Style | What you see |
|---|---|
| **Shatter** | The picture breaks into pieces that fly a little way from the blow and stay where they land. Glass and wood break into many shards, clay into a few, metal and stone into two or three. |
| **Collapse** | Furniture folds into long planks along its length, keeping its outline. Tables, chairs, benches, stools, desks and beds leave leg stubs at the corners. |
| **Topple** | Needs force, or a shove big enough to break stone. Otherwise it shatters. See [Statues](#statues-and-rubble). |
| **Burn away** | Needs fire, and burns across from the side it came from, leaving ash. Otherwise it shatters. |

The mark on the floor shows the damage: a scorch for fire, frost for cold, a stain for acid, a burn for electricity, and dust for anything else. Fire also darkens the pieces, and cold frosts them. Thrown pieces, spills and burning oil stop at the first wall in their way.

Each break has a sound for its material, plus a splash for water, wine or oil, and falling books for books.

### Contents

- **Water**, **Wine**, **Oil**, **Grain**, **Loose goods:** spill round the wreck.
- **Books:** pages and books slide off.
- **Potions:** coloured glass and stains.
- **Lamp oil:** spills, and catches when the break was fire or put out a lit light on the prop. It burns for about a minute as a real light, with flames and smoke, then leaves a scorch.
- **Black powder:** see [Powder kegs](#powder-kegs).

### Lights going out

A prop set as a **Light prop** puts out the visible lights standing on it, within a quarter square of its edge, on its level. Repair lights them again.

### Braziers tipping over

A prop that **Tips over instead of breaking** is knocked over by any shove, of any size. Its lights go out (a brazier is a Light prop too), its hot coals scatter and glow for about 10 seconds, and it clatters as metal does. Spells and blows still go by its material.

### Powder kegs

A keg holding **Black powder** explodes from fire, electricity or another blast. Every prop, door and window whose middle is inside its **Burst (squares)** breaks, nearest first, on the keg's level. Doors set to **Never** and windows set to **Won't break** stay whole. A row of kegs sets each other off in turn, and each keg goes off once.

Anything else that breaks a keg, an axe say, spills the powder instead. A fire spell whose area later covers the spill sets it off.

Creatures aren't hurt. The GMs are whispered the burst's size and the names of the creatures inside it.

### Statues and rubble

A stone statue, pillar, column or obelisk set to topple falls away from the blow. It lies along a strip about 1.4 times its longer side, as wide as its shorter side, and breaks into chunks there, leaving a broken stump on the plinth. A blast or other damage shatters it instead.

With **Rubble is difficult terrain** on (the tile's choice, else the scene's), the strip becomes a region where walking costs double. Other kinds of movement keep their cost.

Creatures under it aren't hurt. If any stand under the fall, the GMs are whispered their names.

### Plants

A **Plant** burns away from fire, whatever **Breaks as** says, with flames running across it and embers rising, and leaves ash. A web or vine is also cut in two by slashing, and the halves sag apart. Cutting makes no sound.

## Doors

Doors break once the scene has **Breakable props** and **Doors and windows break** on. Every door and secret door can break unless you say otherwise, locked ones too.

**Where:** Wall configuration → **Breakable**. These fields show while the Door Type is a door or a secret door.

| Field | Default | What it does |
|---|---|---|
| **Breakable door** | Automatic (on when the scene has Breakable props) | **Never** keeps this door whole. |
| **Material** | Wood | Wood, Metal or Stone. |
| **Can be forced open** | On | Whether a creature can force it open from the door. |
| **Force open DC** | Blank: by material | Your own DC, 1 to 60. Daggerheart calls it **Force open Difficulty**. Draw Steel has no DC. |

### What breaks a door

| Cause | Wood | Metal or stone |
|---|---|---|
| An area spell over the door's middle | Bludgeoning, slashing, fire or force | Force only |
| A creature forced or charging through it | Large or bigger | Huge or bigger |
| A powder keg's burst | Yes | Yes |
| The GM's **Shift+right-click** on its door control | Yes | Yes |
| Forcing it open | Meeting the DC | Meeting the DC |

A broken door becomes an open gap: creatures, sight, light and sound all pass. A dark, ragged hole is drawn over the painted door, with splintered stubs at both ends and planks thrown through to the far side. A wooden door bursts with a crash, a metal one clatters, and a stone one falls like stone.

### Forcing a door open

| System | The roll | Wood | Metal | Stone |
|---|---|---|---|---|
| PF2e, SF2e | The Force Open action (Athletics) | DC 15 | DC 20 | DC 25 |
| D&D 5e | Strength (Athletics) | DC 15 | DC 20 | DC 25 |
| Daggerheart | A Strength roll | Difficulty 13 | Difficulty 16 | Difficulty 19 |
| Draw Steel | A Might test | Tier 2 or 3 | Tier 3 | Tier 3 |

- **A player** right-clicks a closed or locked door. Their token has to be within one square of the door: the selected one, or with none selected, their only token beside it. Not while the game is paused.
- **The GM** selects a token beside the door and **Alt+right-clicks** the door.

A box asks, in the system's words, for example "Force it open? Athletics vs DC 15", then rolls the check. The GM's screen judges the roll against the door's own DC, and a roll that meets it breaks the door. In PF2e and SF2e that means a success or a critical success. In Daggerheart a critical always forces the door. Each roll breaks one door at most.

Players see the DC only when the system lets them: PF2e's and SF2e's setting for showing DCs, or D&D 5e's challenge visibility. The GM always sees it.

In PF2e and SF2e, a Force Open rolled from the character sheet counts for the closest closed door that can be forced open, within one square of the token, against that door's DC.

Other game systems have no Force open roll here. The GM smashes the door with **Shift+right-click** instead.

## Windows

**Where:** Wall configuration → **Breakable**. On a wall with no door, tick **Window** and leave **Material** on **Glass**. **Won't break** keeps it whole. This is separate from the [[Windows and Doors]] choice of what light a window lets through.

A breakable window breaks from:

- an area spell over its middle, of bludgeoning, piercing, slashing, fire, cold, electricity, acid, sonic or force damage,
- a creature of any size forced or charging into it,
- a powder keg's burst,
- a missed melee strike beside the target, never on the attacker's side, if the weapon's damage type breaks glass,
- a ranged attack whose missed shot flies into it. It has to be the first window on the path the miss animation shows, and it breaks as the shot gets there.

A miss goes by the scene's chance, and a critical failure always breaks it. The GM's Shift+right-click and Force open are for doors only.

A broken window lets sight, light and sound through but still blocks movement. The pane goes dark with glass teeth left in the frame, and shards fan out past the wall.

*Read from the code, not tested live:* if the wall is also one of Animater's windows that open and close, that window's own state still decides light, sight and sound. A shut wooden window or shutters still block the view after breaking, until opened.

## What everyone sees

The break plays on every screen at once, with its sound. The tile itself is hidden, so players see only the wreckage. Walls drawn inside the prop's tile, both ends within it, stop blocking, so a broken crate no longer stops anyone or blocks sight. Doors and breakable windows are never counted as a prop's walls: they break by their own rules.

The wreckage stays until it's repaired, through reloads, and every screen lays it out the same way.

## Levels

On a scene with levels, a prop, door or window breaks only from something on its own level, and its wreckage shows only on that level. A tile that names no level is on every level.

## Repairing

- **Repair broken props**, in Scene configuration → **This place**, or the same button in the Animater controls, puts the whole scene back after asking. Broken props show again and their walls block again. Doors come back as they were, so a locked door is locked again. Windows are mended, the lights that went out are lit, rubble regions go and burning oil goes out.
- **Unhiding one broken tile** puts just that prop back, with its walls, lights and rubble.
- **Deleting a broken tile** gives its walls back.

If you edit a broken door's type or restrictions by hand, Animater forgets the break: its wreckage goes and Repair leaves your edit alone.

## What can't break

- A tile whose **Material** is **Won't break**, or that isn't a prop (see [What counts as a prop](#what-counts-as-a-prop)).
- Props painted into the map image, or flattened into one picture with others (FA Nexus's flattened tiles, say). They have no tile of their own.
- A hidden tile.
- A door set to **Never**, or a wall that isn't a door and isn't ticked as a breakable **Window**.
- Anything on a scene without **Breakable props**, or without a GM connected.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Show the Repair broken props button** | — | On | — | In the Animater controls, for the GM: unhides every broken prop in the scene and puts its walls, doors and windows back, as the scene configuration's Repair button does. *(GMs only.)* |

Everything else is set per scene, per tile and per wall, as above.

## See also

[[Windows and Doors]] · [[Fire and Lights]] · [[Scene and Region Options]] · [[Recipe Studio and Finishers]]

## Technical details

*For developers and the curious. Read from the Unreleased code, and not run or measured.*

**Source:** `scripts/engines/props/` (pure rules and drawing), `scripts/ui/prop-config.mjs` (the Tile, Wall and Scene fields), and the wiring in `scripts/main.mjs`.

### Where it's stored

| Document | Flags | Notes |
|---|---|---|
| Scene | `flags.animater.breakableProps`, `propMissChance`, `breakWalls`, `rubbleDifficult` | `breakWalls` counts as on unless it's `false`. |
| Tile | `flags.animater.prop.material`, `style`, `contents`, `light`, `tips`, `burst`, `rubble` | Blank means Automatic, guessed by `propGuesses` in `prop-traits.mjs`. |
| Tile, broken | `flags.animater.prop.broken` | The note: seed, cut angle, where the blow came from, pattern, mark, the walls it opened, the lights it put out, and for kegs `powder` and `burst`, for toppled statues the rubble `region`. `readNote` clamps everything read back. |
| Wall | `flags.animater.breakWall.door`, `material`, `forceOpen`, `forceDC`, `window` | The window group's Material is submitted as `windowMaterial` and merged into `material` by `wallBreakFormMerge`, by the Door Type saved. |
| Wall, broken | `flags.animater.breakWall.broken` | Its `restore` keeps the wall's `door`, `ds`, `move`, `sight`, `light` and `sound` (a window only `sight`, `light`, `sound`), which Repair writes back. A Force Open break keeps the chat message's id. |

### Who decides

Every break is a request. The client that rolled or moved builds a note and emits `prop-break` or `prop-wall-break` on the module socket. The active GM's client runs `validBreakRequest` or `validWallBreakRequest` against its own documents and writes the result. Only the seed, the cut angle and the blow's origin are taken from the requester. Material, walls, lights, style, lamp-oil fire, powder and rubble are all decided on the GM's side. Without an active GM nothing breaks.

Checks include the scene switches, the sender viewing the scene, the material rule (`canBreak`, `canBreakWall`), the cause fitting where things stand, and the level (`onLevel`). A slam's path may be at most `PATH_SQUARES = 12` squares long. A placed area is remembered for `AREA_TTL_MS = 600000` (10 minutes) waiting for its damage roll. A plain miss is rolled by the GM against `propMissChance`, 25 by default. A blast can only come from the GM, from a keg whose note says it exploded.

### Numbers

| Constant | Value | File |
|---|---|---|
| `MAX_SIDE` | 3 squares, 6 for a plant | `prop-material.mjs` |
| `BIG_SLAM` | 2 squares (Large) for metal and stone props | `prop-material.mjs` |
| Door slams | wood 2 squares, metal and stone 3 | `wall-break.mjs` `canBreakWall` |
| `BURST_DEFAULT` | 2 squares, clamped 1 to 4 | `prop-traits.mjs` |
| `BURN_MS` | 60000 ms of burning lamp oil | `prop-lights.mjs` |
| `COAL_MS` | 10000 ms of glowing coals | `prop-tip.mjs` |
| `TOPPLE_REACH` | 1.375 times the longer side | `prop-topple.mjs` |
| Default DCs | d20 systems 15/20/25, Daggerheart 13/16/19, Draw Steel tiers at 12 and 17 | `force-open.mjs` |
| Force Open reach | 1 square from the token's footprint | `force-open.mjs` |
| Lights on a prop | centre within the tile grown by a quarter square | `prop-lights.mjs` |

### Walls, lights and regions

A prop's own walls (`prop-walls.mjs`) are non-door walls with both ends inside the tile's turned bounds, not breakable windows. Breaking opens them; undoing restores only the ones named in the note that no other broken tile still names. A forced move ignores them, so the mover passes through.

Burning lamp oil is a temporary AmbientLight with `flags.animater.propFire = {tileId, until}`. The active GM puts out stale ones on load. Rubble is a Region with a `modifyMovementCost` behaviour doubling walking only, flagged `propRubble` with the tile's id.

### Force Open

A roll from the door carries `flags.animater.forceOpen = {wallId, dc, tokenId}`. Where the system's roll API takes no message data (PF2e/SF2e's `game.pf2e.actions.forceOpen`, Daggerheart's `rollTrait`), the next matching chat message from that actor is stamped in `preCreateChatMessage`, for up to 120 s. A PF2e or SF2e sheet roll is recognised by the `action:force-open` roll option and goes to `closestForcedDoor`. The GM ignores any DC in the message and judges against the wall's own (`forceOpenResult`).

The door control's `_onRightDown` is wrapped at `setup`: the GM's Shift+right-click smashes, a player's right-click or the GM's Alt+right-click forces open, and anything else goes to Foundry's own handler.
