# Loxone mapping (block 7)

Goal: `<model folder>/datapoints.json` plus the `data` references in house.json, as
**suggestions the user confirms**. Schema: `${CLAUDE_PLUGIN_ROOT}/skills/house-model/schema/datapoints.schema.json`. The Loxone facts the
mapping needs are in *Datapoints* below.

## Input

`loxone-inventory.json` in the working folder, written by `"$LOCALAPPDATA/Programs/HouseVis/HouseVis.exe" --inventory`. It lists
the Loxone rooms with their controls: `uuid`, `name`, `type`, `category`, `states`, and
`subControls` with their own UUIDs (`<uuid>/AI1`); `miniserver.lastModified` is the date of the
Loxone program it was read from.

**Refreshing it is your job, not the user's.** Run
`HOUSEVIS_CONFIG=<model folder> "$LOCALAPPDATA/Programs/HouseVis/HouseVis.exe" --inventory` yourself when the file is missing, when
the user asks to refresh, reload or update the inventory, or when the Loxone Config changed since
(controls renamed, added, moved to other rooms) — it simply overwrites the file. It uses the sign-in
the app has stored (read only), and afterwards checks the model folder's `datapoints.json` against
the fresh structure file: exit code 2 means the file was written but those datapoints no longer
match (listed); fix them. If it reports that no sign-in is stored or the token cannot be read, ask
the user to connect HouseVis once in the app (menu → "Mit Miniserver verbinden"); you cannot sign
in yourself, the password lives only in the app's dialog.

The structure file only contains what the signed-in user may see. Rooms without controls usually
mean missing permissions, not missing hardware.

## Datapoints

```json
{
  "sources": { "miniserver": { "type": "loxone" } },
  "datapoints": {
    "kueche.temperature": { "source": "miniserver", "label": "Küche", "loxone": { "control": "<uuid>", "state": "tempActual" }, "unit": "°C" }
  }
}
```

Ids: `<roomId>.<role>` for rooms, `window.<openingId>`, `shade.<openingId>.position` — or follow
the convention of an existing datapoints.json of the user. Datapoint ids allow only lower-case
letters, digits, `.` and `-` (`^[a-z0-9][a-z0-9.-]{0,79}$`): no capitals, underscores, spaces or
umlauts, so a Loxone name is converted (`Licht_Decke` → `licht-decke`, `Küche` → `kueche`).
`label` = the name in Loxone Config.

| HouseVis role | Typical Loxone control → state | `as` |
|---|---|---|
| room `temperature` | `IRoomControllerV2` → `tempActual`; or a sensor `InfoOnlyAnalog` → `value` | (number) |
| room `targetTemperature` | `IRoomControllerV2` → `tempTarget` | (number) |
| room `humidity` | first the room's `IRoomControllerV2` → `humidityActual`, when its humidity input is wired (inventory `"humidityInput": true`; `loxone_controls`: "humidity input wired") and it reports a plausible value; else the room's own humidity sensor, usually its Touch (T5): `InfoOnlyAnalog` → `value`, format "…%", named like "Luftfeuchte …" / "Feuchte …" | (number, %) |
| room `heating` | the climate controller's `controls` (`ClimateController`/`ClimateControllerUS`), picking the room controller | `{ "type": "climateDemand", "control": "<IRoomControllerV2 uuid>", "demand": "heating" }` |
| room `cooling` | same as `heating` | same, with `"demand": "cooling"` |
| room `presence` | `PresenceDetector` → `active` | `"boolean"` |
| room `climateMode` | `IRoomControllerV2` → `activeMode` (0 eco, 1 comfort, 2 building protection) | (number) |
| room `climateOverride` | `IRoomControllerV2` → `overrideReason` (2 window open, 15 pause timer → "paused") | (number) |
| room `light` | `LightControllerV2` → `activeMoods` | `{ "type": "boolean", "notEquals": "[778]" }` (778 = mood "Off") |
| room `lightColor` | the light controller's **output** subcontrol `…/AIn` that has a `color` state | `"color"`; a list for several outputs |
| opening `open` | window contact, often `InfoOnlyDigital` → `active` | `"boolean"`, with `"invert": true` if it reports 1 when closed |
| opening `open` / `tilted` from a WindowMonitor | "Fenster- und Türüberwachung" (`WindowMonitor`) → `windowStates` | `{ "type": "windowMonitor", "window": <index>, "state": "open" }` (or `"tilted"`), with `"name"`: the window's name in the block |
| opening/roof window `position` | `Window` → `position` (motorised windows), `Gate` → `position` (garage gates) | (number 0–1) |
| shade `position` | `Jalousie` → `position` | (number 0–1) |
| shade `slats` | `Jalousie` → `shadePosition` (blinds only) | (number 0–1) |
| indicator condition | e.g. `AudioZoneV2` → `playState` | used in `indicators[].rules[].when` |
| indicator `value` | any value to write out: a sensor `InfoOnlyAnalog` → `value`, a `Meter` → `actual`/`total…`, a `TextState` → `textAndIcon` | (number) or `"text"`; with `"format"` copied from Loxone (`details.format`, a Meter's `actualFormat`/`totalFormat`) |
| light source `lightColor` | a light controller output `…/AIn` (`ColorPickerV2`) → `color` | `"color"`; a list for several outputs |
| light source `light` | a switch output (`Switch` → `active`), or a lamp's output state (`InfoOnlyDigital` → `active`, e.g. "Wandstrahler Haustür") | `"boolean"` |
| light source `lightLevel` | a dimmer (`Dimmer` → `position`, 0–100) | (number) |
| house `outsideBrightness` | the weather station's brightness (`InfoOnlyAnalog` → `value`, format "…Lx") | (number, lux) |
| house `outsideTemperature` | an outside temperature (`InfoOnlyAnalog` → `value`, "…°"): ask which family | (number, °C) |
| house `feltTemperature` | "Gefühlte Temperatur" (weather service) | (number, °C) |
| house `humidity` | "Relative Luftfeuchte" / "Außenluftfeuchtigkeit" | (number, %) |
| house `windSpeed` | "Windgeschwindigkeit (…)" | (number, km/h) |
| house `windDirection` | "Windrichtung" (weather service; degrees where the wind comes from) | (number) |
| house `windWarning` | "Windwarnung" (weather station, `InfoOnlyDigital` → `active`) | `"boolean"` |
| house `rain` | "Regen (…)" (`InfoOnlyDigital` → `active`) | `"boolean"` |
| house `sunshine` | "Sonnenschein (…)" (`InfoOnlyDigital` → `active`) | `"boolean"` |
| house `weatherType` | "Wettertyp" from the weather service, the **number** (`InfoOnlyAnalog` → `value`), not a `TextState` made from it | (number, Loxone's codes 1–29) |

Quirks that matter here:

- Only the light controller **outputs** (subcontrols `AI1…AIn`, state `color`) report the real
  color and brightness; `masterColor`/`masterValue` are inputs and useless as feedback. Plain
  switch outputs (subcontrol type `Switch`, state `active`) have no color: use only `light`.
- Which output belongs to which room is not always obvious (one controller may serve several
  areas, e.g. bedroom and walk-in closet). Ask. With one controller for several rooms, map its
  moods (`light`) only in the room it belongs to; the others get just their outputs
  (`lightColor`). The app's room control switches a controller as a whole (moods, "Aus", "Raum
  verlassen"), so it offers the controller only in the room with its moods, and the others none:
  tell the user so.
- Contacts: write the draft first, then read the live values (see step 4). If (almost) every
  contact reads `true` while the windows are surely closed (night, winter), they report 1 when
  closed → `invert` on all of them. Contacts named "… offen"/"… open" usually report 1 when open.
  Ask the user to open one window if in doubt.
- Left/right in Loxone names ("Fenster Küche links", "Jalousie rechts") is usually **seen from
  inside**, garage gates usually **seen from the street**. Cross-check with names that carry a
  compass direction ("Jalousie Norden"), then let the user confirm.
- `heating` and `cooling` come from the room controller's **demand**, which the climate
  controller lists per room controller in its state `controls` (-1 cooling, 0 none, 1 heating).
  The room controller is the one whose `tempActual` the room's `temperature` uses. Map both roles
  even without active cooling: a valve opens for cooling as well, so a valve-based flame would
  show while cooling, and the snowflake (`cooling`) shows whatever the controller's cooling
  output drives (for example roof windows opened for cooling).
- Only for rooms without a room controller on the climate controller (e.g. a sauna controlled by
  its own block), fall back to the valve: actuator output (`InfoOnlyAnalog` → `value`, "Stellantrieb
  …") with `{ "type": "boolean", "threshold": 0 }`. Several actuators in one room: `heating`
  takes one datapoint; ask, usually the valves are driven together and the first stands for all.
- A control's `presence` state (e.g. on a sauna or audio control) may be wired from another
  room's detector: compare it live with the room's PresenceDetector before showing it.
- Window contacts that appear only inside a "Fenster- und Türüberwachung" (`WindowMonitor`) and
  not as controls of their own are common: map them through the block (row *opening `open` from a
  WindowMonitor* above). The inventory lists the block's `windows` with `index`, `name`,
  `installPlace` and room; match them to the openings by name and place, and always write `name`,
  so a window added to the block later (which shifts the positions) is reported instead of
  silently showing the wrong window. The block reports open and tilted itself; no `invert`. Contacts
  that exist as controls of their own as well (`InfoOnlyDigital`) may be used instead; prefer the
  block when only it has the tilt.
- Sensors the user names but the inventory lacks (a motion detector "Decke") are not enabled for
  the user interface in Loxone Config, or the user lacks permission: record it, map it later.
- `lightColor` alone decides whether a room is lit (black = off); `light` is then optional.
- **Several light controllers in one room** (kitchen and living room, bedroom, bathroom with a
  mirror light): the room's `lightColor` list takes outputs of any controller, mixed into one
  colour, so the room is lit when any of them is on. Put every output there; never pick one.
  `light` and the other roles take one datapoint only. Two controllers with the same name in
  different rooms (an old copy left in another room) are worth mentioning to the user: one is
  often stale.
- `CentralJalousie`, `CentralWindow`, `CentralLightController` are group controls: not per
  opening, skip them.

## Beyond the table

- **Keep every light output**: one datapoint per output, `light.<roomId>.<output-name>`
  (ColorPickerV2 → `color` as `"color"`, Dimmer → `position` with unit `%`, Switch → `active` as
  `"boolean"`), outdoor ones as `light.aussen.<output-name>` or the equivalent. The room's
  `lightColor` refers to the primary output's datapoint instead of a duplicate. Block 8 (light
  sources) refers to the others: an extra output ("Essplatz") becomes a pendant's `lightColor`,
  an outside output a lantern's or wall light's. A room that mixes several outputs keeps them in
  its list even when one of them also drives a light source.
- **Weather**: Loxone offers several sources, often side by side: the physical
  weather station ("… (Wetterstation)": brightness, wind, temperature, rain, sunshine, wind
  warning), the Loxone Weather Service ("… (Server)": the location's weather, weather type, felt
  temperature, humidity, wind direction, pressure, forecasts) and merged values ("… (System)").
  Map them to the house-wide roles of the table: the station's brightness as `outsideBrightness`;
  for the **outside temperature ask which one the user trusts**: a station on the roof reads warm
  in the sun, the System value may include a shaded sensor (e.g. the heat pump's) and is then the
  best ambient temperature, so suggest it. Wind speed: the station's measures at the house,
  suggest it. `rain` from the station's rain sensor (it notices a shower before the service).
  `weatherType` must be the service's **number**: an installation may have a status block
  turning it into its own texts (a `TextState` "Wettertyp"), which the app cannot read; it knows
  the codes itself. Values without a role (pressure, radiation, forecasts, fine dust) stay
  unreferenced datapoints. Offer block 9 (the weather station's place) once these are mapped.
- **Audio**: every `AudioZoneV2` → `<roomId>.audio` on `playState` (0 stopped, 1 paused, 2
  playing), and per room an indicator `{ "kind": "music", "room": …, "rules": [{ "when":
  { "datapoint": …, "equals": 2 } }] }`; a room with several zones uses `any`. Paused (1) may
  get a second rule with `"kind": "music-paused"`; that kind is not shown by default, the user
  can give it an icon (menu "Globale Einstellungen …"), so say so. Any kind can be set to "Nicht
  anzeigen" there (`"hidden"` in global.json). Any other kind you invent gets a placeholder icon
  until the user picks one, so say so too. Other indicators (mailbox, washing machine, robot
  mower, vacuum, camera; SKILL.md block 10): one indicator per thing with a rule per state, see
  `format.md` *Indicators*; for one belonging to an item in a room (an appliance), ask whether it
  goes in the room's row or at the item. Status texts map with `"as": "text"` and compare with
  `equals`. A value to show in the 3D view (a pond's temperature, a heat pump's power) is an
  indicator with `value` (same section), its datapoint with Loxone's `format`. A **room's
  humidity** is not: it is the room role `humidity` (table), shown in the temperature label's
  small line beside the target temperature. As with the temperature, the room controller is the
  source: it is what the heating works with, and the controller averages or picks among the
  room's sensors as the installer set it up. A Touch's own humidity is only the fallback: for a
  room without a controller, or one whose humidity input is not wired (`"humidityInput": false`,
  or a `humidityActual` of 0 or none at all). An older structure file (before Loxone 15.1) has
  neither `humidityActual` nor the flag; then take the Touch.
- **Areas with controls of their own** (a sauna with its control's `tempActual`/`tempTarget`/
  `power`, its own light output and audio zone) can become a room of their own even if Loxone
  files their controls under another room; suggest it.
- **A sauna and a wallbox** get controls of their own in the app, found through an indicator that
  reads the block, as a room's music is through its music indicator. A `Sauna` block: an
  indicator in the sauna's room (`room`) on its states, e.g. `"kind": "sauna"` on `active` with
  rules for `drying` and `error` before it, a `value` on `tempActual` with Loxone's format; the
  room control then offers on, off with drying, the target temperature, the timer and, with an
  evaporator, humidity and mode. A `Wallbox2`: its indicator (usually at a point by the parking
  space, `value` on `actual`, a rule on `connected`, a second for unplugged) is tapped to choose
  its charging mode. Without such an indicator neither is offered; say so when the user has
  either. You write no command here either.
- **Further switches and buttons in the room control** (house.json `rooms[].actions`,
  `${CLAUDE_PLUGIN_ROOT}/skills/house-model/reference/model-format.md`, *Rooms and their values*): **only when the user asks** ("put the
  display cabinet light in the kitchen's control", "a button for the sauna"). The app controls a
  room's light, climate, presence and shading from its roles by itself; an action is for anything
  else the user wants to switch from there. It must be a `Switch` (on and off, its state shown) or
  a `Pushbutton` (a pulse): find it in the inventory, map its `active` state (`"as": "boolean"`;
  reuse a datapoint that already reads it, e.g. a light output's), and add
  `{ "name": <short, as the button says it>, "datapoint": <id> }` to that room's `actions` (at
  most 8). Any other block type the app would not offer: say so instead of adding it. You never
  write a command: what a switch or button does is fixed by its type.
- **The house panel** (house.json `controls`, `${CLAUDE_PLUGIN_ROOT}/skills/house-model/reference/model-format.md`, *Rooms and their values*): **only when
  the user asks** ("house-wide controls", "a panel for the whole house", "Haus verlassen"). Offer
  the installation's house-wide central blocks from the inventory (`CentralLightController`,
  `CentralAudioZone`, `CentralJalousie`, `CentralWindow`, `CentralGate`; usually in a room like
  "Zentral", not the per-room ones named "Alle") and the switches the user names (e.g. "Abwesend"
  for leaving the house, a `Switch` or `Pushbutton`). Map a central block's `events` state, a
  switch's `active` (`"as": "boolean"`), and add `{ "name": <short>, "datapoint": <id> }` (at most
  12, in the order the user wants them). Never the alarm system (`Alarm`, `CentralAlarm`): the
  app does not offer it (owner's decision); say so if asked.
- An interior door's contact goes on that door's `data.open`, as for an exterior one (the door is
  an opening on the interior wall, *Openings* in format.md). Values without a place in the model
  yet (a sauna's bench temperature) are kept as unreferenced datapoints, so they need no second
  search later.

## Procedure

1. Match house.json rooms with inventory rooms by name; present the table (HouseVis room ↔ Loxone
   room ↔ controls found) and ask about areas without a match or with several candidates.
2. Per room propose the datapoints of the table above; per opening the contact, motor and shade
   whose names point to it (Loxone names like "Fenster Küche West 1", "Jalousie Küche links").
   Present ambiguous cases as a short list of options instead of guessing.
3. Write datapoints.json and the `data` references; run `"$LOCALAPPDATA/Programs/HouseVis/HouseVis.exe" --house-check <folder>`, which
   checks that every reference exists.
4. If HouseVis has been connected before (the stored token is used, read-only):
   `HOUSEVIS_CONFIG=<folder> "$LOCALAPPDATA/Programs/HouseVis/HouseVis.exe" --values` prints the live value of every datapoint of
   that folder. Without `HOUSEVIS_CONFIG` it prints the app's configuration folder instead. Filter the
   output with grep; the `loxone:values=<filter>` form printed nothing in practice. Check
   plausibility (temperatures, which rooms are lit or playing, contact polarity) and report it.
