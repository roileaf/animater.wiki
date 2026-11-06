# The Animater workspace

The main window, for browsing, building and previewing.

**Open it:** **Alt+Shift+A**, the wand in the Animater controls (players: the Token controls), or Configure Settings → **Open Animater** (GM).

![Animater workspace on the Recipes page](images/workspace-recipes.png)

*The Recipes page. The left-hand list scrolls, so Setup is just out of view here.*

## Pages

The left-hand list has these, grouped:

| Group | Page | What it's for |
|---|---|---|
| Create | **Recipes** | Your own animations. See [[Recipe Studio and Finishers]]. Player animations waiting for approval are at the bottom. |
| Create | **Finishers** | Finishing moves. See [[Recipe Studio and Finishers]]. |
| Create | **Flash screens** | Full-screen combat cards. See [[Combat Drama]]. |
| Library | **Catalogs** | Depend on your system, such as spells, feats, actions, features, weapons, items, conditions, effects and NPC abilities. See [[Spell and Action Animations]]. |
| Library | **Assets** | Browse and preview media. **Folder sources** indexes your own folders. |
| Borrowed | **Borrowed from SF2e or PF2e** | With **Also use the SF2e catalogs** (or its PF2e twin) on. |
| Tools | **Creature showcase** | Boss entrances and creature previews. |
| Tools | **Damage showcase** | GM: preview the damage lens as players see it. See [[Combat Drama]]. |
| Tools | **Flagged** | Looks you flagged for a new look. PF2e catalogs. |
| Tools | **Tokenshade** | GM: shader effects and your own presets. See [[Looks and Tokenshade]]. |
| Tools | **Activity** | What played and what didn't, and why, with a button to the fix. |
| Tools | **Setup** | Turn catalogs on and see what's missing. |

Players get a shorter list: **My animations**, **Assets** and **Activity**.

![Setup page headed Ready for the table, with Sequencer, JB2A and system checks](images/workspace-setup.png)

*The Setup page, with the left-hand list collapsed to icons.*

![Creature showcase page with Boss entrance options](images/workspace-creature-showcase.png)

*The Creature showcase, on a scene with no NPC tokens, so its creature list is empty.*

![Flagged looks page with nothing flagged](images/workspace-flagged.png)

*The Flagged page, with nothing flagged yet. It explains how to flag a look.*

## The Animater controls

GMs have their own group in the left-hand scene controls, on the token layer, so tokens stay selectable with it open.

| Button | What it does | Hide it with |
|---|---|---|
| **Open Animater** | Opens the workspace | Show Animater scene control button |
| **Cave-in** | Click where the ceiling comes down | Show the Cave-in button |
| **Clear rubble** | Takes away every cave-in's rubble, after asking | Show the Clear rubble button |
| **Clear blood** | Wipes the blood off the floor, on every screen | Show the Clear blood button |
| **Splat blood** | Blood on the ground around the selected tokens, kept with the scene | Show the Splat blood button |
| **Bake blood** | Turns the blood on the floor into a tile | Show the Bake blood button |
| **Clear ground marks** | Wipes every ground mark, on every screen | Show the Clear ground marks button |
| **Energy blast** | Pick a kind, click where it goes off | Show the Energy Blast button |
| **Weather** | Opens the [[Weather Panel]] | Show the Weather button |
| **Animals** | Opens the [Animals panel](Wildlife-and-Town-Life#the-animals-panel). *New in 3.2.3, not released yet* | Show the Animals button |
| **Clouds** | Clouds over the map, on or off, for everyone | Show the Clouds button |

**Flames** is in the lighting controls instead, because it works on selected lights. See [[Fire and Lights]]. It's hidden with **Show the Flames button**.

Hiding a button doesn't turn off its feature. **Clouds over the map** still works from the settings, and a Region can still bring a ceiling down.

## Hover to explain

Hovering a token shows what Animater is playing on it right now: each animation's name, whether it's from a catalog or a recipe, and whether it lasts. Hold **Shift** while it shows for buttons to hide a lasting look, leave it out of its catalog, or flag it for a new look. It's on for GMs and off for players by default.

## Keyboard shortcuts

| Key | What it does |
|---|---|
| **Alt+Shift+A** | Open Animater |
| No key by default | **Clear ground marks** (GM). Bind it under Configure Controls. |

![Animater settings, Interface and performance tab, listing button switches](images/settings-interface.png)

*A test world's window: values shown may differ from the defaults.*

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Show Animater scene control button** | — | On | — | Shows the Animater button in the Animater controls (for players, in the Token controls). Turn off to hide it; Alt+Shift+A still opens Animater. |
| **Show the Cave-in button** | — | On | — | In the Animater controls. Hidden, a Region can still bring a ceiling down. |
| **Show the Energy Blast button** | — | On | — | In the Animater controls. |
| **Show the Clear rubble button** | — | On | — | In the Animater controls. |
| **Show the Clear blood button** | — | On | — | In the Animater controls. Blood still fades by itself. |
| **Show the Splat blood button** | — | On | — | In the Animater controls, for the GM: old blood on the ground around the selected tokens, kept with the scene until Clear blood. *(GMs only.)* |
| **Show the Bake blood button** | — | On | — | In the Animater controls, for the GM: the blood on the floor becomes one tile the scene keeps, saved in the world's files. *(GMs only.)* |
| **Show the Clear ground marks button** | — | On | — | In the Animater controls, for the GM. Marks still fade by themselves. *(GMs only.)* |
| **Show the Weather button** | — | On | — | In the Animater controls: choose the scene's weather and tune its amount, size, speed, colour, fog, lightning, wind and clouds. |
| **Show the Animals button** | — | On | — | In the Animater controls: choose how many of each animal a scene has, and put them down by hand. |
| **Show the Clouds button** | — | On | — | In the Animater controls. Hidden, the Clouds over the map setting still turns them off and on. |
| **Show the Flames button** | — | On | — | In the lighting controls. Hidden, each light still sets its own flame in its configuration. |
| **Minimize Animater during canvas playback** | — | On | — | Local preview and Play at table minimize the Animater window while the animation runs, then restore it. |
| **Explain animations on hover** | — | On for GMs, off for players | — | Hovering a token shows what Animater is playing on it right now: each animation's name, whether it comes from a catalog or a recipe, and whether it lasts. Hold Shift while it shows for buttons to hide a lasting look, leave it out of its catalog, or flag it for a new look. |

## See also

[[Spell and Action Animations]] · [[Recipe Studio and Finishers]]
