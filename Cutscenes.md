# Cutscenes

*New in 4.19.0.*

A cutscene is a short scene you lay out on a timeline and play on every screen at once: the camera moves, tokens walk in, words appear, something explodes. You build it on the live map, with the tokens, props and lights that are already there.

*Read from the 4.26.0 code, not run for this page.*

## Opening it

GM only. **Animater controls → Cutscenes** (the clapperboard, beside Moments) opens a short list of the scene's cutscenes, each with its length and how many times it waits for you. **Cutscenes** (in **Buttons in the Animater controls**), under **Interface & performance**, hides the button on your screen.

| In the list | What it does |
|---|---|
| **▶ Show** | Plays it to everyone. |
| **✎** | Opens it in the editor. |
| **⠿** | A grip. Drag it to the hotbar for a macro that plays the cutscene, or into a journal page for a link. |
| **+ New cutscene** | Starts an empty one in the editor. |

A cutscene is kept with the scene it was made on. A scene can hold several.

**Learning it.** In the editor, **🎓 Show me** runs a guided tour: **A first cutscene** (the camera, a token walking, an effect and words) or **A finishing blow** (dusk, rain, and one token launching another). A tour runs on a temporary practice scene with made-up tokens and deletes that scene when it ends, so nothing of yours is touched.

## The editor

The editor sits round the edges of the live map: the library on the left, the settings of whatever you've clicked on the right, and the timeline along the bottom.

![The cutscene editor with its library, the map with a camera frame, and the timeline](images/cutscene-editor.png)

*A new cutscene in Director view: the library on the left, the camera's frame on the map, the timeline below. Taken on Animater 4.26.0.*

1. Move the red playhead to a moment.
2. On the map, draw a box or drag the orange frame. That is what the players see at that moment.
3. Drag a token. It walks there by that moment.
4. Drag effects, words, pictures and sounds from the library onto the map. Each becomes a clip on the timeline.
5. Press **▶ Play** to watch it on your screen alone, then **Present to players**.

| Top bar | What it does |
|---|---|
| **▶ Play** | Plays it from the playhead, on your screen only. |
| **▶ Continue** | Appears when it stops at a wait. |
| **Tokens stay where it ends** | Off, tokens go back to where they stood. On, they are really moved to where the cutscene leaves them. |
| **🎥 Follow** | The map view follows the cutscene's camera. Panning or zooming yourself stops it. |
| **Director view / Player view** | Director view shows the map round the frame as well. Player view shows only what the players will see. |
| **Present to players** | Plays it on every screen. |

A new cutscene is 10 seconds long. Drag the end mark on the ruler to change that. Changes save as you make them.

**Keys:** **Space** play or pause · **Home** back to the start · **Delete** remove what's selected · **Ctrl+Z** undo · **Ctrl+Y** redo

### The timeline

There is a row for the camera, one for the sun, one for each token you use, and one for each kind of clip. Drag a clip to move it and drag its ends to change its length. Diamonds are the moments you set for the camera, the sun and the tokens.

- **⏸ Wait here** stops the cutscene at the playhead until you press **Continue**. Use it for a line you want to say yourself.
- **✂ Split** cuts the selected clip in two at the playhead.

### Camera and tokens

- **Camera.** Between two camera moments it either **cuts** or **glides**, and you can set how long the glide takes. Click a diamond to change its zoom or frame it on a token.
- **Tokens.** A token can walk, appear and vanish. It fades in or out over half a second. Walls don't stop it.

### The library

| Tab | What's in it |
|---|---|
| **Effects** | Animater's own animations, and JB2A's if you have it. Drop one on the map, or on a token so that it follows the token. |
| **Text** | **Title**, **Speech bubble**, **Handwritten** and **Arcane**. Set the words, size and colour, and whether they fade, are typed out or pop in. Double-click words on the map to edit them there. |
| **Images** | Pictures and videos from your own files. |
| **Sound** | Animater's sounds, your playlists' sounds, and your own files. **▶** plays one to you. |
| **World** | Changes to the map itself. See below. |

Words and pictures can move: drag one at a later moment and it glides there.

### Changing the world

The **World** tab, by what it holds:

| Group | What it does |
|---|---|
| **Break a token** | The token comes apart in pieces. Drop it on a token. |
| **Finish a token** | One of the [finishers](Recipe-Studio-and-Finishers), either flinging the token or ending it where it stands. You choose the token that strikes it, or an angle. |
| **Break a prop** | Smashes a breakable prop with the kind of damage you choose. See [[Breakable Props]]. |
| **Change a light** | Turns a light on the scene on or off, or changes its colour, brightness and flicker over a few seconds. |
| **Time of day** | Dawn, noon, dusk, night or an hour of your own. It can cut or glide. |
| **Weather** | Changes the scene's weather from that moment, with its strength and wind. See [[Weather Panel]]. |

## Presenting it

While a cutscene plays, every player looking at that scene sees the same thing:

- Black bars at the top and bottom, with Foundry's interface, open windows and the names and bars on tokens put away.
- **The camera is yours.** Players can't pan or zoom until it ends. Then each one's view goes back to where it was.
- **Everyone sees every token that isn't hidden**, whatever their own character could see. Sight and fog come back when it ends. Keep a token hidden until its moment if it should be a surprise.
- It starts about a second and a half after you press, so that pictures and sounds can load.

At a wait, everyone sees "…" and you get **▶ Continue**. **■ Stop** ends it at any moment.

Someone who joins or reloads partway comes in where it is. It ends by itself if the GM presenting it leaves, reloads or changes scene. A player on another scene doesn't see it, and Animater tells you when no player is watching.

### What stays afterwards

Your own preview in the editor changes nothing. **Presenting does**:

| Change | Afterwards |
|---|---|
| A hidden token that appears | Stays unhidden. |
| Broken props | Stay broken, until you repair them. |
| Lights and weather | Stay as the cutscene left them. |
| Time of day | The game clock moves on to that hour when the cutscene reaches its end. It never goes back: an earlier hour is the next day's. |
| Tokens that walked, vanished, broke or were finished | Back as they were, unless **Tokens stay where it ends** is on. With it on, they keep their new place, and any that vanished or broke are hidden. That holds if you stop it partway too. |

## From a journal

*New in 4.19.1.*

Write this in a journal page:

```
@Cutscene[The ambush]
@Cutscene[The ambush]{Watch the ambush}
```

A GM sees a **🎬** link, and clicking it shows the cutscene to everyone. Players see only the words. Capitals don't matter in the name.

Dragging a cutscene into the page by its grip writes a link that still works if you rename it. One to a deleted cutscene is struck through.

**A cutscene on another scene.** The link activates that scene for everyone first, waits a few seconds for the players to arrive, then plays.

## From a macro

Drag a cutscene to the hotbar for a ready one, or write your own. GM only.

```js
const { cutscene } = game.modules.get("animater").api;
await cutscene.present("The ambush");                        // to everyone
await cutscene.present("The ambush", { scene: "Old Road" }); // the one on that scene
cutscene.stop();
```

| Call | What it does |
|---|---|
| `cutscene.present(nameOrId, { scene })` | Shows it to everyone. It looks on this scene first, then on every other. *Changed in 4.19.1:* before, only this scene. |
| `cutscene.link(nameOrId)` | The journal link for it, as text. *New in 4.19.1.* |
| `cutscene.list()` | This scene's cutscenes, with their names and ids. |
| `cutscene.open(id)` | Opens the editor. |
| `cutscene.stop()` | Stops whatever is being shown. |

## Limits

- **A cutscene belongs to its scene.** Tokens deleted from the scene show as gone in the timeline.
- **It isn't a way to keep secrets.** Every token that isn't hidden is in plain sight while it plays.
- **Very long ones are heavy.** The whole cutscene is sent to each player as it starts, which can be slow on a poor connection. An hour is the most one can last.
- Sounds follow **All Animater sounds**: a screen with it off hears none. *Changed in 4.22.1.* See [[Sounds and Voices]].

## Settings

| Setting | Everyone (GM) | My screen | What it does |
|---|---|---|---|
| **Cutscenes** (in **Buttons in the Animater controls**) | — | On | The clapperboard in the Animater controls. Under **Interface & performance**. GM only either way. |

## See also

- [[Boss Fights]]: a boss's arrival and title card, from one panel
- [[Moments]]: one effect at a time, called by hand
- [[Handouts and Arrivals]]: a few seconds of arrival when the party reaches a map
- [[Recipe Studio and Finishers]]: the animations and finishers a cutscene can use
