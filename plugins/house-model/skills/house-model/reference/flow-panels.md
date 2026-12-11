# Flow diagrams (the panel library)

A flow diagram shows where energy or heat goes: a hub in the middle (the house, the hot water
tank), the sources and consumers around it, a moving link from each to the hub, faster the more
flows. A tap on it switches from the live values to totals over 24 h, 7 days, 30 days and 12
months, where the Miniserver keeps statistics of the counter. Typical requests: "mach mir ein
Energiefluss-Schaubild", "zeig Warmwasser als Diagramm", "nimm die Wallbox dazu". In German the app
calls it a **Schaubild** (plural Schaubilder); use that word with a German-speaking user.

## Where it goes

`<model folder>/panels/<id>.json`; `<id>` is lower case, digits and hyphens (`energie`,
`warmwasser`). Format: `${CLAUDE_PLUGIN_ROOT}/skills/house-model/schema/panel.schema.json`. The app lists it in its menu **Schaubilder …**
(English: Diagrams …); the user places it on a page in the device editor ("+ → Schaubild"). In the house assistant the
file is created whole: `apply_patch` with one `add` at path `""`. Do not place it in
`devices.json` yourself unless the user asks; tell them where to place it.

## Roles give the meaning

You say which Loxone value belongs to which **role**; the role gives the node its icon, colour,
sign and place. A role left out is not drawn. Links always run from a node to the hub, or to the
group a consumer belongs to (below): never between other nodes, since each link carries exactly its
node's meters.

| Domain | Hub | Roles (value slots) |
|---|---|---|
| `energy` | `house` (computed, takes no values) | `pv` (power), `grid` (power), `battery` (power, level), `car` (power, level), `heatPump` (power, active), plus up to 24 `consumers`; `rest` (computed, takes no values) |
| `heating` | `heatPump` (power, active, flowRate, supply, return) | branches `circuit` (active, pump, demand, supply, return, cooling) and `tank` (active, level, levelLow, target, circulation; `draw`, `heatingRod`, `solarThermal` under it); `backupHeater`, `boiler` beside the heat pump; `ventilation` (airFlow, fanSpeed, active) joined to it by air |

- **power** is what flows on the node's link (kW or W, as its `format` says). Its Meter's
  counters give the history totals. **Several meters** go in a list and are summed, live and in
  the history (the node then shows in the first meter's unit):
  `"power": [{ "loxone": { "control": "<Küche>", "state": "actual" }, "format": "%.2f kW" }, { … "<Herd>" … }]`.
  Only sum meters that do not count the same power twice.
- **level** / **levelLow** are shown at the node (a battery's charge as a ring, a tank's
  temperatures); they have no history. `display` `gauge` (the default for a level), `number` or
  `bar`, between `min` and `max` (defaults: 0–100 for a battery or car, 20–70 °C for a tank).
- **The house** in an energy diagram shows what it uses in all, the balance of the sources: PV +
  grid import + battery discharge − export − battery charge. **The rest** ("Sonstiges") is a node
  of its own beside the consumers: the house's use − car − heat pump − consumers, clamped at 0; it
  appears by itself as soon as one consumer is measured. Name every measured consumer, or the rest
  shows too much; consumers inside a group count only through their group. `nodes.rest` takes no
  values, only a `name`, `icon`, `at` and `via`: give it an `at` (and a `via` on its own lane) when
  the other nodes are placed, or the app puts it on the right side, where it may land on a placed
  node (`check_house` warns).

## Heating and hot water (hydraulics)

One diagram for both (`"domain": "heating"`, there is no separate hot-water diagram): the **heat
pump** on the left, two **branches** to the right, each joined to it by a **pair of pipes**, the
flow out (warm colour) and the return back (cool colour), each labelled with its temperature. Only
the branch the heat pump serves flows; the pipes move with the **flow rate** and grow with it.

- `heatPump`: `power` (its electric Meter), `flowRate` (the volume flow, l/h, l/min or m³/h as its
  `format` says), `supply` and `return` (flow and return temperature). From these the app shows the
  **heat** it gives (1.163 kWh per m³ and K) and the **COP** against its power, while water moves.
  It turns fire red while it runs (violet in standby): by `active` where a state says the
  compressor runs (map it when there is one), else by its power above 0.1 kW. Node colours are the
  roles' own; a panel cannot set them.
- `circuit` (the heating circuit, drawn as the house): `active` (served: the heat pump heats, e.g.
  "WP Status: Heizung") and `pump` (the circuit pump, "WP Status: Heizkreispumpe": map it too, it
  moves the water when the heat pump stands); `active` decides where both are mapped, and a circuit
  known only by its pump does not flow while the tank is charged (one pump, a switching valve); `demand`, the climate controller's state `controls`,
  shown on the circuit as "5 von 14 heizen" with a ring (the circuit and the rooms are one node,
  decided by the owner; **never one node per room**); its own `supply`/`return` only where a mixer
  makes them differ from the heat pump's; `cooling` (below).
- `tank` (the hot-water tank): `active` (served: the heat pump charges hot water, e.g. "WP Status:
  Warmwasser"), `level` (its temperature, top) and `levelLow` (bottom), `target` (its target), all
  shown as numbers; `circulation`: while it runs a segment circles the tank's badge (no node of its
  own, decided by the owner): its state (a status digital, a daytimer's output; `activeWhen` for a
  text), or its Meter with a W/kW `format` (it then runs above 2 W). Under it: `draw` (draw-off),
  `heatingRod` (an electric rod in the tank), `solarThermal`.
- `backupHeater` (the heat pump's electric backup, "WP Status: Zusatzheizung" as `active` or its
  Meter) and `boiler` beside the heat pump.
- `ventilation` (the central ventilation): `airFlow` (its air volume, m³/h or as its `format`
  says) is the number at the node and the air link's width; `fanSpeed` (Hz, % or rpm by its
  `format`) shows as "Lüfter 30 Hz" and turns the fan icon; `active` only for a state that says the
  fan runs. Units differ widely, so **find out which values follow the level before mapping**, do not
  assume:
  - Ask the user to switch through the levels and read the values at each, best on the unit's own
    display: values over Modbus or a heat pump interface are often polled only every few minutes,
    and units ramp between levels over time, so a reading right after a switch proves nothing.
  - Of a supply and an exhaust fan only one may follow the level (on the owner's unit the exhaust
    fan: 25, 30, 36 Hz for levels 1 to 3, the supply fan's reading stood near 50 Hz). Map the one
    that changes.
  - An air flow may be a target rather than a measurement; that is fine for the number and the
    width, but then let the fan speed decide whether it runs (it does when one is mapped).
  - A status that sounds right may mean something else: the owner's "WP Status: Lüftung" was off
    while the fan turned (a mode), and as `active` it stopped the ventilation in the diagram. Leave
    `active` out unless its value is shown to follow the fan.
  - Set `scale.airMax` to the highest level's air flow and `fanSpeed`'s `max` to the highest level's
    speed (the owner's: 250 m³/h, 36 Hz), so each level shows its own width and turning speed.
  It shows no level (rarely reported) and no heat recovery. Its default place is bottom left, where
  `backupHeater` also sits: with both, give one an `at`.
- States are on above 0 (an InfoOnlyDigital's `active`); for text use `"activeWhen": "…"`. Prefer
  decoded status digitals over a status text.

**Cooling** shows in the same diagram: the circuit's `cooling` state decides where the house has
one; without it the app cools while more rooms ask for cold than for heat. Pipes and circuit turn
blue, the rooms count those asking for cold.

`scale.flowMax` sets the flow rate at the pipes' full width (default 1500, in the flow rate's unit),
`scale.airMax` the air flow at the air link's (default 300, in the air flow's unit; linear: set it
to the highest level's air flow, so each level shows its own width).

```json
{ "title": "Heizung und Warmwasser", "kind": "flow", "domain": "heating",
  "nodes": {
    "heatPump": { "power": { "loxone": { "control": "<WP Meter>", "state": "actual" }, "format": "%.2f kW" },
                  "flowRate": { "loxone": { "control": "<WP Volumenstrom>", "state": "value" }, "format": "%.0f l/h" },
                  "supply": { "loxone": { "control": "<WP Vorlauf>", "state": "value" }, "format": "%.1f°" },
                  "return": { "loxone": { "control": "<WP Rücklauf>", "state": "value" }, "format": "%.1f°" } },
    "circuit": { "active": { "loxone": { "control": "<WP Status: Heizung>", "state": "active" } },
                 "pump": { "loxone": { "control": "<WP Status: Heizkreispumpe>", "state": "active" } },
                 "demand": { "loxone": { "control": "<Climate controller>", "state": "controls" } } },
    "tank": { "active": { "loxone": { "control": "<WP Status: Warmwasser>", "state": "active" } },
              "level": { "loxone": { "control": "<Warmwasser IST>", "state": "value" }, "format": "%.1f°" },
              "target": { "loxone": { "control": "<Warmwasser SOLL>", "state": "value" }, "format": "%.1f°" },
              "circulation": { "loxone": { "control": "<Zirkulation Meter>", "state": "actual" }, "format": "%.0f W" } } } }
```

## Consumers and groups (energy)

`consumers` lists up to 24 more measured consumers, each with an `id`, a `name`, its `power` (one
meter or a list) and optionally an `icon`, or `like: "car"` / `"heatPump"` for that role's icon and
colour (a second wallbox).

**Groups** form a tree: a consumer with `"group": "<id>"` hangs under that consumer instead of the
house, and its link runs there. A group either has a meter of its own (it shows that, plus a line
"Sonstiges" for what its members leave over: a kitchen circuit with the stove and the oven measured
below it), or none (it shows its members' sum: "Wäsche" over the washing machine and the dryer).
Groups may nest; a group never contains itself. Ask the user how they would group their consumers
before inventing groups.

The **car** and the **heat pump** may join a group too (`"group"` on `nodes.car` / `nodes.heatPump`,
naming a consumer): two wallboxes under "Laden", the car role being one of them, without giving up
what only the role has (the car's charge `level`, the heat pump's running colour). Other roles
cannot: a group sums what its members use, so a source (PV, grid, battery) never joins one.

```json
"nodes": { "car": { "name": "Wallbox rechts", "group": "laden", "power": { … }, "level": { … } } },
"consumers": [
  { "id": "laden", "name": "Laden", "icon": "car" },
  { "id": "wallbox-links", "name": "Wallbox links", "like": "car", "group": "laden", "power": { … } }
]
```

```json
"consumers": [
  { "id": "kueche", "name": "Küche", "power": { "loxone": { "control": "<Küche>", "state": "actual" } } },
  { "id": "herd", "name": "Herd", "group": "kueche", "power": { … } },
  { "id": "waesche", "name": "Wäsche" },
  { "id": "waschmaschine", "name": "Waschmaschine", "group": "waesche", "power": { … } },
  { "id": "wallbox-2", "name": "Wallbox rechts", "like": "car", "power": { … } }
]
```

## Placing nodes

Every node sits at its role's place unless the file gives `at: { "x": …, "y": … }` (stage units,
origin top left), on a role's node or a consumer. Use it when the user wants a particular
arrangement (two staggered columns, the wallboxes next to each other, a group's members around it)
or when one side gets crowded; the app keeps spreading the nodes without `at` along their sides. A
smaller stage makes badges and text larger, so placing nodes in two columns lets a stage stay
small. Keep about 60 units between nodes in a column and 90 in a row, and room for the text below
each badge (about 20 units). `house:check` prints every node's position and warns about badges or
their text running into each other, a node off the stage, and links crossing; fix what it names.

## The stage: ask for the orientation

A diagram is laid out on a grid of its own, `stage` (default 300 × 200, landscape). Before writing
one, **ask the user where it will go and how it is oriented**: across a landscape page, in a tall
column beside a view, on an upright tablet or phone, or a square corner. Then set the stage's shape
to match the area: landscape 300 × 200, upright 200 × 300, square 240 × 240 (or the area's own
proportions, e.g. 37 % × 60 % of a 16:10 page is about square). The hub sits in the middle, each
side's nodes spread along it; node positions and corners scale with the stage.

Badges and text keep their size in stage units, so a larger stage makes them smaller in the
drawing. The app enlarges the stage on its own (keeping its shape) when a side has more nodes it
places itself (without `at`) than fit: about 60 units between nodes in a column, 90 in a row. `house:check` prints the stage used
("enlarged from …"); corners are in those units.

```json
"stage": { "width": 200, "height": 300 }
```

`scale` makes every badge and its text larger or smaller at once (0.5 to 2, default 1), when the
user finds the icons too small or the diagram crowded: `"stage": { "width": 300, "height": 200,
"scale": 1.2 }`. The room the nodes need grows with it (the stage enlarges sooner, `house:check`'s
warnings follow); line widths stay.

## Look at it

After creating a diagram and after every change to it, **look at it**:
`"$LOCALAPPDATA/Programs/HouseVis/HouseVis.exe" --house-check --render <model folder> --diagrams` writes `diagram-<id>.png` per diagram, alone
and framed as on a page, with simulated values (`--live`: the Miniserver's). The numbers (`house:check`) say where things
sit; the picture says whether it reads well: text crowding a badge, a lonely corner of empty space,
lines that look tangled even without crossing. Fix and look again; show the user the picture.

## Fit the stage

Once the layout stands, **always fit the stage to the drawing**, so the panel has no empty space
around it, only a small margin to the edges (4 units; 12 at the top, where the panel's title sits
over the stage), and fills the area it is placed in:
`house:check` prints "room to spare" per side beyond that margin (negative where the drawing comes
closer or runs over the edge, so the fit grows the stage there) with the stage that holds the
drawing and the shift for every `at` and corner, and prints nothing once it fits. Apply it every
time and tell the user you did; while the user is still arranging, fit it again after each change. Nodes without `at` take their place from the stage's
size and would move: give every node `at` where it sits now (the hint lists them, the hub
included), then shrink the stage and move every `at` and `via` point by the shift, and check again.
Fitting changes the stage's shape, so the area on the page should take that shape too: say which
proportions it has now (e.g. 268 × 182, about 3:2).

## Links and their corners

The app routes every link to its hub or group at right angles with rounded corners: straight where
the node lines up with it, otherwise along a lane of its own beside it. That is usually right; set corners only when asked, or when the check names a
problem. `via` on a node (or a consumer) lists its link's corners in order from the node, in stage
units: the stage `house:check` prints, origin top left, the hub in its middle (150, 100 on the
default stage). Keep every stretch horizontal or
vertical: give each corner the x of the stretch before it or the y, and end where a straight line
into the hub is horizontal or vertical (within the hub's badge, radius 14.5).

`house:check` (the assistant: `check_house`) prints each diagram's geometry, where every node sits
and the points its link runs through, and warns about links crossing or lying on top of each other, a link through another
node's badge, a corner off the stage and a slanted stretch. Read it after each change and fix
what it names.

```json
"car": { "power": { … }, "via": [{ "x": 200, "y": 40 }, { "x": 200, "y": 96 }, { "x": 150, "y": 96 }] }
```

## Line width

A link's width grows with its power up to full width at `scale.max` kW (default 10). Set it to
what the house's largest flow normally reaches (the PV plant's peak, the wallbox's 11 kW; a few kW
for hot water), and `"auto": true` if a larger flow should raise it (until the app restarts):

```json
"scale": { "max": 11, "auto": true }
```

## Signs

Each role expects Loxone's own sign, so a Loxone Meter maps **without** `invert`. Loxone fixes it
for its Meter block whatever the house: positive is energy delivered **to the house**, negative
energy leaving it; `total` counts the positive direction, `totalNeg` the negative one.

| Role | Positive means | A Loxone Meter |
|---|---|---|
| `pv`, heat sources | producing (towards the hub) | `actual` > 0 produces, `total` produced |
| `grid` | import from the grid | bidirectional: `actual` > 0 imports, `total` import, `totalNeg` export |
| `battery` | **discharging** (towards the house) | storage (it has a `storage` state): `actual` > 0 discharges, `total` discharged, `totalNeg` charged |
| `car`, `heatPump`, `consumers`, `draw` | consuming (away from the hub) | `actual` > 0 consumes, `total` consumed |

Never invert a Loxone battery Meter: charging is negative there by design (an earlier version of
this skill had it the other way round, and the owner's diagram showed charging while the battery
discharged). `invert: true` is only for a value that is not a Loxone Meter's (an InfoOnlyAnalog from
an inverter, a Modbus register) and counts the other way. Check at a moment the direction is
known: PV producing at noon, the grid exporting then; the battery discharging on an evening
without sun (`actual` > 0).

## History

A value's history comes from its control's Statistics V2 counters: `loxone_controls` lists them
as "statistics of total, totalNeg" on the control. Without them the node shows no value in a
history range (its icon stays). `counters` names other outputs where they are not `total` /
`totalNeg`. `ranges` limits the ranges offered in the diagram's full-screen view (a tap on it opens that;
on the page it stays live).

## Mapping from Loxone

- **Meter** (`actual` for power; `details.type` `bidirectional` for grid and battery): the usual
  source. Copy `actualFormat` into `format`.
- **Wallbox2** (`actual`) for the car; a car's charge level where the house has one.
- **EnergyManager2** / a battery's Meter (storage type: its states include `storage`): the
  battery's power as Loxone signs it (discharging positive, no `invert`); its `storage` state (or
  `storageLevel`, or an InfoOnlyAnalog) for its charge.
- **EFM** (Energy Flow Monitor, newer Loxone Config): it already names the house's nodes and
  their meters; take the roles and their Meters from it, and ask about anything that does not fit.
- Heat meters (a Meter in kW) for the hot water's sources and its draw; tank temperatures from
  InfoOnlyAnalog.

## Example

```json
{
  "title": "Energie",
  "kind": "flow",
  "domain": "energy",
  "nodes": {
    "pv": { "power": { "loxone": { "control": "<PV Meter>", "state": "actual" }, "format": "%.2f kW" } },
    "grid": { "power": { "loxone": { "control": "<grid Meter, bidirectional>", "state": "actual" }, "format": "%.2f kW" } },
    "battery": {
      "power": { "loxone": { "control": "<battery Meter>", "state": "actual" }, "format": "%.2f kW" },
      "level": { "loxone": { "control": "<battery>", "state": "value" }, "format": "%.0f%%" }
    },
    "car": { "name": "Wallbox", "power": { "loxone": { "control": "<Wallbox2>", "state": "actual" }, "format": "%.1f kW" } }
  },
  "consumers": [{ "id": "sauna", "name": "Sauna", "power": { "loxone": { "control": "<Meter>", "state": "actual" }, "format": "%.1f kW" } }]
}
```

The demo house has one of each domain in `example/panels/`.
