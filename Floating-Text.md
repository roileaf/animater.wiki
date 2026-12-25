# Floating text

*New in 4.26.0.* When a creature is hurt, healed, missed or gains a condition, the text that floats over it is drawn in Animater's own lettering in place of your system's plain text. It works in **PF2e, SF2e, D&D 5e, Daggerheart and Draw Steel**, and it's **on by default**.

![Four hits on a stone floor: a critical 34 of cold on a brush stroke, and smaller numbers of fire, acid and electricity](images/floating-text-damage.jpg)

*A critical hit of cold, then fire, acid and electricity. Pictures on this page are from a PF2e test world on 4.26.0.*

## What floats

- **Damage.** Each kind has its own look: fire burns, cold frosts over, lightning crackles, acid eats at its edges. Harder hits are bigger, and the number is knocked away from whoever struck.
- **Critical hits** land on a brush stroke, with *Critical* under the number.
- **Healing and temporary HP** rise in green and blue with a plus sign.
- **Misses** say *Miss* beside the target. Power rolls in **Draw Steel** never miss, so they show their tier instead.
- **Conditions** are listed under the creature as it gains them, up to five at a time. One that gets worse or better shows the old value turning into the new one, and one that ends says so.

![A +18 rising over an ogre in green, and a grey Miss beside a wolf](images/floating-text-heal-miss.jpg)

*Healing, and an attack that missed.*

![Frightened 2 and Off-Guard listed under one creature, Sickened 1, Prone and Blinded under others](images/floating-text-conditions.jpg)

*Conditions as they land.*

![Frightened 3 under one creature and Prone ended under another](images/floating-text-condition-change.jpg)

*Frightened going from 2 to 3, and Prone ending.*

## What players can read

The GM sees everything, and players always see the full text on creatures a player owns. For the rest, the GM chooses:

| Setting | Default | What it does |
|---|---|---|
| **Monster damage, for players** | Numbers | **Numbers** shows the amount. **Words** shows how bad it was: *Scratched* (under a tenth of its maximum HP), *Wounded*, or *Crushed* (over three tenths). Healing reads *Healed*, and temporary HP *Protected*. **Nothing** shows no text. |
| **Show monster conditions to players** | On | Players see a condition's name as a monster gains or loses it. |
| **Show misses** | On | An attack that misses says so, or shows its tier in Draw Steel. This one is for everyone, the GM included. |

![Crushed on a critical hit, Wounded and Scratched over three monsters](images/floating-text-words.jpg)

*The same kind of hits on a player's screen, with* ***Words*** *chosen.*

Some things stay secret whatever you choose:

- Creatures a player can't see show that player nothing, and a hidden attacker isn't given away by the way the number flies.
- A GM's private attack roll never says *Miss*, and a critical from a private roll isn't marked.
- Players see no *Miss* while the system hides attack results from them. **D&D 5e does this by default:** change its **Attack Result Visibility** if you want players to see misses. In PF2e and SF2e, it follows the system's setting for showing check outcomes to players.
- Unidentified effects in PF2e and SF2e stay unnamed for players.

## Settings

They're at the top of the **Combat** tab in Animater's settings.

![The Floating text rows in Animater's settings, Combat tab](images/settings-floating-text.png)

**Floating text** has a switch for everyone (GM) and one for **my screen**. With either off, that screen shows the system's own text. What the GM keeps from players stays hidden there too, as long as the switch for everyone is on.

### Floating text styles

**Floating text styles** (GM) opens a window that sets how each kind of damage and each condition looks, for the whole table.

![The Floating text styles window, with a live preview of fire damage above its choices](images/floating-text-styles.png)

| Choice | Options |
|---|---|
| **Lettering** | Painted, Metal or Plain |
| **Font** | Modesto Condensed, Signika, Amiri or Bruno Ace |
| **Movement** | Knocked away by the blow, Rises, Drops and lands, Drifts aside, or Stays on the creature. Conditions can also be Listed beside the creature. |
| **Colour** | Any colour, one kind at a time |
| **Size** | 60% to 170% |
| **Time on map** | 1 to 5 seconds |
| **Effect** | How strong the fire, frost or sparks are, down to none |

Pick **All of them** to change every kind at once. **Try it on the selected creature** plays it on your screen only. Nothing is kept until you press **Save**, and **Reset this one** brings the original look back.

## If you don't see it

- **Foundry's own scrolling status text** has to be on, in Foundry's core settings. With it off, nothing floats.
- **Animation quality** set to Off on your device leaves the system's text. On Low, the letters lose their burning, frost and sparks but still show.
- Just after a scene loads, the system's own text may show for a moment while the looks are prepared.
- **PF2e RPG Numbers** keeps its own damage numbers when it's active, and Animater draws only misses and conditions.
- **DAS** (D&D 5e) keeps its own floating text while that is on. Turn it off there to use Animater's.
- In **Daggerheart**, Hope, Stress and armor changes keep the system's text.

With Foundry's **Photosensitive Mode** on, the flashing looks, such as lightning, are much calmer.

## See also

- [[Combat Drama]]: what else a hit does
- [[Integrations]]: other modules
- [[Settings Reference]]: every setting
