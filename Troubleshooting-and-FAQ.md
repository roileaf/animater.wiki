# Troubleshooting and FAQ

## First stop: the Activity page

**Workspace → Activity** answers "why didn't it play?" Skipped events name the item and say why in plain words, with a button for the fix. It also tells you when nothing is set to play automatically.

## Nothing plays

| Check | Fix |
|---|---|
| Is anything turned on? | **Automatic playback is off until you enable it.** Use a catalog's **Use entire catalog** on the Setup or catalog page. |
| Is it your own recipe? | Turn on **Play my own recipes automatically**. It's off by default, and catalogs don't need it. |
| Is Sequencer active, version 4.2 or later? | The workspace warns at the top of every page if not. |
| Is a JB2A pack active? | One of JB2A Free or Patreon. |
| Is your **Animation quality** Off? | Set it to something else. It's per device. |
| Is another module claiming it? | Activity says so. See [[Integrations]]. |

## It plays twice

Another animation module is also playing it. Use the takeover settings in [[Integrations]], or turn off the overlap in that module.

## A feature isn't showing

Work through these in order:

1. **Is it on for the scene?** Outdoor life (in the **Animals** panel), Old tracks, painted floors and breakable props are off until you turn them on per scene. Town and farm animals need a count in the Animals panel.
2. **Everyone and My screen:** both must be on. See [[How Settings Work]].
3. **Animation quality:** the row says if your level never draws it. See [[Performance and Quality]].
4. **Is the scene right for it?** Many are outdoors or underground only. A region that suppresses weather counts as a roof.
5. **Does it depend on something else?** Hints say so, such as *Needs Tokenshade token filters on* or *Needs Ground marks on*.

## Map painting and Floor regions

**There's no Map painting button.** The world's **Map making tools** switch hides it, along with this screen's **Show the Map painting button**. *From 4.6.0* a world that never painted a map with it starts with the tools off.

**There's no Floor regions button.** Turn on **Experimental: floor regions from the map** (world) and **Show the Floor regions button** (your screen). *From 4.6.3* those two decide it on their own, whatever **Map making tools** says.

**The smart model falls back to Colour.** *From 4.1.4* it runs on the processor when the graphics card can't, which is slower but works. See [[Map Painting]] and [[Floor Regions]].

## Weather

**The Weather panel shows a warning.** It says why: **Weather on the map** is off, or the scene is underground with no region marked **Open to the sky**.

**I can't see the Weather button.** It's controlled by **Show the Weather button**, in Configure Settings rather than the Animater settings window.

**No weather shows at all.** Check the scene isn't set to **No weather on this scene**.

**The weather on another scene isn't what the calendar says.** Calendaria is reported to sync only its active scene, though that isn't confirmed from Animater's code. Set that scene's weather in the [[Weather Panel]].

**Calendaria's scene colouring stopped working.** Animater turned it off when **Weather light** or **Sunrise and sunset colour** came on. See [[Integrations]].

**Lightning flashes are too bright.** Turn down **Lightning flash strength**, or use **Lightning flashes on my screen**.

**The scene went dark and players can't see.** **Storms change the scene's darkness** is on, and the storm passed the global light limit. Lower **Storm darkness**, or tick **Storms leave the darkness alone** on that scene. See [[Storm Darkness]].

## Water

**No waves.** Every water region moves now, but only with **Moving water** and **Moving water on my screen** on, and with Animation quality above Low. A sea's breakers also need some wind.

**The region panel doesn't open.** It needs a GM, the Tokens or Regions layer active, and a region under the pointer. How it opens is your own **A region's panel opens on** setting: a quick right-click by default, or Shift + right-click, a double right-click, or only from the region's own configuration (*from 4.4.2*). A right-click on a token, an animal or a window's or door's icon opens that one's own menu instead. See [[Region Steps and Painted Floors]].

**No gulls.** They live only over water marked as sea, with **Outdoor life on this scene** on in the Animals panel, or with a count set there.

**Water won't freeze.** It needs −3 °C or below (or deep snow lying with no temperature known) and takes 24 to 48 game hours by default. The region may have **Never freezes** ticked.

## Windows

**Foundry asked to install other modules with Animater.** Before 4.4.0 Animater listed sound packs and FXMaster as recommended. Now only Sequencer is asked for. Uninstall any you don't want: Animater carries on without them.

**I set a window but nothing opens.** Not every kind of window opens. [[Windows and Doors]] lists which do.

**A player can't use a window.** They need door permission, the game not paused, and a creature within 1.5 squares past its edge. The window may also be locked.

**Creatures walk through.** A window only lets creatures through if it's set to when fully open. Otherwise check the wall's own movement setting. A broken window still blocks movement.

## Animals and creatures

**No animals.** Open the **Animals** panel: with Outdoor life on and nothing showing, it says why, such as the screen's quality, a scene floor animals don't live on, or a map all under roofs. They need open ground out of doors: grass, dirt, sand, mud or snow, and water. Animals you place or give orders show even with Outdoor life off.

**Animals in a place they shouldn't be.** Draw a region and use its **Keep out**, in the region panel. See [[Wildlife and Town Life]].

**A creature has no voice.** Animated objects and elementals stay silent. On PF2e with PF2e Creature Sounds, that module voices them. See [[Sounds and Voices]].

## Sun and shadows

**No wall shadows.** **Walls cast shadows in sunlight** has been on by default since 4.1.0, but a world that turned it off keeps it off. There are none at night, with no sun, or under a roof.

**Only fliers cast shadows.** **Shadows under every token** has been on by default since 4.1.0, but a world that turned it off keeps it off.

**No moonlight.** It needs Calendaria or Simple Calendar Reborn for the phase.

**A tile casts the wrong shadow.** Set it in Tile configuration → **Sunlight**. Auto goes by the file name and picture.

## An effect looks wrong

Turn off **Faster animations (this device)**. If that fixes it, please report it. See [[Performance and Quality]].

If a token jitters, check **Animater's token motions come first**.

## FAQ

**Does it change my scenes or tokens?**
Most of what it draws is on each screen and never saved. Things that are saved include your scene, region, tile and wall settings, region steps, decorations, broken props and their repair state, placed animals and their orders, Tokenshade looks put on tokens, Old tracks, baked blood tiles, a finisher's real token move, and, if you turn them on, the scene's Darkness Level and real pushes from force and sonic blasts.

**Can players turn things on that I turned off?**
No. **My screen** can only turn things off.

**Can I force a setting for all players?**
Only with Big Bad Module Manager. See [[How Settings Work]].

**Does it need Calendaria?**
No. Calendaria adds the weather, temperature, season and moon. Simple Calendar Reborn adds season and moon. Without either, Foundry's clock gives the time.

**Do the storm effects affect the rules?**
Only with **Storms change the scene's darkness** on. Otherwise it's only a look. See [[Storm Darkness]].

**Do cave-ins, energy blasts and breaking props hurt anyone?**
No, they're a show only. Force and sonic blasts can really move tokens if **Force and sonic blasts really push** is on. A powder keg or a falling statue only whispers the GM the names of whoever stood there.

**What about reduced motion?**
If your browser asks for it, camera shake, the damage lens, damage type effects and tunnel vision start off, and lightning gets a gentler flash.

## Reporting a bug

[Open an issue](https://github.com/roileaf/animater/issues). Say your Foundry version, game system, Animater version and what the **Activity** page showed. The console (F12) may have errors starting with `Animater`.
