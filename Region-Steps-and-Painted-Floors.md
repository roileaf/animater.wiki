# Region steps and painted floors

Change the ground during play without opening a window. Fresh grass burns, clear water turns bloody, stone floods. Each step has its own look, footsteps and sounds, and can switch on an effect such as mist or lava.

## Using steps

**As GM, with tokens selectable (the Token or Animater controls), quickly right-click a region that has a floor.** A hold or drag pans as usual, and a token keeps its own right-click.

The menu lists the region's steps. Click one and the floor changes, spreading from where you clicked (or from upstream on a river).

Every floor starts with a ready-made list. For example:

| Floor | Some of its steps |
|---|---|
| Grass | Fresh, Rain-soaked, Bloodied, Trampled, Flowering, Withered, Blighted, Burning, Burnt |
| Water | Clear, Murky, Bloody, Frozen over, Oil slick, Burning oil, Boiling, Glowing, Poisoned, Drained to mud |
| Stone | Dry, Rain-wet, Dripping, Steam vents, Lava, Bloodied, Crystals, Webbed, Flooded, Rubble, Runes glowing |
| Snow | Fresh, Churned to slush, Bloodied, Melted, Blizzard-drifted, Crusted ice, Scorched |

After its own list, each floor adds what any floor can become, such as Bloodied, Frozen over, Flooded or Scorched, where that makes sense.

## The right-click menu

![Right-click menu on a water region, listing steps and water options](images/region-steps-menu.png)

*The menu on a water region. It scrolls: the rest of the list, and **Edit steps…** below, are out of view.*

| Choice | What it does |
|---|---|
| **The steps** | Click to move to one. The menu shows where you are, and "Walks as…" when a step changes what the floor walks as. |
| **Hide this step** | Hides the current look without leaving the step. |
| **Show floor texture** or **Hide floor texture** | Paints the region's floor over the map, or stops. |
| **Texture style** | Choose among the floor's styles while it's painted. |
| **Look strength** | 10% to 200%. How strong the look is, such as how much blood. |
| **Pattern size** | 25% to 300%. Bigger or smaller, such as more panes of glass. |
| **Edge softness** | How far the edge fades, in about squares (0.1 to 3). |
| **Affected by season** | Grassy floors: whether the season colours it. |
| **Animal sounds** | Sounds of animals inside this region. |
| **Dripping sound** | A dripping region that isn't water. |
| **Edit steps…** | Opens the editor below. |

Water regions have more. See [[Water]].

## The steps editor

**Edit steps…** in the menu, or Region configuration → Animater → **Steps**. Every change saves at once.

For each step you set its name, its **look on the floor**, what it **walks as** (its footsteps, sounds and prints), and the **effect it switches on**.

![Steps editor listing steps with look, walks as and effect](images/region-steps-editor.png)

*The steps editor for a water region.*

| Field | Choices |
|---|---|
| **Look on the floor** | As painted; weather and wear (Wet, Frozen solid, Snowed over, Frost, Slush, Flooded and more); Blood, Dried blood, Bones; Moss, Vines, Flowers, Blight; Arcane glow, Consecrated, Cursed, Dead magic, Electrified; Burnt, Burning, Ash, Oil, Acid, Poison, Boiling, Red-hot, Lava cracks |
| **Walks as** | Stone, Wood, Dirt, Grass, Sand, Snow, Water, Ice, Mud, Pebbles, Glass, Metal |
| **Effect it switches on** | None, Mist on the floor, Dripping water, Steam vents, Lava, Wet walls, Cobwebs, Glowing fungus (3 colours), Crystals (3 colours), Bad air |
| **How it changes** | Spreads from where you click (or from upstream), or Fades everywhere |
| **Takes** | At once, 3, 6 or 12 seconds |
| **Floor texture** | As the scene says, Paint it, Don't paint it |

**Back to the … list** restores the floor's ready-made steps. Changing a region to another floor gives it that floor's list until you set it back.

![Region configuration with the Edit steps button](images/region-keep-out-and-steps.png)

*The Edit steps button in Region configuration. The floor looks themselves aren't pictured.*

## Painted floors

For a bare or blank map, a region can paint its floor, including grass blades that respond to wind, sun and whatever walks through them.

- **For a whole scene:** Scene configuration → Animater → **Region floor textures**, default **Off** because the map is usually painted already.
- **For one region:** its right-click menu or its steps.

Painted floors, shiny looks and moving water respond to the world around them: the sun and moon, nearby lights, clouds, rain, wind, lightning and wall shadows.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Region steps** | On | On | — | The GM right-clicks a region with a floor on the map to move it through its steps: grass goes from fresh to bloodied to burnt, a cave from dry to steam to lava. A region can also paint its floor for a bare map (Scene configuration, or its menu). A step can draw blood, wet or burnt on the floor, change what the floor walks as (its footsteps, sounds and prints), switch on a region effect such as mist or steam, and set a river's speed. The steps are set in Region configuration → Animater. Off stops the menu and the looks; steps already chosen keep their floor and effects. Each screen's Animation quality sets how much it draws: Full and Light keep grass blades, moving flames and bubbles and shine on every look, Light with fewer torches; Balanced keeps floors catching the sun, moon and two lights; Low draws them still. Drawn at Balanced quality or better. |

**Off** stops the menu and the looks. Steps already chosen keep their floor and effects.

## Limits

- GM only.
- The region must have a floor, or a water name. Without one, Region configuration says so.
- Animals stay off ground a step has made dangerous or foul, such as burning, lava, acid, poison, cursed, burnt or freshly bloodied ground. Snow, frost, mist, bones and dried blood don't bother them.

## See also

[[Water]] · [[Movement Effects]] · [[Caves and Underground]]
