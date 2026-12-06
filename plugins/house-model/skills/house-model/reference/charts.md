# History charts (the chart library)

A chart shows values over time: room temperatures over the last week, the power of PV, grid and
battery over a day, or as bars the energy per day, month or year. A selector in its top right
corner picks the window (Tag, Woche, Monat, Jahr, 5 Jahre: the last 24 hours, 7, 30 days, 12
months, five years), a swipe moves it back and forth in time, a double tap zooms into the next
shorter window, a tap shows every series' value at that moment. The values come from the
Miniserver's own statistics. Typical requests: "mach mir eine Zeitreihe der Raumtemperaturen", "zeig
PV und Netzbezug als Kurve", "nimm die Außentemperatur dazu", "zeig mir PV-Ertrag und Netzbezug
pro Tag als Balken". In German the app calls it a **Zeitreihe** (plural Zeitreihen; "Verlauf"
before); use that word with a German-speaking user.

## Where it goes

`<model folder>/charts/<id>.json`; `<id>` is lower case, digits and hyphens (`temperaturen`,
`strom`). Format: `${CLAUDE_PLUGIN_ROOT}/skills/house-model/schema/chart.schema.json`. The app lists it in its menu **Zeitreihen …**
(English: Charts …); the user places it on a page in the device editor ("+ → Zeitreihe"). In the house assistant the file is
created whole: `apply_patch` with one `add` at path `""`. Do not place it in `devices.json`
yourself unless the user asks; tell them where to place it.

## Only what the Miniserver records

A series is an output of a control **that keeps statistics**: `loxone_controls` (or
`loxone-inventory.json`, `series`) lists them per control as "chart series", e.g.
`"actual" Leistung (V2, every 30 min)` on a Meter or `"0" Temperatur (legacy, hourly)` on a room
controller. A control without them has no history: the user turns statistics on for it in Loxone
Config (the block's "Statistik" property), and the chart shows values from then on. Say so instead
of mapping a series that will stay empty; `check_house` warns about every series whose control or
output keeps no statistics.

- **Statistics V2** (Meter, Wallbox, energy manager, EFM, spot price optimizer): `output` is the
  data point's output name, e.g. a Meter's `actual` (power). A group marked "a counter" (`total`,
  `totalNeg`) records the meter's reading, which only rises: not useful as a line, but the right
  source for bars (`"amount": "delta"`, see *Bars*).
- **Legacy statistics** (room controller, InfoOnlyAnalog and other analog blocks): `output` is the
  output's id as text: a room controller's `"0"` is its temperature, `"2"` its humidity (`"1"`, no
  name, is not useful); an InfoOnlyAnalog has only `"0"`.
- `control` is always the control's own uuid (`uuidAction`), never a subcontrol's (`…/AI1`).

## Stats4Lox as a source

When the user records with Stats4Lox on a LoxBerry and has set it up on this device (menu
**Stats4Lox …**), `loxone_controls` names per control its **Stats4Lox fields**, e.g.
`Stats4Lox fields "Default", "Mrc", "Mrd"`. A series can then take its values from there:

```json
{ "name": "Batterie", "color": "#4a9dff", "format": "%.2f kW", "source": { "kind": "stats4lox", "control": "<control uuid>", "field": "Default" } }
```

- `field` exactly as listed (`Default` is the block's main value; others such as `Mrc`, `AQ`,
  `ϑt` are its outputs as Stats4Lox names them).
- Prefer it when the Miniserver keeps no statistics of the control, or when a long history
  matters; Stats4Lox usually records every few minutes for years. Keep the Miniserver's source
  where it has the values: it works without a LoxBerry, also on a tablet not set up for Stats4Lox.
- Without the Stats4Lox fields in `loxone_controls`, Stats4Lox is not set up on this device: tell
  the user to set it up (menu **Stats4Lox …**) instead of guessing fields. `check_house` warns about a
  Stats4Lox series whose control or field it does not record.
- Each device that shows such a chart needs Stats4Lox set up once (the tablet too); without it the
  series shows no data.

## A chart

```json
{
  "title": "Temperaturen",
  "range": "7d",
  "axes": {
    "left": { "min": 18, "max": 24, "autoMin": true, "autoMax": true, "unit": "°C" },
    "right": { "unit": "°C außen" }
  },
  "series": [
    { "name": "Wohnen", "color": "#ffb454", "format": "%.1f°C", "source": { "kind": "loxone", "control": "<room controller uuid>", "output": "0" } },
    { "name": "Außen", "color": "#7fb4ff", "axis": "right", "format": "%.1f°C", "source": { "kind": "loxone", "control": "<InfoOnlyAnalog uuid>", "output": "0" } }
  ]
}
```

- **series**: up to 8, each with a `name` (legend, the values at a tap), a `color` (`#rrggbb`; pick
  colours that stay apart on a dark background) and a `format` (printf style as in
  datapoints.json: the values at a tap and the axis' unit).
- **style** `line` (default), `area` (filled down to zero) or `bar` (see *Bars*). **stack**:
  series with the same key are laid on each other in their order (positive values up, negative
  down), e.g. the PV arrays as stacked areas. A stack stays on one axis.
- **axis** `left` (default) or `right`, e.g. room temperatures left and the outdoor temperature
  right, or power left and a battery's charge in % right. The legend shows each series on the
  side of its axis. A third or fourth unit gets an outer scale, `right2` or `left2`, outside
  `right` or `left` (which must be in use too), e.g. grid power left, cost in €/h right and the
  spot price in €/kWh on `right2`: rather than two units sharing a scale, where the smaller one
  lies flat. Each scale costs width; use one only where a unit really needs its own. A filled `area` on the right axis (a battery's charge)
  lies behind the lines and reads well as a background.
- **axes**: each end is fixed (`min`, `max`) or follows the data (`autoMin`, `autoMax`, or no value
  given), rounded out to the next tick; with both, the value applies while there is no data.
  `unit` stands above the axis (default: the unit of its first series' format), `decimals` fixes
  its numbers' decimals.
- **invert** swaps a series' sign (export drawn below zero).
- **dash**: `true` draws a line dashed, e.g. a set point beside its actual value in the same
  colour (lines and areas only).
- An **area** fills down to zero, so its axis always shows zero: draw temperatures (40–55 °C hot
  water) as lines, or the scale wastes its lower half.
- **lines**: horizontal reference lines, `{ "value": 0, "color": "#6d7c96" }`, with an optional
  `label` (a set point, a threshold).
- **range**: the window it opens with (`24h`, `7d`, `30d`, `12m`, `5y`; default `24h`); **ranges**
  limits the selector (absent: all but `5y`, and `5y` too when the chart has bars).
- **frameColor**, **gridColor**, **background**: the frame's border when the page frames the
  chart, the grid lines, the plot's background (`#rrggbb`).

Keep a chart to one subject (temperatures, power, a heating circuit), so its axes mean something;
several small charts read better than one with eight series on two different scales.

## Bars

A bar stands for an **amount per period**: kWh per hour, day, week, month or year. A series with
`"style": "bar"` needs an **amount**:

- `"delta"`: what a counter went up by. The source is a counter's output: a Meter's `total`
  (import, or what a PV meter produced) or `totalNeg` (export; for a battery Meter `total` is
  discharged, `totalNeg` charged), marked "a counter" in `loxone_controls`. The Miniserver gives
  these differences itself, exactly as the Loxone app's bars. Prefer it wherever a counter exists.
- `"integral"`: a rate times the hours, for a source that only records a rate: a power in kW
  (`actual`) gives kWh, l/h gives l. Close to the counter, not exact.
- `"mean"`: the period's average, e.g. the outdoor temperature per day.

`check_house` warns about a counter drawn as anything but `delta`, and about `delta` on a V2
output that is no counter.

```json
{
  "title": "Energie",
  "range": "7d",
  "axes": { "left": { "unit": "kWh", "decimals": 0 } },
  "series": [
    { "name": "PV Dach", "color": "#ffd34d", "style": "bar", "amount": "delta", "fill": 0.55, "stack": "pv", "format": "%.1f kWh", "source": { "kind": "loxone", "control": "<PV meter uuid>", "output": "total" } },
    { "name": "PV Carport", "color": "#ffa63d", "style": "bar", "amount": "delta", "fill": 0.55, "stack": "pv", "format": "%.1f kWh", "source": { "kind": "loxone", "control": "<PV meter uuid>", "output": "total" } },
    { "name": "Bezug", "color": "#9ab0d0", "style": "bar", "amount": "delta", "fill": 0.3, "format": "%.1f kWh", "source": { "kind": "loxone", "control": "<grid meter uuid>", "output": "total" } },
    { "name": "Einspeisung", "color": "#6fd0c8", "style": "bar", "amount": "delta", "fill": 0.3, "format": "%.1f kWh", "source": { "kind": "loxone", "control": "<grid meter uuid>", "output": "totalNeg" } }
  ]
}
```

- **Stacked or side by side**: bars with the same `stack` key stand on each other (the PV arrays
  as one column); bars without a common key stand side by side in each period. A stack is all bars
  or none.
- **fill**: the filling's opacity (0 to 1); the outline is the series' `color`. Without `fill` a bar
  is an outline only. (`fill` works for areas too; their default is 0.35.)
- **Periods**: by default an hour in the 24 h window, a day in 7 and 30 days, a month in 12
  months, a year in 5 years. **bars** changes them per window, e.g. `"bars": { "30d": "week",
  "12m": "week" }`; at most 400 bars (no hours in 30 days, no days in 5 years). A chart with bars
  shows whole periods: the window ends with the current day (month, year) so far.
- A chart with bars offers **5y** by default; list `ranges` to leave it out.
- Bars and lines may share a chart (energy per day as bars, the daily mean temperature on the right
  axis as bars with `mean`, or a line), but keep the units apart by axis.
- A `format` with the amount's unit (`%.1f kWh`), not the rate's.

## Computed series

For what no meter measures, a series can add sources up and subtract others (Grafana's math
expressions): the household appliances as one area, the heat pump's meters as one, or the **rest**
of the consumption, the total minus every metered consumer, on top of a stack.

```json
{ "name": "Rest", "color": "#c0d8ff", "stack": "verbrauch", "fill": 0.35, "format": "%.2f kW", "source": {
  "kind": "sum",
  "of": [{ "kind": "stats4lox", "control": "<inverter uuid>", "field": "Cpwr" }],
  "minus": [
    { "kind": "stats4lox", "control": "<wallbox uuid>", "field": "Cp" },
    { "kind": "stats4lox", "control": "<kitchen meter uuid>", "field": "Default" }
  ]
} }
```

- `of` (added) and `minus` (subtracted) hold `loxone` or `stats4lox` sources, at most 24 together;
  no sum inside a sum, so a rest lists every consumer again (also those summed in another series).
- Sources are bridged over their own gaps before they are added, so meters recording at different
  intervals sum smoothly; a missing one counts as zero.
- Every source counts towards the limit of 32 sources per chart (each source once, however many
  sums use it). A sum is a way to stay within the 8 series too: two wallboxes as one "Wallboxen".
- Bars work as well: `delta` sums the counters' increases, `integral` the powers.
- `check_house` lists each sum's sources and checks each one.

## Look at it

Check with `house:check` (it lists every chart and its series) and look at it with
`house:render -- <model folder> --charts` (`chart-<id>.png`, simulated values draw only the
demo house's statistics; with `--live` the Miniserver's), or in the assistant with `render_charts`
after every change: does every series show values, do the axes and colours read well.
