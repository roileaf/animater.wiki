# Carriers

*New in 4.4.0.*

A carrier is a token that carries other tokens: a wagon, a hand cart, a rowing boat, a sled or a horse. The GM puts the party aboard with one press and moves the carrier as any other token. Everyone aboard keeps their seat as it goes and is put down beside it again with another press.

A carrier is an ordinary token, so it moves with the ruler, stops at walls and carries light and vision like any token. Animater draws a painted vehicle in place of its picture, gives it sounds, and keeps the passengers with it. Nothing is ever deleted, and a passenger's conditions and its place in the combat tracker are left alone.

## Making a carrier

Open **Token configuration** on the token. On its **Character** tab Animater adds four rows:

| Row | What it does |
|---|---|
| **Animater: carrier** | What kind of carrier it is: **Not a carrier**, **Carries (nothing added)**, **Wagon**, **Cart (hand cart)**, **Boat**, **Sled** or **Mount**. The kind decides what it looks like, what it sounds like, what tracks it leaves and roughly how many it holds. **Carries (nothing added)** carries and does nothing else: no vehicle drawn, no sound, no tracks. Use it for a party token, a palanquin or a giant's hand. |
| **Animater: carrier look** | The painted vehicle it wears instead of its own picture: **Automatic**, **Open wagon and horse**, **Covered wagon and horse**, **Hand cart**, **Sled**, **Rowing boat**, **Riding horse** or **Token picture**. **Automatic** follows the kind (a wagon wears the open wagon, a mount the riding horse). **Token picture** keeps the token's own art. |
| **Animater: passenger limit** | How many may ride this one. 0, the default, is off. |
| **Animater: stow passengers out of sight** | Hides everyone aboard while they ride. Off by default. See [Hiding the passengers](#hiding-the-passengers). |

You don't have to set any of this first. Pressing **Load** on a token that isn't a carrier makes it one on the spot, as **Carries (nothing added)**, and says so in a notification. You can pick its kind afterwards.

## Loading and unloading

**From the token HUD.** Select who is getting in and the carrier with **Shift+click**, or drag a box round them all, then right-click the carrier. With tokens selected, the HUD has a people button with a count: it puts the selected tokens aboard. On a token already marked as a carrier, with nothing selected, the same button loads the party. With passengers aboard, the button turns into an unload button with their number on it. Its tooltip says whether they will ride in plain sight or hidden. Only a GM sees it.

**From the Animater controls.** The **Carrier** button does the same from the left-hand controls, which means it can take a keybind. Target the carrier (press **T** over it), select who is getting in, and press it. Pressed on a carrier that has passengers, it unloads them. **Carrier** (in **Buttons in the Animater controls**) hides it on your screen; the HUD button stays either way.

**Who counts as the party.** The members of the world's party actor, if your system has one, and with them the player-owned helpers: familiars, animal companions, eidolons, hirelings and anyone else player-owned and friendly. Without a party actor, it's player-owned characters and familiars plus player-owned friendly tokens. Hostile tokens, tokens already riding something else and other carriers are left where they are.

**Where they sit.** Passengers gather on the carrier's own squares, one to a square, and round again if there are more of them than squares. On a hex or gridless map they all ride at the carrier's own place.

**Getting out.** Unload puts everyone down round the carrier. Someone who got on from right beside it goes back to that spot if it is still free. Everyone else takes the nearest free square round it, on the side your pointer is on when you press the button. A spot is free if it is on the scene, not on another token (hidden ones included) and not through a wall from the middle of the carrier. If nowhere is free, they are put down beside it anyway.

**One at a time.** Drag a passenger off the carrier and that one gets out where you dropped it. Drag it to another square of the carrier and it takes that seat. A player can drag their own token off too: the active GM's screen does the work, and the player is told they are getting out. A player who drags their token about on the carrier is told it is aboard.

**Walking onto a carrier boards nobody.** Getting aboard is always asked for, with the HUD or the controls button.

**On the way.** *Changed in 4.25.3.* Riders travel with the carrier the whole way, in their seats, round every corner and waypoint, whether you drag it, use the keyboard or move it off the grid. Before, they jumped to where it was going and waited. Riding costs them no movement, takes them through no walls and makes no footsteps or tracks of their own.

**Selecting the carrier.** While they ride, passengers let clicks through to the carrier under them, so you can take hold of a loaded wagon. A rider on a mount is the exception: the rider takes the click, not the horse.

**The number at its corner.** A loaded carrier wears a small number at its top right corner saying how many ride it, for everyone who can see the carrier. *New in 4.25.4:* **Show how many are aboard** (GM, on by default) hides it on every carrier.

## Size and passenger limits

- **Size.** A passenger wider or longer than the carrier's token gets a notification ("bigger than" the carrier) when it is loaded. It still gets on. *The changelog says a size check stops a horse climbing into a hand cart; the code only warns.*
- **What a kind holds.** Each kind has a rough figure: a wagon 6, a boat 4, a hand cart 2, a sled 2, a mount 1, and **Carries (nothing added)** any number. Loading more than that is allowed, with a notification ("that is 9 in a boat, which holds 4").
- **Passenger limit.** A limit set on the token is kept. Loading fills the free seats and names how many stayed behind, and a full carrier refuses with a notification. With a limit set, the kind's figure is not mentioned.
- **A carrier can't be cargo.** You can't put one carrier inside another. Unload it and move it itself.

## Hiding the passengers

By default passengers ride in plain sight. They stay visible, their light still lights the road, they still see out, and their own players still see them.

Tick **Animater: stow passengers out of sight** to hide them. The hint says what it costs, because Foundry treats a hidden token harshly: it gives off no light, it has no vision (in PF2e, unless the system's party vision setting is on), and nobody but the GM can see it, its own player included. A party that boards at night with this on puts out its own torches and goes blind.

Ticking or unticking it takes effect at once for anyone already aboard. When a fight starts with stowed passengers on the scene, the GM is warned that nothing can see or target them. A passenger the GM had hidden before boarding stays hidden when it gets out.

## Keeping track

The carrier keeps the list of who is aboard, and each passenger remembers which carrier it rides, so a loaded carrier survives a reload. Deleting a carrier puts its passengers down first, where it stood. If a carrier loses its list some other way (the scene imported, the flag wiped, a loaded carrier copied), the passengers nobody claims any more are put back on their feet, made visible, the next time the scene loads, with a notification.

Only the active GM's screen writes any of this, so two GM screens open at once don't both move the party.

## What it looks like

**Painted art.** The wagon, covered wagon, hand cart and sled are painted in the same hand as the map's decorations (see [[Decorations]]), at the size the screen is showing them, so they stay sharp when you zoom in. The rowing boat is the decorations' own rowboat. The riding horse and the draught horses come from the painted farm animals, the wolves from the wild animals. The token's own picture is hidden while it wears one and comes back with **Token picture**.

**True size.** A vehicle is drawn at the size the real thing is, from the scene's grid (feet or metres), whatever size the token is. A wagon on a one-square token is still a wagon. The token covers the vehicle's bed; the team walks out in front of it.

**How it rides.** The vehicle turns the way it is going. Its wheels turn as far as it has rolled. Its body sways a little as it goes, kicks when a wheel drops, and on a turn swings wide before it comes straight. Rough ground (mud, a rutted track) throws it about more than a paved road or ice, and a laden one swings further and lands heavier.

**A wagon's team.** The open and covered wagon have a pair of draught horses in the shafts, each walking its own stride. A horse standing still goes through its standing round, shifting its weight and putting its head down.

**A sled and its wolves.** A sled is pulled by two to four wolves, the number settled once by the token and never changing. They run two abreast, each a little out of step, drawn at a wolf's own five feet. Each is tied by its own trace, a slightly sagging line, to the front corner of the sled on its side; a lone leader takes a line from the middle.

**Breathing.** A standing team animal breathes, each on its own clock so a pack doesn't breathe as one. It stops with **Idle life**.

**Shadows and reflections.** The vehicle throws its own shadow, as long as the thing is tall: a hand cart a short one, a covered wagon a longer one. Every animal pulling throws its own shadow from where it stands, aimed by the light at that spot, so a pack's shadows fan out. In still water the vehicle is reflected, not the token's picture.

**Tracks.** A carrier leaves the tracks its kind would, through the movement effects: a wagon two ruts with hoofprints between them, a hand cart a narrower pair with boot prints, a sled two broad grooves with paw prints. Deep in mud and snow, faint on stone. See [[Movement Effects]].

**Boats on water.** A boat is a hull. On land it leaves nothing behind. On water it drives the same ripple engine the ducks use, so real rings spread behind it and open into a V as it outpaces them, clipped to the water. Where that engine isn't running, it falls back to a drawn wake. See [[Water]].

**Under the creatures, in the light.** The vehicle, its team and the traces are drawn on the map below the creatures, not on the token layer. The scene's darkness, lamps and torches, the sun, the moon and the walls fall on it as they fall on a painted bush. A passenger is drawn over the vehicle they ride in.

**Rolling ships are a different thing.** The changelog's "a ship that rolls" in this release is the ship tile that rocks with the sea (a tile ticked **Animater: rocks with the sea**, setting **Ships rock with the sea**), which carries the tokens on its deck as it rolls. It is a tile, not a carrier. A rowing-boat carrier sways as described above.

**Waves against a ship token.** *New in 4.25.4.* A token can have the sea's waves break along it too: tick **Animater: waves break on it** on the Character tab of its configuration. It works on any token, carrier or not, and the foam lifts while the token moves. See [[Water]].

## Sounds

Each kind sounds like what it is. Sounds come from the carrier's place: loudest beside it, gone about nine squares away, and quieter through a wall. You hear them from Foundry's listening positions (your tokens) or, with none, from the middle of your view.

- **Wagon:** iron rims on what it's crossing (dirt, wood, or snow for snow and ice), the team's hooves under them at once, harness and trace chains jingling with the pace, the axle creaking when a wheel drops, the load shifting, the brake when it stops short, and for a covered wagon the canvas pulling at its ropes. A horse waiting in the shafts neighs now and then, when its head is up.
- **Hand cart:** a barrow's wheel, a creak and the load.
- **Sled:** runners on snow, on whatever ground it crosses, and the load.
- **Boat:** on water, the wash along the hull while it moves, the stroke of the oars with the pace, the hull knocking and bumping, and water lapping at the hull while it sits still. On dry land it makes no wash.
- **Mount:** a real horse's hooves at the pace it is going. It sets off at a walk, falls into a trot after about two squares and gallops after about six, and starts at a walk again after it has properly stopped. Its usual footstep sound is silenced while carrier sounds are on, so it doesn't clop over the gallop. A standing mount neighs now and then too.
- **Carries (nothing added):** silent.

The recordings are CC0. They follow **All Animater sounds**, **Carrier sounds** and your own **Carrier volume**.

## Settings

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Carriers** | On | — | — | Tokens that carry other tokens. Off: no carrier button, no riding and no painted vehicle is drawn. Anyone already aboard stays where they are. |
| **Carrier volume** | — | 1 | 0 to 2 | How loud carriers are for you: 0 silent, 1 as recorded, 2 twice as loud. |
| **Show how many are aboard** | On | — | — | *New in 4.25.4.* A loaded carrier wears a small number at its corner saying how many ride it, for everyone who can see it. Off: no number on any carrier. |
| **Carrier** (in **Buttons in the Animater controls**) | — | On | — | The **Carrier** button in the Animater controls, on your screen. The carrier's own HUD button is there either way. |
| **Carrier sounds** | On | On | — | Carriers you can hear, loudest beside them and fading within a few squares. The hint describes a wagon or a cart; boats, sleds and mounts follow it too. Only for a token set as a carrier. |

*Changed in 4.16.0.* **Carriers**, with **Carrier volume** and **Show how many are aboard** under it, and **Carrier sounds** are in Animater's settings window under **Scenes & map making**. **Carrier volume** is also with the other volumes in the **Sound** tab. the button's switch is **Carrier** in the **Buttons in the Animater controls** list, under **Interface & performance**.

## Technical details

The carrying logic is `engines/motion/carriers.mjs` and is pure: `CARRIER_KINDS`, `CAPACITY` (wagon 6, cart 2, sled 2, boat 4, mount 1, party Infinity), `seatsOf`/`seatsLeft`/`overSeats` for the per-token limit, `tooBig`, `boarding` (never the carrier, anyone aboard or another carrier), `aboardSpots`, `boardList`, `ridePlan`, `aroundSpots` (four rings, sorted by angle to `toward` then distance), `landPlan` and `boardLabel`.

Token flags under `flags.animater`: `carrier` (kind), `carrierLook`, `carrierSeats`, `carrierStow` on the carrier, `aboard` (the list: `id`, `dx`/`dy` where it got on, `ax`/`ay` its seat, `dz`, `hidden`) on the carrier, and `ridingOn` on each passenger. Rides are written by the lead GM with `updateEmbeddedDocuments` and the option `animater.carrying`, deferred a tick from `updateToken` and read from the change (v14 fires `updateToken` before the document moves). *Since 4.25.3* (`rideCarrier`, `rideMovement`) each rider is given the carrier's own waypoints and the same duration, so it walks the same path; a change with no path (a carrier put somewhere, or Stow changed) still places them at their seats at once. Visibility is only written on load, unload and a Stow change, never on an ordinary move. `orphanRiders` runs on `canvasReady`. A player's drag off the carrier is stopped in `preUpdateToken` and sent as socket message `carrier-off`, which the active GM checks for ownership before acting.

The look is `engines/motion/carrier-look.mjs` (`CARRIER_LOOKS`, `SETS`, `lookStep`, `bodyRide`, `leanTurn`, `teamStep`, `packSize`, `breathAt` at 4 s and 2.5%, `TRUE_FEET`) and `engines/motion/carrier-paint.mjs` (canvas 2D, using the decorations' `PAINT_KIT`). Painted textures are cached per set, coat, power-of-two size (192 to 2048) and one of six tread steps, and dropped at `canvasTearDown`. The rig is a container in `floorLayer("carriers")`; the token mesh is set non-renderable while it wears one. Frames are driven by a canvas ticker (`tickCarrierLooks`). `carrierShadowOf` feeds the shadow engine the worn picture, a true height from `TRUE_FEET` and one extra shadow per team animal lit by `flierLight` at its own spot.

Sounds are `engines/sound/carrier-sound.mjs`: three held voices per carrier (rims or wash, hooves, a boat's idle lap) plus one-offs by kind (`KNOCKS_BY_KIND`), the pace voice (harness or oar), and the horse call `wildlife/farm/horse-0863-0.ogg`. `mountPace` uses squares covered since setting off (`PACE_AT`: trot 2, gallop 6). Reach is `(1 - d / 9 squares)^1.6`, times 0.35 through a sound-blocking wall. Files are in `assets/sounds/vehicles/`. Tracks come from `CARRIER_GAITS` in `main.mjs` (`wheels`, `barrow`, `runners`, `hooves`, `hull`) through `engines/motion/movement-feel.mjs`; `hull` lays nothing on land and calls `swimRipples` on water.

## See also

- [[Movement Effects]]: the tracks and footsteps a carrier's kind uses
- [[Water]]: the ripples a boat drives, and ship tiles that rock with the sea
- [[Wildlife and Town Life]]: the painted animals the teams are drawn from, and Idle life
- [[Sounds and Voices]]: Animater's sound switches
- [[Decorations]]: the painted style the vehicles share
