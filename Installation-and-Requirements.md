# Installation and requirements

## What you need

| | Module | Notes |
|---|---|---|
| **Required** | Foundry VTT 14 | Animater's minimum and verified version are both 14. |
| **Required** | [Sequencer](https://github.com/fantasycalendar/FoundryVTT-Sequencer) 4.2 or later | Plays the effects. |
| **Required, pick one** | JB2A Free (`JB2A_DnD5e`) or JB2A Patreon (`jb2a_patreon`) | The art for the catalogs. Patreon unlocks the full set, and every animation has a Free fallback. You don't need both. |
| Recommended | [GGG](https://github.com/ChasarooniZ/GGG-Sequencer-Sound-DB-Collection) | Primary sound library for spells, feats and weapons. |
| Recommended | [SoundFx Library](https://github.com/MaterialFoundry/SoundFxLibrary) | Fallback sounds when GGG or PSFX are missing. |
| Recommended | [PF2e Creature Sounds](https://github.com/olilan1/pf2e-creature-sounds) | Creature voices for natural attacks in PF2e. |
| Recommended | [FXMaster](https://github.com/gambit07/fxmaster) | Brief scene weather for storm and weather spells in the catalogs. |
| Optional | PSFX | Another sound pack Animater can use. |
| Optional | Calendaria or Simple Calendar Reborn | The date, season, moon phase and (Calendaria) the weather and temperature. See [[Sun Moon and Shadows]] and [[Weather Panel]]. |

Spell, weapon and icon media comes from the packs you install. Animater does ship some sounds of its own for the world around the fight, including creature voices, weather and wildlife.

## Supported game systems

| System | Notes |
|---|---|
| Pathfinder 2e | The most live table testing, and the richest catalogs. |
| Starfinder 2e | Shares PF2e's rules engine. Less live testing. |
| D&D 5e | Built from the public 2014 and 2024 SRD content. Less live testing. |
| Daggerheart | Verified against system 2.10.12, and the least live testing. Its library lists the system's own domain cards, weapons and conditions. |
| Draw Steel | Verified with Draw Steel 1.1.2, according to the changelog. |

Multiplayer playback has also had less testing than single-table PF2e use.

## Install

1. In Foundry, go to **Add-on Modules → Install Module** and paste this manifest URL:

   ```
   https://github.com/roileaf/animater/releases/latest/download/module.json
   ```

   For a specific version, use the manifest attached to that version on the [releases page](https://github.com/roileaf/animater/releases).
2. Activate **Sequencer**, one **JB2A** pack and **Animater** in your world.
3. Carry on with [[Getting Started]].

## If something is missing

The workspace shows a warning at the top of every page if Sequencer isn't ready or JB2A is missing, with a button to its Setup page. More in [[Troubleshooting and FAQ]].

![Setup page with Sequencer, JB2A and system checks](images/workspace-setup.png)

*The Setup page when everything is in place. The versions shown are from one test world.*

