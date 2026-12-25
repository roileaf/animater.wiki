# Boss fights

*New in 4.15.0.*

A boss can arrive the way it moves, with the room's lights reacting, then have its title card, and die the way it was killed. All three play on every screen. You start the arrival yourself from a small panel; the defeat plays by itself when the boss drops to 0 HP.

It is a show: nothing is rolled and no one is hurt. What it does write to the world is listed under [What it changes in the world](#what-it-changes-in-the-world).

*Read from the 4.26.0 code, not run for this page.*

## The Boss entrance panel

![The Boss entrance panel with ways to arrive, energies and the title card fields](images/boss-entrance-panel.png)

*The Boss entrance panel for a selected creature, with **Title card and camera** open. Taken on Animater 4.26.0.*

GM only. Open it from any of these:

- **Animater controls → Boss entrance** (the crown). Press it again to close the panel. **Boss entrance** (in **Buttons in the Animater controls**), under **Interface & performance**, hides it on your screen.
- **The crown on a creature's token HUD**, on NPC creatures.
- **♛ Boss entrance…** on the **Creature showcase** page of [[The Animater Workspace]]. The workspace steps aside while the panel is open.

Drag the panel by its title bar. It follows the creature you select, and closes when you change scene. The line at the top says what will play.

*Since 4.15.1* each creature keeps its own picks while you switch between them, until the page reloads. One you haven't set up yet starts from **Auto**.

| Button | What it does |
|---|---|
| **Preview** | The whole entrance on your screen only. Nothing is sent and the creature isn't marked. |
| **Play for everyone** | The entrance on every screen. The creature is now a boss, so its own defeat plays at 0 HP. |
| **Stop entrance** | Stops it everywhere. A hidden boss that hasn't shown yet stays hidden. |

## How it arrives

Each arrival lasts about four to seven seconds.

| Tile | What the players see |
|---|---|
| **Auto** | Animater picks from the creature and the map. The tile it would pick is marked. |
| **Walks** | It steps out of the dark a few squares off, with a footfall and dust at each step. A heavy one shakes the view. |
| **Flies** | Its shadow crosses the map, then it lands. |
| **Burrows** | A trail of churned earth runs up to the spot and bursts open. |
| **Surfaces** | A shadow gathers in the nearest water, breaks the surface and wades out. |
| **Drops** | A shadow prowls overhead, tightens, and it lands from above. |
| **Ghosts** | The lights fail outward from the nearest wall and it seeps through, pale and then solid. With no wall within 12 squares it drifts in. |
| **Blinks** | The lights stutter and cut out. When they come back, it's there. |
| **Awakens** | A grey statue sheds its dust and the colour returns. |
| **Oozes** | A slick pool spreads and heaps up into the creature. |
| **Swarms** | Four dark ribbons coil in and gather. |

A way the map can't show is greyed out, and its tooltip says why: **Surfaces** needs water on the map, **Drops** needs a ceiling (an indoor area or an underground scene), and **Flies** needs open sky.

**How Auto decides.** It reads the creature's speeds, traits and type. On Daggerheart it reads the words in the creature's features. It takes the first of these that fits the creature and the map: passes through walls, teleports, stands dormant, oozes, swarms, burrows, flies, swims, climbs, walks. A construct named as a statue, golem, mimic or something animated awakens.

## Its energy

The **Energy** chips colour the room's lights and add a beat of that energy as the boss is revealed: **None, Fire, Cold, Shock, Acid, Poison, Void, Radiant, Force, Sonic** or **Psychic**. **Auto** takes the energy most common in the creature's strikes, or none.

## The title card

Open **Title card and camera** in the panel. The card comes after the boss has arrived, never over it, and stays about six seconds.

| Field | What it sets |
|---|---|
| **Look** | **Banner** (the default), **Nameplate** (pinned under the boss and following it), **Brushstroke**, **Crest**, **Whisper** or **Portrait**. Portrait fills the middle of the screen; the others leave the boss in view. |
| **Title** | Up to 100 characters. Blank uses the token's name. |
| **Line** | A line of your own under it, up to 160 characters. |
| **Show** | **Card**, **Camera** and **Sound**, each on or off. |
| **Volume** | How loud the entrance is. It starts at 50%. |

Each player can put the card away with **Skip · Esc**. The camera moves to the boss only on screens at **Full** animation quality, and not on a browser that asks for reduced motion. Clicking or scrolling the map takes the view back.

**A boss that starts hidden** is unhidden the moment any of it shows, so players see it arrive whole. Played for everyone, a hidden boss has no title card.

## How it dies

When a boss drops to 0 HP its defeat plays by the kind of the killing blow, in place of the usual death and of any [finisher](Recipe-Studio-and-Finishers). It lasts about six seconds.

| Killing blow | What the players see |
|---|---|
| **Fire** | It burns to char and blows away. |
| **Cold** | It freezes and shatters. |
| **Electricity** | It convulses and the lights pop. |
| **Acid** | It melts into a stain. |
| **Poison** | It sways and collapses in a haze. |
| **Void** | It is drained, and the lights go out in a wave. |
| **Radiant** | It burns away into rising light. |
| **Force** | It is thrown back. |
| **Sonic** | It shakes apart in pulses. |
| **Psychic** | It trembles and is left limp. |
| **Slashing**, **Piercing** | Blood sprays and pools. |
| **Bludgeoning** | It staggers and falls, raising dust. Also used when the kind of blow isn't known. |

- The body **keeps its death pose** until it is healed above 0 HP or deleted, through scene changes and reloads.
- **Slow-motion kill-cam**, if on, plays first.
- It doesn't need **Play my own recipes automatically**.
- A boss that is hidden when it dies takes the ordinary path, so its death doesn't give away where it was.
- In D&D 5e, a boss with Undead Fortitude waits for its save first. See [[Combat Drama]].

## Sounds

Footfalls, rumbles, splashes and slime come from Animater's own library, in step with what is drawn. The roar and the death cry are in the creature's own voice. A construct with no voice grinds stone instead. With **PF2e Creature Sounds** active, the roar uses that module's attack sound for the creature and its death cry is left to that module. See [[Sounds and Voices]].

A screen with **All Animater sounds** off hears none of it. *Since 4.22.1* that includes the title card's sting and thud.

## What it changes in the world

- **Play for everyone** marks the token as a boss, and the mark stays with the token. No button in Animater takes it off; a macro can (below).
- A **hidden** boss is unhidden as it arrives.
- The token remembers that it **fell**, so its pose lasts.

The room's lights change only on each screen while it plays, and go back afterwards. No light is edited.

## Settings

| Setting | Tab | Everyone (GM) | My screen | What it does |
|---|---|---|---|---|
| **Boss arrivals and defeats** | Combat | On | — | Off: no arrivals and no boss defeats. A boss's death is then an ordinary one. |
| **Boss entrance** (in **Buttons in the Animater controls**) | Interface & performance | — | On | The crown in the Animater controls. GM only either way. |

A screen with **Animation quality** set to **Off** draws none of it.

## Macros

All of these are for a GM. `tokenId` is the token's id on the current scene.

```js
const { api } = game.modules.get("animater");
api.bossEntrancePanel(tokenId);                                // open the panel on it
api.bossArrival(tokenId, { mode: "burrow", energy: "fire" });  // the arrival alone, on every screen
api.bossEntrance(tokenId, { everyone: true, design: "crest", title: "The Ash King", subtitle: "He remembers you" });
api.stopBossEntrance({ everyone: true });

// No longer a boss:
canvas.tokens.get(tokenId).document.unsetFlag("animater", "boss");
```

| Option | Values |
|---|---|
| `mode` (`move` in `bossEntrance`) | `auto`, `walk`, `fly`, `burrow`, `swim`, `climb`, `incorporeal`, `teleport`, `dormant`, `amorphous`, `swarm` |
| `energy` | `auto`, `none`, `fire`, `cold`, `electricity`, `acid`, `poison`, `void`, `radiant`, `force`, `sonic`, `psychic` |
| `design` | `banner`, `plate`, `brush`, `crest`, `whisper`, `portrait` |
| `card`, `camera`, `sound` | `true` or `false` |
| `volume` | 0 to 1 |

Without `everyone: true`, `bossEntrance` is a preview on your screen. A way the map can't show gets Auto's pick instead. `bossArrival` marks the token as a boss.

## See also

- [[Cutscenes]]: a scene of your own on a timeline, played on every screen
- [[Combat Drama]]: the kill-cam, flash screens and the damage lens
- [[Recipe Studio and Finishers]]: finishers for every other creature
- [[Moments]]: a shadow flying over, and effects called by hand
- [[Sounds and Voices]]: creature voices
