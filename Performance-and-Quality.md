# Performance and quality

Each player chooses for themselves, so one slow computer doesn't change what anyone else sees.

## Animation quality

**Where:** **Animation quality (this device)**, in Configure Settings and the Look & light tab. Default: Full. It's the first thing to change on a slow computer.

| Level | What that player sees |
|---|---|
| **Full** | Every layer, token motion and token filters. |
| **Light** | Every layer and token motion, without blur, glow or token filters. |
| **Balanced** | Skips decorative layers and token filters. Up to 3 persistent effects per token. |
| **Low** | Only the main effect of each animation, one effect per token, plus token motion. |
| **Off** | No Animater visuals or sounds on this client, as the setting itself says. |

The player who starts an animation only sends optional layers to viewers whose level allows them, so slower computers never load footage they won't show.

![Animater settings with Animation quality at the top](images/settings-look-and-light.png)

*A test world's window: values shown may differ from the defaults.*

### What each level draws in the world

| Feature | Full | Light | Balanced | Low |
|---|---|---|---|---|
| Map distortion, heat haze, heat shimmer | Yes | No | No | No |
| Camera shake, kill-cam | Yes | Yes | No | No |
| Tokenshade filters | Yes | No | No | No |
| Moving water | Full | Full | Simpler | No |
| Floor looks | Full | Fewer torches | Sun, moon and two lights | Still |
| Most world effects (idle life, smoke, wildlife, wall shadows, Tavern murmur and more) | Yes | Yes | Yes | No |

The window shows a note on a row when your quality level never draws it. Full and Light also paint floors at twice the resolution, while Balanced and Low keep the smaller size to save memory.

Features marked **Needs Tokenshade token filters on** need Full. That covers Weather on creatures, Region looks, Creatures lit by their surroundings, and Heat and cold around creatures.

## Faster animations

**Faster animations (this device)** is on by default. It patches Sequencer in memory (its files are untouched) so every Sequencer effect in the world costs less per frame, for every module using it:

- The animation engine runs without per-frame allocations.
- Attached effects only recompute when something they follow moved.
- Positional sounds reuse their area and muffling until something changes.
- Effects with filters or masks aren't drawn while out of view.

It also works ahead for your screen. The next creature's weapons load before its turn, copies of an effect aimed at several targets start a frame apart, and small decorative layers you couldn't see at your zoom are skipped. Skipping never drops a spell's main hit.

**If an effect from any module looks wrong, turn this off first.** If an effect trails behind a token that another module moves, lower **Faster animations: position recheck** instead.

To measure it, run this with the setting on and again with it off (console):

```js
await game.modules.get("animater").api.sequencerSpeedups.profile(10)
```

Single patches can be switched too, for example `game.modules.get("animater").api.sequencerSpeedups.set("sound", false)`.

## If it's still slow

Work down this list on the slow computer:

1. Lower **Animation quality**. Balanced removes Tokenshade and map distortion.
2. Turn off what you don't need with its **My screen** switch, such as **Moving water on my screen** or **Region steps on my screen**.
3. Lower **Smoke amount on my screen**.
4. As GM, consider **Aura style** set to Tokenshade (its own description calls it lighter on slower computers), or **Auras outside combat** set to hide them until combat.

**Energy blasts** are heavy on the graphics card for the few seconds they play, whatever the quality.

The weather on the map is drawn in one pass on the graphics card, so a blizzard costs what a drizzle does.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Animation quality (this device)** | — | Full | Full / Light / Balanced / Low / Off | Lower this on slower computers. Applies only to what you see; other players keep their own setting. |
| **Faster animations (this device)** | — | On | — | Makes animations cheaper for your computer to draw, with no change in how they look. Covers every module that plays animations through Sequencer, not only Animater. In combat it also loads the next creature’s animations ahead of its turn, and it skips tiny details you could not see at your current zoom. Only your screen is affected. Turn this off if an animation from any module looks wrong. |
| **Faster animations: position recheck (frames)** | — | 30 | 1 to 600 | How often effects and sounds that follow a token double-check where it is, even when nothing seems to have moved. 30 frames is about half a second. Lower it if an effect trails behind a token that another module moves. |
| **Minimize Animater during canvas playback** | — | On | — | Local preview and Play at table minimize the Animater window while the animation runs, then restore it. |

## How far this was checked

The table above comes from setting text and code, and wasn't measured. No frame-rate numbers are given because none were measured for this wiki.

## See also

[[How Settings Work]] · [[Troubleshooting and FAQ]]
