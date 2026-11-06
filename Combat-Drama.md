# Combat drama

The things that make a fight feel heavy. Several can be uncomfortable to watch, so each player has their own switch, and those whose browser asks for reduced motion start with the strongest ones off.

## The damage lens

Blood on the lens, on **players' screens only**. Preview all of it on the workspace's **Damage showcase** page, which plays it on the GM's screen as a player would see it.

- When a creature is hurt, its blood splats on the screens of players whose creature stands next to it, whoever struck it. **Enemy blood reaches** changes who that is.
- When your own creature is hit, the view closes in (**Tunnel vision when hurt**) and its own blood splashes the screen. A few heavy heartbeats go with it (**Heartbeat when hurt**).
- **Wounded view** keeps your creature's state on screen: the edges darken red from half its HP, and at 0 HP the view closes to a dim blurred window while the world goes nearly silent.
- **Damage type effects** adds a mark for each energy type: fire scorches the edges, cold frosts them, lightning arcs across, force cracks the lens, and so on.

Bloodless creatures, creatures that screen can't see and hidden tokens never bleed on it. The **Blood** choice in the Hit sounds window also affects it: Off turns it off, Subtle makes it subtle. With Splatter active, it uses Splatter's blood colours and bloodless creatures.

## The view

| Feature | What it does | Quality needed |
|---|---|---|
| **Camera shake** | Big blasts jolt the view, less the further away. | Full or Light |
| **Giant footfalls shake the view** | A small tremor from Huge and Gargantuan creatures. Needs Camera shake on. | Full or Light |
| **Slow-motion kill-cam** | On a killing blow on an NPC, the view eases toward it and the colour fades for a moment. **Off by default.** | Full or Light |
| **Map distortion** | Blasts ripple the map, lasting fire shimmers, teleports warp the air. | Full |
| **Screen tint** | An elemental spell washes the view in its colour as it lands. Weapon Strikes never tint. | Any |

## Hits and kills

- **Momentum:** hits in a row by the same attacker on the same target land harder. In PF2e and SF2e, a third Strike in a turn that misses looks strained.
- **Damage reactions:** a token taking energy damage flashes in that damage's look.
- **Damage-typed knockouts:** a creature dropping to 0 HP goes down in the look of what dropped it.
- **Dispels shatter lasting effects:** a successful counteract or dispel breaks lasting areas and auras like glass.
- **Hide the result of private GM rolls:** a GM's private attack animates without showing whether it hit. **Off by default.**
- **Hero Point, Mythic Point and Heroic Inspiration glows:** a character awarded one glows, in the systems that have them.
- **Wait for Dice So Nice:** attack and damage animations start when the 3D dice have landed.

Finishers are on [[Recipe Studio and Finishers]].

## Flash screens

Full-screen cards for moments in combat, built on the workspace's **Flash screens** page.

The Combat Tracker shows **⚡ Opening** and **Ending** menus for the current combat: a screen, Random or None, plus ▶ to preview. PF2e HUD's tracker has the same menus. A combat that picks nothing uses the world default. Screens such as Last One Standing, Enemy Defeated and Party Member Down wait for a kill finisher to end.

![Animater settings, Combat drama tab](images/settings-combat-drama.png)

*A test world's window: values shown may differ from the defaults.*

![Flash screens page with title card previews and on-off switches](images/workspace-flash-screens.png)

*The Flash screens page. Screens are grouped by when they play, and each has an on-off switch.*

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Momentum** | On | — | — | Hits in a row by the same attacker on the same target, in one turn (or within 12 seconds out of combat), land harder: bigger, louder and with stronger ripples. A miss starts the streak over. In PF2e and SF2e, a third Strike in a turn that misses looks strained. |
| **Hero Point glow** | On | On | — | A character awarded a Hero Point glows gold for a moment, on every screen that can see their token. *(Only PF2e and SF2e.)* |
| **Mythic Point glow** | On | — | — | A character who gains a Mythic Point pulses violet and gold; one who spends one flares violet. *(Only PF2e and SF2e.)* |
| **Heroic Inspiration glow** | On | On | — | A character given Heroic Inspiration glows gold for a moment; one who spends it flares bright. On every screen that can see their token. *(Only D&D 5e.)* |
| **Damage lens** | On | On (off at first if the browser asks for reduced motion) | — | Blood on the lens, on players' screens only. When a creature is hurt, its blood splats on the screens of players whose creature stands next to it, whoever struck it (Enemy blood reaches), more for more damage, on the side it is; a ranged attacker far off sees none. When the player's own creature is hit, the view closes in (tunnel vision) and its own blood splashes the screen; a badly hurt creature keeps a faint tunnel in combat. Uses Splatter's blood colours and bloodless creatures when Splatter is active. Bloodless creatures, creatures that screen cannot see and hidden tokens never bleed on it. Players' Blood sounds choice (Hit sounds) Off turns it off, Subtle makes it subtle. |
| **Damage lens amount** | — | Heavy | Heavy / Subtle / None (no blood) | Heavy: bigger splats that drip and stay about four and a half seconds for a big hit. Subtle: a few small splats near the edges for about three seconds, and a lighter tunnel vision. None: no blood on the screen, with tunnel vision and the heartbeat kept by their own switches. Low animation quality draws Subtle in place of Heavy. How long it stays is set with Damage lens duration. |
| **Tunnel vision when hurt** | — | On (off at first if the browser asks for reduced motion) | — | When your creature is hit, the view closes in from the edges for a few seconds, harder hits closer. Off at first when this browser asks for reduced motion. |
| **Heartbeat when hurt** | — | On | — | When your creature is hit, a few heavy heartbeats under the tunnel vision, harder hits louder and faster; while it stays at or under a quarter of its HP in combat, a quiet heartbeat that quickens the lower it gets. Played at the Hit sounds volume. |
| **Wounded view** | — | On | — | With the damage lens on, your own creature's state stays on your screen: from half its HP the edges darken red, deeper as it falls (beating with the heartbeat at a quarter HP in combat, much fainter out of combat), each hit taken leaves a stain or two on the edges that stay until it is healed, and under a quarter HP in combat the music and ambience close in. At 0 HP, dying or unconscious, the view closes to a dim blurred window, the world goes nearly silent and a faint heartbeat goes on; waking up gasps back to the light. Damage lens amount Subtle halves it; Low animation quality keeps only the edges. |
| **Damage type effects** | On | On (off at first if the browser asks for reduced motion) | — | On players' screens only, with the same rule as the damage lens: each energy damage type their creature takes, or a creature next to it takes, leaves its own short mark on the screen beside the blood. Fire scorches the edges and throws embers, cold frosts them over, lightning arcs across, acid drops and bubbles, poison sways the view, sonic ripples it, force cracks the lens, void drains its colour, vitality flares, mental damage doubles the view, spirit sends pale wisps; Daggerheart's magic shimmers. Stronger for more damage, clearly stronger for critical hits. Damage lens amount Subtle and Subtle gore tone it down; Low animation quality keeps only the marks. |
| **Enemy blood reaches** | Adjacent creatures | — | Adjacent creatures / Within one square (reach) / The attacker, wherever it is | Whose screens a hurt creature's blood splashes: players whose creature is adjacent to it, also those one square away (reach), whoever struck it; or only the player whose creature struck it, wherever it stands (a ranged shot too). With adjacent or reach, a ranged attacker far off sees none. |
| **Damage lens shows** | Hits taken and creatures hurt nearby | As the GM set | Hits taken and creatures hurt nearby / Only hits taken / Only creatures hurt nearby | Which blows reach a player's screen: hits their creature takes and blood from creatures hurt next to it, only hits it takes, or only creatures hurt next to it. Covers the blood, tunnel vision, the heartbeat on a hit and the damage type effects. The wounded view of a hurt creature stays with its own switch. |
| **Damage lens duration (seconds)** | 4.5 | 0 | 2 to 20 | How long a big hit's blood stays on players' screens, in seconds (4.5 by default). Smaller hits stay proportionally shorter, drying and fading stretch with it, and damage type effects hold longer or shorter to match. |
| **Show flash screen menus in the Combat Tracker** | — | On | — | The ⚡ Opening and Ending menus in the Encounter tab, its popout and PF2e HUD's tracker. Hidden, combats still play the default flash screens. *(GMs only.)* |
| **Hide the result of private GM rolls** | Off | — | — | A GM's private attack or save animates without showing whether it hit or missed: the shot flies at the target and nothing lands. Off: private rolls animate their real result, like public ones (the numbers stay private either way). |
| **Wait for Dice So Nice** | — | On | — | Attack and damage animations start when the 3D dice for that roll have landed, so a hit or miss plays after you see the result. *(Only with Dice So Nice active.)* |
| **Hope/Fear accent** | On | — | — | Daggerheart: a duality roll with Hope adds a short gold glint on the roller's token, one with Fear a dark purple wisp, beside the item's own animation. Critical successes keep their own crit visuals. *(Only Daggerheart.)* |
| **Camera shake** | On | On (off at first if the browser asks for reduced motion) | — | Big blasts jolt the view for a moment on each screen, more for bigger blasts and less the further away they land. Drawn only on screens at Full or Light animation quality. |
| **Camera shake strength** | — | 1 | 0.25 to 4 | How hard blasts shake the view on this screen, as a multiple of the usual jolt. Above 1 it also lasts longer (4 shakes about twice as long). |
| **Giant footfalls shake the view** | On | — | — | Every footfall of a Huge or Gargantuan creature gives a small tremor to screens that hear it nearby, stronger the heavier it is (a stone golem or a dragon more than a giant). Needs Camera shake on. |
| **Slow-motion kill-cam** | Off | On | — | When a killing blow lands on an NPC, every screen that can see it eases the view towards it with a gentle zoom, slows Animater's effects on it and fades the colour for a moment, then pans back. The finisher and Finish Him! wait for it. Drawn only on screens at Full or Light animation quality. |
| **Map distortion** | On | On | — | Big blasts ripple across the map, lasting fire shimmers with heat and teleports warp the air. Drawn only on screens at Full animation quality. |
| **Shockwave reach (× blast size)** | 1.5 | — | 1 to 4 | How far a blast's shockwave ripples across the map, as a multiple of the blast's size. It always clears the blast by at least a square, and its ripple keeps the same width at any reach. |
| **Screen tint** | On | On | — | An elemental spell washes the view in its element's colour for a moment as it lands: a Fireball glows orange, lightning strobes blue-white, cold blinks icy blue, void dims the screen. Bigger areas tint more, and a far-off blast less. Weapon Strikes never tint. |
| **Screen tint strength** | — | 1 | 0.25 to 2 | How strongly the colour washes over this screen, as a multiple of the usual tint. |
| **Afterimage trails** | On | On | — | Charges, leaps, knockbacks and teleports that Animater plays leave a brief trail of ghost copies behind the token. |
| **Damage reactions** | On | — | — | A token that takes energy damage (fire, cold, lightning, acid, poison and so on) flashes in that damage's look. Physical damage keeps its weapon animation only. |
| **Damage-typed knockouts** | On | — | — | A creature dropping to 0 HP goes down in the look of the damage that dropped it: burned to ash, frozen and shattered, fried by lightning. Off: a plain collapse. |
| **Dispels shatter lasting effects** | On | On | — | After a successful counteract check (PF2e, SF2e) or Dispel Magic or Counterspell (D&D 5e), Animater's lasting areas and auras that end in the next few seconds break apart like glass. A failed one makes the lasting animations on its targets flicker, then hold. |

## See also

[[Blood and Aftermath]] · [[Performance and Quality]] · [[For Players]]
