# Spell and action animations

Catalogs are ready-made animations with sounds for your game system. Turn one on and it plays when the thing happens in your normal workflow.

## What's covered

- **Spells:** casting, flight, impact and area footage that follows the native template: bursts, cones, lines, emanations and walls. Spells that let you choose a damage type animate in the chosen element.
- **Feats, actions and class features:** Demoralize, Grapple, Raise a Shield, Rage, Sneak Attack, Flurry of Blows and many more. Damage riders like Sneak Attack play alongside the Strike.
- **Weapons:** melee, ranged and thrown uses, chosen from the actual Strike. Elemental runes, bombs and firearms are included.
- **Effects and conditions:** persistent layers that follow the token and end when the native effect does. See [[Looks and Tokenshade]].
- **NPC abilities (PF2e, SF2e):** Grab, Constrict, Swallow Whole, Breath Weapon, Trample, Pounce and more.
- **Token motion:** cosmetic lunges, recoils, leaps, charges and stagger poses. Tokens return to their place, so the real position never changes, except for finishers and teleports.
- **Sound:** optional, in step with the visuals, from packs you've installed. See [[Sounds and Voices]].

## Using a catalog

1. Open the catalog in the workspace.
2. Search and filter to find what you want.
3. Turn on the whole catalog with **Use entire catalog**, or one entry with **Use animation**.

While the whole catalog is on, hover a card and use **⊘** to exclude that entry. Click again to include it. Excluded cards appear dimmed.

You can also preview any entry, adjust its token motion, sounds and volume from the catalog controls, and choose **Customize** to make it an editable recipe. Entries marked as needing configuration need setup before automatic playback.

**Catalogs play on their own switch** (Plug & play). **Play my own recipes automatically** covers only your own recipes, not the catalogs.

Every catalog works the same way. The PF2e NPC abilities page also has three switches, the same as the NPC settings below, and **Leave out** skips one ability. The numbers on these pages are from one PF2e test world, so yours may differ.

**When catalogs load.** *New in 3.8.12.* Catalog data no longer loads with the module. See [[Performance and Quality]].

![PF2e spell catalog with filters and the Fireball entry](images/workspace-spells.png)

*The PF2e spell catalog. No animation is playing in this picture. It was taken before 3.8.7, so its header has no **Reset catalog…** button.*

![PF2e active feat catalog](images/workspace-feats.png)

*Feats.*

![PF2e NPC ability catalog with its three switches](images/workspace-npc-abilities.png)

*NPC abilities. The three switches here are the same as the settings below, and **Leave out** skips one ability.*

### Resetting a catalog

*New in 3.8.7. Read from the code, not tested live.*

A GM sees **↺ Reset catalog…** in the header of each catalog page. It puts that one catalog back to the stock catalog:

- Entries you picked, left out or customized are cleared, and its motion, sound, volume, visibility and lasting look choices go back to their defaults.
- The recipes **Customize** made from its entries are deleted. The question it asks first names them (up to ten) and marks the ones you've edited since.
- Your own recipes, the starters, other catalogs' recipes and players' recipes are kept.
- The catalog stays on or paused as it was, unless you tick **Also switch this catalog back to its fresh-install state (off)**.

Before it changes anything, it keeps a copy of what it removes in the world and downloads the same copy as a file. **↶ Restore last reset…** then appears beside the button and puts the catalog back as it was, including whether it was on, and brings the deleted recipes back. Only the latest reset of each catalog is kept. The downloaded file can be brought back with **Import** on the Recipes page.

## Systems

| System | Notes |
|---|---|
| **PF2e** | Spells, feats, actions, class features, weapons, items, conditions, effects, NPC abilities. Weapon rune flourishes. |
| **SF2e** | Its own catalogs. Can borrow PF2e's, and PF2e can borrow its, with **Also use the … catalogs**. |
| **D&D 5e** | Public 2014 and 2024 SRD content. Passive features are excluded from active ability catalogs. See the changes below. |
| **Daggerheart** | The system's own domain cards, weapons and conditions. Animations are designed from the card's domain and kind or the weapon's family and range, not from card text. |
| **Draw Steel** | Hero abilities, with a fallback for monsters and homebrew, and its ten conditions. |

### D&D 5e changes in 3.3.0

*New in 3.3.0. Read from the code, and not seen running in a D&D world.*

- **Casting with nobody targeted.** A spell with no roll to wait for, such as Dragon's Breath, now plays on the caster. What would fall on the target falls on the caster, and what flies or strikes at a target is left out. A spell with an attack, damage or healing roll to come, or a save that deals damage, still waits for that roll, when its targets are known.
- **Breath.** Catalog breath weapons and exhales now draw breath first, but only with a sound pack that has an inhale.

## Areas

- **At a raised creature's height.** *New in 3.5.1.* An area's art from a flying or elevated caster, such as a dragon's breath, is drawn as high as the highest of the caster and those caught in it, instead of on the ground under them. On a scene with levels it stays within the caster's level.
- **With nobody in the area.** *New in 3.5.2, from the changelog; the code path wasn't traced.* An NPC breath or other area ability whose template catches no one still plays, with the creature lunging toward the area.
- **Fewer false alarms in Activity.** *New in 3.5.2.* Using something that places an area no longer also logs "No animation is set" when the area's own animation plays.

## Teleports

Teleport spells let whoever cast them click a spot, and the token jumps there. Turn off **Teleport tokens** if another module already moves tokens for these spells: they then only play their animation.

## Lighting from effects

Glowing effects light the scene around them while they play. See [[Fire and Lights]].

## Scene weather from spells

With FXMaster active, weather-like catalog spells add brief scene effects such as rain, fog or embers. Skipped automatically when the module is missing.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Play my own recipes automatically** | Off | — | — | Your saved recipes play when their spell, attack, damage or area happens. The catalogs have their own Plug & play switch and play whether or not this is on. Turn off overlapping animations in other modules to avoid playing twice. |
| **Also use the SF2e catalogs** | Off | — | — | Items none of this world's recipes or catalogs know, such as Starfinder Anachronism guns and tech, play their SF2e catalog animation. The SF2e spell, feat, action, feature and weapon catalogs appear in Animater under Borrowed from SF2e, where you can turn them on, exclude entries or customize them. *(Only PF2e and SF2e.)* |
| **Animate NPC abilities** | On | — | — | PF2e and SF2e NPCs' monster abilities animate when used: Grab, Constrict, Swallow Whole, Engulf, Breath Weapon (when its area is placed), Trample, Pounce, Rend, Knockdown, Throw Rock, Ferocity, Change Shape and more. Your own recipes for an ability still come first. *(Only PF2e.)* |
| **Animate other NPC abilities from what they do** | On | — | — | With Animate NPC abilities on, an NPC ability that has no animation of its own gets one from what it does: an area it places plays in that shape (cone, line, burst, emanation) and its damage's colour, damage with no area strikes its target, else its traits decide (a teleport blinks, a fear ability cries out). Off: only the named monster abilities animate. *(Only PF2e.)* |
| **Guess NPC Strikes** | On | — | — | An NPC Strike that no weapon or creature attack name places still animates: by its damage (a slashing one rakes like a claw, others land as a blow), and a ranged one by what it throws or spits. Off: those Strikes play nothing unless you make a recipe for them. *(Only PF2e.)* |
| **Weapon effect size** | 1.5 | — | 0.5 to 3 | Multiplies the size of weapon hit and residue effects (1 = the target token's footprint). |
| **Weapon rune flourishes** | On | — | — | Catalog weapon Strikes show each weapon’s runes: potency adds a glint, striking a bigger hit, and each property rune (flaming, frost, shock, holy…) its own accent on a hit. Saved recipes are never changed. *(Only PF2e.)* |
| **FXMaster scene effects in catalog animations** | On | — | — | When FXMaster is active, weather-like catalog spells add brief scene effects (rain, fog, embers). Skipped automatically when the module is missing. |
| **Tokenshade filters in catalog animations** | On | — | — | Catalog animations add matching shader effects on the token itself (flames, frost, glows, shimmer). Drawn by Animater on each screen; nothing is saved to the token. |
| **Teleport tokens** | On | — | — | Teleport spells (Translocate, Friendfetch…) let whoever cast them click a spot, and the token jumps there (Friendfetch drags its targets to the caster on its own). Turn off if another module already moves tokens for these spells: they then only play their animation. |
| **Animater's token motions come first** | On | — | — | While Animater moves a token (a finisher or attack, a condition's trembling or swaying, a look that rocks it), other modules' passing Sequencer motions on that token don't play, such as PF2e RPG Numbers' damage shake. Off: both play, and the token can jitter between them. |
| **Projectiles stop at walls** | On | — | — | Arrows, bolts and thrown weapons strike walls instead of passing through; a hit aims at the part of the target the shooter can see. |
| **Lasting condition animations (this device)** | — | Follow the catalog setting | Follow the catalog setting / Always visible / On application and at its turn start / On application only | How lasting conditions and effects show on your screen. "Follow the catalog setting" uses each catalog's Lasting animation switch in Animater. "On application and at its turn start" plays them when applied and again briefly whenever that creature's turn starts in combat. The Defeated look keeps its own setting. Each player's choice affects only their screen. |

## Limits

- Area animations play once when the area is placed. For visuals that last as long as the area does, use Spell Arsenal. See [[Integrations]].
- Actions whose area is placed separately, such as Dragon Breath, use their regular animation.
- Turn off overlapping animations in other modules to avoid playing twice. See [[Integrations]].

## See also

[[Recipe Studio and Finishers]] · [[The Animater Workspace]]
