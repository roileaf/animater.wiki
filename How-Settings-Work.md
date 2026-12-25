# How settings work

## Where they are

**Configure Settings → Animater → Animater settings** opens one window with a tab per topic and a search box that looks through every tab:

| Group | Tabs |
|---|---|
| **Creatures** | Look & light · Motion · Combat · Blood |
| **The map** | Ground & tracks · Light & shadow · Weather & seasons · Water · Caves & indoors · Life |
| **Spells & sound** | Spells & impacts · Sound |
| **Table** | Scenes & map making · Automation & catalogs · Interface & performance · Integrations |

*Changed in 4.16.0.* The long **Floor & world** tab was split into the map's own tabs, and **Combat drama** became **Combat** and **Blood**. **Integrations** shows only when a module it has a setting for is active.

Changes apply as soon as you make them. There is no Save button in this window.

Configure Settings itself keeps **Animation quality (this device)** and the buttons that open Animater's windows.

**Every setting in one window.** Every setting has a row here, beside the feature it belongs to. Which buttons you see in the Animater controls is one list of ticks, **Buttons in the Animater controls**, under **Interface & performance**. Every sound's volume can also be set in one place: **Volumes**, under **Sound**.

**Searching.** *New in 3.3.0.* Clicking a tab during a search keeps your words and shows that tab's matches. Typing again looks through every tab.

## Rows worth knowing

**Caves & indoors** has two headings: **Caves**, for what an underground scene adds, and **Fire, smoke and air**. Each stays at the top of the panel while its rows scroll under it.

**Floor regions in one row.** *Changed in 4.6.3.* The experimental Floor regions button has two switches, and they now sit together in one row under **Ground & tracks**: the world's **Experimental: floor regions from the map**, and each screen's **Show the Floor regions button** under it. The row is shown to GMs only. **Map making tools** no longer hides this button; see [[The Animater Workspace]].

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
- **Tours**, beside it, opens the welcome tour; see [[Getting Started]].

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

Some rows in the window are buttons that open their own windows:

| Button | Where | What it opens |
|---|---|---|
| **Show and choose** | Ground & tracks | [Choose your immersion](Getting-Started#4-choose-what-your-table-wants) |
| **Sun and time of day** | Light & shadow | The world's default sun and calendar (GM). See [[Sun Moon and Shadows]]. |
| **Hit sounds** | Sound | Weapon surface sounds and your own mix. See [[Sounds and Voices]]. |
| **Floating text styles** | Combat | The lettering of each kind of damage and condition (GM). See [[Floating Text]]. |
| **Blood colours** | Blood | Colours by creature type (GM). See [[Blood and Aftermath]]. |

The Hit sounds window has its own **Save** button.

## Keeping a setting the same for all players

With **Big Bad Module Manager (BBMM)** active, each player's own Animater options are also listed in Configure Settings under the same tabs, so a GM can lock them or push a default using BBMM's lock icons. Without BBMM there is no lock, and each player's own switches stay theirs.

## See also

- [[Settings Reference]] lists every setting with its default.
