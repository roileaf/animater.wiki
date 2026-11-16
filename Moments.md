# Moments

*New in 4.4.3.*

Everything else Animater does, it does because it read the game: a hit landed, a condition took hold, the weather turned. That leaves one gap — the moment a GM needs the floor to shudder because the thing in the dark just moved, and no roll will ever tell Animater so.

**Moments** is that, and only that. It is a GM's dashboard of the effects Animater already draws, called by hand. A moment is shown on the screens you choose, it **writes nothing to the world**, and it stops.

![The Moments dashboard](images/moments-panel.png)

## Opening it

**Animater controls → Moments** (the wand). GM only, and you can hide the button in **Configure Settings → Animater → Show the Moments button**.

Drag the dashboard by its title bar to wherever suits you; where you leave it is remembered on that screen. Press a moment to call it; press it again to stop it.

## The moments

| | Moment | What it does |
|---|---|---|
| **The map itself** | **Shake** | One jolt, dying away. |
| | **Rumble** | A floor that will not keep still. |
| | **Lean** | The whole view tilts and sways. |
| | **Swim** | Nothing will quite come into focus. |
| | **Grey** | The colour drains out of the world. |
| | **Split** | The colours come apart at the edges. |
| | **Smear** | Everything drags a ghost behind it. |
| **Over the map** | **Pulse** | A wash of colour over everything. |
| | **Close in** | The edges close in, dark or in a colour of your own. |
| | **Grain** | The air is full of something. |
| | **Streak** | Lines of speed tearing past. |
| **At a place** | **Glow** | A light swelling where you put it. |
| | **Shock** | The map's own shockwave — the one a blast sends out, bending the ground and what stands on it. |
| | **Dust** | Dust shaken down from above. |
| **On what you picked** | **Sway** | What you picked rocks where it stands. |
| | **Bob** | It rides up and down, as on water. |
| | **Tether** | A line drawn between the things you picked. |

## Where it happens

This is the part worth knowing, and the reason Moments is more than a set of screen filters. The **Where** row decides it, and the dashboard then shows only the moments that can work there.

**Screen.** The whole view, for everyone it was sent to.

**A place.** Press a moment and a ring follows your pointer, exactly as **Cave-in** and **Energy blast** do: **scroll** to change how far it reaches, **Shift** to double it, **click** to place it, **Escape** or right click to cancel. A moment placed this way is strongest for whoever is **looking at that place** and barely there for someone across the map — so you can shake the floor of one room without touching the party on the other side of it.

**Picked.** The tokens *and tiles* you have selected. The moment follows them as they move. A sway moves the **picture** of a token, never the token: nothing is written, and what it looked like is put back exactly when the moment stops.

## The controls

| Control | What it does |
|---|---|
| **Who** | Everyone, or **the players only** — so you can grey the world for them while you watch it plainly. |
| **Strength** | How hard, from a touch to all of it. |
| **For** | How many seconds. 0 leaves it as it is: the ones that hold, hold until stopped. |
| **Easing** | How long it takes to come up and go down, so nothing snaps on or vanishes on a frame. |
| **Colour** | For Pulse, Glow, Close in and Tether. |
| **Look** | How a **Tether** is drawn — rope, chain, beam or thread — and how a **Sway** or **Bob** moves: in a breeze, on a cart, or on the swell. |
| **Breathing** | The moment comes and goes instead of sitting flat. Any moment that holds can do it. |

The readout at the top says what is running and where, so nothing is left on by accident, and **Stop everything** clears it on every screen.

## Sets

A roof coming down is a rumble and some dust and a little grain, and reaching for them one at a time while the table waits is how a good idea becomes a fumble. A **set** is several moments called as one.

Five come with Animater:

- **The roof comes down** — rumble, dust, a little grain.
- **Something is wrong here** — breathing grey, a vignette, a touch of blur.
- **A blow lands** — a hard shake and a red pulse.
- **Under the water** — breathing blur, smear, a blue-green vignette.
- **Their sight is going** — a breathing vignette, grey, a little split.

**Call** plays the chosen set **where the dashboard says**, not where it was saved: the same set is a roof falling here or over there. A moment in a set that cannot work in the chosen Where falls back to the whole screen rather than being dropped.

**Keep this** saves whatever is running now as a set of your own, under a name you choose. Sets are kept for **the whole table**, so one GM's work is every GM's to use. **Forget** removes one of your own; the five above cannot be deleted.

## Macros

**Copy** puts the last moment on the clipboard as a line you can paste into a script macro. **Make macro** creates that macro in your directory and opens it. The line looks like this:

```js
game.modules.get("animater").api.moment({
  "kind": "shock",
  "strength": 0.8,
  "where": "point",
  "x": 1200,
  "y": 800,
  "radius": 350
});
```

The same API is open to other modules and to your own scripts:

| Call | What it does |
|---|---|
| `api.moment({ kind, strength, where, x, y, radius, ids, ms, fade, colour, style, beat, audience })` | Calls a moment. GM only. |
| `api.stopMoments()` | Stops everything, everywhere. GM only. |
| `api.moments()` | The moments there are, with their names and what they want. |

## What it will not do

- **It changes nothing in the world.** No flags, no scene data, no token data. The only document any of it writes is a macro, and only when you press **Make macro**.
- **Only a GM can put a moment on another screen.** What arrives over the wire is read back through Animater's own rules before anything is drawn.
- **It cannot make a map unusable.** Strengths are capped, several shakes at once do not add up past one, and nothing runs longer than ten minutes, so a moment left behind cannot outlast the session.
- **It stops.** Changing scene stops it, and so does **Stop everything**.

## Settings

| Setting | Everyone (GM) | My screen | What it does |
|---|---|---|---|
| **Show the Moments button** | On | — | The button in the Animater controls. GM only either way. |

Sets of your own are kept with the world and have no setting of their own.

## See also

- [[Combat Drama]]: the camera shake, damage lens and kill-cam Animater plays by itself
- [[Scene and Region Options]]: what a scene does when the party arrives on it
- [[The Animater Workspace]]: the main window
