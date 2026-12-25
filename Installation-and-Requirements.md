# Installation and requirements

## What you need

| | Module | Notes |
|---|---|---|
| **Required** | Foundry VTT 14 | Animater's minimum and verified version are both 14. |
| **Required** | [Sequencer](https://github.com/fantasycalendar/FoundryVTT-Sequencer) 4.2 or later | Plays the effects. |
| **Required, pick one** | JB2A Free (`JB2A_DnD5e`) or JB2A Patreon (`jb2a_patreon`) | The art for the catalogs. Patreon unlocks the full set, and every animation has a Free fallback. You don't need both. |
| Optional | [GGG](https://github.com/ChasarooniZ/GGG-Sequencer-Sound-DB-Collection) | Primary sound library for spells, feats and weapons. |
| Optional | [SoundFx Library](https://github.com/MaterialFoundry/SoundFxLibrary) | Fallback sounds when GGG or PSFX are missing. |
| Optional | [PF2e Creature Sounds](https://github.com/olilan1/pf2e-creature-sounds) | Creature voices for natural attacks in PF2e. |
| Optional | [FXMaster](https://github.com/gambit07/fxmaster) | Brief scene weather for storm and weather spells in the catalogs. |
| Optional | PSFX | Another sound pack Animater can use. |
| Optional | libWrapper | If it's active, Animater wraps Foundry's methods through it. |
| Optional | FA Nexus | Its asset browser can hand your own pictures to Map painting. See [[Map Painting]]. |
| Optional | Calendaria or Simple Calendar Reborn | The date, season, moon phase and (Calendaria) the weather and temperature. See [[Sun Moon and Shadows]] and [[Weather Panel]]. |
| Optional | Simple Weather | *From 4.20.0* the weather it rolls for today shows on the map. See [[Integrations]]. |

Spell, weapon and icon media comes from the packs you install. Animater does ship some sounds of its own for the world around the fight, including creature voices, weather and wildlife.

*Changed in 4.4.0:* Animater only asks Foundry for Sequencer. It used to list the sound packs and FXMaster as recommended, and Foundry's install dialog ticked them for you. Everything Animater does with an optional module is skipped when it's missing, so you can uninstall any you don't want.

Map painting's **Edges: Model**, Lift from map and Floor regions' Smart selection use a segmentation model that downloads once, about 456 MB, after asking. It runs in your browser, on the graphics card where it can and otherwise on the processor (*from 4.1.4*), and the map isn't sent anywhere.

## Supported game systems

| System | Notes |
|---|---|
| Pathfinder 2e | The most live table testing, and the richest catalogs. |
| Starfinder 2e | Shares PF2e's rules engine. Less live testing. |
| D&D 5e | Built from the public 2014 and 2024 SRD content. Less live testing. |
| Daggerheart | Verified against system 2.10.12, and the least live testing. Its library lists the system's own domain cards, weapons and conditions. |
| Draw Steel | Version 1.2's ability cards are read *from 4.26.0*. Before that it was checked with 1.1.2, according to the changelog. |

Multiplayer playback has also had less testing than single-table PF2e use.

## Install

1. In Foundry, go to **Add-on Modules → Install Module** and paste this manifest URL:

   ```
   https://github.com/roileaf/animater/releases/latest/download/module.json
   ```

   For a specific version, use the manifest attached to that version on the [releases page](https://github.com/roileaf/animater/releases).
2. Activate **Sequencer**, one **JB2A** pack and **Animater** in your world.
3. Carry on with [[Getting Started]]. *From 4.20.0* a welcome tour opens by itself for a GM the first time.

## If something is missing

The workspace shows a warning at the top of every page if Sequencer isn't ready or JB2A is missing, with a button to its Setup page. More in [[Troubleshooting and FAQ]].

![Setup page with Sequencer, JB2A and system checks](images/workspace-setup.png)

*The Setup page when everything is in place. The versions shown are from one test world.*

