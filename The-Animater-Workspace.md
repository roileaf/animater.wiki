# The Animater workspace

The main window, for browsing, building and previewing.

**Open it:** **Alt+Shift+A**, the **A** button in the Animater controls (players: the same **A** button in the Token controls), or Configure Settings → **Open Animater** (GM).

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

GMs have their own group in the left-hand scene controls, marked with a serif **A**, Animater's own letter (the same as in the workspace's header). It works on the token layer, so tokens stay selectable with it open. Players don't get this group; their **A** button to open Animater sits in the Token controls.

The buttons, in the order they appear:

| Button | What it does | Hide it with |
|---|---|---|
| **Select Tokens** | The usual token selection, so you can pick tokens without leaving the group | Can't be hidden |
| **Open Animater** (the **A**) | Opens the workspace | Show Animater scene control button |
| **Map painting** (a paintbrush) | Opens a brush with two tabs: **Floors** paints floor regions onto the map (see [Floor Regions](Floor-Regions)), **Decorations** paints rocks, trees, crates and more (see [Decorations](Decorations)). Click again to stop. *Not yet released (in the changelog's Unreleased section).* |
| **Cave-in** | Click where the ceiling comes down | Show the Cave-in button |
| **Clear rubble** | Takes away every cave-in's rubble, after asking | Show the Clear rubble button |
| **Repair broken props** (a hammer) | Puts every broken prop, door, window, breached wall and decoration in this scene back, after asking. See [Breakable Props](Breakable-Props). *Not yet released (in the changelog's Unreleased section).* | Show the Repair broken props button |
| **Breach wall** (a brick wall) | Click on a wall marked **Breakable wall: Yes** to breach it there at once; it lights up under the pointer. Escape or a right-click cancels. See [Breakable Props](Breakable-Props#breakable-walls). *Not yet released (in the changelog's Unreleased section).* | Show the Breach wall button |
| **Clear blood** | Wipes the blood off the floor, on every screen | Show the Clear blood button |
| **Splat blood** | Blood on the ground around the selected tokens, kept with the scene | Show the Splat blood button |
| **Bake blood** | Turns the blood on the floor into a tile | Show the Bake blood button |
| **Clear ground marks** | Wipes every ground mark, on every screen | Show the Clear ground marks button |
| **Energy blast** | Pick a kind, or one of your own, and click where it goes off. See [Combat Drama](Combat-Drama#energy-blasts). | Show the Energy Blast button |
| **Weather** | Opens the [Weather Panel](Weather-Panel) for this scene | Show the Weather button |
| **Floor regions** (a polygon) | Proposes water and other floor regions from this level's map. Experimental: shown only with **Experimental: floor regions from the map** on. *New in 3.8.0 as water detection; now Floor regions, not yet released.* See [Floor Regions](Floor-Regions). | Show the Floor regions button |
| **Animals** | Opens the [Animals panel](Wildlife-and-Town-Life#the-animals-panel). *New in 3.3.0* | Show the Animals button |
| **Weather for all scenes** (a globe) | The same panel for every scene at once; a scene's own settings still come first. *New in 3.7.0* | Show the Weather button |
| **Clouds** | Clouds over the map, on or off, for everyone. This one stays lit while on. | Show the Clouds button |

The order is read from the code, not checked on screen.

**Flames** is in the lighting controls instead, because it works on selected lights. See [[Fire and Lights]]. It's hidden with **Show the Flames button**.

Hiding a button doesn't turn off its feature. **Clouds over the map** still works from the settings, a Region can still bring a ceiling down, the scene configuration still has its own Repair button, and a region's Decorations section its own **Repair decorations**. A hidden **Breach wall** has no other button: walls still breach from kegs, spells and slams.

## Hover to explain

Hovering a token shows what Animater is playing on it right now: each animation's name, whether it's from a catalog or a recipe, and whether it lasts. Hold **Shift** while it shows for buttons to hide a lasting look, leave it out of its catalog, or flag it for a new look. It's on for GMs and off for players by default.

## Tokenshade on the token HUD

Right-clicking a token also gives a **Tokenshade** button on its HUD, for putting a look on that token for everyone. *Not yet released (in the changelog's Unreleased section).* See [[Looks and Tokenshade]].

## Keyboard shortcuts

| Key | What it does |
|---|---|
| **Alt+Shift+A** | Open Animater |
| No key by default | **Clear ground marks** (GM). Bind it under Configure Controls. |

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Show Animater scene control button** | — | On | — | Shows the Animater button in the Animater controls (for players, in the Token controls). Turn off to hide it; Alt+Shift+A still opens Animater. |
| **Show the Map painting button** | — | On | — | In the Animater controls: a brush for painting floors (water, grass, stone…) and decorations (rocks, trees, crates…) onto the map. A region's Decorations section can still scatter decorations. |
| **Show the Cave-in button** | — | On | — | In the Animater controls. Hidden, a Region can still bring a ceiling down. |
| **Show the Energy Blast button** | — | On | — | In the Animater controls. |
| **Show the Clear rubble button** | — | On | — | In the Animater controls. |
| **Show the Repair broken props button** | — | On | — | In the Animater controls, for the GM: unhides every broken prop in the scene and puts its walls, doors, windows, breached walls and decorations back, as the scene configuration's Repair button does. *(GMs only.)* |
| **Show the Breach wall button** | — | On | — | In the Animater controls, for the GM: click on a wall marked Breakable wall: Yes to breach it there at once. *(GMs only.)* |
| **Show the Clear blood button** | — | On | — | In the Animater controls. Blood still fades by itself. |
| **Show the Splat blood button** | — | On | — | In the Animater controls, for the GM: old blood on the ground around the selected tokens, kept with the scene until Clear blood. *(GMs only.)* |
| **Show the Bake blood button** | — | On | — | In the Animater controls, for the GM: the blood on the floor becomes one tile the scene keeps, saved in the world's files. *(GMs only.)* |
| **Show the Clear ground marks button** | — | On | — | In the Animater controls, for the GM. Marks still fade by themselves. *(GMs only.)* |
| **Show the Weather button** | — | On | — | In the Animater controls: choose the scene's weather and tune its amount, size, speed, colour, fog, lightning, wind and clouds. |
| **Show the Floor regions button** | — | On | — | In the Animater controls: propose water and other floor regions from this level's map (experimental). |
| **Experimental: floor regions from the map** | Off | — | — | Adds a Floor regions button in the Animater controls that proposes water and other floor regions from the level background. Off by default. It runs only when you click that button. |
| **Show the Animals button** | — | On | — | In the Animater controls: choose how many of each animal a scene has, and put them down by hand. |
| **Show the Clouds button** | — | On | — | In the Animater controls. Hidden, the Clouds over the map setting still turns them off and on. |
| **Show the Flames button** | — | On | — | In the lighting controls. Hidden, each light still sets its own flame in its configuration. |
| **Minimize Animater during canvas playback** | — | On | — | Local preview and Play at table minimize the Animater window while the animation runs, then restore it. |
| **Explain animations on hover** | — | On for GMs, off for players | — | Hovering a token shows what Animater is playing on it right now: each animation's name, whether it comes from a catalog or a recipe, and whether it lasts. Hold Shift while it shows for buttons to hide a lasting look, leave it out of its catalog, or flag it for a new look. |

## See also

[[Spell and Action Animations]] · [[Recipe Studio and Finishers]] · [[Decorations]] · [[Breakable Props]] · [[Floor Regions]]
