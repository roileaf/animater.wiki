# Handouts and arrivals

Two moments when the table is handed something new: a page shown to the players, and a map they have just been pulled to. Foundry does both in one frame, with a grey window or a map that is simply there. Animater can give each a short arrival instead. Both are off until a GM chooses one, and both only change what is drawn on each screen: nothing about the journal, the page or the scene is altered.

## Handouts take the screen

*New in 4.5.0.*

With an arrival chosen, a page you show the players no longer opens in Foundry's window. The room behind it goes dark, the interface is put out of the way, and the page comes in at the size of something held in front of you. A click anywhere, or **Escape**, puts it down again.

Foundry's own window is still open underneath, hidden, so whatever Foundry or another module does with it still works. Closing that window takes the handout away too, and so does changing scene. Only one handout is up at a time: a second one shown replaces the first.

### The ways a page arrives

The list is the same everywhere you can choose one:

| Choice | What the players see |
|---|---|
| **No arrival: Foundry's own window, as it is today** | Nothing changes. |
| **Unfolds: a folded letter opening along its creases** | A folded sheet tips up off the table and opens out along its folds. |
| **Unrolls: a scroll, the rolled edge running down it** | The page is uncovered from the top as the rolled edge runs down. |
| **Spread open: a map scroll pulled apart, a rod running out to each side** | Opens from the middle with a rod going out to each side. It is given a wider sheet than the rest, as a map would be. |
| **Laid down: put on the table in front of them, knocking up dust** | Comes up from below, drops onto the table and knocks up a puff of dust. |
| **Held up: raised from below and held there, swaying until it settles** | Lifted into view and held, with a small sway that dies away. |
| **Blown in: a loose page caught by the wind, tumbling until it lands** | Falls in from above, turning, and lands flat. |
| **Pinned up: swung in from the side and pinned, swaying until it stops** | Swings in from the left, two pins go in at the top corners, and it swings on them until it settles. |
| **Lamplight over it: already lying there in the dark, a lamp carried across it** | Nothing moves. The page lies in the dark and a pool of lamplight is carried across it. |
| **Whichever suits it: a different one each time** | One of the eight above, picked from the handout itself, so the same page always arrives the same way on every screen and two different pages in a row usually don't. |

Most take about a second. **Spread open** takes a little longer, and **Lamplight over it** is slow on purpose, at about 1.8 seconds.

### Lit by the scene

However it arrives, the page is lit by the scene it arrives in, from what Animater already knows:

- **Dark scene:** the map behind it darkens further and the paper is lit warmer and dimmer. It never goes too dark to read.
- **A light of the party's own:** if any light or any token on the scene gives off light, the warm light on the page is stronger, and after dark it flickers.
- **Overcast, fog, rain or snow:** a cooler, duller light. In rain, rain runs over the view.
- **Underground:** only warm, unsteady light, as from what the party carries.

With no darkness and no weather it is plain daylight.

### What arrives

- **A journal page** you show with **Show Players** arrives as the page itself. If your system or a module dresses journal pages (Kingmaker's parchment and illuminated capitals, for example), the handout keeps that look, because it is a copy of the page as the journal draws it, with the journal's own styling. Buttons and edit controls on the page are left off. A text page with no dressing is set on Animater's own paper, and an image page shows its picture with its name as a caption.
- **A picture** in Foundry's image window (Show Players on an image, art from a sheet) arrives the same way, with its caption. This is decided on each screen as the image window opens, so a picture you open for yourself also arrives this way on your screen. *Read from the code, not tested live.*
- **PDF and video pages** are left to Foundry's own window.

A journal arrives only on the screens you showed it to. The GM who shows it keeps the sheet they were already reading. A journal a player opens for themselves opens normally.

### Choosing per page, journal and scene

The narrowest choice wins: the page's own, then the journal's, then the scene's, then the world setting. Anything left at its blank option passes the choice up to the next one.

- **The button on the journal's window.** A GM sees a scroll button in the header of an open journal, **How this arrives (Animater)**. It opens a small dialog with two rows: **This page:** followed by the name of the page in front of you, and **This journal, for pages that say nothing**. **Save** keeps both, **Cancel** keeps neither.
- **Preview.** *New in 4.5.1.* **Preview**, beside **Save**, plays the arrival on your screen alone with the choices as they stand in the dialog, saved or not, then opens the dialog again. You can try one look after another without showing anything to the table. With nothing to show (the arrival is off, or the page has no picture or words yet) it says so.
- **On the page itself.** The page's edit sheet (image, text, video or PDF) has a row, **How this one arrives**. It's the same choice as the dialog's page row. The page keeps it, so it travels with the page into any scene or world. *Changed in 4.13.0:* the row shows only where arrivals are in use, which means the world setting, the scene you're viewing, the page's journal or the page itself has one. The scroll button in the journal's header is always there.
- **On the scene.** **Scene configuration → Animater → Arriving here → Handouts arriving here** sets the arrival for handouts shown while the players are on that map. **From the module** uses the world setting. See [[Scene and Region Options]].

A picture opened in the image window has no journal to ask, so it goes by its page (when Foundry says which page it came from), then the scene, then the world setting.

### Sounds

Seven of the eight have a sound of their own, from CC0 recordings: **Unfolds**, **Unrolls**, **Spread open**, **Held up**, **Blown in**, **Pinned up** and **Lamplight over it**. **Laid down** still has no recording in 4.26.0 and arrives silently. A page that is pinned up is quiet until the pins go in. The same handout always picks the same recording. The sound plays only on the screen the handout arrives on, and it follows **All Animater sounds**.

### Reduced motion

On a browser set to reduced motion, **Handouts arrive on my screen** starts off. Turned on there, a handout is still lit by the scene, but it is simply there, without the movement.

## Arriving on a scene

*New in 4.4.3.*

A scene can give the party a few seconds to arrive instead of appearing at full size on the first frame. There are six beats:

| Beat | What it does | Length |
|---|---|---|
| **Settle** | A breath of dark, then the map eases into place. | 2.6 s |
| **Sweep** | Starts in close and off to one side, and drifts out across the map. | 3.4 s |
| **Dawn** | Barely moves. The light comes up on the map instead. | 3.8 s |
| **Tremor** | The ground is still shaking as they get there, and quietens. | 2.8 s |
| **Storm** | A flash of lightning shows them where they are, and a weaker second one follows. | 3.0 s |
| **Wide** | Starts back from the map and pushes in on it. | 3.2 s |

While it plays, the scene's name appears in the middle of the screen with a line under it, then fades. The line is the hour from the calendar (**Deep night**, **Night**, **Dawn**, **Morning**, **Midday**, **Afternoon** or **Dusk**) and the weather Animater is drawing, joined by a dot. With no calendar and no weather there is no line. A click ends the beat at once and leaves the map exactly as it would have been.

The beat moves and veils the picture only. It doesn't touch the scene's sound.

### Choosing per scene

Each scene says for itself, in **Scene configuration → Animater**, under **Arriving here**:

- **Arriving on this scene**: **From the module** (the world setting), **No arrival: the map is simply there**, or one of the six beats.
- **Name the place**: **Name it as they arrive** or **Say nothing**. The text box beside it takes a line of your own, said under the name instead of the hour and the weather, on this map only.

The rows themselves are also listed in [[Scene and Region Options]]. A beat that suits a reveal soon tires on a corridor the party crosses four times a session, so most maps are best left with none.

It plays when a screen arrives on a new scene: when you pull the party there, and also when someone loads or reloads the world on that scene. Redrawing the same scene (a wall edited, a light moved) doesn't play it again. *Read from the code, not tested live.* It is skipped on a screen whose **Animation quality** is **Off**.

## Settings

Both pairs are in Animater's settings window, under **Scenes & map making**. *Changed in 4.16.0:* before, they were under Interface & performance.

| Setting | Everyone (GM) | My screen | Choices or range | What it does |
|---|---|---|---|---|
| **Handouts arrive** | No arrival | On | The ten choices above | How a handout shown to the players reaches their screens, for pages, journals and scenes that don't choose for themselves. However it arrives, it is lit by the scene. **Handouts arrive on my screen**, off, always shows Foundry's plain window on that screen; it starts off on a browser that asks for reduced motion. |
| **Arriving on a scene** | No arrival | On | No arrival, Settle, Sweep, Dawn, Tremor, Storm, Wide | What a scene does when the party arrives, for scenes that haven't chosen for themselves. **Scene arrivals on my screen**, off, takes that screen straight to every map, however the scene is set. |

The setting hint for **Handouts arrive** names only five of the ways; the list itself has all eight.

## Technical details

**Handouts.** The engine is `engines/camera/handout-arrival.mjs` and is pure. `HANDOUT_ARRIVALS` holds the choices and labels, `HANDOUT_MS` the lengths (unfold 900, unroll 1100, spread 1250, laid 820, held 1000, blown 1400, pinned 900, lamp 1800 ms). `handoutHere(...choices)` returns the first recognised choice, narrowest first. `handoutPick` resolves `any` from `handoutSeed` (an FNV-1a hash of the page uuid, entry uuid or name, or the image src). `handoutAt(look, t)` gives each frame as fractions of the page. `handoutLight` turns darkness, weather word, underground and a lit flag into warm, cool, veil, paper, flicker and wet.

The shell is in `main.mjs`. Image handouts come from `renderImagePopout`. Journals use Foundry's `showEntry` socket: a uuid is noted for 6 s (`HANDOUT_SHOWN_MS`), and the next `renderJournalEntrySheet` for that entry (or the page's parent) plays the arrival. Foundry emits `showEntry` only to other clients, which is why the GM who shows it doesn't see it. The window gets the class `animater-handout-instead` and stays open; `closeJournalEntrySheet`, `closeImagePopout` and `canvasTearDown` put the stage down. The flag is `flags.animater.handout` on the page, the journal entry and the scene. The page row is added on `renderJournalEntryPage{Image,Text,Video,PDF}Sheet`; the header button and its `DialogV2` (Save, Preview, Cancel) on `renderJournalEntrySheet`, GM only. Saving a blank choice unsets the flag. The dressed copy (`handoutDressedArt`) rebuilds `.journal-entry-content > .journal-entry-pages > article.journal-entry-page` with the sheet's classes on a wrapper, minus buttons and edit controls. Sounds come from `assets/sounds/handouts/` through `BUNDLED_SOUND_DIRS.handouts`, files named `<look>-<id>.ogg`, at volume 0.55. Pinned sounds at 46% of the arrival, laid at 40%. Nothing is sent over the socket and nothing is saved.

**Scene arrivals.** The engine is `engines/motion/scene-arrival.mjs` (`ARRIVALS`, `ARRIVAL_MS`, `arrivalHere(flag, setting)`, `arrivalAt`, `arrivalShake`, `arrivalFlash`, `arrivalWords`, `hourWord`). The shell `playArrival` runs on `canvasReady` when the scene id differs from the last one, transforming and filtering `#board` and laying an `animater-arrival` overlay with veil, flash and card. It needs `allowsMotion(quality)`, so only quality Off skips it. Only `pointerdown` on the overlay ends it early; there is no key listener, though the setting hints say a key does. Scene flags: `arrival`, `arrivalCard` (`"off"` for Say nothing) and `arrivalSays`. `arrivalRise` is exported but not used by the shell.

## See also

- [[Scene and Region Options]]: every row on a scene's Animater tab
- [[Moments]]: effects the GM calls by hand during play
- [[Cutscenes]]: a scene of your own on a timeline, played on every screen
- [[Boss Fights]]: a boss's arrival and title card
- [[Sounds and Voices]]: Animater's sound switches
- [[Performance and Quality]]: animation quality on each screen
