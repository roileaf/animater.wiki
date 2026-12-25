# Moments

*New in 4.4.3.*

Everything else Animater does, it does because it read the game: a hit landed, a condition took hold, the weather turned. That leaves one gap — the moment a GM needs the floor to shudder because the thing in the dark just moved, and no roll will ever tell Animater so.

**Moments** is that, and only that. It is a GM's dashboard of the effects Animater already draws, called by hand. A moment is shown on the screens you choose, it **writes nothing to the world**, and it stops.

![The Moments dashboard](images/moments-panel.png)

## Opening it

**Animater controls → Moments** (the wand). GM only, and you can hide the button with **Moments** (in **Buttons in the Animater controls**), in Animater's settings window under **Interface & performance**.

Drag the dashboard by its title bar to wherever suits you; where you leave it is remembered on that screen. Press a moment to call it; press it again to stop it.

*Changed in 4.4.4.* The dashboard is laid out as one grid: a label column down the left so every row lines up, every control the same height, four moments to a row, and the small buttons in a strip above a full-width **Stop everything**. It is the same size on every screen, whatever font size the world uses.

## The moments

The **Works with** column says which of the three places (see [Where it happens](#where-it-happens)) each moment can be called in.

| | Moment | What it does | Works with |
|---|---|---|---|
| **The map itself** | **Shake** | One jolt, dying away. | Screen, A place |
| | **Rumble** | A floor that will not keep still. | Screen, A place |
| | **Lean** | The whole view tilts and sways. | Screen |
| | **Swim** | Nothing will quite come into focus. | Screen, A place |
| | **Grey** | The colour drains out of the world. | Screen, A place |
| | **Split** | The colours come apart at the edges. | Screen, A place |
| | **Smear** | Everything drags a ghost behind it. | Screen |
| **Over the map** | **Pulse** | A wash of colour over everything. | Screen, A place, Picked |
| | **Close in** | The edges close in, dark or in a colour of your own. | Screen, A place, Picked |
| | **Grain** | The air is full of something. | Screen, A place |
| | **Streak** | Lines of speed tearing past. | Screen, A place |
| **At a place** | **Glow** | A light swelling where you put it. | A place, Picked |
| | **Shock** | The map's own shockwave — the one a blast sends out, bending the ground and what stands on it. | A place, Picked |
| | **Dust** | Dust shaken down from above. | A place, Picked |
| **On what you picked** | **Sway** | What you picked rocks where it stands. | Picked |
| | **Bob** | It rides up and down, as on water. | Picked |
| | **Tether** | A line drawn between the things you picked. Needs two or more. | Picked |

### Something flies over

*New in 4.13.0. From the module's own description, not tested live.*

From the dashboard a GM can send **Something flies over**: a great shadow crosses the map in the creature's own shape, with its wing beats and its cry heard where it is.

- **Its shape** is the creature's top-down token art, wings spread and beating. For a portrait or a framed token it is a drawn dragon, bird, bat-winged thing, insect or wingless serpent.
- **Where and which way.** Press on the map where it crosses and drag the way it flies.
- **What it does.** It can cross, circle once, or come down. Coming down, its shadow shrinks to the creature as it lands, the ground thuds, and its token is put on the spot. One of it already on the scene is brought there instead of a second.
- **Who sees it.** **Try it here** shows only you, though a token it lands is still put down for everyone. **Send to everyone** shows every screen on the scene.
- **Where it isn't cast.** The shadow stays off the floors of rooms and is not cast underground.

It pushes a gust of wind along its path and scares the animals under it, and one that lands shakes the water nearby. See **Huge creatures** in [[Movement Effects]].

## Where it happens

This is the part worth knowing, and the reason Moments is more than a set of screen filters. The row of three buttons at the top of the dashboard decides it — **Screen**, **A place** or **Picked** — and the dashboard then shows only the moments that can work there.

**Screen.** The whole view, for everyone it was sent to.

**A place.** Press a moment and a ring follows your pointer, exactly as **Cave-in** and **Energy blast** do: **scroll** to change how far it reaches, **Shift** to double it, **click** to place it, **Escape** or right click to cancel. A moment placed this way is strongest for whoever is **looking at that place** and barely there for someone across the map — so you can shake the floor of one room without touching the party on the other side of it.

**Picked.** The tokens *and tiles* you have selected. The moment follows them as they move. A sway moves the **picture** of a token, never the token: nothing is written, and what it looked like is put back exactly when the moment stops.

## The controls

| Control | What it does |
|---|---|
| **Strength** | How hard, from 5% to 100%. It starts at 60%. |
| **Who** | **Everyone**, or **Players** only — so you can grey the world for them while you watch it plainly. |
| **Time** | Two numbers. **s for**: how many seconds, up to 600; 0 leaves it as it is, and the ones that hold, hold until stopped. **s easing**: how long it takes to come up and go down, up to 10 seconds, so nothing snaps on or vanishes on a frame. |
| **Colour** | For Pulse, Glow, Close in and Tether. |
| **Breathing** | A tick beside **Colour**. The moment comes and goes instead of sitting flat. Any moment that holds can do it. |
| **Look** | Shown only with **Picked**. How a **Tether** is drawn (**Rope**, **Chain**, **Beam** or **Thread**) and how a **Sway** or **Bob** moves (**In a breeze**, **On a cart** or **On the swell**). |
| **Heard** | What it sounds like. See [Heard](#heard). |

The readout at the top says what is running and where, so nothing is left on by accident, and **Stop everything** clears it on every screen.

## Heard

*New in 4.4.4.*

A moment can be heard as well as seen. Four have a sound of their own from Animater's library, and the rest stay quiet unless you give them one:

| Moment | Heard as |
|---|---|
| **Shock**, **Dust** | **Stone giving way**: a cave-in's crumble. |
| **Pulse** | **Thunder, close** |
| **Rumble** | **Thunder, far off** |

*Fixed in 4.20.0:* before, these four were silent unless you gave them a file of your own.

The **Heard** row chooses for the moments you call next:

- **What suits it** (the default): the moment's own sound above, or none.
- **Nothing**: silent.
- **Stone giving way**, **Thunder, close** or **Thunder, far off**: that sound, whichever moment it is.
- **A file of my own…**: a **File** row appears. Type the path to a sound in your world's files, or press **…** to choose one in Foundry's file browser.

**Where it is heard from.** A moment placed on the map is heard from that place, so it comes from the right side. One on picked tokens and tiles is heard from them. One over the whole screen is heard from the middle of whatever each person is looking at, so everyone hears it wherever they have scrolled to. A placed moment carries about two and a half times as far as its ring reaches; walls don't muffle it.

**How loud.** It follows the strength: from a quarter of full volume at the lowest strength to full at 100%. Where the library has several recordings of a sound, one is taken at random each time, so the same moment twice is not quite the same noise.

Each screen plays the sound itself, in its own room's acoustics, and only screens the moment was sent to hear it. It follows **All Animater sounds**.

## Sets

A roof coming down is a rumble and some dust and a little grain, and reaching for them one at a time while the table waits is how a good idea becomes a fumble. A **set** is several moments called as one. The sets are under **Together** on the dashboard.

Five come with Animater:

- **The roof comes down** — rumble, dust, a little grain.
- **Something is wrong here** — breathing grey, a vignette, a touch of blur.
- **A blow lands** — a hard shake and a red pulse.
- **Under the water** — breathing blur, smear, a blue-green vignette.
- **Their sight is going** — a breathing vignette, grey, a little split.

**Call** plays the chosen set **where the dashboard says**, not where it was saved: the same set is a roof falling here or over there. A moment in a set that cannot work in the chosen place falls back to the whole screen rather than being dropped.

**Keep this** saves whatever is running now as a set of your own, under a name you choose. Your own sets are marked **· mine** in the list. Sets are kept for **the whole table**, so one GM's work is every GM's to use. **Forget** removes one of your own; the five above cannot be deleted.

## Macros

**Copy** puts the last moment on the clipboard as a line you can paste into a script macro. **Macro** creates that macro in your directory and opens it. The line looks like this:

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

A moment with a sound other than its own carries it in the line too: `"heard"` for one of the library's sounds (`""` for silence), or `"sound"` for a file of your own.

The same API is open to other modules and to your own scripts:

| Call | What it does |
|---|---|
| `api.moment({ kind, strength, where, x, y, radius, ids, ms, fade, colour, style, beat, heard, sound, audience })` | Calls a moment. GM only. |
| `api.stopMoments()` | Stops everything, everywhere. GM only. |
| `api.moments()` | The moments there are, with their names and what they want. |
| `api.flyover({ x, y, angle, … })` | Something flies over. GM only. *New in 4.13.0.* |

`flyover` takes `{ x, y, angle }` (where it crosses and which way, in radians), `squares` (its true width, 3 by default), `art` (a picture of it from above; `faces` "down", "up", "left" or "right" says which way that picture points) or `shape` ("dragon", "bird", "bat", "insect", "wingless"), `spread` (false to leave its wings as drawn), `height` ("low" or "high"), `pass` ("straight", "circle" or "land"), `wings` (false for no wing beats), `voice` (an actor's uuid, or "group:dragon" for a voice family) and `actor` (the uuid of the one whose token is put down where it lands; `place: false` not to). `here: true` shows and sounds it on your screen only; its token is still put down where it lands.

```js
game.modules.get("animater").api.flyover({ x, y, angle, pass: "land", actor: actor.uuid });
```

## What it will not do

- **It changes nothing in the world.** No flags, no scene data, no token data. The only document any of it writes is a macro, and only when you press **Macro**. The one exception is **Something flies over** when it lands: that puts the creature's token on the map.
- **Only a GM can put a moment on another screen.** What arrives over the wire is read back through Animater's own rules before anything is drawn. A sound file has to be a plain path to an audio file in your world's files.
- **It cannot make a map unusable.** Strengths are capped, several shakes at once do not add up past one, and nothing runs longer than ten minutes, so a moment left behind cannot outlast the session.
- **It stops.** Changing scene stops it and closes the dashboard, and so does **Stop everything**.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Moments** (in **Buttons in the Animater controls**) | — | On | — | The button in the Animater controls, on your screen. GM only either way. In Animater's settings window under **Interface & performance**. |

Sets of your own are kept with the world, in a hidden world setting (**Moment sets**), and have no row of their own.

## Technical details

The engine is `engines/camera/screen-moments.mjs` and is pure: `MOMENTS` (each with `name`, `hint`, `on`, `holds`, `ms`, default `strength`, `colour` and `wheres`), `SWAYS`, `TETHERS`, `WHERES`, `momentCall` (which validates everything that crosses the socket), `PRESETS`, `presetCalls`, `presetFrom`, `presetsAll` and `momentMacro`. `MOMENT_LONGEST_MS` is ten minutes and `MOMENT_MOST` caps the sum at 1.

Sounds (4.4.4): `MOMENT_SOUNDS` (`crumble`, `thunder`, `distant`), the defaults in `HEARD` (`shock` and `dust` → `crumble`, `rumble` → `distant`, `pulse` → `thunder`), `soundPath` (an audio extension, no `..`, `//` or leading `/`) and `momentSound`, which returns the file, a volume of `0.25 + 0.75 × strength` and the place. The shell's `momentHear` in `main.mjs` plays it through `playUnder("moment", …)` with walls off, `gmAlways`, a reach of `max(4, radius in squares × 2.5)` for a placed moment or 60 squares otherwise, from the place, the picked things or the middle of the view.

The dashboard's HTML is `ui/moments-panel.mjs` (`momentsPanelHtml`, `momentsPanelMode`, `momentsReadout`). Its position is kept in `localStorage` under `animater.momentsPanelAt`. Calls go out as one socket message per call with the GM's clock in `at`; the world setting `momentPresets` holds the table's own sets.

## See also

- [[Combat Drama]]: the camera shake, damage lens and kill-cam Animater plays by itself
- [[Boss Fights]]: a boss's arrival, title card and defeat
- [[Cutscenes]]: camera, tokens, effects and words on a timeline
- [[Handouts and Arrivals]]: what a scene does when the party arrives on it, and handouts that take the screen
- [[Sounds and Voices]]: Animater's sound switches
- [[The Animater Workspace]]: the main window
