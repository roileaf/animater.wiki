# Integrations

Animater works alone once Sequencer and JB2A are in place. These modules add to it. Settings for a module show only with that module active.

## Other animation modules

Two modules that play the same event would play twice, so Animater offers two opposite ways to share.

### Automated Animations

- **Take over from Automated Animations when Animater has an animation** (default on): Automated Animations skips items Animater animates. Items you customized in Automated Animations stay with it.
- **Only animate what Automated Animations doesn't** (default off): items it animates stay with it, and Animater animates the rest. If both are on, this one wins.

### Trigger Animations

- **Take over from Trigger Animations when Animater has an animation** (default off): it skips what Animater animates, its wildcard triggers and Trove's included. A trigger naming that very item's UUID stays with it.
- **Only animate what Trigger Animations doesn't** (default off): items a trigger names stay with it. Wildcard triggers like `damage:*` don't count. If both are on, this one wins.

### Spell Arsenal

Spells mapped to a Spell Arsenal area rule keep their lasting Spell Arsenal tiles. Tick *Also play Animater recipe* on a mapping to play Animater's animation beside them. It needs Tile Arsenal too.

### Trigger Engine

Adds an *Animater: Play animation* node.

### Sequencer

Required. **Faster animations (this device)** makes every Sequencer effect in the world cheaper to draw, in memory only, so Sequencer's files aren't touched. See [[Performance and Quality]].

**Animater's token motions come first** stops other modules' passing motions on a token Animater is moving, such as PF2e RPG Numbers' damage shake. Off, both play and the token can jitter.

## Weather and calendars

### Calendaria

Gives Animater the time, sunrise, sunset, moon phase, season, weather, wind and temperature. Animater draws Calendaria's weather itself with **Weather on the map**.

- **Weather on the map** on: Animater draws Calendaria's weather. *Changed in 4.9.1:* FXMaster's effects for Calendaria's weather are no longer hidden. With Calendaria, FXMaster and **Weather on the map** together, both weathers show at once: turn FXMaster's weather off.
- **Weather light** on: the GM's client turns off Calendaria's **Sync Scene Ambience with Weather**, and says so in a notification.
- **Sunrise and sunset colour** on: the GM's client turns off Calendaria's **Sync Scene Ambience with Time of Day**, and says so in a notification.
- **Color the scene as the time of day** off: *new in 3.7.0.* Animater leaves Calendaria's Sync Scene Ambience settings as you set them and steps aside, for tables that prefer Calendaria's colouring.
- **Darkness follows the sun** on: *new in 3.7.1.* Calendaria's darkness by the time of day is turned off while it's on, and a scene where Calendaria was told to leave the darkness alone is left alone. See [[Sun Moon and Shadows]].
- **Weather sounds** on: Calendaria's own weather sound stands down on this screen for the weathers sounded here. Its fantasy weathers keep theirs.

**Animater changes those two Calendaria settings for real, and doesn't change them back.** It turns them off again at each start while its own setting is on. If you turn Animater's setting off and want Calendaria's colouring back, turn it on in Calendaria's settings yourself. Calendaria's darkness by the hour and the weather stays, because that's game rules.

Calendaria's weather comes before any other calendar's, and before Simple Weather's. A weather you set for a scene in the [[Weather Panel]] comes before them all.

*Not confirmed from Animater's code:* Calendaria is reported to sync the weather only on its active scene. If a scene's weather looks wrong, set it in the [[Weather Panel]].

### Simple Calendar Reborn

Gives the time, sunrise, sunset, moon phase and season. It has no weather of its own, so *from 3.7.6* the Weather panel can make weather from the date, with a climate you pick, and shows the coming week with the calendar's day names. *From 4.21.0* the GM can also choose the weather for any part of a coming day by hand. See [[Weather Panel]].

### Simple Weather

*New in 4.20.0. Read from the 4.26.0 code, not tested live.* The weather Simple Weather has rolled for today is used as the calendar's weather: rain, snow, fog, wind, storms with lightning, and its temperature. It works beside Simple Calendar Reborn, for example. There is nothing to set up, and the [[Weather Panel]] says the weather comes from Simple Weather.

- With Calendaria active, Calendaria's weather is used instead.
- While Simple Weather gives the weather, Animater doesn't make any from the date, so there is no climate to pick in the panel.
- A scene's own weather still overrides it.

### FXMaster

Brief scene effects for weather-like catalog spells, with **FXMaster scene effects in catalog animations**. That is all Animater does with it. *Changed in 4.20.0:* its switch on the Setup page shows only while FXMaster is active.

*Changed in 4.9.1:* FXMaster's weather is no longer read, followed or hidden. Animater used to cast cloud shadows from FXMaster's clouds, take its wind from them, flash for FXMaster's lightning, wet the ground and soak creatures for FXMaster's rain and snow, and list FXMaster's effects in the Weather panel. All of that is gone, with the work it did every frame. Rain and snow on the ground and on creatures now come from Foundry's scene weather or Animater's own only. The **FXMaster scene effect** stage in recipes is unchanged and still plays FXMaster's effects.

## PF2e

### PF2e Visioner

- Footsteps, tracks and other movement effects respect what each player's tokens have detected (**Movement respects stealth**). A sneaking creature counts for **Sneaking is quiet**, and a creature only heard can leave **Heard footsteps**. See [[Movement Effects]].
- **Visioner's daylight.** *New in 4.20.0.* Its daylight through windows and openings lights the map for the rules only, and Animater paints how it looks. Those lights don't count as lamps on Animater's floors, water, snow or window glows, so nothing is lit twice.
- **Smoke** that fills a room conceals who is in it, through Visioner. See **Fire and Smoke**.
- **Effect light reveals creatures** is off by default and homebrew: a creature lit by a spell's light counts as lit. Needs Visioner 8.14.12 or later.
- With **Storms change the scene's darkness** on, Visioner follows the real Darkness Level. See [[Storm Darkness]].

### PF2e Creature Sounds

- Large and bigger NPCs sometimes growl as their turn starts (**Creatures growl on their turn**).
- It voices attacking, hurt and dying creatures in place of Animater's own cries, except tokens given an Animater voice.
- Picking an Animater voice mutes it for that token's actor, and going back restores its sound set.
- *New in 4.15.0.* A boss entrance roars with the creature's attack sound from this module, and the boss's death cry is left to it.

### PF2e Summons Assistant

Its creatures count as summoned for **New creatures appear**, and its walls and glowing summons cast effect light.

### PF2e Combater

Players can pick finishers in its item sheet, and sustaining a spell keeps the spell's animation running. Needs Combater 2.6.7 for the second.

### PF2e HUD

Its tracker has the flash screen menus.

### PF2e RPG Numbers

*New in 4.26.0.* With it active, its own damage and healing numbers show, and Animater's [[Floating Text]] draws only misses and conditions.

## Blood

### Splatter

- **Splatter: blood follows the damage** (default on): Animater sets how much each wound bleeds. Slashing and piercing bleed most, bludgeoning less, fire and lightning little, psychic not at all. Crits and killing blows bleed more.
- With that on, Splatter paints the floor's blood instead of Animater.
- The damage lens uses Splatter's blood colours and bloodless creatures, and its Blood Sheet replaces **Blood colours**.

## Others

| Module | What it does with Animater |
|---|---|
| **Dice So Nice** | Attack and damage animations wait for the 3D dice (**Wait for Dice So Nice**). *New in 4.19.0:* so does a critical hit's flash screen, for 12 seconds at most, in PF2e, SF2e and D&D 5e. |
| **Dicer** | *New in 4.19.0.* A critical hit's flash screen waits for its dice too. *From 4.10.0,* a dice set made for it can ask for a short burst of weather over the map, such as snow on a natural 20. **Players' rolls can bring a burst of weather** (Weather & seasons, on by default) says whether a player's roll may. |
| **Light Sources** | *Improved in 4.14.2 and 4.14.3.* Animater knows the lamp, lantern, torch or candle that is lit, in any language, and draws the token holding it. See [[Fire and Lights]]. |
| **The Forge** | *Changed in 4.18.0:* files from its assets library work in flash screens. *Changed in 4.25.9:* the smart selection model runs there. |
| **libWrapper** | *New in 4.3.0.* If it's active, every Foundry method Animater wraps goes through it, so it no longer warns about Animater. |
| **FA Nexus** | *New in 4.8.0.* **Pick in Nexus** on the Map painting bar opens its asset browser and takes the picture you click for walls, doors, windows, roofs, ground, paths or decorations. Nothing of the art is shipped with Animater. *New in 4.23.0:* rooms in **Build a map** and the **Plan view** can be furnished with its pieces, which are downloaded into your world. See [Map Painting](Map-Painting) and [Buildings](Buildings). |
| **DAS · Core** (D&D 5e) | *New in 4.8.3.* A smite it casts after a weapon hit counts as the spell's cast, so its animation plays, on the smite's area or the creature hit. See [Spell and Action Animations](Spell-and-Action-Animations). *From 4.26.0,* while DAS's own floating text is on, it shows in place of Animater's. See [Floating Text](Floating-Text). |
| **Wall Height** | Its top and bottom give wall shadows their height, and Animater's own fields hide. |
| **Token Magic FX** | Optional. Your world's presets are listed and drawn by Tokenshade. |
| **Big Bad Module Manager** | Lock players' Animater options. See [[How Settings Work]]. Features you hard-lock for players are left out when they're asked to choose their immersion. |
| **Arms Reach** | *New in 3.7.0.* Windows use its rule for how far a creature reaches, as doors do. See [Windows and Doors](Windows-and-Doors). |
| **Image Hover** | *New in 3.7.0.* With **Blood on portraits** on, its hover picture shows the creature's blood too. See [Blood and Aftermath](Blood-and-Aftermath). |
| **GGG, PSFX, SoundFx Library** | Sound packs. Whichever are active get used, including for Energy blasts from 3.7.0. |

![Animater settings, Integrations tab with one row](images/settings-integrations.png)

*Only rows for active modules show. This world had PF2e Visioner active and none of the others listed there, so there is one row, and its value isn't the default.*

## For other modules' authors

Animater offers other modules the sun, the moon, sunlight through windows, bursts of weather, boss arrivals and cutscenes. The [API section of the README](https://github.com/roileaf/animater#api) describes the sun, the moon and sunlight; [[Boss Fights]] and [[Cutscenes]] have macros for theirs.

## How far this was checked

Setting names and defaults were read from the code. Other modules' behaviour wasn't tested live while writing this page, and module version numbers come from the changelog and setting text.

## See also

[[Installation and Requirements]] · [[Troubleshooting and FAQ]]
