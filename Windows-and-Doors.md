# Windows and doors

## Windows that open

Animater has three window types that open and close with a control on the map, like a door's.

**To make one:** Wall configuration → **Animater window** → **Window**. Setting a type makes any wall a window, even a solid one.

| Type | Shut | Middle stage | Open |
|---|---|---|---|
| **Wooden window** | Stops light, sight and sound | None | Lets light, sight and sound through |
| **Wooden shutters** | Stops light, sight and sound | **Slats open:** you can see out, and light shows in bands. Sound and, by the rules, light still stop. | Lets light, sight and sound through |
| **Glass** | Light and sight come through. Sound doesn't. | None | Lets light, sight and sound through |

Wooden shutters take three clicks to go round: shut, slats open, open, then shut again.

**The bands of light through shutters are only a look.** They show by day and night, but by the rules the light stops at the shutters.

Air and fog also come through only when a window is open.

![Wall configuration with the Animater window section](images/wall-window-setting.png)

*The Window choice in Wall configuration, set to Wooden shutters.*

![Window icons on a hut: open shutters, shut glass and an open wooden window](images/map-windows.jpg)

*Window controls on the map at 3.2.2. Top: Wooden shutters, open. Right: Glass, shut. Bottom: Wooden window, open.*

### Who can use them

| Who | When |
|---|---|
| **GM** | Always, unless it's locked. |
| **Players** | They need Foundry's permission to use doors, the game not paused, and one of their creatures within reach: 1.5 squares past its edge. Otherwise they're told they're too far away. |

**The GM's right-click locks one shut or unlocks it**, as on a door. Locking also shuts it. A locked window won't open for anyone until the GM unlocks it, and clicking it says it's locked.

### What they don't change

- **The wall's own settings are left as they were.** Change the window type back to Auto and the wall is as you set it.
- **Movement is never affected.** It stays as the wall has it, so a wall that stops creatures still stops them with the window open.
- Windows make no sound of their own.

The icon shows each window's type and state, with no box or border round it, and a locked one shows a padlock.

### Other window choices

These choose how light passes but don't open and close:

| Choice | What it does |
|---|---|
| **Auto (Foundry's window: glass)** | Foundry's window walls count as glass. Other walls aren't windows. The default. |
| **Empty frame: always open** | Lets all the light through. |
| **Curtained** | A dim, soft light, spread wide and short, in which creatures cast only faint shadows. |

Walls set to the older *Glass, fixed* or *Shuttered, fixed* keep showing that choice, but new walls can't pick them.

### Light through them

See [[Sun Moon and Shadows]]. Sunlight shines in by day and a lit room's glow spills out at night, in the colour of the light in the room. The glow only comes from a light that actually reaches the opening, and it stops at any wall outside. A wall just beyond an opening keeps sun and lightning out, and a lightning flash only lights the windows and open doors facing the strike.

## Doors

### Things bursting through

Wall configuration → **Animater door** → **Bursting through** sends creatures through a door as it opens, from the far side and over whoever is nearest.

| Field | Choices |
|---|---|
| **What** | Nothing (default), A flock of bats, A run of rats |
| **When** | The first time it opens (default), Every time it opens |
| **How many** | Few, Some (default), Many |

Once a door's creatures have gone, set it to Nothing and back, or to Every time, to send them again.

### Air and light through doors

- **Drafts:** the air flows through open doors toward the way out, in underground scenes. See [[Caves and Underground]].
- **Fog and mist** creep through open doors. See [[Weather Panel]].
- **Tavern murmur** spills out through an open door. See [[Sounds and Voices]].
- **Light through windows** and **Warm light from windows** also use open doors.

## Other wall options

| Field | Where | What it does |
|---|---|---|
| **Casts no shadow** | Animater shadow | No shadow in sunlight. |
| **Shadow top**, **Shadow bottom** | Animater shadow | The wall's height for shadows. Hidden when the Wall Height module is on. |
| **Wildlife passes through** | Animater wildlife | Animals treat this wall as if it weren't there: a thicket a character can't get through, say. Creatures, sight and light aren't changed. |

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Bats and rats bursting through doors** | On | On | — | A door set to it (Wall configuration → Animater door) sends a flock of bats or a run of rats through as it opens, over whoever opened it, with their sounds. Drawn at Balanced quality or better. |
| **Light through windows** | On | On | — | The sun shines through windows and open doors onto the floor inside, in from where it stands: short shafts at noon, long golden ones at dawn and dusk, silver under a bright moon. Shows only under a roof, a region that keeps the weather out (as for snow and rain). Drawn at Balanced quality or better. |
| **Warm light from windows** | On | On | — | At night a lit room's light spills out of its windows and open doors onto the ground outside, in the light's colour, further the brighter the room. A room is a region that keeps the weather out; any light inside it that reaches the window lights it. Drawn at Balanced quality or better. |

The window types themselves have no on-off setting.

## Limits

- The three opening types need a GM connected for a player's click to take effect, because the GM's screen makes the change. A player's request is checked again there.

## See also

[[Sun Moon and Shadows]] · [[Scene and Region Options]]

## Technical details

*For developers and the curious. Read from the 3.2.2 code, with 3.3.0's changes added, and not run or measured.*

**Source:** `scripts/engines/motion/window-state.mjs` and the wiring in `scripts/main.mjs`. Light through windows is on [[Sun Moon and Shadows]].

### How a window changes vision without changing the wall

The state is saved on the wall document's flags: `flags.animater.window`, `windowOpen`, `windowSlats` and `windowLocked`. The wall's own `light`, `sight` and `sound` are never written.

Instead, `shapeWindowEdge` finds Foundry's working edge with `canvas.edges.get(doc.id)`, and `applyWindowEdge` assigns new values to it with `Object.assign`. `move` isn't in the assigned object, so movement stays as the wall has it.

| State | light | sight | sound |
|---|---|---|---|
| Any kind, open | 0 | 0 | 0 |
| Shutters, slats open | 20 | 0 | 20 |
| Wooden window or shutters, shut | 20 | 20 | 20 |
| Glass, shut | 0 | 0 | 20 |

Here `NONE = 0` and `NORMAL = 20`, matching Foundry's restriction values.

**Keeping it applied.** Foundry makes the edge anew when a wall changes, so at `setup` the module wraps `CONFIG.Wall.documentClass.prototype.initializeEdge` and reapplies after each call. `canvasReady` applies to every wall. On `updateWall` with a window flag it calls `doc.initializeEdge()` and then `canvas.perception.update` with the light, vision and sound rebuilds, because Foundry wouldn't re-check on a flag change alone.

Every client derives its edge from the synced flags, and the edge change itself is never saved. Only `woodWindow`, `shutterWindow` and `glassWindow` touch the edge. The other kinds affect only the drawn light.

**Bands through shutters.** With slats open, `light` stays 20, so by Foundry's rules the light stops there. The bands are drawn by the window light pass.

### Who may change it

`mayUseWindow` allows a GM, or a user with door permission, unpaused and within `WINDOW_REACH_SQUARES = 1.5` past the token's edge. A player's click emits a `window-toggle` socket message, and the active GM's client rechecks everything before writing.

### The icons

`drawWindowIcon` makes one `PIXI.Graphics` per window, in a container on `canvas.controls`, rebuilt on wall changes. Since 3.2.2 it has no box or border. Visibility is rechecked on `sightRefresh`.

### Wall shadows and windows

*`wallsHere` reads the wall document's `light`, not the edge, and `wallShadowStrength` doesn't look at `windowOpen`. So a window wall's sun shadow follows what the GM set on the wall, not whether it stands open. That comes from reading the code and wasn't tested.*

### Door bursts

`scripts/engines/motion/door-burst.mjs` uses a sprite and shadow per creature, plus a tail `PIXI.Graphics` for rats, reusing the vermin art. Rats and shadows sit on `sortLayer` 660 and bats on 1100. Paths are worked out once and followed by Catmull-Rom interpolation. Counts are small 8, medium 16, big 30. Every screen seeds from the wall id and `_stats.modifiedTime`, so flocks match. It needs rank at least 2.
