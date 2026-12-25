# Combat drama

The things that make a fight feel heavy. Several can be uncomfortable to watch, so each player has their own switch, and those whose browser asks for reduced motion start with the strongest ones off.

Most of these settings are on the settings window's **Combat** tab. Camera shake, giant footfalls and afterimage trails are under **Motion**, screen tint under **Look & light**, and energy blasts, map distortion and dispels under **Spells & impacts**. *Changed in 4.16.0:* before, they were spread over other tabs. *New in 4.6.0:* **Choose your immersion** has a **Combat drama** start for a GM, which ticks living creatures, footprints, blood and what a fight leaves behind, and keeps the cave-in, blast, breach, Moments, Blood and Tidy up buttons on the bar. See [[The Animater Workspace]].

## The damage lens

*Changed in 4.16.0:* the lens is one row on the **Combat** tab, with all its options under it.

Blood on the lens, on **players' screens only**. Preview all of it on the workspace's **Damage showcase** page, which plays it on the GM's screen as a player would see it.

- When a creature is hurt, its blood splats on the screens of players whose creature stands next to it, whoever struck it. **Enemy blood reaches** changes who that is.
- When your own creature is hit, the view closes in (**Tunnel vision when hurt**) and its own blood splashes the screen. A few heavy heartbeats go with it (**Heartbeat when hurt**).
- **Wounded view** keeps your creature's state on screen: the edges darken red from half its HP, and at 0 HP the view closes to a dim blurred window while the world goes nearly silent.
- **Damage type effects** adds a mark for each energy type: fire scorches the edges, cold frosts them, lightning arcs across, force cracks the lens, and so on.
- **A friend's blow** (below) shows an ally's hit crossing the screen before the enemy's blood lands.

Bloodless creatures, creatures that screen can't see and hidden tokens never bleed on it. The **Blood** choice in the Hit sounds window also affects it: Off turns it off, Subtle makes it subtle. With Splatter active, it uses Splatter's blood colours and bloodless creatures.

### A friend's blow

*New in 4.0.0. Read from the code, not tested live.*

When a friend strikes the enemy standing next to your creature, the blow itself sweeps across your screen first, much larger than on the map and coming from the friend's side. As it connects, the view flinches, a flash in the damage's colour goes off, and then the enemy's blood lands on the lens.

- **Who counts as a friend:** a creature you own, or one with the same disposition as yours (friendly or neutral, never hostile).
- **What it shows:** a sword, axe, spear or mace swing, an arrow, or a fire, cold, lightning or force bolt. Animater picks it from the weapon's or spell's name and the damage type. Bows and crossbows always show an arrow, even where the system calls them melee.
- **It needs JB2A** (the free or Patreon module), since it plays JB2A's own weapon and spell clips. Without it only the blood plays.

Turn it off for your screen with **Show a friend's blow**, under the damage lens row. It's on by default.

On the **Damage showcase** page, **A friend hits** plays it on the GM's screen. Its **Strikes with** list picks the weapon or spell, or **By damage type**. The nearest other player creature to the enemy is used as the friend.

## The interface bleeds

On **players' screens only**, a badly hurt creature's wound leaves the map and carries across Foundry's own interface: the chat log, the hotbar and the tool strip. It starts at half the creature's HP and grows as it falls. It has its own row on the **Combat** tab, with a tick for each look under it.

| Look | What it does | At first |
|---|---|---|
| **Wound at the edges** | The interface darkens and reddens at its outer edge. | On |
| **Blood on the glass** | Blood is thrown across the whole window when the creature is hurt. | On |
| **Colour drains** | The colour fades from Foundry's panels as the creature nears death. | On |
| **Heartbeat** | A slow double beat in the darkened edges, at a quarter HP or less. | On |
| **Tunnel** | The whole interface closes in from every side. | Off |
| **Shudder** | The whole window jolts on a hit. | Off |

**Keep the chat readable** thins the blood over the chat log, so a roll is never lost under it. Each player sets **Interface bleed strength** for their own screen, or turns the whole thing off there. Low animation quality turns it off.

*Changed in 4.14.2:* **Blood and impact** in **Choose your immersion** now covers the red edges and the heartbeat too, so unticking it turns them off. A player who turns **Heartbeat when hurt** off also stops the red edges from beating, and turning the damage lens off on a screen stops the heartbeat there.

## The view

| Feature | What it does | Quality needed |
|---|---|---|
| **Camera shake** | Big blasts jolt the view, less the further away. | Full or Light |
| **Giant footfalls shake the view** | A small tremor from Huge and Gargantuan creatures. Needs Camera shake on. | Full or Light |
| **Earth spells shake the ground** | *New in 4.13.0.* A spell of earth jolts the view, brings dust down from a ceiling and rings nearby ponds. See [[Spell and Action Animations]]. The jolt needs Camera shake on. | Full or Light |
| **Slow-motion kill-cam** | On a killing blow on an NPC, the view eases toward it and the colour fades for a moment. **Off by default.** | Full or Light |
| **Map distortion** | Blasts ripple the map, lasting fire shimmers, teleports warp the air. | Full |
| **Screen tint** | An elemental spell washes the view in its colour as it lands. Weapon Strikes never tint. | Any |

**Kill-cam length.** *New in 3.8.4.* **Kill-cam length** (GM) sets how long the slow motion lasts, from 1 to 5 seconds, including the pan back. The default is 2.5 seconds; before 3.8.4 it was 1.2. A longer kill-cam also slows the effects further. Finishers and Finish Him! screens wait this long. The row's **Preview** button plays a kill-cam on your own screen at the length set, on your selected token, else the first token you can see, else the middle of your view.

## Hits and kills

- **Floating text:** *New in 4.26.0.* damage, healing, misses and conditions float over creatures in Animater's own lettering. See [[Floating Text]].
- **Momentum:** hits in a row by the same attacker on the same target land harder. In PF2e and SF2e, a third Strike in a turn that misses looks strained.
- **Damage reactions:** a token taking energy damage flashes in that damage's look.
- **Saving throw reactions:** a creature reacts to its own saving throw: it shrugs it off, resists, or staggers as it takes the brunt. *New switch in 4.10.2;* the reaction itself is not a catalog entry, so this is the only place to turn it off. *Also since 4.10.2,* a prone creature takes what is done to it (a stagger, a shake, a recoil) lying down, and is shown on its feet only for what it does itself (a lunge, a leap, a throw).
- **Damage-typed knockouts:** a creature dropping to 0 HP goes down in the look of what dropped it.
- **Undead Fortitude (D&D 5e):** *new in 4.25.25.* A creature with Undead Fortitude that drops to 0 HP isn't treated as dead until its save is known, whether a module rolls it or you do. The finisher, the death, the kill-cam and Finish Him! all wait. If the save is made, none of them play; if it fails, they play then. A critical hit or radiant damage kills at once, as the rule says. With no save rolled within ten seconds, the creature counts as dead.
- **Bosses:** *new in 4.15.0.* A creature you've brought in with the Boss entrance panel dies in a way of its own, by the kind of the killing blow. See [[Boss Fights]].
- **Dispels shatter lasting effects:** a successful counteract or dispel breaks lasting areas and auras like glass.
- **Hide the result of private GM rolls:** a GM's private attack animates without showing whether it hit. **Off by default.**
- **Hero Point, Mythic Point and Heroic Inspiration glows:** a character awarded one glows, in the systems that have them. *New in 3.3.0, and not tested live:* **Hope glow** in Daggerheart and **Victory glow** in Draw Steel. A recipe can play in place of any of them, and since 3.7.6 each glow comes as a ready starter recipe you can change. See [[Recipe Studio and Finishers]].
- **Wait for Dice So Nice:** attack and damage animations start when the 3D dice have landed.
- **Fights break things.** *New in 4.0.0.* On a scene with **Breakable props** on, a melee miss can break a prop beside its target, and a creature thrown into a prop by a finisher's knockback, a push or a blast's push smashes it. See [[Breakable Props]].
- **The first hit in Firefox.** *Fixed in 4.5.4.* The looks a hit puts on a creature are now prepared ahead in Firefox, so the first hit of a session no longer freezes the map. See [[Performance and Quality]].

Finishers are on [[Recipe Studio and Finishers]].

## Energy blasts

The **Energy blast** button in the Animater controls (GM) sets off a blast where you click. Its settings are under **Spells & impacts** in the settings window. Pick a kind (Fire, Cold, Lightning, Acid, Force, Void, Radiant, Sonic, Poison or Psychic), scroll to size it, hold Shift to double it, and click. Escape or a right-click cancels. It's **a show only: no one is hurt.** It's drawn at Balanced quality or better. Fire also melts lying snow; see [[Snow and Wet Ground]].

### Your own blasts

*New in 3.7.6, changed in 3.8.0. Read from the code, not tested live.*

After the ten kinds, the picker lists the world's own blasts. A GM makes one with **New blast** and changes or deletes them with **Edit mine**. Each has:

| Field | What it sets |
|---|---|
| **Name** | Its button in the picker. |
| **Based on** | The kind it's built on: what it leaves on the floor, and what "As …" means in the fields below. |
| **Look** | Animater's own blast of that kind, or **An animation from the asset browser**. *New in 3.8.0:* **Choose…** opens Animater's asset browser on its impacts, and the chosen animation plays at the blast's size, with the kind's mark left under it. A screen without Sequencer or that animation sees Animater's own blast instead. |
| **Size** | In squares from its middle. Scrolling still changes it while you aim. |
| **On creatures** | As its kind, Nothing, Burn, Frost, Shock, Shove, Tremble, or **A Tokenshade preset**, picked under **Tokenshade preset**. |
| **Sound** | As its kind, as any other kind, **A file…** (Foundry's file picker, starting in Animater's own sounds) or Silent. |
| **Shake** | As its kind, None, Light or Heavy. |
| **Melts snow** | On by default for fire-based blasts. |

They're kept for the world. A fired blast carries its whole description, so every screen draws it the same way.

*Code and changelog differ:* the 3.7.6 changelog says a blast of your own has its own main and highlight colours. The editor in the current code has no colour fields, so your blasts use their kind's colours.

### Blasts touch the creatures

*New in 3.7.0. Read from the code, not tested live.*

With **Blasts touch the creatures** on (the default), creatures caught in a blast react for **Blast reactions last** seconds (5 by default, 2 to 12): fire sets them alight, cold rimes them in frost, lightning crackles round them, force and sonic throw them back, and void and psychic make them tremble. Acid, radiant and poison have no reaction. A creature is caught when its middle is inside the ring, or a big one's body reaches into it.

Since 3.7.6 the flames, frost and dark haze are sized by the creature's squares, not by its art, so a one-square token with oversized art no longer burns several squares high.

**Blasts break things.** *New in 4.5.0. Read from the code, not tested live.* With **Energy blasts break what they catch** on (the default), a blast breaks the props, doors, windows and decorations its own energy would break, by the same rules a spell's area follows: fire burns a rug and lights lamp oil, force and sonic smash stone, psychic breaks nothing. As for a spell's area, what may break at all is up to the scene's own switches. See [[Breakable Props]]. Turn it off to keep blasts a show for the eye alone.

**Force and sonic blasts really push** (off by default, GM) moves the caught creatures' tokens half a square away from the blast instead of only throwing them back for show. A wall stops the push, but a breakable prop or door in the way is smashed (see [[Breakable Props]]). This one does change where tokens stand.

### Blast sounds and frost

*New in 3.7.0.* With a sound pack installed (GGG, PSFX or Sound FX Library), each kind layers a matching spell hit from the pack over its own sound, for example a thunder crash for lightning or ice cracking for cold. Without a pack, blasts keep Animater's own sounds. A cold blast leaves hoarfrost on the floor, with a glazed, cracked sheet of ice at its middle.

## Flash screens

Full-screen cards for moments in combat, built on the workspace's **Flash screens** page.

The Combat Tracker shows **⚡ Opening** and **Ending** menus for the current combat: a screen, Random or None, plus ▶ to preview. PF2e HUD's tracker has the same menus. A combat that picks nothing uses the world default. Screens such as Last One Standing, Enemy Defeated and Party Member Down wait for a kill finisher to end.

*Changed in 4.19.0:* the **Critical!** screen waits until the 3D dice have landed (Dice So Nice or Dicer), so it no longer gives the roll away. This works in PF2e, SF2e and D&D 5e.

![Flash screens page with title card previews and on-off switches](images/workspace-flash-screens.png)

*The Flash screens page. Screens are grouped by when they play, and each has an on-off switch. Taken on Animater 4.26.0.*

### Turn screens

*New in 4.18.0. Read from the 4.26.0 code, not run for this page.*

A flash screen can play as turns pass, in every system. The **Turns** group on the Flash screens page has four to start from. All are switched off at first, and each says for itself whose turns it plays on and who sees it.

| Screen | Plays | Shown to, at first |
|---|---|---|
| **Your Turn** | As a turn begins | Its players and the GM |
| **Your Move (cut-in)** | As a turn begins | Everyone |
| **Spotlight** | As a turn begins | Everyone |
| **Up Next** | One turn before | Its players only |

One screen can be on for turns beginning and one for up next. In the editor:

| Field | Choices |
|---|---|
| **Plays at** | **Turn start**, or **Up next (one turn before)**. |
| **Turns of** | **The party** (the default) or **Everyone in combat**. |
| **Shown to** | **Everyone**, **Its players + GM** or **Its players only**. |

- A **Portraits** layer can show **Whose turn it is** or **Who is up next**, and text can use `{turn}` and `{next}` for their names.
- A **hidden combatant's** turn is never shown to players.
- A turn screen waits for one that is already playing. If the turn has moved on by then, it is skipped.
- **Show players' turn screens to me (GM)**, on the **Combat** tab, lets a GM skip the turn-start screens of the players' characters. The players still see theirs. *New in 4.25.21.*

### Pictures and sounds on a screen

- **Several sounds for one screen.** *New in 4.19.0.* In the editor's **Screen** tab, **+ Add another sound** lists more under the first. Each time the screen plays, one is picked at random, never the same one twice in a row, and everyone hears the same one.
- **Web links.** *Since 4.18.0* a picture, video or sound can be a full web link, which is what The Forge's Assets tab gives. Before, it was saved empty.
- **Animated tokens.** *Since 4.25.2* a Portraits layer shows a token whose art is a video.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Momentum** | On | — | — | Hits in a row by the same attacker on the same target, in one turn (or within 12 seconds out of combat), land harder: bigger, louder and with stronger ripples. A miss starts the streak over. In PF2e and SF2e, a third Strike in a turn that misses looks strained. |
| **Hero Point glow** | On | On | — | A character awarded a Hero Point glows gold for a moment, on every screen that can see their token. A recipe with the Heroic resource trigger plays instead. *(Only PF2e and SF2e.)* |
| **Mythic Point glow** | On | — | — | A character who gains a Mythic Point pulses violet and gold; one who spends one flares violet. A recipe with the Heroic resource trigger plays instead. *(Only PF2e.)* |
| **Heroic Inspiration glow** | On | On | — | A character given Heroic Inspiration glows gold for a moment; one who spends it flares bright. On every screen that can see their token. A recipe with the Heroic resource trigger plays instead. *(Only D&D 5e.)* |
| **Hope glow** | On | On | — | A character who gains Hope glows gold for a moment; one who spends it flares bright. On every screen that can see their token. A recipe with the Heroic resource trigger plays instead. *(Only Daggerheart. New in 3.3.0.)* |
| **Victory glow** | On | On | — | A hero who earns a Victory glows gold for a moment, on every screen that can see their token. A recipe with the Heroic resource trigger plays instead. *(Only Draw Steel. New in 3.3.0.)* |
| **Damage lens** | On | On (off at first if the browser asks for reduced motion) | — | Blood on the lens, on players' screens only. When a creature is hurt, its blood splats on the screens of players whose creature stands next to it, whoever struck it (Enemy blood reaches), more for more damage, on the side it is; a ranged attacker far off sees none. When the player's own creature is hit, the view closes in (tunnel vision) and its own blood splashes the screen; a badly hurt creature keeps a faint tunnel in combat. Uses Splatter's blood colours and bloodless creatures when Splatter is active. Bloodless creatures, creatures that screen cannot see and hidden tokens never bleed on it. Players' Blood sounds choice (Hit sounds) Off turns it off, Subtle makes it subtle. |
| **Damage lens amount** | — | Heavy | Heavy / Subtle / None (no blood) | Heavy: bigger splats that drip and stay about four and a half seconds for a big hit. Subtle: a few small splats near the edges for about three seconds, and a lighter tunnel vision. None: no blood on the screen, with tunnel vision and the heartbeat kept by their own switches. Low animation quality draws Subtle in place of Heavy. How long it stays is set with Damage lens duration. |
| **Tunnel vision when hurt** | — | On (off at first if the browser asks for reduced motion) | — | When your creature is hit, the view closes in from the edges for a few seconds, harder hits closer. Off at first when this browser asks for reduced motion. |
| **Heartbeat when hurt** | — | On | — | When your creature is hit, a few heavy heartbeats under the tunnel vision, harder hits louder and faster; while it stays at or under a quarter of its HP in combat, a quiet heartbeat that quickens the lower it gets. Played at the Hit sounds volume. Off also stills the beating of the interface bleed's red edges. Turning off the damage lens on this screen stops it too. |
| **Wounded view** | — | On | — | With the damage lens on, your own creature's state stays on your screen: from half its HP the edges darken red, deeper as it falls (beating with the heartbeat at a quarter HP in combat, much fainter out of combat), each hit taken leaves a stain or two on the edges that stay until it is healed, and under a quarter HP in combat the music and ambience close in. At 0 HP, dying or unconscious, the view closes to a dim blurred window, the world goes nearly silent and a faint heartbeat goes on; waking up gasps back to the light. Damage lens amount Subtle halves it; Low animation quality keeps only the edges. |
| **Show a friend's blow** | — | On | — | With the damage lens on, when a friend hits the enemy next to your creature, their blow crosses your screen first, big and from their side: the weapon's swing or shot, or the spell's bolt, then a flinch and a hit flash before the enemy's blood lands. Needs JB2A. |
| **Damage type effects** | On | On (off at first if the browser asks for reduced motion) | — | On players' screens only, with the same rule as the damage lens: each energy damage type their creature takes, or a creature next to it takes, leaves its own short mark on the screen beside the blood. Fire scorches the edges and throws embers, cold frosts them over, lightning arcs across, acid drops and bubbles, poison sways the view, sonic ripples it, force cracks the lens, void drains its colour, vitality flares, mental damage doubles the view, spirit sends pale wisps; Daggerheart's magic shimmers. Stronger for more damage, clearly stronger for critical hits. Damage lens amount Subtle and Subtle gore tone it down; Low animation quality keeps only the marks. |
| **Enemy blood reaches** | Adjacent creatures | — | Adjacent creatures / Within one square (reach) / The attacker, wherever it is | Whose screens a hurt creature's blood splashes: players whose creature is adjacent to it, also those one square away (reach), whoever struck it; or only the player whose creature struck it, wherever it stands (a ranged shot too). With adjacent or reach, a ranged attacker far off sees none. |
| **Damage lens shows** | Hits taken and creatures hurt nearby | As the GM set | Hits taken and creatures hurt nearby / Only hits taken / Only creatures hurt nearby | Which blows reach a player's screen: hits their creature takes and blood from creatures hurt next to it, only hits it takes, or only creatures hurt next to it. Covers the blood, tunnel vision, the heartbeat on a hit and the damage type effects. The wounded view of a hurt creature stays with its own switch. |
| **Damage lens duration (seconds)** | 4.5 | 0 | 2 to 20 | How long a big hit's blood stays on players' screens, in seconds (4.5 by default). Smaller hits stay proportionally shorter, drying and fading stretch with it, and damage type effects hold longer or shorter to match. The Wounded view's stains on the edges are apart: they stay until the creature is healed (turn off Wounded view to drop them). |
| **The interface bleeds** | On | On | — | On players' screens only, from half their own creature's health down to none: the wound leaves the map and carries across Foundry's own furniture — the chat log, the hotbar, the tool strip. What each of the six looks does is set on its own below, and how strongly by Interface bleed strength. Low animation quality turns it off. |
| **Interface bleed strength** | — | 1 | 0 to 1.5 | How strong all six looks are together, against 1. Below 1 for a hint of it, above for a table that wants to be told. |
| **Keep the chat readable** | On | — | — | Blood that lands over the chat log and the sidebar is drawn smaller and much thinner, so a damage roll is never lost under it. Turn off for blood that falls wherever it falls. |
| **Interface bleed: wound at the edges** | On | — | — | The whole interface darkens and reddens at its outer edge as a player’s own creature goes down, from half its health to none. |
| **Interface bleed: blood on the glass** | On | — | — | Blood thrown across the whole window when a player’s own creature is hurt, over the chat log and the hotbar as well as the map, running and drying where it lands. Keep the chat readable thins it where text is. |
| **Interface bleed: colour drains** | On | — | — | The colour pulls out of Foundry’s own panels as a player’s own creature nears death. Never all the way: an unreadable sheet helps nobody. |
| **Interface bleed: heartbeat** | On | — | — | A slow double thump in the darkened edges while a player’s own creature is at or under a quarter of its health, the same quarter the damage lens already beats at. |
| **Interface bleed: tunnel** | Off | — | — | The whole interface closes in from every side. The map already does this on its own (Damage lens tunnel vision), so this is it everywhere else; off at first because doing it twice is a great deal. |
| **Interface bleed: shudder** | Off | — | — | The whole window jolts when a player’s own creature is hurt. The loudest of these and the first to turn off, so it starts off. |
| **Show flash screen menus in the Combat Tracker** | — | On | — | The ⚡ Opening and Ending menus in the Encounter tab, its popout and PF2e HUD's tracker. Hidden, combats still play the default flash screens. *(GMs only.)* |
| **Show players' turn screens to me (GM)** | — | On | — | *New in 4.25.21.* For GMs: the turn-start flash screen ("Your Turn") when a player's character begins its turn. Off, you skip it and the players still see theirs. |
| **Hide the result of private GM rolls** | Off | — | — | A GM's private attack or save animates without showing whether it hit or missed: the shot flies at the target and nothing lands. Off: private rolls animate their real result, like public ones (the numbers stay private either way). |
| **Wait for Dice So Nice** | — | On | — | Attack and damage animations start when the 3D dice for that roll have landed, so a hit or miss plays after you see the result. *(Only with Dice So Nice active.)* |
| **Hope/Fear accent** | On | — | — | Daggerheart: a duality roll with Hope adds a short gold glint on the roller's token, one with Fear a dark purple wisp, beside the item's own animation. Critical successes keep their own crit visuals. *(Only Daggerheart.)* |
| **Camera shake** | On | On (off at first if the browser asks for reduced motion) | — | Big blasts jolt the view for a moment on each screen, more for bigger blasts and less the further away they land. Drawn only on screens at Full or Light animation quality. |
| **Camera shake strength** | — | 1 | 0.25 to 4 | How hard blasts shake the view on this screen, as a multiple of the usual jolt. Above 1 it also lasts longer (4 shakes about twice as long). |
| **Giant footfalls shake the view** | On | — | — | Every footfall of a Huge or Gargantuan creature gives a small tremor to screens that hear it nearby, stronger the heavier it is (a stone golem or a dragon more than a giant). Needs Camera shake on. |
| **Earth spells shake the ground** | On | — | — | *New in 4.13.0.* A spell of earth (one with the earth trait, or named for it: Earthquake, Tremor, Rockslide and the like) is felt as it is cast: the view jolts, dust comes down from any ceiling over its area, ponds near it ring and the animals bolt, for a moment. Only seen and heard: no rubble is left and nothing falls on anyone. The view's jolt needs Camera shake on, the dust needs Dust from the ceiling. |
| **Slow-motion kill-cam** | Off | On | — | When a killing blow lands on an NPC, every screen that can see it eases the view towards it with a gentle zoom, slows Animater's effects on it and fades the colour for a moment, then pans back. The finisher and Finish Him! wait for it. Drawn only on screens at Full or Light animation quality. |
| **Kill-cam length** | 2.5 | — | 1 to 5 | How long the slow motion lasts, in seconds, pan back included. Longer also plays the effects slower. The finisher and Finish Him! wait this long. |
| **Map distortion** | On | On | — | Big blasts ripple across the map, lasting fire shimmers with heat and teleports warp the air. Drawn only on screens at Full animation quality. |
| **Shockwave reach (× blast size)** | 1.5 | — | 1 to 4 | How far a blast's shockwave ripples across the map, as a multiple of the blast's size. It always clears the blast by at least a square, and its ripple keeps the same width at any reach. |
| **Screen tint** | On | On | — | An elemental spell washes the view in its element's colour for a moment as it lands: a Fireball glows orange, lightning strobes blue-white, cold blinks icy blue, void dims the screen. Bigger areas tint more, and a far-off blast less. Weapon Strikes never tint. |
| **Screen tint strength** | — | 1 | 0.25 to 2 | How strongly the colour washes over this screen, as a multiple of the usual tint. |
| **Afterimage trails** | On | On | — | Charges, leaps, knockbacks and teleports that Animater plays leave a brief trail of ghost copies behind the token. |
| **Damage reactions** | On | — | — | A token that takes energy damage (fire, cold, lightning, acid, poison and so on) flashes in that damage's look. Physical damage keeps its weapon animation only. |
| **Saving throw reactions** | On | — | — | *New in 4.10.2.* A creature reacts to its own saving throw against a spell or effect: it shrugs it off, resists, or staggers as it takes the brunt (Activity shows it as "Saving throw: ..."). Off: nothing moves for a save. One lying on the floor takes it lying down either way. |
| **Damage-typed knockouts** | On | — | — | A creature dropping to 0 HP goes down in the look of the damage that dropped it: burned to ash, frozen and shattered, fried by lightning. Off: a plain collapse. |
| **Dispels shatter lasting effects** | On | On | — | After a successful counteract check (PF2e, SF2e) or Dispel Magic or Counterspell (D&D 5e), Animater's lasting areas and auras that end in the next few seconds break apart like glass. A failed one makes the lasting animations on its targets flicker, then hold. |
| **Energy blasts** | On | On | — | The GM can set off a blast of fire, cold, lightning, acid, force, void, radiance, sound, poison or the mind (the Energy blast button in the Animater controls; scroll to size it): a flash, a shockwave bending the floor, the energy, and a mark left behind. A show only: no one is hurt. Heavy on the graphics card for the few seconds it plays. Drawn at Balanced quality or better. |
| **Blasts touch the creatures** | On | — | — | Creatures caught in an energy blast react: fire sets them alight a while, cold rimes them with frost, lightning crackles round them, force and sound throw them back, the void and the mind make them tremble. A show only. |
| **Blast reactions last** | 5 | — | 2 to 12 | How many seconds a caught creature burns, stays rimed, crackles or trembles. |
| **Energy blasts break what they catch** | On | — | — | A blast breaks the props, doors, windows and decorations its own energy would break: fire takes a rug and lights lamp oil, force and sonic smash stone, psychic breaks nothing at all. The same rules a spell's area goes by. Turn it off to keep blasts to the eye alone. *(New in 4.5.0.)* |
| **Force and sonic blasts really push** | Off | — | — | The creatures they catch are really moved half a square away from the blast (never through a wall), instead of only being thrown back and settling. It changes where their tokens stand. |

## See also

[[Boss Fights]] · [[Cutscenes]] · [[Floating Text]] · [[Blood and Aftermath]] · [[Performance and Quality]] · [[For Players]] · [[Caves and Underground]] · [[Breakable Props]]

## Technical details

*For developers and the curious. Read from the 3.2.2 code, with 3.3.0's changes added, and not run or measured. The lens drawing files were read in part.*

**Source:** `scripts/engines/distortion/` `distortion-host.mjs`, `scene-distortion.mjs` and `fire-haze.mjs`; `scripts/engines/tokenshade/filters/scene-warp.mjs`; `scripts/engines/camera/` `camera-shake.mjs`, `screen-tint.mjs`, `kill-cam.mjs` and the `lens-*` files; `scripts/engines/flash/` `flash-render.mjs` and `flash-combat.mjs`; `scripts/engines/playback/shatter-fx.mjs`.

Many of these aren't PIXI passes at all.

| Effect | Approach | Quality |
|---|---|---|
| Map distortion | `PIXI.Filter` on `canvas.primary` | Full only |
| Camera shake | Offset on `canvas.stage.position` | Full, Light |
| Kill-cam | `canvas.animatePan`, effect playback rate, DOM vignette | Full, Light |
| Screen tint | DOM overlay | All but Off |
| Damage lens | DOM canvases with 2D contexts | All but Off; Low is reduced |
| Flash screens | DOM and CSS, Web Animations API | All but Off |
| Dispel shatter | `PIXI.Graphics` | All but Off |

### Map distortion

One screen-space filter, pushed last onto `canvas.primary.filters`, existing only while something distorts. With nothing in view, `filter.enabled = false` skips the pass. A shader compile failure turns the feature off with one warning.

**Slots.** `SCENE_WARP_SLOTS = 4`, in uniform arrays rewritten each frame. Over 4, shocks come first, then lasting ones, then those nearest the view's centre. Kinds are shock, haze and warp.

**Constants.** `SHOCK_MS = 1400`, `SHOCK_PX = 24`, `HAZE_PX = 2.5`, `WARP_PX = 10`, ring 3 to 12 squares. Longer reach extends duration, not speed.

**Data.** The starting client plans once and tags a tier 0 effect as `animaterWarp`, so it travels inside Sequencer's own sync and nothing else is written. At most `perAnimation = 4`.

*The setting doesn't mention this:* when frames are tight, a new teleport warp is skipped. Shockwaves and hazes still show.

### Camera shake

No filter. Last frame's offset comes off first, another writer's change becomes the new base, and the position is restored exactly at the end. `MAX_SHAKE_PX = 10`, `MIN_MS = 350`, `MAX_MS = 600`, `STACK = 2`. The waveform is three sines at 23, 31 and 17 Hz with a squared decay. Footfall tremors are 1 to 3 px, `TREMOR_MS = 180`.

### Screen tint

A `position:fixed` div right after the canvas view, `pointer-events:none`. The background is a radial gradient centred on the blast. `mix-blend-mode` is `screen`, or `multiply` for void. Only `opacity` updates per tick. `MAX_ALPHA = 0.42`, `RISE_MS = 90`, `HOLD_MS = 260`, `FADE_MS = 900`, `STACK = 2`.

### Kill-cam

No PIXI pass. It uses `canvas.animatePan` for the camera, a slowed `effect.mediaPlaybackRate` on Animater's own effects only (slower the longer the kill-cam), and a DOM div with a radial gradient and `backdrop-filter:saturate(0.4)`. One at a time. It arrives by socket `kill-cam`. Its length is `killCamSeconds`, `KILL_CAM_LENGTH` in `kill-cam.mjs`: 1 to 5 s in 0.25 s steps, default 2.5. The settings window's Preview calls `killCam.preview` locally. The slow rate is `killCamRate(ms)`: 0.3 × 1200 / length, capped at 0.3 and never under 0.08, so about 0.14× at the 2.5 s default.

### Damage lens

DOM canvases, not PIXI, and players only.

- `#animater-lens-blood` uses `mix-blend-mode:multiply`, right after `#board`.
- `#animater-lens-blood-glint` sits above with normal blending, because "multiply can only darken".
- Further layers: a stains canvas, wound and pulse divs and a flash div.
- Canvas pixel ratio is capped at 2.

**Baking.** Splats are painted in a worker on `OffscreenCanvas` and returned as `ImageBitmap`s, falling back to the main thread. Effect plans bake static shapes into a cropped sprite. The loop is `requestAnimationFrame`, stopping when nothing is alive.

**Board effects.** Poison sway, sonic and double vision are a short CSS `filter` and `transform` on the board, including an SVG filter.

**Caps.** `maxAlive 20`, `maxDroplets 1100`, `cooldownMs 600` per source. Effects have `maxAlive 4`, `maxEnergy 2`.

**A friend's blow (4.0.0).** `lens-friend-hit.mjs` adds a `#animater-lens-friend-hit` DOM layer over the board and under the lens blood, playing a JB2A clip (`jb2a_patreon` first, then `JB2A_DnD5e`) as a CSS-transformed video. `FRIEND_HIT_CLIPS` holds nine clips, each with measured `from`, `hit` and `end` fractions, an impact point and the art's span; melee art is sized to about 0.95 of the screen height. `isFriendlyHit` accepts an attacker the player owns or one of the same non-negative disposition. The blood's `lensShow` runs as `onHit`, or at once if the clip can't play.

**Quality.** Off draws none. Low forces the amount to Subtle and draws static marks only. Balanced, Light and Full are the same. "Every screen decides for itself", from the HP changes and messages it observed.

### Flash screens

Entirely DOM and CSS, driven by the Web Animations API, with no PIXI. Animations are created paused and scrubbable. Sizes use container units, so the small editor frame and the full window match. The overlay is appended to `document.body`, one at a time per client.

**The canvas.** An optional backdrop `freeze` sets a CSS filter on `#board` and stops the canvas ticker until the card ends. Playing music fades to 30% and back.

**Data.** Screens are in world settings, and per-combat picks in combat flags. Playback is a socket message with the whole screen object. *Limits on layer and particle counts weren't confirmed.*

### Dispel shatter

One `PIXI.Graphics` per shatter, cleared and redrawn every frame, on `sortLayer` 800. `SHATTER_MS = 700`, `MAX_SHARDS = 40`, at most 12 at once. It's seeded from the effect id, so shard geometry is the same everywhere.

## Calling these by hand

*New in 4.4.3.* Everything on this page happens because Animater read the game. For the moments it cannot read — the floor shuddering because something moved in the dark — see [[Moments]], the GM's dashboard of the same effects called by hand.
