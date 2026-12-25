# Getting started

## The welcome tour

*New in 4.20.0.* Short guided chapters show each part of Animater: what it does and where you set it. A GM opens them with **Tours**, at the foot of the Animater settings window, or **Take the tour** on the workspace's Setup page. Players don't have it.

![The welcome window with the tour's chapters in groups](images/welcome-tour.png)

*The tour's window, with its first chapters. Taken on Animater 4.26.0.*

The window also opens by itself when a GM logs in, until that GM has watched every **Start here** chapter. Untick **Show this when I log in until I've seen Start here** to stop that.

There are 37 chapters, three to six minutes each, in five groups:

| Group | Chapters |
|---|---|
| **Start here** | What Animater is, and where everything lives · Ready for the table · Choose your immersion · Finding any setting |
| **Spells and attacks** | Catalogs · Recipe Studio · Assets · Tokenshade · Finishers · Flash screens · Cutscenes · Players' animations |
| **Creatures** | Combat drama · Boss entrance · Blood · Movement and creature life · Sound · Carriers |
| **The map** | Setting up a scene · Sun, moon and shadows · Fire and lamplight · Weather and seasons · Water · The region panel · Floor regions · Caves and underground · Map painting · Build a whole map · Decorations · Breakable props, doors and walls · Fire spreading, smoke and ice · Ground marks and tracks · Animals and town life |
| **The GM's table tools** | Moments and flyovers · Energy blast · Interface and performance · Other modules |

Each chapter plays on a practice scene made for it, and nothing in your world changes. **Back**, **Next**, **Replay** and **Stop** move you through it. When it ends or you stop it, you're back on your own scene and the practice scene is gone. The window keeps count of the chapters you've watched and offers the next one.

The steps below do the same by hand.

## 1. Open Animater

Any of these work:

- **Alt+Shift+A** (you can rebind it under Configure Controls)
- The **A** button: GMs find it as Animater's own group in the left-hand scene controls, players in the Token controls
- **Game Settings → Configure Settings → Animater → Open Animater** (GM)

A GM whose table plays nothing automatically yet starts on the **Setup** page, where the catalogs are turned on.

![Setup page headed Ready for the table](images/workspace-setup.png)

*The Setup page, with each requirement checked. The left-hand list is collapsed to icons here.*

## 2. Turn on some animations

**Automatic playback is off until you enable it.** Open a catalog in the left-hand list (Spells, Feats, Weapons and so on), then either:

- Choose **Use entire catalog**, or the matching **Use … catalog** button, to turn on the whole catalog.
- Select one entry and choose **Use animation** to turn on just that one.

While a whole catalog is on, hover a card and use **⊘** to leave that entry out. Excluded cards appear dimmed.

![PF2e spell catalog in the workspace](images/workspace-spells.png)

*The PF2e spell catalog, in a world where it is already on.*

## 3. Play

Cast, attack or use the ability the normal way in your system. To preview without rolling anything, select a caster token, target any affected creatures, and use the preview in the workspace.

If nothing plays, the workspace's **Activity** page says why, in plain words, with a button to the fix.

## 4. Choose what your table wants

Animater does a lot, and not every table wants all of it. Open **Animater settings → Ground & tracks → Choose your immersion** and press **Show and choose**. Each group of features is explained and shown live on the open scene, on your screen only, and nothing is saved until you choose.

- The GM chooses for the whole table.
- Each player chooses for their own screen, from what the GM left on.

*New in 4.6.0.* A new world opens the window on four starts: **Animations**, **Combat drama**, **Map making** and **Everything**. Each ticks a set of features, and you can press more than one; pressing a pressed start takes its set back out. A start saves nothing by itself: the list below shows what you'd get, and **Save** saves it. On Save, the buttons left in the Animater controls are the ones your starts bring. Each is still its own switch per screen, in **Buttons in the Animater controls** under Animater settings → Interface & performance.

The window also opens by itself once after an update that brings a new feature. *From 3.4.0,* that's only for the GM. **Ask players to choose their immersion**, in the same tab and off by default, brings it back for players, and skips features whose player settings are all hard-locked with BBMM. A soft lock still asks.

![Choose your immersion window with a ticked list of features](images/immersion-window.png)

*The window as a GM sees it, with the four starts at the top. The list scrolls on below these. Taken on Animater 4.26.0.*

## 5. Make the scene yours

Some features are per scene or per region, and several are **off until you turn them on**. Water always moves now, so it has no switch per scene.

| Feature | Where | Default |
|---|---|---|
| Outdoor life (animals) | The **Animals** panel → **Outdoor life on this scene** | Off |
| Town and farm animals | The **Animals** panel, by giving them a count | None |
| Rats, bats and other cave life | On an underground scene, the **Animals** panel → **Cave life on this scene** | Off |
| Old tracks | Scene configuration → Animater → Old tracks | Off |
| Painted floors | Scene configuration → Animater → The place → Regions paint their floors | Off |
| Grass, flowers and leaves over the map's floors | Scene configuration → Animater → The place → Floor cover | Off |
| Sea, waterfall, river, floors | Right-click the region for its panel. See [Region Steps and Painted Floors](Region-Steps-and-Painted-Floors) | Not set |
| Map painting: floors, decorations, raised ground, paths, buildings | The **Map painting** button. It needs the world's **Map making tools** switch. See [Map Painting](Map-Painting) | Not used |
| A whole map from an empty scene | **Build a map**, beside Map painting, and **Plan view** to move its rooms and doors about. See [Buildings](Buildings) | Not used |
| Decorations scattered over a region | The region's panel. See [Decorations](Decorations) | None |
| Fire spreading and room smoke | Scene configuration → Animater → **Breaking, fire and ice**, with **Breakable props** on. See [Fire and Smoke](Fire-and-Smoke) | Off |
| Handouts and scene arrivals | Animater settings → Scenes & map making, or one scene's configuration. See [Handouts and Arrivals](Handouts-and-Arrivals) | Off |
| Breakable props | Scene configuration → Animater → **Breaking, fire and ice**. See [Breakable Props](Breakable-Props) | Off |
| Windows | Wall configuration → Animater window | Auto |

The full list is in [[Scene and Region Options]].

Set a scene's **Floor** while you're there, under **The place**. Footsteps, dust and prints all follow it. See [[Movement Effects]].

## Good next pages

- [[How Settings Work]]
- [[Weather Panel]]
- [[Water]]
- [[Performance and Quality]] if your table has slower computers
