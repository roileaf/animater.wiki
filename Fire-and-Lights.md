# Fire and lights

Animater gives fire lights a body: a real flame, smoke, sparks and heat. A "fire light" means a light animated as a torch, flame or fire, or one you've set on yourself.

## The Flames button

**Where:** the lighting controls, GM only. It sets the options below on the selected lights, or on all of them if none are selected. Each choice can keep what's already there.

The same options are on each light: Light configuration → Light Animation → **Animater**.

| Field | Choices | What it does |
|---|---|---|
| **Flame** | Auto (fire lights), On, Off | A flame burning where this light stands. Turn it off where the map already draws its fire. |
| **Fire** | Auto (one flame), Torch or candle, Brazier or fire bowl, Campfire or bonfire | One tongue for a torch, a bed of flames across a brazier or campfire. |
| **Flame size** | Tiny (40%) to Huge (200%). Default: as its light. | Fit the sconce or bowl the map draws. |
| **Moths** | Auto, On, Off | Moths loop round it. Auto: every fire light in an underground scene. On: this light, on any map. |
| **Soot** | Auto, On, Off | The wall behind it blackened. Auto: a fire light against a wall in an underground scene. On: any light against a wall, anywhere. |
| **Smoke** | Auto, On, Off | Smoke rising from this light. |
| **Heat haze** | Auto, On, Off | The heat shimmer over it. |
| **Chimney smoke** | Auto, On, Off | A hearth in a room smokes from the roof above it while the roof is drawn. On always smokes above the roofs, like a forge. Off never. |

![Animater section of Light configuration](images/light-config-animater.png)

*The Animater section of Light configuration, with test values.*

## Fire on creatures

A creature whose own light burns holds a small burning torch in its square, or carries a hanging lantern. A creature lit by a Light spell has an orb floating at its shoulder. In each case its light comes from what it holds.

Token configuration has two fields for this:

| Field | Choices |
|---|---|
| **Animater light held on** | Right side (default), Left side, Nothing drawn (light from the middle) |
| **Animater light shown as** | Auto, A torch, A lantern, A glowing orb |

**Hide light icons on tokens** leaves that light's status icon off the token, since what it holds already shows it.

## Wind and draft

- **Flames in the wind:** out of doors, flames, torches and their smoke lean with the wind. Under a roof they feel none of it. The light itself never changes.
- **Flames in the draft:** where the air moves underground, flames lean and flicker harder. When a door opens on their way out, they gutter for a few seconds.

## Effects from spells

Fire, lightning and other glowing effects light the scene around them while they play, blocked by walls like any light. Each player can turn that off on their own screen, or see it as a steady glow without flicker. See [[Spell and Action Animations]].

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Flames on fire lights** | On | On | — | A light animated as a torch, flame or fire burns with a real flame where it stands (the held torch's own fire), flickering, leaning with the draft; for maps whose torches and braziers are drawn without fire. Light configuration → Animater → Flame turns it off for one light, or on for any light. Drawn at Balanced quality or better. |
| **Sparks from fires** | On | On | — | Every fire light (a light animated as a torch, flame or fire, or set to on in its Animater options) throws sparks now and then, rising on the heat, flaring and dying out; brightest in the dark. Drawn at Balanced quality or better. |
| **Dust in the light** | On | On | — | In dim and dark scenes, fine dust turns slowly in the air where the lights reach, a soft sparkle inside each light's glow that stops at the walls. Drawn at Balanced quality or better. |
| **Smoke above fires** | On | On | — | Every fire light (a light animated as a torch or flame: braziers, campfires, a carried torch) sends up a thin trail of smoke that rises, sways and thins out. A bigger fire smokes more. Drawn at Balanced quality or better, only for fires you can see. |
| **Smoke amount on my screen** | — | 1 | 0.25 to 2 | How much smoke fires send up on this screen: 1 as drawn, less for a lighter screen, more for a smokier one. |
| **Heat haze over fires** | On | On | — | The air above every fire light (a light animated as a torch or flame: braziers, campfires, a carried torch) shimmers with heat. Uses map distortion, so it shows at Full quality with Map distortion on. |
| **Creatures hold their torches and lanterns** | On | On | — | A creature whose own light burns (a light animated as a torch or flame) holds a small burning torch in its square: a flickering flame that leans back as it walks, its smoke rising from the flame. One holding a lantern carries it hanging from its hand instead, swaying. Either way its light comes from what it holds, not its middle. Drawn at Balanced quality or better. |
| **Light spells float as orbs** | On | On | — | A creature lit by a Light spell (PF2e’s Light or Everlight, D&D’s Light) has its light float at its shoulder as a small glowing orb, bobbing gently in the light’s own colour, the light coming from the orb. Drawn at Balanced quality or better. |
| **Hide light icons on tokens** | On | — | — | A creature drawn holding its torch or lantern, or with a Light spell orb at its shoulder, leaves that light’s status icon off its token (the lit torch, Spell Effect: Light): what it holds already shows it. Off: the icons stay. Only while held lights or light orbs are drawn. |
| **Flames in the wind** | On | On | — | Out of doors, flames, torches and their smoke lean with the wind, swelling in the gusts and pressed low by the strongest. Under a roof or in a room they feel none of it. Never changes the light itself. Drawn at Balanced quality or better. |
| **Flames in the draft** | On | On | — | Where the air moves ("Drafts"), the flames of fire lights lean with it and flicker harder; when a door opens on their way out they gutter for a few seconds, then settle. Drawn at Balanced quality or better. |
| **Effect lighting** | On | On | — | Fire, lightning and other glowing effects light up the scene around them while they play (lasting areas and auras until they end), blocked by walls like any light. |
| **Effect lighting in daylight** | On | — | — | Also add a soft coloured glow around effects in fully lit scenes. |
| **Flickering and flashing effect lights** | — | On | — | Turn off to see effect lights as a steady glow, without flicker or strobe. |

## Limits

- **Heat haze over fires** uses map distortion, so it shows only at Full quality with **Map distortion** on.
- Most of the others are drawn at Balanced quality or better. See [[Performance and Quality]].
- Bad air (see [[Caves and Underground]]) makes fire lights reach less far.
- With PF2e Visioner, effect lights only count as lighting creatures if you turn on **Effect light reveals creatures**. See [[Integrations]].

## See also

[[Sun Moon and Shadows]] · [[Caves and Underground]] · [[Scene and Region Options]]

## Technical details

*For developers and the curious. Read from the 3.2.2 code, with 3.3.0's changes added, and not run or measured.*

**Source:** `scripts/engines/motion/` `lamp-air.mjs`, `held-torch.mjs`, `held-lantern.mjs`, `light-flames.mjs`, `light-orb.mjs`, `fire-smoke.mjs`, `flame-wind.mjs` and `wall-reach.mjs`, and `scripts/engines/lighting/` `effect-lights.mjs` and `light-host.mjs`.

**Quality.** Most use rank at least 2 with the world and `...Local` switches: on at Full, Light and Balanced, off at Low and Off, with no simplified variants. Effect lights differ, as described below.

### Sparks, dust and draft flames

`createLampAir` is one full-scene `PIXI.Mesh`, ADD, output alpha 0, in `glowRoot` and clipped to sight. There are no CPU particles.

- **Limit:** `MAX_FIRES = 24`, passed as `uFires[24]`, `uReachA[24]` and `uReachB[24]`.
- **Samplers:** 3, `uLit`, `uDraft` and `uDraftWas`.
- **Mask:** `uLit` at `min(0.25, 2048 / longest side)`: each light is 6 stacked circles masked by its lit polygon, blurred by 2.
- **Rebuild:** debounced by 400 ms on light and wall changes.
- **Per frame:** the clock and `uDraftMix`. `look` is throttled to 250 ms, or 50 ms near a gust.
- **Which fires:** fire lights within 2 squares of the view, nearest first, cut to 24.

*Comment and code differ:* the header says "a dungeon of torches costs what one does". The shader loops over `uCount` fires with distance skips, so the cost is bounded, not constant. *It also appears a token's own light is never counted as a fire here, so a carried torch throws no shader sparks. Read from the code, not tested.*

### Smoke in the air

A second mesh sharing that geometry, Normal blend, premultiplied, on `sortLayer` 760. Samplers: `uSmoke`, `uFill`, `uDraft` and `uDraftWas`. `uFill` comes from `createSmokeAir` in `indoor-air.mjs`, stepped at most every 0.25 s. It's shown only in underground scenes.

### Plumes above fires

`fire-smoke.mjs` is CPU particles, one `PIXI.Sprite` per puff from a shared soft disc.

- **Limits:** `SMOKE_CAP = 320` per engine, `SMOKE_FIRES = 24`, at most 3 puffs per fire per tick.
- **Rate:** `10 * sqrt(size)` puffs a second, with time scaled by `fireSmokeAmount`.
- **Layers:** `vaporRoot` at `sortLayer` 900, and chimneys on `chimneyRoot` at 1099, just above the highest tile.

### Held torches and lanterns

Each torch is one `PIXI.Mesh` quad with the flame shader, plus `PIXI.Graphics` for handle, ghost, glow and sparks. The shader runs 2 `fbm` calls of 5 octaves per pixel, with no samplers. Glow and sparks are ADD. The handle is rebuilt only when the pose changes, while glow and sparks redraw per frame.

Lanterns reuse the flame shader, with `PIXI.Graphics` parts. `inside` and `halo` redraw per frame, while iron and glass redraw only on a size change. Both use `torchLightRoot`, `zIndex` 250 in `canvas.interface`.

**Moving the real light.** `installTorchLight` wraps `Token.prototype._getLightSourceData` on the client, so a held light's `x, y` moves to the flame, lantern glass or orb. Walls, radius and animation stay Foundry's.

### Flames on map lights

Per fire, a container of flame meshes from `flameMesh` plus two sprites from one shared 64×64 radial texture. Torch has 1 tongue, brazier 3, bonfire 5. Per frame it only sets uniforms and sprite properties, with no `Graphics` redraw, and a comment says redrawing shapes "made the garbage that stalled the canvas". Sync runs every 500 ms, or 100 ms near a gust. No cap on the number of map flames was found.

**Visibility.** Foundry's `testVisibility`, then `flameCovered`. A map's foreground picture hides a fire only if it covers at least `FIXTURE_AROUND = 6` of 8 surrounding points.

### Light orbs

A `PIXI.Mesh` with `ORB_FRAG` (`fbm` 4 octaves, no samplers), plus 4 `PIXI.Graphics` motes per orb, ADD. Dancing Lights makes 4 wisps, and other lights 1. The orb shader isn't in the warm-up list.

### Wind and walls

`flame-wind.mjs` is pure and outputs `{ lean, dip, drift }`. *Comment and code differ:* its header says nothing here changes a real light, which holds for that file. But `gutterFlames` in `main.mjs` adjusts `anim.intensity`, `speed` and `seed` on the live Foundry light source's `animation` object on this client. The document isn't changed.

`wall-reach.mjs` casts 8 octants with a 3-ray fan each, default 4 squares. A wall counts if `move > 0`, so movement restriction, not light restriction, is what stops sparks and smoke.

### Effect lights

No Animater shader here: each is a Foundry light source from `CONFIG.Canvas.lightSourceClass`, drawn by Foundry's lighting.

- **Planning:** the client that starts an animation plans once in `effect-lights.mjs`, and the plan travels as `animaterLight` on the Sequencer effect's data. `perAnimation = 3` spot lights plus 3 flight glows. Radius is clamped to `MIN_SQUARES = 1` and `MAX_SQUARES = 12`.
- **Host:** `max = 8` lights per client. When full, a new one-shot is skipped.
- **Per frame:** `source.data.alpha` and `luminosity` are written and `source.refresh()` is called, keeping the wall polygon. Changes under `LEVEL_STEP = 0.002` are skipped. At most one `canvas.perception.update` per frame.
- **Saved:** nothing.
- **Quality:** no check in the host. Lights ride tier 0 effects, which reach every level but Off.
