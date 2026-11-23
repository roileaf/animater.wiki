# How settings work

## Where they are

**Configure Settings → Animater → Animater settings** opens one window with a tab per topic and a search box that looks through every tab:

Look & light · Motion · Floor & world · Sound · Combat drama · Automation & catalogs · Interface & performance · Integrations

Changes apply as soon as you make them. There is no Save button in this window.

Configure Settings itself keeps **Animation quality (this device)** and the buttons that open Animater's windows.

**Every setting in one window.** *New in 4.6.0.* Twenty-three settings that used to be listed only in Configure Settings now have a row in the Animater settings window, beside the feature they belong to: among them the interface bleed family, handout and scene arrivals, how long wet ground and snow last, **Blood on portraits**, **Window icons** and the carrier's volume. *Read from the 4.9.0 code:* five are still listed only in Configure Settings, because the window has no row for them: **Show the Breach wall button**, **Show the Animals button**, **Show the Weather button**, **Painted walls** (with its **on my screen** twin) and **Carrier sounds** (with its twin).

**Searching.** *New in 3.3.0.* Clicking a tab during a search keeps your words and shows that tab's matches. Typing again looks through every tab.

## Floor & world's headings

*New in 4.6.0.* **Floor & world** is the longest tab, so its rows sit under eight headings. Each heading stays at the top of the panel while its rows scroll under it:

| Heading | What's in it |
|---|---|
| **Ground & movement** | Choose your immersion, ground marks, movement effects (with footprints, burrowing, swimming and the floor's blood under it), region steps, floor regions |
| **Shadows & sunlight** | Token, wall, light and cloud shadows, window and canopy light, glints, the sun's colour and time of day |
| **Weather & seasons** | Lightning, leaves, mist, wet ground, snow, ice, trees in the wind, the season, the weather on the map and its sounds |
| **Water & shore** | Coasts, waterfalls, reflections, moving water, rocking ships, river sounds |
| **Caves** | Everything an underground scene adds |
| **Indoors & air** | Sparks, dust, drips, drafts, smoke, fire sounds |
| **Life around the map** | Rats and bats, wildlife, fireflies, the dawn chorus, flies and crows, town life, the tavern murmur |
| **Impacts & breakage** | Energy blasts, doors bursting, projectiles and walls, dispel shatter, shots that stick |

Nothing left the tab, and search works as before. A heading only shows when at least one of its rows does, so a search, a game system or a player's shorter list never leaves an empty heading behind.

**Floor regions in one row.** *Changed in 4.6.3.* The experimental Floor regions button has two switches, and they now sit together in one row under **Ground & movement**: the world's **Experimental: floor regions from the map**, and each screen's **Show the Floor regions button** under it. The row is shown to GMs only. **Map making tools** no longer hides this button; see [[The Animater Workspace]].

## Everyone and My screen

Most features have two switches side by side:

| Switch | Who sets it | What it does |
|---|---|---|
| **Everyone** | Only a GM | Turns the feature on or off for the whole world. |
| **My screen** | Each person, for themselves | Turns it off on this device only. Other players keep theirs. |

A feature shows on your screen only when **both** are on. **My screen can only say no**: a player can't turn on what the GM has turned off for everyone. When that happens, the row shows *Off in this world*.

Players see only the settings for their own screen, so their window is much shorter than the GM's.

## Extra choices

Under some rows you'll find extra settings such as lifetime, strength or reach. Those marked *(this screen)* belong to each player. The rest are the GM's.

A few rows also have a **Preview** button that plays the feature on your own screen as it's set now. *New in 3.8.4:* the kill-cam's row has one. See [[Combat Drama]].

## Putting settings back to their defaults

*New in 3.8.7. Read from the code, not tested live.*

- **Reset this tab**, beside each tab's heading, resets that tab's settings.
- **Reset to defaults…**, at the foot of the window, resets every tab.

Both ask first. A GM chooses **World settings (everyone)**, **This screen's settings**, or both; a player can only reset their own screen's. Before anything changes, a backup file of the values about to change downloads, named `animater-settings-backup-` plus the date and time. Settings already at their default are left alone, and if any reset setting needs a reload, it asks for one.

What a reset leaves alone:

- The buttons that open other windows (Hit sounds, Blood colours and so on) and everything inside them.
- Catalogs and their choices, and recipes. To reset one catalog, use **Reset catalog…** on its page; see [[Spell and Action Animations]].
- **Play my own recipes automatically** and **Also use the … catalogs**, so a reset never silently stops recipes or borrowed catalogs from playing.
- Settings for a system or module that isn't active here, GM-only rows when a player resets, and settings that aren't in the window.

A GM's world reset is applied on every connected screen as it goes, so players may see a short burst of redraws mid-session.

## Settings that only appear sometimes

A setting for one game system or module shows only where it applies. For example, **Wait for Dice So Nice** appears only with Dice So Nice active.

Some rows also show a note such as *Needs Full animation quality on this screen*. That means your **Animation quality** never draws that feature, whatever the switches say. See [[Performance and Quality]].

## Settings per scene, region and object

The window sets the rule for the whole world. Scenes, regions, walls, lights, tiles and tokens each have Animater fields of their own that can change it for that one place. They are all listed in [[Scene and Region Options]].

For example, **Rain and snow fall down the map** is a world setting, and each scene can follow it or choose for itself.

## Other windows

Four rows in the window are buttons that open their own windows:

| Button | Where | What it opens |
|---|---|---|
| **Show and choose** | Floor & world | [Choose your immersion](Getting-Started#4-choose-what-your-table-wants) |
| **Sun and time of day** | Floor & world | The world's default sun and calendar (GM). See [[Sun Moon and Shadows]]. |
| **Hit sounds** | Sound | Weapon surface sounds and your own mix. See [[Sounds and Voices]]. |
| **Blood colours** | Combat drama | Colours by creature type (GM). See [[Blood and Aftermath]]. |

The Hit sounds window has its own **Save** button.

## Keeping a setting the same for all players

With **Big Bad Module Manager (BBMM)** active, each player's own Animater options are also listed in Configure Settings under the same tabs, so a GM can lock them or push a default using BBMM's lock icons. Without BBMM there is no lock, and each player's own switches stay theirs.

## See also

- [[Settings Reference]] lists every setting with its default.
