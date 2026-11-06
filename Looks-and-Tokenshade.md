# Looks and Tokenshade

**Tokenshade** is Animater's built-in shader engine for effects on the token's own artwork: flames off the outline, frost creeping in, auras, force fields, material changes and bindings. It needs no other module, and it's drawn on each screen, so nothing is written to tokens or scenes. Hidden tokens pause their effects.

In a PF2e test world at 3.2.2, its page listed 263 token presets and 45 region presets. Every Token Magic FX preset name works, so older recipes keep playing. With Token Magic FX active, your world's own presets are listed too and drawn by Tokenshade.

## Where to find it

- **Tokenshade page** in the workspace (Tools): browse, build and save your own.
- **Recipe Studio:** open *Customize effect* on a token filter stage to change every layer's settings. GMs can save the result to **My presets**.

![Tokenshade page with a preset list, preview and layer controls](images/workspace-tokenshade.png)

*The Tokenshade page, with the Bevel preset open.*

## Conditions and effects

Persistent looks follow a token while the native condition or effect is active, and end when it ends.

- **Condition looks** chooses Tokenshade (a quiet look on the creature itself) or JB2A (the condition's JB2A animation).
- **Conditions transition in** plays a transition as one lands: stone creeping up a petrified creature, for example.
- **Condition looks grow with their value:** Frightened 1 to 4 and the like show stronger looks.
- **Subtle effects, conditions and auras** draws them all smaller, fainter and calmer. Attack, spell and one-time animations, and your own recipes, are unchanged.
- **Lasting condition animations (this device)** lets each player show them always, on application and at the creature's turn, or only on application.

Each conditions and effects catalog has a **Lasting animation** choice: Stay while active, Play once, then fade, or Play once and at turn start. The conditions catalog also has a **Condition look** switch. The numbers on these pages are from one PF2e test world, so yours may differ.

![PF2e condition catalog with Condition look and Lasting animation](images/workspace-conditions.png)

*Conditions.*

![PF2e effect catalog with Lasting animation](images/workspace-effects.png)

*Effects.*

## Auras

**Aura style** chooses how an aura's reach is drawn:

| Style | How it looks |
|---|---|
| **JB2A animations** | Looping JB2A footage across the reach. The default. |
| **Tokenshade** | Drawn on the ground, a crisp line exactly at the reach with a pattern in the aura's colour and theme, and nothing over the creatures inside. Lighter on slower computers. |

**Auras outside combat** can show them, make them subtle, or hide them until initiative is rolled.

## Other looks on creatures

| Feature | What it does |
|---|---|
| **Region looks** | A region gives every creature inside it a look, fading in and out. Region configuration → Animater → **Creatures inside** → **Animater look**. |
| **Weather on creatures** | Soaked in rain, dusted in snow. **Off by default.** A creature under a roof stays dry. |
| **Heat and cold around creatures** | A fire creature's air shimmers, a cold one breathes mist. |
| **Creatures lit by their surroundings** | Takes on a nearby light's colour, with a rim of it on the facing side. |
| **Sustained spells show who holds them** | A faint thread from caster to target while a spell is sustained. |
| **New creatures appear** | A creature placed on the map forms in a look. By default only summoned creatures do. |
| **Teleports dissolve** | A teleporting creature dissolves away and forms again where it lands. |
| **Defeated look** | How a Defeated token is drawn. New defeats only. |

Several of these **need Tokenshade token filters on**, meaning **Animation quality** at Full on that screen. See [[Performance and Quality]].

![Animater settings, Look and light tab](images/settings-look-and-light.png)

*A test world's window: values shown may differ from the defaults.*

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Condition looks** | Tokenshade | — | Tokenshade / JB2A | How catalog conditions show on a creature. Tokenshade: a quiet look on the creature itself. JB2A: the condition’s JB2A animation only, with no Tokenshade filters. Also set from each conditions catalog in Animater. |
| **Conditions transition in** | On | — | — | A condition that has just landed plays a transition before its lasting look: stone creeping up a petrified creature, sickness spreading over the sickened, a curse taking hold of the doomed, life draining from the drained, poison spreading through the veins. Only as it lands, never on a reload. Needs the Tokenshade condition looks. |
| **Subtle effects, conditions and auras** | Off | — | — | For tables that want only light touches: every catalog effect, condition and aura look on a creature is drawn smaller, fainter and calmer. An aura's ring keeps its size so you still see its reach. Attack, spell and other one-time animations are unchanged, and so are recipes you made yourself. To show lasting looks only when they land, each player can also set "Lasting condition animations". |
| **Aura style** | JB2A animations | — | JB2A animations / Tokenshade (drawn by Animater) | How an aura’s reach is drawn. JB2A animations: looping JB2A footage across the reach. Tokenshade: drawn by Animater on the ground, a crisp line exactly at the reach with a pattern in the aura’s colour and theme (flame, frost, runes, vines and more) and nothing over the creatures inside; lighter on slower computers. Either way the aura’s small accent stays around its creature. |
| **On-token effect under the token** | Off | — | — | With the Tokenshade aura style, draws the small effect an aura keeps on its creature under the token instead of over it. Art that fills its square hides whatever does not reach past its edge. Recipes you made yourself keep their own layering. |
| **Tokenshade follows the game** | On | — | — | Tokenshade effects set to follow the game change with the creature: a look that drains as it is hurt, glows on its turn, shimmers as it climbs. Off: they hold their starting look. |
| **Tokenshade reacts to light and weather** | On | — | — | Effects that follow the game can also follow how dark it is where the creature stands (a glow brighter in the dark, dimmer in torchlight) and rain, snow or a storm over it (none under a roof). |
| **Weather on creatures** | Off | — | — | In rain every creature on the scene is soaked (darker, bluer, wet), in snow dusted with snow, from Foundry’s scene weather or FXMaster’s rain and snow. A creature under a roof (a Suppress Weather region) stays dry. Needs Tokenshade token filters on. |
| **Condition looks grow with their value** | On | — | — | A valued condition (Frightened, Drained, Doomed, Dying…) shows a stronger Tokenshade look at each value. Off: one look for every value, only stronger. |
| **Region looks** | On | On | — | A region given an Animater look (Region configuration) shows it on every creature inside, fading in and out as they come and go. Needs Tokenshade token filters on. |
| **Heat and cold around creatures** | On | On | — | A fire creature’s air shimmers with heat; a cold one breathes a faint mist. From its traits, else its name. Needs Tokenshade token filters on. |
| **Creatures lit by their surroundings** | On | On | — | A creature near a light (a torch, a brazier, a glowing spell) takes on its colour and catches a rim of it on the side facing it. Strongest in the dark. Needs Tokenshade token filters on. |
| **Sustained spells show who holds them** | On | On | — | While a creature sustains a spell on another (PF2e and SF2e sustained spells; D&D concentration, its summoned creatures included), a faint shimmering thread runs from the caster to it, motes flowing along it, so everyone sees who holds what. It goes when the spell ends. Drawn at Balanced quality or better. |
| **Tokenshade fades** | — | Smooth (0.7 s) | At once / Quick (0.3 s) / Smooth (0.7 s) / Slow (1.5 s) | How Tokenshade effects come and go on this screen: they fade in and out, and a look that changes (Frightened 2 easing to 1) crossfades into the next. |
| **Auras outside combat** | Show them | — | Show them / Subtle (smaller, fainter, calmer) / Hide them until combat | How aura looks (an aura's ring around its creature, often 30 to 90 feet) show while no combat has started on the scene. Subtle draws them smaller, fainter and calmer; Hide them until combat keeps them off the map until initiative is rolled. Allies inside an aura keep their small copy. In combat every aura shows as usual. |
| **Tokenshade filters in catalog animations** | On | — | — | Catalog animations add matching shader effects on the token itself (flames, frost, glows, shimmer). Drawn by Animater on each screen; nothing is saved to the token. |
| **New creatures appear** | Summoned creatures form in | — | Summoned creatures form in / Every new token forms in / Off | A creature placed on the map forms in a Tokenshade look: fiends and undead rise from shadow, celestials step out of light, fire creatures rise from the ashes, the rest form from sparkles. Summoned creatures: the ones PF2e Summons Assistant places or that have the summoned trait. Needs Tokenshade token filters on. |
| **Teleports dissolve** | On | — | — | A teleporting creature dissolves away in a look matched to the spell (sparkles, embers, shadow, light) and forms again where it lands. Off: it fades out quickly. Needs Tokenshade token filters on. |
| **Defeated look** | Foundry default (skull over the whole token) | — | Foundry default (skull over the whole token) / Small icon / Animater effect | How a Defeated token is drawn (combat tracker, system or finisher). Small icon: a normal status icon instead of the skull over the whole token. Animater effect: the small icon, faint skull smoke and a greyed token while it stays Defeated. Applies to tokens defeated from now on; existing Defeated effects keep their look. |
| **Lasting condition animations (this device)** | — | Follow the catalog setting | Follow the catalog setting / Always visible / On application and at its turn start / On application only | How lasting conditions and effects show on your screen. "Follow the catalog setting" uses each catalog's Lasting animation switch in Animater. "On application and at its turn start" plays them when applied and again briefly whenever that creature's turn starts in combat. The Defeated look keeps its own setting. Each player's choice affects only their screen. |

## See also

[[Spell and Action Animations]] · [[Recipe Studio and Finishers]] · [[Fire and Lights]]
