# 3 – Using the app

[← Overview](README.md) · [Deutsch](../de/3-app-benutzen.md)

## Where things are

![Menu](../images/en/menu.jpg)

- **Page bar** (top): one button per page. A page shows one or more views, or the Loxone
  interface.
- **Switches** (top, in the picture): show or hide parts of the house while you look, e.g. the
  roof or everything outside.
- **Badge** (top left): only when the values do not come live from the Miniserver (connecting or
  disconnected, simulated data, a demo).
- **Menu ☰** (top left):

| Menu item | What for |
|---|---|
| Connect to Miniserver | sign in, change the Miniserver |
| Loxone UI sign-in … | how the Loxone page signs in. Best sign in once directly on the Loxone page (**Go to the Loxone page** takes you there and, in the desktop app, adds one if the device has none): HouseVis keeps only a token, your password stays private, and the page stays signed in – without the Miniserver's login mail. HouseVis renews the token itself; only if the app is not used for a long time can it expire. Optionally, user and password can be stored in HouseVis too (encrypted; a small extra risk). Only with an encrypted connection |
| Cameras … | add and set up cameras (Reolink, Loxone Intercom, others), store a camera's user and password, look at a test picture ([Cameras](#cameras)); on the tablet only the sign-in |
| Stats4Lox … | set up Stats4Lox on the LoxBerry as a second source of charts ([Values from Stats4Lox](#values-from-stats4lox)); once on each device |
| House assistant (AI) … | change the model with Claude ([chapter 2](2-house-model.md)) and more: create playbacks, check the mapping to Loxone |
| Edit views … | from where you look, which rooms are open, what is left out |
| Diagrams … | your diagrams (energy flow, hot water) with a preview and the pages they are on; rename, delete, change with the assistant ([Diagrams](#diagrams)) |
| Charts … | your charts (values over time) with a preview and the pages they are on; rename, delete, change with the assistant ([Charts](#charts)) |
| Edit devices / pages … | which pages a PC, tablet or phone shows; per device also simple lighting and a reduced frame rate for slower devices; export for the tablet |
| Global settings … | two pages, chosen on the left. **Options**: the app's language (otherwise the device's); size of the Loxone page (smaller fits more in, e.g. for the Loxone app's Ambient mode; default 90 %); the house's **font** ([Fonts](#fonts)). **Symbols**: icons for heating, music, … from three sets: **Fluent Emoji** (colour), **Fluent Emoji (High Contrast)** (the same in one colour) and **Lucide** (plain lines); suggestions first, otherwise by group or with the search, e.g. "speaker" or "washing machine". One-colour icons take a **color** (default, one from the palette or "Custom …"; pick the color, then the icon). A state can also be hidden altogether ("Do not show", e.g. paused music) |
| Configuration folder … | which house model the app shows |
| Load configuration … | tablet only: load an exported file ([chapter 1](1-install.md)) |
| Remove configuration … | tablet only: take the loaded configuration off the device, back to the start screen; the sign-in stays |
| Settings … | tablet only: the app's language and the size of the Loxone page for this device, apart from the global settings |
| Device: … | test how another device's pages look; the devices are in its submenu |
| Playbacks … | what the app shows by itself. **Demo house**: the house itself with its values, to look around in (“End the demo” in the menu brings back yours); every weather type in turn (weather demo; a click on the house shows the next); a whole day in two minutes, the pages turning by themselves (showcase, for a screen left running); and short clips (lights in the evening, …). **Your house**: your own playbacks, made for you by the house assistant, e.g. “Make a playback like ‘A day in two minutes’ for my house”, with made-up values or the current ones. Esc or a click ends a playback; “Continuous loop” keeps it running. |
| **Forum: help and feedback (German)** | opens [forum.housevis.de](https://forum.housevis.de) in the browser: questions, bug reports, ideas (desktop app only) |

## Views: what you see

A **view** is a camera position plus a choice of what is open. **Active rooms** are cut open:
you see inside, with temperature, light colour and indicators. All other rooms are closed walls.

![View editor](../images/en/view-editor.jpg)

Menu → **Edit views …**. On the left are the views, the camera and the settings; what you choose
there shows in the column next to it. Then:

- **Active rooms** – tick the rooms you want to see into. None ticked: the closed house from
  outside.
- **Camera** – drag in the picture to turn, wheel to zoom, right mouse button to move.
- **Shown elements** – show only some storeys; untick **Show** for groups such as the roof or the
  garden; give a group a **Switch** on the page. Click a wall in the picture to make it
  transparent or hide it. The **roof** is open by itself over the active rooms where it is their
  ceiling (rooms under a low roof, knee wall); a click on the roof makes it transparent, hidden
  or fully solid.
- **Status displays** – how the view shows the state of the house, saved with the view. Under
  **Temperature**: the **climate panel** with numbers (temperature, target, humidity, heating and
  cooling, plus the weather station's weather), a **bar** or a **thermometer** (fill level and
  colour from blue around 15 °C to red from 26 °C, a white tick at the target; beside it a droplet
  filled to the humidity: amber below 40 %, light blue up to 60 %, violet above) or **tint the
  floor** (each room in the colour of its temperature; for views from above, the light then shows
  on the walls only). Tapping the bar, thermometer or floor opens the climate panel, tapping again
  closes it; where the room has a control (see *Controlling*), it opens that instead. Each can also be turned off: **climate icons** (mode, heating, cooling) and **status
  icons** (music, open windows and other indicators). Under **Open windows and doors** their
  colour, strength and whether they pulse; under **Presence** how strongly the floor of a room
  with someone in it pulses (off at the far left). Drag climate panels and icons in the picture to
  their place (also an icon at a place of its own, like the mailbox at the front door; for this
  view only). Shift while dragging lifts or lowers it; a double-click puts it back.
- **Appearance** – how opaque glass is, how strong the outlines are, and the **room names**. A
  name can be dragged onto another wall of the room or onto its floor, which suits a view looking
  down on a storey; such views put names on the floor by themselves where no wall shows them well.
  **Text …** changes how they are written ([Fonts](#fonts)).
- **Views** – **+** creates a new view (every room open, from the southwest); the copy icon next
  to a view starts a new one from it, the trash can deletes it. On a new view's first **Save**
  (Ctrl+S) HouseVis asks whether every device should get a page with it. Ctrl+Z undoes.

### Controlling

**A tap on a window** with shading or a motor of its own (a roof window, a garage door) shows its
control as icons (their names show when pointing at them): open, close, ajar and stop for the
window itself, a gate asks once more before it opens or closes; the window lights up meanwhile, so
you see that you hit the right one. For the shading down and up (the chevrons), stop (the square),
shade (the sun) and **A** for Loxone's automatic shading by the sun: the A is lit while it is on,
and any command by hand switches it off. At the top it says how far the shading is closed and
whether it is moving. A command shows a spinner in its button until the Miniserver
has carried it out. A tap beside it (which does nothing else), **✕** or Esc closes the control; after half a minute without a touch it closes by
itself.

![Controlling a window's shading](../images/en/shade-control.jpg)

**A tap on a room** (its floor or one of its walls) shows its control, the room outlined meanwhile: the **light** with
its moods and **Off**, the **climate** with actual and target temperature, **−** and **+** (0.5°
each) and **Comfort** (for two hours), **presence** with **Leave room** (which switches the light off too), the **music** (play or pause, next track, quieter, louder), the **windows** together
where Loxone has a central block for the room's windows, and the **shading** of all the room's
windows together. Under **More** are switches and buttons you want for the room
(e.g. a display cabinet light): tell the house assistant what to add; it finds the block in
Loxone and enters it.

![Controlling a room](../images/en/room-control.jpg)

A **sauna** appears in its room's control once one of the room's indicators shows it: **Switch
on**, **Switch off (dry)** (starts its drying phase; while drying or airing the button says **Off
now**), the target temperature with **−** and **+** (1° each) and the **timer**; with an evaporator
also the humidity (5 % each) and the program. A tap on a **wallbox**'s indicator chooses its
charging mode: the modes named in Loxone and **Manual**. The house assistant adds the indicators
for them.

![Controlling a sauna](../images/en/sauna-control.jpg)

![Choosing a wallbox's charging mode](../images/en/wallbox-control.jpg)

**A tap on the house itself** (a roof, a slab's edge, an outbuilding; not on a room, a window or
the garden) opens the controls for the whole house: e.g. the **light** (how many rooms are lit,
**All off**), the **music** in every zone, the central **shading** and switches such as **Haus
verlassen**. The house assistant sets up what is there on request, from the central blocks of your
Loxone configuration; "Haus verlassen" switches your own Loxone switch for it (e.g. "Abwesend").
The alarm system stays in the Loxone app.

![Controlling the whole house](../images/en/house-control.jpg)

A button on a tile opens the same controls, e.g. on a tablet mounted in that room
([tiles](#tiles)).

Only what is in the Loxone mapping can be controlled, and only if HouseVis's Miniserver user has
the right to; otherwise the control says that the Miniserver refuses. In the device editor
**Allow house control** (at the top of the settings) switches it off for a device (e.g. a display in the hall that should only
show). In the demonstrations every command goes to the demo house, never to your Miniserver.

## Pages and devices

![Device editor](../images/en/device-editor.jpg)

Menu → **Edit devices / pages …**: every device (PC, tablet, phone) has its pages. The **+** beside
**Pages** adds a **HouseVis page** (views, clock, date and tiles, placed in the preview,
which shows the views themselves) or a **Loxone UI** page with the Loxone interface. Per page: the
**Title**, with its icon in the page bar in front of it (a click chooses it from the same sets as
the indicators, one-colour ones with a color, or "Show no icon"), **Show the current
weather** and **Link charts**. The **+** beside **Panels** adds what lies on the page: a **View** (beside it the views
not on the page yet), **Clock**, **Date** (the time and the long date with weekday and month as the
device's system settings format them, e.g. 12 or 24 hours), **Tile** and **Camera**
([Cameras](#cameras)). Only the chosen
panel is open and marked in the preview; a click on its name opens or closes it. The list is also
the order from front to back: what is higher lies in front and covers everything below it; the
arrows at the top right of each panel move it one layer forward or back, the trash can removes it.

![Adding to the page](../images/en/device-add-menu.jpg)

**Copying panels:** **Ctrl+click** in the preview or the list selects several panels,
**Ctrl+A** all of them (Ctrl+click takes single ones out again); they can be
moved, copied and deleted together. With the usual keys or a right click:

- **Copy**, **Cut**, **Paste** (Ctrl+C, X, V): to another page, another device or a second open HouseVis
  with the same house. What the page already has is replaced, with all its settings: the same view,
  camera, chart or diagram, clock and date, and of tiles and weather forecasts the one with the same
  **name**. Everything else is added.
- **Paste, keep position** (Ctrl+Shift+V): a replaced panel stays where it lies on the page and keeps
  its size, e.g. on a device with another aspect ratio.
- **Duplicate** (Ctrl+D): a second tile or weather forecast, slightly offset.
- **Apply to**: straight onto the page of the same title on one or all other devices. If something
  is missing there, HouseVis asks whether to add it.

Tiles and weather forecasts are first called "Tile 1", "Tile 2" and so on; change that under
**Name**. The name appears only in the editor. Give the same tile the same name on every device: a
renamed tile is a new one for the other devices. If two tiles share only such an automatic name and show
different things, HouseVis asks before replacing one with the other.

With two HouseVis open: save in one before you go on changing things in the other. With unsaved
changes in both, only those of one are kept.

Per view on the page:
**With frame and title**, **Hide climate panels and status icons** (the house alone, e.g. for a small
second view) and **Size of climate panels and status icons** (30 to 150 %; double-click the slider for
100 %).

Per device (the **+** beside **Devices** adds one, with a page showing the house and a Loxone
page; the icons in its line duplicate or delete it):
**Name**, **Platform** and **Aspect ratio**. **Separate orientations** gives the device pages of
their own for landscape and portrait (otherwise the same in both); two small icons beside
**Pages** then choose which list you edit, and beside **Preview** you see the page in either
shape. Under **Settings**: **Allow sleep mode** (off for wall tablets), **Automatic presence
detection** (dark while nobody is in the room; the screen then stays on anyway), **Loxone page on
doorbell** (on from the start; when a Loxone Intercom rings, the device shows its Loxone page with the door dialog,
wakes a dimmed screen, and goes back to the page before once the ring ends, after a minute),
**Simple lighting** and **Reduced frame rate** (both for weaker devices), and **Default font …** ([Fonts](#fonts)). Right-click a device to make it
the **default** (the device the PC shows without a choice of its own) or to copy all its pages to
another device; right-click a page to copy it. Where the target keeps landscape and portrait
pages apart, you choose where: **Landscape**, **Portrait** or both; that also turns a landscape
page into a portrait page, on another device or under **This device** on the same one. Where the
target already has a page of the same name, it is replaced after asking; the question names the
format.

![Right-click on a device](../images/en/device-menu.jpg)
 **Export device …** writes the file
for the Android tablet ([chapter 1](1-install.md#android-tablet)); with unsaved changes it asks
whether to save them first. Each device remembers the file it was last exported to: **Export all
devices** writes all those devices there again without asking. An export never overwrites another
device's file: a tablet loading it would show the wrong device.

### Fonts

![The dialog for the text of the room names](../images/en/text-style.jpg)

**Text …** changes how a text is written: its **font** (Neutral, Rounded, Narrow, With serifs,
Technical or the system font), **weight**, **italic** and **color**. HouseVis brings the fonts along, so
they look the same on every device. The button is

- in the view editor under **Appearance** for the **room names**, per view and with their **size** too
  (50 to 200 %). By itself their colour is light in dark rooms and dark in lit ones; a fixed colour may
  be hard to read in one of the two.
- in the device editor for **clock**, **date**, **tile** and **weather forecast**. Their size follows
  from their area: drag it larger for larger text. A tile has two: **Text of the values …** and **Text
  of the names …**; the names follow the values until you change them, only their color is always their own.

**Global settings → Font** is for everything without a font of its own, and for temperatures,
indicators, diagrams and charts. A device can differ: in the device editor under **Settings → Default
font …**. So a text's own font counts, else the device's, else the global one. The first entry of the
list ("Default font", for a device "As global") takes a font of its own back, **Reset** everything.

### Tiles

![A tile in the device editor](../images/en/data-panel.jpg)

A **tile** shows any values from Loxone on a page, e.g. the power of the PV system, the power drawn
from the grid or the battery's charge: each with an icon, a name and the number in the format
Loxone gives for it (e.g. “%.2f kW”). It can also hold switches and buttons that open a room's
controls. **+** → **Tile** adds one (in front of everything); it is placed and sized like the clock, and a
page can hold several. Per tile: **Arrangement** (side by side or one below the
other; every entry gets the same space, the text as large as fits) and the **Background**: its color and
its **Opacity** (0 %: no background and no border; double-click the slider: the default).

The **+** next to **Entries** adds an entry and asks what it should be. **Data point …** opens the
list of every value of the connected Miniserver, filtered by **Room** and **Category** and searchable by name, each with its current value:

![Choose a data point](../images/en/value-picker.jpg)

A click takes the value with the block's name, its format and a fitting icon. If a block you
have just added in Loxone Config is missing, **Reload from the Miniserver** fetches the list again. Everything can be
changed afterwards: the **icon** (or “Show no icon”), the **name** (empty: icon and value alone) and
the **format** (`%.1f` one decimal, `%d` none, `%%` a percent sign, the unit after it; **From
Loxone** fetches it again). The list needs a connection to the Miniserver; it shows only what the
signed-in user may see in Loxone.

**Show** decides when a value appears: **Always**, or only while the value itself is **=**, **≠**,
**>** or **<** what you enter (a text such as “Ok”, case does not matter, or a number). A value that
has not arrived yet does not show. A tile with no entry showing disappears entirely, so a warning
appears only when needed: e.g. a Loxone **Status** block that writes “Ok”, “Notstrom” or
“Stromsparen”, in a tile at the top of the page with a red background and **Show** “Only if value
≠ Ok”. In the editor's preview, entries hidden right now are faded.

The same **+** also adds something to tap:

- **Switch or push button …** takes a **Switch** block (shows **On** or **Off**, a tap turns it over)
  or a **Push button** (triggers once) from Loxone. **Ask first** puts a question before it;
  recommended for anything that must not happen by accident, e.g. a gate.
- **Controls of a room** opens that room's controls, as a tap on the room in the picture does.
  Without a name of its own the button shows the room's name.
- **Controls of the house** opens the controls for the whole house.

![Controls on a tile](../images/en/panel-controls.jpg)

Faded controls cannot be used right now: without a connection to the Miniserver, or because **Allow
house control** is off for the device. Blocks protected by the visualization password are not offered.

**Forecast** (also in the **+**) adds a value from the Miniserver's forecasts instead: per spot price optimizer the
**cheapest hour** still to come, its **price** and the **next planned hour**; per PV production
forecast the **PV of the next hour** and of the **rest of today**; from the weather the
**temperature in a few hours**, the **rain in the next hours** and when the **rain starts**. A time
counts as the hours until it for **Show**: "Rain from" with "Only if value < 2" appears only when
rain is due within two hours.

### Weather forecast

![A weather forecast in the device editor](../images/en/weather-forecast.jpg)

A **weather forecast** shows the coming hours or days of the Loxone weather service on a page:
per hour or day an icon for the weather, the temperature (for a day its highest and lowest) and the
rain in mm. **+** → **Weather forecast** adds one at the top of the page; **Shows** chooses
**Hours** (up to 24, from the current one) or **Days** (up to 4, from today), **Count** how many,
**Arrangement** side by side or one below the other, and the background as with a tile. It
needs the Loxone weather service on the Miniserver; without a forecast the panel stays invisible.

**A tap** on the weather forecast shows it full screen: at the top the current hour with feels like,
precipitation, humidity, pressure, dew point, solar radiation and wind, beside it **notices** such
as “Frost from 11:00 PM, down to -3.4°” or “Rain from Wed 3:00 PM” (rain, snow, thunderstorm,
frost, strong wind, heat). Below, the whole forecast over time (temperature, feels like dashed,
precipitation as an area, the nights darker): **a tap** on it shows that hour at the top. At the
bottom a box per day; a tap shows that day alone, a second one all of them again. In the device
editor the **PV forecast** (the expected yield per day) and the **spot price** (its planned hours
shaded green) can be ticked for it; if Loxone has several, you choose which one below.

![The weather forecast on the full screen](../images/en/weather-fullscreen.jpg)

### Diagrams

![Energy and heating](../images/en/diagram-live.jpg)

A **diagram** shows where the energy goes: the house in the middle with PV, grid, battery, wallbox
and heat pump around it. Or heating and hot water: the heat pump with the heating circuit and the
hot water tank, each joined by flow and return pipes with their temperatures; only what the heat
pump serves flows, and it shows its flow rate, heat output and COP. The rooms appear as one
summary ("5 of 14 heating"). The dots on the lines move the way it flows, faster the more flows;
what stands still does not move.
The house shows what it uses in all (worked out from PV, grid and battery); **Other** beside it
what is left of that once the measured consumers are taken off. On a page a diagram always shows
the live values; **a tap** on it shows it full screen, over the whole window. There the buttons at the top
choose, instead of **Live**, what flowed in the last **24 hours**, **7 days**, **30 days** and **12
months**, from the Miniserver's statistics (meter blocks with statistics); **✕**, Esc or a tap
beside it goes back to the page.

![The last 24 hours](../images/en/diagram-history.jpg)

The **house assistant** makes diagrams (desktop app), e.g. “Make me an energy flow diagram”: it
finds the meters in Loxone and asks when a direction is unclear. It goes on a page in the device
editor with **+** → **Diagram**, moved and sized like a tile; dragged by its handles it keeps
its shape (not with **Shift** held). As with a tile **Background** and **Opacity**, and on
its own **With title**. **Diagrams …** in the menu shows
them all with a preview; **New diagram …** there opens the assistant for another one:

![Diagrams](../images/en/diagrams.jpg)

A tap on a preview shows the diagram full screen as from a page, with the same buttons for the ranges;
**✕** (or Esc) goes back to the list:

![A diagram on the full screen](../images/en/diagram-enlarged.jpg)

### Charts

![Power and temperatures](../images/en/chart.jpg)

A **chart** shows values over time: the room temperatures of the last week, the power of PV, grid
and battery over the day. Each value is a line in its colour, an area or a **bar** per hour, day,
week, month or year (e.g. kWh per day); areas and bars also stacked on each other (e.g. two PV
arrays), other bars stand side by side. Values in another unit stand on a second scale on the
right, a third and fourth unit on a further scale outside it. A value can also be **coloured by
its height**, e.g. the electricity price from dark blue (cheap) through green and yellow to red
(expensive), or the outside temperature from violet to red; the assistant sets that up with your
thresholds on request. The values come from the **Miniserver's statistics**: only what it records can be shown (in Loxone Config the
block's "Statistics" property).

- **Hour**, **Day**, **Week**, **Month** in the top right choose the unit of the time axis and with
  it the period: hours over 2 days, days over 2 weeks, weeks over 2 months, months over 2 years, so
  the current day (month …) always stands beside the one before. A chart with bars offers **Year**
  as well: years over 10 years.
- **Swiping** moves the period into the past and back; **Now** returns to the current values.
- A chart up to now **updates itself**: hours every 5 minutes, days every 15 minutes, weeks,
  months and years every hour. A page that is not shown waits until it shows again.
- **A tap** shows the values at that moment; a second tap on the same spot hides them.
- **A double tap** zooms into the next shorter period around that spot (weeks out of months, days
  out of weeks, hours out of days).
- **The mouse wheel** and **two fingers** (apart, together) show less or more time in the same
  unit, around the spot under the mouse pointer or between the fingers (hours e.g. over 6 hours up
  to 7 days); a button in the top right brings back the unit's own period.
- **The zoom icon** in the top right shows the chart full screen, over the whole window, in the same
  period; everything there works as on the page. Linked charts on the page stay put meanwhile and
  take the full screen's period when it closes (**✕** or Esc).

A chart can also **look ahead** with what the Miniserver forecasts: the **spot price** of a
Spot Price Optimizer block (today's, tomorrow's from about 1 pm, and the hours it plans to switch
on), the **PV production** of a PV Production Forecast block, and the **weather** of the Loxone
weather service (temperature, rain, wind, sun, about three and a half days). Its period then
reaches past now, a line marks **now**: recorded values left of it, expected ones right. The house
assistant makes such charts ("zeig mir den Strompreis bis morgen"); nothing goes to the internet,
the Miniserver has it all already.

![The values at a moment](../images/en/chart-crosshair.jpg)

A chart with **bars** shows whole periods: the last bar is today (the current hour, the current
month) so far, and a swipe stops at whole days (months, years). A tap marks the day and shows its
amounts. HouseVis works out a bar's amount from a counter (e.g. an energy meter's reading: exactly
as in the Loxone app) or from a power over time (kW to kWh).

![Bars: energy per day](../images/en/chart-bars.jpg)

![A chart on the full screen](../images/en/chart-fullscreen.jpg)

The **house assistant** makes charts (desktop app), e.g. “Make me a chart of the room
temperatures”: it looks in Loxone for what the Miniserver records and says where statistics are
missing. A chart goes on a page in the device editor with **+** → **Chart**, with
**Background**, **Opacity** and **With title** as a diagram has. With **Link charts** in the
page's settings its charts go together: another range, swiping, **Now** and a tap act on all of
them, and charts stacked above each other show the same moment at the same place (e.g. the power
price, PV and heating over the same day). One that does not offer the chosen range itself goes
along all the same; where another looks further ahead, it stays empty right of now. Each keeps its
own scales. **Charts …** in the
menu shows them all with a preview; a tap on one shows the chart full screen, **New chart …** opens the
assistant for another one:

![Charts](../images/en/charts.jpg)

#### Values from Stats4Lox

If your LoxBerry records with the **Stats4Lox** plugin, a chart can show those values too – often
more and longer than the Miniserver's statistics. Once on each device, in the menu
**Stats4Lox …**:

1. Enter the **address of the LoxBerry** (e.g. `loxberry.home`) and **Check certificate**.
2. HouseVis shows the certificate of the database on the LoxBerry. Confirm **This is my LoxBerry**:
   from now on HouseVis connects only with exactly this certificate.
3. Either enter the **user and password of the LoxBerry web interface and the SecurePIN** –
   HouseVis uses them to fetch the database password from Stats4Lox – or, if you know it, the
   **InfluxDB password** directly.
4. **Set up**: HouseVis creates a user of its own that may only read, and stores only that user's
   password, encrypted on this device. Your LoxBerry sign-in and the PIN are not stored.

![Setting up Stats4Lox](../images/en/stats4lox.jpg)

Tell the house assistant which values a chart takes from Stats4Lox ("take the battery power from
Stats4Lox"). After six wrong PINs the LoxBerry locks the PIN for five minutes.

### Cameras

![Cameras](../images/en/cameras.jpg)

HouseVis shows camera pictures on a page: as a **still picture** renewed every few seconds (beside
the house that is enough and spares the tablet), or as the **live picture**.

**Adding a camera:** menu → **Cameras …** → **New camera …**, give it a **Name** and choose the
**Kind**:

- **Reolink (still and live picture)** – the camera's **Address** (name or IP address, optionally
  with :port). On the camera, switch on **HTTP** and **RTMP** under *Network → Advanced → Server
  settings* and save there; the live picture comes over RTMP, RTSP is not needed. **Stream for the
  live picture**: **Fluent** suits a tablet; *Balanced* is not on every model; *Clear* is the full
  resolution, often in H.265, which not every device plays. For the "Fluent" stream choose H.264
  and a low frame rate in the Reolink app (e.g. 4 fps); that plays smoothly. **Channel** only on a
  recorder (NVR), otherwise 0.
- **Loxone Intercom (through the Miniserver)** – choose the **Intercom** (2nd generation) from the
  list; HouseVis finds it in the Miniserver, no address is needed. The picture comes through the
  Miniserver, encrypted; for that, HouseVis must be signed in with **Encrypted connection (TLS)**.
  The intercom needs no sign-in of its own: HouseVis fetches the picture with its own sign-in to
  the Miniserver, without a password. So the Miniserver sends no login mail for it (since Loxone
  17.3 it sends one for every sign-in with a password). The user HouseVis is signed in with needs
  the right for the intercom.

  ![Cameras: a Loxone Intercom](../images/en/cameras-intercom.jpg)
- **Other camera (still picture only)** – the **Address** and the **Path of the still picture**
  from the camera's manual, e.g. `/cgi-bin/snapshot.cgi?channel=1`.

Under **Sign-in** enter **User** and **Password** and **Save**. The password lies encrypted on this
device and only there: on the tablet, enter it once more under **Cameras …** (the cameras
themselves are there already; they come with the configuration). Best use a camera user that may
only watch. **Show a test picture** shows whether everything is right and fetches a new picture
every few seconds. A camera still on a page cannot be removed; the dialog names the pages.

**Putting it on a page:** menu → **Edit devices / pages …**, at the page **+** → **Camera** → the
camera. Per camera: which **Camera**, **Live picture** (otherwise a still picture,
**Refresh (seconds)** says how often a new one comes, 30 if not set) and **With frame and title**. The preview always shows a still picture.

![A camera on a page of its own](../images/en/camera-page.jpg)

**A tap** on a camera shows it full screen, over the whole window, as a live picture where the camera has
one (also when the page shows a still); otherwise the still picture renews every two seconds.
**✕**, Esc or a tap beside it goes back to the page.

![A camera on the full screen](../images/en/camera-fullscreen.jpg)

The live picture is best on a page of cameras alone; beside a 3D view a still picture is usually
enough. A live picture is about a second behind reality. To try it, the demo house has a camera
"Haustür": small beside the house and live on the page **Haustür**.

How to get the Loxone Intercom's picture is documented nowhere by Loxone. It rests on the work of
Markus Laube: [loxone-intercom2](https://github.com/markuslaube/loxone-intercom2). Thank you!

## Ideas: ways to use HouseVis

**The whole house in 3D** – one view from the south-west with all living rooms active, a second
small one from the north-east for the back. Good as the main page on the PC.

![Whole house](../images/en/house.jpg)

**Storey models** – one page per storey: a view with only that storey (**Shown elements**),
roof left out, the camera steep from above. Reads like a live floor plan: which room is warm, where
the light is on, which window is open.

![Upper floor from above](../images/en/storey.jpg)

**The house from outside** – no active room: facades, roof, terrace, garden lights, the weather
over the house. Nice for a phone or as a "good night" page that shows open windows.

![From outside](../images/en/outside.jpg)

**Wall tablet** – a device without **Allow sleep mode** and with **Automatic presence detection**
(it goes dark when the presence detector sees nobody), a storey page per floor and a Loxone page
for switching.

**Switches instead of many views** – one view of the whole house with switches for the roof and
the upper floor: tap to look into the ground floor.

Next: [4 – Troubleshooting](4-troubleshooting.md)
