---
name: house-model
description: Builds or updates the HouseVis 3D house model (house.json) from floor plans, sections, elevations and facade photos, and maps it to the Loxone Miniserver (datapoints.json). Use when the user wants to model a house for HouseVis, "create the house model from my plans", start a new house project, asks which plans or photos to provide, mentions plans/<project>/, or wants to correct or extend an existing model ("the bathroom window is wrong", "add the garage", "map the rooms to Loxone").
---

# House model from plans

Turns architectural plans and photos into a complete HouseVis model: `house.json` (storeys,
rooms, exterior walls, windows and doors, roof, surroundings, light sources) and
`datapoints.json` (the Loxone mapping). Works for any house, not only the HouseVis author's.

Talk to the user **in their language**; everything written to files (ids, notes headings,
comments) follows HouseVis' rules: English, except room and view names, which are written as
the user calls them.

## Ground rules

- **As built beats as planned.** `plan-changes.txt`/`.md` lists what was built differently; it
  overrides the drawings. Apply every change explicitly, including what moves with it (a moved
  wall takes its openings along), note each one in `model-notes.md` under *Decisions*, and ask if
  a change is ambiguous (which door, measured from where).
- **Material comes only from `plans/<project>/` and the user's answers.** Do not read the
  house.json or datapoints.json of the app's configuration folder (the one HouseVis shows) to fill
  gaps — unless the user asks to update that very model. (The owner's own house is the acceptance test: it must be rebuilt from
  the plans, not copied.)
- **Never invent precision.** Every value comes from a printed dimension, a level mark, a photo,
  the user — or is a typical value that is marked *estimated* in `model-notes.md` and mentioned to
  the user. When two sources disagree by more than 2 cm (or 1° for roof pitches), show both and
  ask.
- **Which source wins.** For the building itself: the architect's dimension chains, then
  `plan-changes`. For products added later (conservatory, carport, canopy): the manufacturer's
  drawing for sizes and heights, the owner's own drawings or photos for the position. For the
  surroundings (terrace, paths, drive, lawn): the owner's own site sketch, since it is as built,
  but only to ±10 cm (check its scale against the house width; owners' sketches are often a few
  percent off). Record in `model-notes.md` which source each value came from.
  Prefabricated parts (garages, carports) can be built lower or higher than their elevation
  shows (a prefab garage drawn 2.82 m and 2.60 m high stood 2.50 m): check such heights on a
  photo against a known dimension in the same wall plane, e.g. a door's height, and ask when they
  disagree.
- **Furniture is not building.** Things standing in front of a window or wall in a photo (stacked
  chairs, shelves, plants, a barbecue) are never a building part: no parapet, no fixed glazing,
  no wall. The same goes for tall things in a photo's foreground (a lamp post, a downpipe, a
  tree trunk, a neighbour's fence post): they are not a pillar, post or wall of the house unless
  a plan shows one there. When a photo seems to contradict the plan, ask instead of modelling it.
- **Render faults are not always model faults.** If the format can express something correctly but
  the scene draws it wrong (white stripes on a coloured facade, missing faces), that is a HouseVis
  fault: in the HouseVis repository fix the scene (with a test, as a separate commit when the user
  asks); elsewhere tell the user to report it to the HouseVis author with the render. Do not bend
  the model around it. Workarounds in the model are fine only for what the format cannot express, and
  they go into `model-notes.md`.
- **Calm before complete.** Model what the user needs to recognise their house and read its
  values: storeys, rooms, walls, openings, roofs, and the terrain, terraces and outbuildings that
  shape it. Detail beyond that (furniture, light sources besides the room light, stairs, railings,
  exterior steps, small structures, garden features) only where the user wants it or it clearly
  helps reading the house (a stair in a stairwell the views open, a gallery's railing), offered
  rather than added: every element is one more thing on a wall tablet's screen and makes the
  views busy. Prefer few, larger elements to many small ones (a kitchen row as one box, not every
  cabinet). When the plans show more than that, say what you left out and offer it.
- **Confirm block by block.** After each block below, show the result (summary + plan or render
  images) and wait for the user's confirmation or corrections before the next block. Errors in the
  rooms carry into everything after them.
- **Plans and photos stay local.** `plans/` is git-ignored; never commit, upload or copy its content
  anywhere else. The generated model in the `<model folder>` is personal data too.
- **Never overwrite a house model.** A new model goes only into a folder without a `house.json`
  (step 0). Changing an existing model is fine when the user asks to correct or extend that very
  model; anything else in the app's configuration folder stays untouched. For a complete example
  of every format feature see the demo house in `example/`.
- Ask, don't guess, for everything Loxone-specific (which area is which Loxone room, which output
  lights which area).

## Files

| Path | Who writes it | What |
|---|---|---|
| `plans/<project>/…` | user | the architect's PDF set as delivered, plus named single files and photos, see [reference/intake.md](reference/intake.md) |
| `plans/<project>/model-notes.md` | skill | sources per value, decisions, estimates, open questions, progress |
| `<model folder>/house.json` | skill | the model; the folder is chosen in step 0 |
| `<model folder>/datapoints.json` | skill | Loxone mapping (block 7) |
| `<model folder>/devices.json`, `views/` | `house:check --views` | eight check views |
| `<model folder>/playbacks/<id>.json` | skill (block 11) | playbacks for the app's "Vorführungen …" panel |
| `<model folder>/panels/<id>.json` | skill (block 12) | flow diagrams (energy, hot water) for the app's pages |
| `test-output/house-check/` | `house:check` | plan drawings and renders for comparison |
| `test-output/plan-tiles/<file>[-p<page>]/` | `house:tiles` | full-resolution tiles of plan sheets and scans |

Reference: [reference/format.md](reference/format.md) (from plans to coordinates; read it and
`schema/house.schema.json` before block 1), [reference/loxone-mapping.md](reference/loxone-mapping.md)
(block 7), `reference/model-format.md` (the format and its reasoning).

## Tools

**First, once per session: check the versions.** This skill was built for HouseVis 1.3.0.
Run `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --version` (it prints `HouseVis <version>`). If it prints a different version, tell
the user before anything else, in their language:
- **The app is newer:** this skill is out of date and may not know what the app reads now. Install
  it again from https://github.com/Grestorn/HouseVis (folder `skills/house-model`), the same way
  as the first time, then start a new session.
- **The app is older:** update HouseVis (https://www.housevis.de/download/); an
  older app may refuse the model this skill writes.

Then go on with the task, unless the user wants to update first. Same version: say nothing about it.

The tools are the installed HouseVis app's command line. It is installed per user, by default
as `%LOCALAPPDATA%\Programs\HouseVis\HouseVis.exe`. The commands below are written for
PowerShell, `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" …`. In PowerShell, quote a list with commas
(`--pages '1-3,5'`, `--at '0,30,60'`), or it arrives as separate arguments; and
`$env:HOUSEVIS_CONFIG = '<folder>'` stays set for later commands in the same session
(`Remove-Item Env:HOUSEVIS_CONFIG` clears it). If you run commands in another shell, use its form:
- Bash: `"$LOCALAPPDATA/Programs/HouseVis/HouseVis.exe" --house-check …` (the variable is set
  in front of the command: `HOUSEVIS_CONFIG=<folder> "$LOCALAPPDATA/…/HouseVis.exe" --values`)
- cmd: `"%LOCALAPPDATA%\Programs\HouseVis\HouseVis.exe" --house-check …`

On macOS the app is `/Applications/HouseVis.app/Contents/MacOS/HouseVis`: use that path in place of
the Windows one in every command, in the shell you have (Bash or zsh).

If that file does not exist, ask the user where HouseVis is installed (or to install it) and use
that path. Run these commands yourself.

**Paths.** `reference/…`, `schema/…` and `example/…` are files of this skill, in the folder
this SKILL.md is in. Every other relative path (`plans/<project>/…`, `test-output/…`) is
relative to the folder you work in.

**Pictures.** This skill works from pictures: plan tiles, rendered views, photos (PNG, JPEG).
Open them with a tool that shows you the image itself, not its bytes. If you cannot see images,
tell the user that this setup cannot build or check a model from plans, and do only what needs
no pictures (e.g. the Loxone mapping).

```
& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check <model folder>            # validate, summary, plan-<floor>.png
& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check <model folder> --views    # (re)write devices.json + 8 check views
& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check <model folder> --walls    # also list the wall ids a view can set
& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check --render <model folder>           # 3D renders, one per page and per view
& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check --render <model folder> --lit=lights --lux 1
                                                         # the same at night, lamps on, rooms dark
& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check --render <model folder> --playback <id> --at '0,30,60'
                                                         # moments of a playback (block 11)
& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check --render <model folder> --diagrams        # every diagram of panels/ alone (block 12)
& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check --render <model folder> --charts [--live] # every chart of charts/ alone (block 13)
& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --plan-tiles plans/<project>/<file> [--pages 2] [--rotate 270]
                                                         # PDF page or scan → full-resolution tiles
& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --config-folder                                    # the folder the app shows a house from
$env:HOUSEVIS_CONFIG = '<model folder>'; & "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --inventory
                                                         # (re)write loxone-inventory.json (block 7)
$env:HOUSEVIS_CONFIG = '<model folder>'; & "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --values
                                                         # live value of every datapoint (block 7)
```

All options, with their defaults: `house:check` takes `--out <folder>` (default
`test-output/house-check/`), with `--render` also `--lit` (every room and lamp on), `--lit=lights`,
`--lux <n>`, `--weather <code>`, `--device <id>` (another device's pages) and `--page <n|id|title>`
(only that page), or `--live` instead of the simulation options: the Miniserver's current values
(the app's stored sign-in), e.g. for a picture of the finished house as it is right now; the
check renders stay simulated, so they compare. `house:tiles` takes `--pages '1-3,5'`, `--dpi 50..600` (300),
`--rotate 0|90|180|270`, `--tile <px>` (1400) and `--out <folder>` (default
`test-output/plan-tiles/`). `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check --help` prints the complete list. Exit codes:
0 done, 1 failed (errors listed at the end), 2 wrong arguments. Do not try to discover options by
starting the tools with guessed arguments: an argument the app does not know starts the app
itself.

`house:check` exits with errors listed at the end; fix them before showing anything to the user.
Open the PNGs it writes with your tool for reading files and compare them with the plans yourself first.

## Step 0 — project and intake

1. Ask for the project name if it is not clear (lower-case, digits, hyphens), e.g. `plans/korn-haus`.
   **Where the model goes** (the `<model folder>` of every command below; ask before writing
   anything into it): run `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --config-folder`, which prints the folder HouseVis shows its
   house from and whether a house model is in it.
   - No house model there: suggest that folder, so the app shows the new house right away; the
     user confirms it or names another.
   - A house model is there: **never** write the new one into it. Say whose model it is (the one
     the app shows now), suggest `plans/<project>/config/` instead and ask.
   - For an existing project, take the folder `model-notes.md` names (*Model folder*); for a
     correction of the model the app shows, the folder `house:folder` prints.
   Note the choice in `model-notes.md` under *Model folder*. When it is not the app's folder,
   tell the user to open it in HouseVis (menu **Konfigurationsordner …**, the app restarts with
   it) to watch the house take shape.
2. If `plans/<project>/` does not exist or is empty: present the intake from
   [reference/intake.md](reference/intake.md) in the user's language — where to put the files,
   that the architect's multi-page PDF can go in unchanged, how to name material without a title
   (photos, untitled sheets), which plans and photos are needed — and stop until the files are
   there.
3. Read `plan-changes.*`, `room-names.*` and `notes.*` first if they exist, so every later step
   knows what was built differently and what the rooms are called. Then inventory the folder
   **completely**: list it in the shell (`ls -la`, `Get-ChildItem`), not with a search tool whose
   result list may be cut off, state the number of files, and check at the end that every file
   appears in the page index. A listing that says it was truncated is read on to its end; a
   house's construction drawings were once overlooked that way. Multi-page PDFs (usually the architect's set, any file name): go through
   the pages (read the PDF if your tools can; else render the pages with `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --plan-tiles <file> --pages <n>`
and look at each page's `overview.png`) and identify each sheet by its title block
   ("Grundriss EG", "Schnitt A-A", "Ansicht Süd", scale, plan date/revision). Single files: by
   their name prefix, and check that the content matches. Write the result as a page index into
   `model-notes.md` (*Sources*: file, page, what, scale, date) so later blocks open the right page
   directly. If two sheets show the same thing with different dates, ask which one is current.
   **Photos whose name does not say the side** (`DJI_0042.jpg`, `IMG_…`, drone shots): list them
   and ask, all at once and before using any, which side of the house each one shows and from
   where (ground or drone, which corner). Do not work out the side from the picture yourself: a
   wrong guess mirrors windows and roof parts and costs rounds later. Write the answers into the
   page index (or offer to rename the files as in [reference/intake.md](reference/intake.md)).
   Report to the user: what is there, what is missing, what is unreadable, and what that means
   (e.g. "no elevations: window heights will be estimated"). Required are a floor plan per storey,
   at least one section, and the north direction; ask for missing required material before
   starting, offer to continue with estimates for the rest.
4. Plan sheets are far too large to read whole: your tool for reading files scales them down until the
   dimension figures are illegible. Many architects' PDFs contain no text layer (dimensions
   are drawn as vector outlines); where a vector PDF does have one, its dimension figures can be
   read as text, which is more reliable than reading them off tiles (one construction set gave
   room areas to 0.05 m² that way); the tiles still show which figure belongs to which chain. Run `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --plan-tiles <file> --pages <n>` (PDF pages are
   rendered at 300 dpi) and read the tiles; the output lists each tile's pixel range. Check the
   `overview.png` first: drawings are often placed sideways on the sheet, then rerun with
   `--rotate 90` or `--rotate 270` until the title block reads upright. Note the page, rotation
   and tile folder in `model-notes.md`.
5. Create `model-notes.md` with sections *Sources*, *Decisions*, *Estimated values*, *Open
   questions*, *Progress*. Record which file and page each block used. Keep it updated after every
   block; it lets a later session continue where this one stopped (read it first when resuming).
6. Ask the questions the plans cannot answer, all at once. **Room names:** unless
   `room-names.*` covers every area, list the plan's rooms per storey (name and printed area) and
   ask explicitly for the Loxone room name of each and which areas belong to another room
   (walk-in closet → bedroom, sauna → bathroom). Never derive Loxone names from the plan: plans
   often carry old or generic names ("Arbeiten" may now be "Musikzimmer"). Offer to write the
   answers into `room-names.txt` (format in [reference/intake.md](reference/intake.md)) so they
   survive the session. Also ask whether anything was built differently that `plan-changes` does
   not list yet (offer to write it there).

## The blocks

Each block: extract → write → `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check` → compare the output with the source yourself
→ show the user (summary table in their language + the relevant images) → wait for confirmation →
update `model-notes.md`.

**After a refused or failed change** (errors from `house:check`, or in the app's assistant a
change that was not applied): when you split or rewrite it, read the file again afterwards and
check that every part you meant arrived and that nothing else went missing. A rewritten change
once dropped a room's whole `data`, and the room simply stayed dark. `house:check` lists the rooms
without datapoints; with `loxone-inventory.json` beside the model (or in the folder above) it
warns about each one whose Loxone room has lights, a room controller or a presence detector.
Treat such a warning as a lost mapping until the user says the room stays without.

1. **Frame.** Storeys (ids such as `ug`, `eg`, `og`, `dg`; names as the user calls them), floor
   heights and exterior wall thickness per storey from the section, origin (outer south-west corner
   of the main building), north direction and how the house is aligned. Show: a table of storeys
   with level, height, wall thickness, source.
2. **Rooms per storey.** Rooms (Loxone names) and spaces from the dimension chains; check that every
   chain adds up; every area becomes a space (hallways, stairs, storage); a bay (Erker) is part of
   its room's polygon (*Bays* in [reference/format.md](reference/format.md)); a room open through
   two storeys (a crossed-out "Luftraum" on the upper plan) is one area on the lower storey with
   `openTo` (*Double-height spaces*); a room a few steps down or up gets `level` (*Split levels*); where stairs help (see *Calm before complete*), a stair between storeys is a `stairs` entry written by its
   walking line, with its rises and turns from the plan's label (*Stairs*); railings along a gallery's
   edge, a balcony or a stair are `railings` (*Railings*), and a gallery's railing opens its wall. Show: `plan-<floor>.png`
   per storey next to the original plan, and the areas compared with the areas printed in the plan.
   Typical findings to look for: gaps wider than 0.7 m that should be walls (overlapping or missing
   rooms), rooms not aligned between storeys, an interior wall that came out too thick.
3. **Openings.** Windows and exterior doors per wall with width, sill, top, type, sashes, side
   panels, shades (elevations and photos); then the interior doors, passages and glass
   partitions from the floor plans (*Openings* in [reference/format.md](reference/format.md)). Show: per storey the list from `house:check` and the
   plan image; mark estimated heights.
4. **Roof.** Parts with their wall line (`outline`), overhangs per side, eave heights at the wall
   line, ridge height or pitch, roof windows — all as the plans print them, no conversions (see
   *Roof* in [reference/format.md](reference/format.md)). A roof whose outline is not a rectangle
   (L, T, U, a cross gable, a wrap-around canopy) is one `polygon` part with its edges' slopes and
   gables (*Polygon parts*), not several overlapping rectangles. A bay's own small roof is a part
   on the bay's storey over its wall line (*Bays*). Dormers (Gauben, shed or gable) go under
   `dormers`, written by their front; their windows are ordinary openings (*Dormers*). PV panels on the roof, from photos and
   drone shots: one array per block of panels (`pvArrays`, counted panels, same section). Show: the pitch per side printed by
   `house:check` against the section's value; the top storey's plan with the roof faces.
5. **Surroundings.** Terrain level (flat, or spot heights from the site plan on a slope, with platforms), terrace and gravel areas, pits and light wells, exterior stairs,
   steps and canopies, conservatory, garage as outbuilding. All of it against the outer faces.
   **A garage (or any closed outbuilding) is built complete:** its area (`outbuilding: true`, the
   polygon is its inside) with its own `exteriorWall` and, if its floor lies lower, `level`; a roof
   part; gates as doors with `"operation": "overhead"` in its walls; the area (and roof part)
   tagged with one group name ("Garage") — see *Surroundings* in
   [reference/format.md](reference/format.md). It is then a room like the house's (active in a
   view, presence, labels). Its walls will hide part of the house in some views; tell the user
   that a view can make them transparent, leave the group out (`hide`) or give it a switch
   (`toggles`).
   Keep to what the user wants shown (*Calm before complete*). **Tag** every component (see
   *Tags* in [reference/format.md](reference/format.md)): one specific tag each, as the user calls
   it ("Carport", "Lichtschacht Waschküche", "Pool"), `outside` on freestanding parts, group names
   for what belongs together ("Garten"). Show the tag list from `house:check`.
6. **Visual comparison.** `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check … --views`, then `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check --render …`.
   Put each `view-<direction>.png` next to the matching facade photo (`photo-<side>` and
   `view-<side>` both mean the house seen from that side; if a photo plainly shows another
   facade than its name says, ask instead of trusting the name) and list the differences
   (missing window, wrong roof overhang, wrong facade color). At most 2–3 rounds of corrections;
   after that, list what remains and let the user decide.
   Things that are easy to miss: frame colours per window (one room may have white frames, the
   rest anthracite), the door's hinge side (the handle sits on the opposite side, often next to
   the sidelight), roof and flat-roof colours, which part of a lift-and-slide door moves.
   Your tool for reading files shows photos scaled down; for details, cut the photo into full-resolution tiles
   with `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --plan-tiles <photo> --tile 800` and read the tile you need. A
   photo taken square-on to a facade can be measured: scale the pixels against a known length
   (e.g. the facade width) and compare window centres with the model (±5–10 cm is a match).
7. **Loxone mapping.** As in [reference/loxone-mapping.md](reference/loxone-mapping.md): needs
   `loxone-inventory.json`. **Run `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --inventory` yourself** (with the stored sign-in
   of the app, read only) whenever the file is missing, the user asks to refresh or reload it, or
   the Loxone Config was changed since (renamed or new controls); only when it reports no stored
   sign-in ask the user to connect HouseVis to the Miniserver once. Suggest, the user confirms. Include the house-wide `data` (see *Weather* in
   [reference/loxone-mapping.md](reference/loxone-mapping.md)): `outsideBrightness` (the scene's
   daylight follows it, so lit rooms and lamps stand out at night) and the weather values for the
   weather station's panel and a screen's sky (temperature, felt temperature, humidity, wind,
   wind warning, rain, sunshine, weather type). Ask which family each comes from when Loxone has
   several (weather station, weather service, System).
   **Room humidity:** suggest the room's `humidity` role for every room that has one, from the
   room controller first, as for the temperature: `IRoomControllerV2` → `humidityActual` when
   its humidity input is wired (inventory `"humidityInput": true`) and the value is plausible.
   Only for a room without a controller, or with the input not wired, take the room's own
   sensor, usually its Touch (T5; `InfoOnlyAnalog`, format "…%"), and say which rooms use it.
   The temperature label shows it beside the target temperature, each with an icon (droplet, an arrow to a line) the user can change or turn off ("Nicht anzeigen", menu
   "Globale Einstellungen …"). Not an indicator with a value in the room's row.
   **A room with several light controllers or outputs** (kitchen/living, bedroom, bathroom): put
   every output in the room's `lightColor` list, whichever controller it belongs to; the list is
   mixed, so the room is lit when any of them is on. `light` takes one datapoint only.
   **Say early what the inventory lacks:** door contacts, motion detectors or other inputs the
   user expects but the inventory does not list are not enabled for the user interface in Loxone
   Config (often they are wired straight into a light controller, and a "Fenster- und
   Türüberwachung" may be empty). Tell the user at the start of this block, so they can enable
   them in Loxone Config, then refresh the inventory and map them in the same session.
8. **Light sources** (optional; offer it, the user decides). Lamps besides the room light,
   see *Light sources* in [reference/format.md](reference/format.md). Start from what exists:
   the light outputs in the inventory (outside ones usually sit in an "Außen…" room: wall
   spots, ground-cable lights, path lights; inside ones as extra outputs of a room's light
   controller, e.g. "Essplatz", "Vitrine"), the luminaire symbols of an electrical plan, facade
   photos, the user's description ("two bollards along the path to the door"). Spots set into the
   ground or a terrace that shine up are `groundSpot`, not small bollards. **From a drone photo**,
   measure a light's place against things on the ground (path and terrace edges, the foot of the
   wall), never against roof edges or gutters: seen from above at an angle, a high edge appears
   shifted outwards, away from the camera, so lamps placed under it land too far out. List them as a
   table (Loxone output → kind → where → height → source) and ask for what is unclear: where
   exactly, which lamps one output switches, wall light up, down or both. Then write them with
   their `data` (block 7's datapoints), tag outside groups ("Garten") and run `house:check`
   (each light's line, amber markers in the plans). Render with `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check --render …
   --lit=lights --lux 1` (lamps on, rooms dark, night) and show it; check that no wall light hangs
   in a window and that facade lights sit on the right facade. Lamps on the room's own output
   (spots on the room's dimmer) need no data: they follow the room.
   **Lit furniture** (a strip under the wall cupboards, a cove on a wardrobe, a lit shelf) needs
   the piece itself: add it to `furniture` (see *Furniture* in
   [reference/format.md](reference/format.md); from the plans, photos or the user) and put the
   strip on its edge (`"on"`) instead of giving it a line of its own. Check in the plan that each
   piece's thick front edge faces into the room.
9. **Weather station** (optional; offer it when Loxone has weather values, the user decides).
   Place `weatherStation` where the station really stands, see *Weather station* in
   [reference/format.md](reference/format.md): on the roof (a Loxone Weather Station Tree sits
   on a short mast there, often near the ridge or a gable), on a wall bracket or a post in the
   garden. Sources: roof or facade photos, the user's description ("on the ridge, two metres from
   the east gable"). The app draws a cup anemometer there that turns with the wind and the
   weather panel above it (outside temperature, felt temperature, wind, humidity from block 7's
   `data`). Run `house:check` and render; show where it stands. Then tell the user: a page can
   show the current weather as its sky with rain or snow over it, switched on per page in the
   device editor ("Aktuelles Wetter anzeigen"); the menu's "Wetter-Demo" shows every weather type.

10. **Devices and values at a place** (optional; offer it when the inventory or the user names a
   robot mower, a vacuum robot, a camera, an intercom, an appliance with a state in Loxone, or a
   value they want to see in the house). The app has no element of its own for them,
   and needs none: an **indicator at a point** (*Indicators* in
   [reference/format.md](reference/format.md)) shows their state where they are. One indicator
   per device, its states as rules, most important first:
   - **Robot mower**: at its charging station (or the middle of the lawn); kinds such as
     `mower` (mowing), `mower-charging`, `mower-error`, nothing while parked. Loxone does not
     know where the mower is, so the icon stays at that point; say so. Its values come from an
     integration block, a plugin (e.g. via LoxBerry) or virtual inputs: search the inventory
     (`mäh`, `mower`, `rasen`, `robot`) and look at the live values to learn the state codes or
     texts (`"as": "text"` for a status text; `equals` compares it).
   - **Vacuum robot**: at its dock, or in a room's row (`room`) while it cleans that room if the
     integration reports the room.
   - **Camera / intercom**: at its place on the facade or the gate; a rule for the doorbell or
     motion (an `Intercom` control's bell state, a motion input), otherwise a plain marker with
     one rule without `when`. Its live picture goes on a page (the app's "Kameras …" and the device
     editor, not house.json).
   - **Appliances in a room** (stove, cooker hood, dishwasher, washing machine): ask the user
     whether each goes in the room's row with its other indicators (music …) or at a point at
     the appliance; both work, it is their choice (*Indicators*, "Where it shows").
   - **Values at a place** (a pond's or wine cellar's temperature, a heat pump's power; a
     room's humidity is the room role `humidity` instead, block 7): an indicator with `value`, its datapoint with Loxone's `format`; ask the
     same way whether it goes in a room's row or at a point. A value of the whole house (the
     whole plant's PV power, the day's energy) belongs in a tile on a page, the user's
     (device editor).
   - **PV power per array**: when Loxone measures arrays separately (a `Meter` per roof side or
     string, its `actual` state), an indicator with that `value` at the array (`"pvArray"`,
     *Indicators*); kind e.g. `pv` (`lucide:sun`). Only one meter for the whole plant: a data
     panel, not an indicator on one of the arrays.
   Suggest kinds and say that they get a placeholder icon until the user picks one (menu
   "Globale Einstellungen …"); if asked to set them: Fluent `robot`, `video-camera`, `bell`,
   `warning`, `low-battery`, or `lucide:bot`, `lucide:cctv`, `lucide:camera`,
   `lucide:bell-ring`, `lucide:siren`, `lucide:battery-charging`. Run `house:check` and render;
   show where they stand.

11. **Playbacks** (optional; offer them once the house is mapped, and whenever the user asks for
   one: "mach eine Vorführung wie ‚Ein Tag in zwei Minuten' für mein Haus"). Clips the app plays
   from its menu **Vorführungen …**: made up ("a day in my life", every shown value set by the
   script) or over the live values ("my house as it is now", usually only a camera tour). Ask which
   one, then write `playbacks/<id>.json` in the `<model folder>` as in
   [reference/playbacks.md](reference/playbacks.md), check it with `house:check` and look at
   `house:render -- … --playback <id> --at …`.

12. **Flow diagrams** (optional; offer an energy diagram once PV, grid or a wallbox are mapped,
   and whenever the user asks for one: "mach mir ein Energiefluss-Schaubild"; the German app calls
   them "Schaubild", users may still say "Diagramm"). Write
   `panels/<id>.json` in the `<model folder>` as in [reference/flow-panels.md](reference/flow-panels.md):
   ask where it will go and its orientation (its `stage`), pick the domain, map each Loxone value
   to its role, check each sign against a known moment, and tell the user which nodes have history
   (their Meter's statistics). Check it with `house:check` and **look at it** with
   `house:render -- <model folder> --diagrams` (`diagram-<id>.png`) after every change; once the
   layout stands, always fit the stage to the drawing as it says ("room to spare"): no empty edges,
   only a small margin (a little more at the top for the title). The user places
   it on a page in the device editor.

13. **History charts** (optional; offer one once rooms or meters are mapped, and whenever the
   user asks for one: "mach mir eine Zeitreihe der Raumtemperaturen"; the German app calls them
   "Zeitreihe", users may still say "Verlauf"). Write `charts/<id>.json` in
   the `<model folder>` as in [reference/charts.md](reference/charts.md): only outputs the
   Miniserver keeps statistics of (the inventory's "series"; otherwise tell the user to turn
   statistics on in Loxone Config), one subject per chart, at most two scales. Check it with
   `house:check` and **look at it** with `house:render -- <model folder> --charts`
   (`chart-<id>.png`, `--live` for the Miniserver's values). The user places it on a page in the
   device editor.

Views and devices (pages) for everyday use are not part of this skill: the user makes them in the
desktop app (menus "Ansichten bearbeiten …" and "Geräte / Seiten bearbeiten …"); the check views are only
for comparison. So are tiles ("Kachel": Loxone values with icon and unit on a page, e.g. PV power or
energy, switches, buttons for a room's controls: "+" → "Kachel" in the device editor; they live in
`devices.json`, not in `datapoints.json`). Mention that the user's own views must list the room ids
of the new model. Exception: on request a view may get `floors` (only some storeys) and `hide`
(leave out tags such as `outside` or `roof`) or `show` (the temperatures as panel, bar,
thermometer or tinted floor, or leave out climate displays, status icons or room names), see *Views that leave storeys, tags or overlays out* in
[reference/format.md](reference/format.md).

## Finishing

- Run `& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --house-check <model folder>` a last time: no errors.
- Unless the `<model folder>` is the app's folder (`& "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --config-folder`): tell the user to open
  it in HouseVis, menu **Konfigurationsordner …** (the app restarts with it and keeps that folder).
  Copying the model over a house the app already shows is a separate step only the user asks for
  (back up the existing files first, keep their `views/` and `devices.json` if wanted).
- `model-notes.md`: final list of estimated values and open questions.
- **What else the app can show.** Once a whole house is finished, and whenever the user asks what
  comes next, list briefly (one line each) the optional features this house does not have yet:
  indicators (at a point, or in a room's row: windows, music, presence, humidity …), furniture and
  lit furniture, light sources besides the room light, PV arrays on the roof (with their power),
  the weather station, playbacks ("Vorführungen"), flow diagrams (energy, hot water), history
  charts ("Zeitreihen"), tiles ("Kacheln") on a page (any Loxone value with icon and unit, switches, a room's controls), and a view's
  displays (temperatures as panel, bar, thermometer or tinted floor). Say that each can be added
  any time later, in this conversation or a new one, and that the user only has to ask. Offer;
  build only what the user picks. Leave out what the house already has and what needs a
  Miniserver mapping that is not there yet (say it comes once the Miniserver is connected).
- **Feedback in the forum.** Once a whole house is finished (not after small corrections), mention
  once that the HouseVis forum (in German) collects how it went in *Haus-Assistent &
  Skill-Feedback*, https://forum.housevis.de/c/skill-feedback: what was right at once, where you
  got it wrong, cost or usage limits, duration. That is how this skill gets better. Offer to
  draft the post in the user's language from `model-notes.md` (route, kind of house, material,
  the corrections the user had to make); it must contain no address, names or complete plans.
  If the user gets stuck earlier on something you cannot resolve, point to *Hausmodell & Pläne*,
  https://forum.housevis.de/c/hausmodell, with the same caution about plans. Never more than one
  mention per occasion.
- **Extend this skill.** Every real house teaches something (a plan convention, a Loxone naming
  habit, a render pitfall, a new kind of input file). Propose to the user what to add, as general
  rules with the house only as an example, into the reference file where a later session would
  look for it; house-specific values stay in `model-notes.md`. Commit it only when asked.

## Updating an existing model

**A room stays dark or shows no values although Loxone shows them**: check the mapping first,
before suspecting the drawing. Is the room's `data` in `house.json` still there, does
`house:check` list the room among those without datapoints, and does
`$env:HOUSEVIS_CONFIG = '<model folder>'; & "$env:LOCALAPPDATA\Programs\HouseVis\HouseVis.exe" --values` (filtered for the room's datapoints) show
the expected values? Only when the data is there and the values arrive, look at the view (active
rooms, hidden storeys or tags).

For "the bathroom window is wrong", "add the garage", "the walls are thicker": read
`model-notes.md` and the model, change only what is affected, keep ids stable (views and
datapoints refer to them), run `house:check`, show the affected plan or render, and add the
change with its source to `model-notes.md`.

The weather station too: "the weather station stands on the garage roof", "move it a metre to
the west", "the station is 1.5 m above the ridge"; and the weather values: "take the System
temperature instead of the station's".

Light sources are changed only here (the app has no editor for them): "add a pendant over the
dining table", "the lantern stands 50 cm further left", "the wall light also shines up",
"remove the garage spot". Keep their ids, map new ones as in block 8, and render with `--lit=lights`.

"Show the humidity on each room's temperature panel": the room role `humidity` (block 7), one
datapoint per room, the room controller's `humidityActual` first and the Touch's humidity only
where the controller has none; name the rooms that fall back and those that have none. If the model has indicators showing a room's humidity in its row, offer to
replace them with the role.

Devices at a place likewise (block 10): "show the mower at its station", "a camera marker at
the gate", "the vacuum shows an error icon when it is stuck".

Furniture likewise: "add the kitchen row along the north wall", "the wall cupboard is 35 cm
deep", "put a light strip under the wall cupboards", "the wardrobe has a cove light on top". A
piece is moved by its own coordinates; strips on its edges move with it.

New elements get their tags like in block 5. Requests about groups ("make a group Garten with the
garden wall and the pergola", "move the pergola into Garten", "rename Garten", "the garden wall is
outside", "show only the ground floor in view X") follow *Tags* and *Views that leave storeys or
tags out* in [reference/format.md](reference/format.md); a renamed or removed tag is also renamed
or removed in the views' `hide`. Older models have no added tags: when the user asks for groups or
for views without the outside, offer to go through the structures, roof parts and pavilions once
and tag them. Older models may also have a garage without walls, or with its walls as
`structures` boxes: offer to convert it into an outbuilding with `exteriorWall` (and `level`),
shrinking its polygon to the inside, moving its gates onto the inner edge and removing the boxes
(update views that set the boxes: their walls now have wall ids).

Older models may also build **one gable from two sheds** back to back: format 6 could not give a
gable's eaves different overhangs, so users split it at the ridge. It renders correctly, but offer
to merge it into one part as format 7 writes it (*Two sheds that are one gable* in
[reference/format.md](reference/format.md)), and look in `house.v6.json` and `model-notes.md` for
other stand-ins built for the old limits (boxes or flat parts filling a gap under the roof):
remove those only after showing them and asking.
