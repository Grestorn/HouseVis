# Version history

[← Overview](README.md) · [Deutsch](../de/versionen.md)

What changed for you in each version. Update the plugin together with the app (`/plugin marketplace update
housevis`, [chapter 2](2-house-model.md)).

## 1.3.0

- **Tiles with controls:** a data panel is now called a **tile**. It can also hold **switches** and **push
  buttons** from Loxone (asking first if you like) and buttons that open the controls of a room or of the
  whole house, e.g. for a tablet in that room: the **+** next to **Entries** in the device editor
  ([chapter 3](3-using-the-app.md#tiles)). The app on tablet and phone needs 1.3.0 for it too.
- **Fonts:** font, weight, italic and colour can be changed: for the **room names** in the view
  editor under **Appearance** (their size too), for **clock**, **date**, tile (values and names apart) and weather forecast
  in the device editor, each with **Text …**. One font for the whole house is in the **Global
  settings**, one for a single device in the device editor under **Default font …** ([chapter 3](3-using-the-app.md#fonts)). The app on tablet and phone needs 1.3.0 for it too.
- **Copying panels:** in the device editor several panels can be selected (Ctrl+click), copied, cut,
  pasted, duplicated and applied to other devices, also between two open HouseVis with the same
  house. Tiles and weather forecasts have a **name** for it; a camera can be added only once per page
  from now on ([chapter 3](3-using-the-app.md#pages-and-devices)).
- **Desktop app and tablet need not be updated together any more:** from this version on, the app on
  tablet and phone also loads files from a newer desktop app. It leaves out what it does not know
  yet and says so; after its update everything appears without loading the file again.
- **View editor:** saving twice in quick succession could bring back an outdated state of the view.
- **The notice "wall … does not exist (any more)":** since 1.2.3 it could appear without a change to the
  house. The setting of such a wall works again.
- **A house that no longer loaded since 1.2.3:** with a window or passage reaching past the corner of the room
  behind its wall, the house was refused ("start" and "end" lie on no edge …). It loads again.
- **Room names on a wall** that borders another room along part of its length stay where you put them;
  since 1.2.3 they could jump back to their automatic place.
- **House assistant:** a key typed in is cleared when you choose another provider. An answer of
  Gemini or OpenAI that broke off is reported as such.
- **iPad and iPhone, watched configuration file:** the app could lose a file that a sync app such as
  QFile Pro replaces, until it was restarted; a likely cause is fixed. The notice now comes only
  when the file stays away, gives the reason, and goes by itself once the file is back.
- **Android app in an open test on Google Play:** anyone can take part, without signing up by mail
  ([chapter 1](1-install.md#android-tablet)).
- **The apps for Mac, iPad and iPhone are no longer a beta:** the note next to the version
  under **About HouseVis …** is gone.

## 1.2.3

- **House assistant with a local model:** with Ollama on your computer (address
  `http://localhost:11434`) the key field stays empty; nothing leaves the computer
  ([chapter 2](2-house-model.md)).
- The menu item is now called **House assistant (AI) …**.
- **Claude Sonnet 5.6 is the house assistant's recommended model:** on the demo house as accurate as
  Opus, at a third of the cost (about €2.50 for the house from its plans) and twice as fast.
- **Windows in a wall exterior along part of its length:** a window in a wall that borders another
  room along the rest of its length did not show from outside.
- **Other providers for the house assistant to choose from:** OpenAI, Google Gemini, OpenRouter, Moonshot (Kimi), Z.ai
  (GLM), MiniMax, Alibaba (Qwen), DeepSeek and Ollama, with the address given and a link to the key page.
- **A conversation too long for the model is reported plainly:** when it no longer fits the model's
  context window with all the plans it looked at (a local model's, say), the assistant says so
  instead of showing a technical error.
- **A refused API key is reported:** the assistant then asks for a new one at once instead of only
  not letting you choose the model.
- **Humidity beside bar and thermometer:** a droplet filled to the humidity, amber when too dry,
  light blue when fine, violet when too humid ([chapter 3](3-using-the-app.md)).
- **HouseVis for iPad and iPhone is in the App Store:** no more sign-up for TestFlight
  ([chapter 1](1-install.md#ipad-and-iphone)).
- **The desktop app without a house model links the website** www.housevis.de with the guide (on
  tablet and phone since 1.2.1).

## 1.2.2 (tablet and phone only)

- **Remove configuration …** in the menu on tablet and phone: back to the start screen without
  resetting the app; the Miniserver sign-in and the settings stay.

## 1.2.1 (tablet and phone only)

- **Without a configuration the app leads to the website:** started on a tablet or phone without a
  house, the app shows a large link to www.housevis.de with the guide and the desktop app you set
  up the configuration with; the desktop app without a house model links the guide there.
- **The demo house first:** the start screen on tablet and phone says in one sentence what
  HouseVis does and offers the demo house as its main button; loading a configuration of your own
  follows below.

## 1.2.0

**Important for the tablet:** a configuration with a data panel value shown only under a condition
or taken from a forecast, a chart with a forecast, more than 8 values or a period by its new name
or colours by value (from the assistant from 1.2.0 on), a weather forecast, a page with linked
charts, a device with **Allow house control** turned off, a room with switches or controls for the
whole house does not load in an app from before 1.2.0. Update the app on the tablet together with
the desktop app before you export it.

**New: Mac and iPad (beta)**
- **HouseVis for macOS:** the desktop app as on Windows, with the editors and the house assistant,
  for Apple Silicon and Intel ([chapter 1](1-install.md#macos)). Signed and notarized by
  Apple. Still a beta: so far only tried on a rented Mac in the cloud.
- **HouseVis for the iPad:** the tablet app as on Android, through TestFlight
  ([chapter 1](1-install.md#ipad-and-iphone)). Still a beta.

**Controlling the house**
- A tap on a window with shading offers up, down, stop, shade and Loxone's automatic shading, one
  with a motor of its own (roof window, garage door) open and close; the window lights up
  meanwhile.
- A tap on a room (floor, wall or temperature) shows its light, climate, presence, music and
  shading, plus switches the assistant adds on request; "Raum verlassen" (leave room) switches
  the light off too.
- A sauna (on, off with drying, temperature, timer, with an evaporator humidity and program) and,
  with a tap on its indicator, a wallbox's charging mode.
- A tap on the house itself shows the controls for the whole house (light, music, shading,
  switches such as "Haus verlassen").
- **Allow house control** per device in the device editor.

**Full screen**
- **Diagrams:** a tap shows a diagram over the whole window; buttons there choose the ranges
  (24 hours to 12 months), on the page it stays live.
- **Weather forecast:** a tap shows the whole forecast over time, any hour in detail, notices of
  rain, frost, wind and heat, and per day the expected PV yield too.
- **Cameras:** a tap shows a camera over the whole window, live where it has a live picture.
- **Charts:** the zoom icon shows a chart over the whole window, with range, swiping and tapping as
  on the page.

**Charts**
- **Linked:** on a page all charts go together – range, swiping, **Now** and a tap on a moment;
  charts stacked above each other show the same moment at the same place (a page setting in the
  device editor).
- **Periods by unit:** **Hour**, **Day**, **Week**, **Month**, **Year** show two of it each (hours
  over 2 days … months over 2 years, years over 10 years), so today stands beside yesterday and this
  month beside the last. Existing charts take this on by themselves.
- **Zooming** with the mouse wheel and with two fingers: more or less time in the same unit.
- **Colour by value:** a value is coloured by its height, e.g. the electricity price from dark blue
  to red or the outside temperature from violet to red (through the assistant).
- **Scales with a least range:** a scale with a value and "automatic" shows at least that range
  and grows only when the values go beyond it (e.g. outside -10 to 35 °C).
- **Up to 10 values** in a chart (8 before).

**Forecasts and data panels**
- **Forecasts in charts:** spot price (and the hours the optimizer plans), PV production and the
  Loxone weather service's forecast, from the Miniserver; a chart's period reaches past now with a
  line at now. The demo house shows them on a page "Prognose".
- **Weather forecast on a page:** the coming hours or days of the Loxone weather service, each
  with an icon, the temperature and the rain.
- **Forecast values in data panels:** the cheapest hour still to come, the next planned hour, PV
  for the rest of the day, the temperature in a few hours, when the rain starts.
- **Data panels show values only when needed:** per value **Show** “Always” or only while it is =,
  ≠, > or < a text or number, e.g. only when rain is due within two hours; a panel with nothing to
  show disappears, e.g. a red warning while Loxone reports an emergency power mode.

**Fixed**
- With a real Miniserver the weather forecast showed only the current hour.
- The background colour was hard to see in the device editor.
- A view with many light sources was all see-through on some tablets: there it now draws simple
  lighting and says so.

## 1.1.0

**Important for the tablet:** a configuration with a diagram, a chart or a view with a bar, thermometer or tinted floor does not load in an app from before
1.1.0. Update the Android app together with the Windows app before you export it.

**Diagrams and charts**
- **Energy flow, heating and hot water as a diagram:** the house in the middle with PV, grid,
  battery, wallbox and heat pump, the flows moving, HouseVis working out the house's own use; or
  the heat pump with the heating circuit and the hot water tank, joined by flow and return pipes,
  with flow rate, heat output and COP. A tap shows what flowed in 24 hours, 7 and 30 days and 12 months, from the Miniserver's
  statistics. The house assistant makes them, the device editor puts them on a page, **Diagrams …**
  in the menu shows them all, a tap on one shows it large. The demo house has an "Energie" page.
- **More in the diagrams:** up to 24 consumers, in groups too (e.g. two wallboxes under
  "Charging"); what the measured consumers leave unexplained shows as an "Other" node. The heat
  pump glows red while it runs, and the heating diagram shows the ventilation too, with its air
  flow and fan speed.
- **Charts:** values over time from the Miniserver's statistics, as lines or stacked areas on up to
  two scales, e.g. the room temperatures or PV, grid and battery. Choose a day, week, month or year,
  swipe back in time, double tap to zoom in, tap for the values. The house assistant makes them,
  **Charts …** in the menu shows them all; the demo house has a "Zeitreihen" page.
- **Values from Stats4Lox:** charts also show what Stats4Lox records on the LoxBerry. Set it up once
  on each device under **Stats4Lox …**; HouseVis stores only the password of a user of its own that
  may only read.
- **Bars in charts:** amounts per hour, day, week, month or year, e.g. kWh per day from the meters,
  stacked or side by side, with an outline and an optional filling; and the **5 years** period. The
  demo house has a "Bilanz" page.
- **Computed series and dashed lines in charts:** a series can add up several meters (the household
  appliances as one) or subtract them from a total (the consumption no meter measures), as in
  Grafana; a set point can be drawn dashed beside its actual value; a third and fourth unit get a scale of
  their own outside the first ones.

**Device editor**
- **Export device …** works with unsaved changes too and asks whether to save them first.
- **Export all devices:** every device exported before goes to its file again in one click.
- An export no longer overwrites another device's file; on the tablet the menu shows under **Load
  configuration …** which device is loaded from which file.
- Elements on a page can be as small as 2 % of the page (was 5 %), e.g. a thin data panel.
- **Reload from the Miniserver** in the data point list: blocks just added in Loxone Config, without
  reconnecting.
- **Background of your choice:** data panels, diagrams and charts with their own background color and
  opacity; the title turns on and off on its own.
- **Diagrams keep their shape** when resized by their handles; with Shift held, freely.
- **Copy pages into portrait:** copying to a device with separate landscape and portrait pages lets
  you choose the format (or both), on the same device too; the question before overwriting names it.

**View editor**
- **Laid out like the device editor:** views, camera and settings on the left, the chosen setting
  next to them, the buttons across the bottom.
- **New view** with **+**; copy and delete right next to each view in the list.
- **Climate panel, status icons and room names** can each be hidden per view (the first two under
  **Status displays**, the names under **Appearance**), saved with the view (until now a switch
  for the editor only).
- **Temperature without numbers:** per view as a **bar**, **thermometer** or **tinted floor**
  instead of the climate panel, on a fixed scale from blue to red, the tick at the target; a tap
  shows the climate panel. The icons for mode, heating and cooling can be hidden separately.
- **Presence pulse** per view: stronger, weaker or off; like the colour of open windows and doors it is under **Status displays**.

**House assistant**
- The assistant's panel is now on the left, its buttons run across the bottom like in the
  editors; the main menu is hidden while it is open.

**Menu**
- The devices are in a submenu under **Device: …** instead of each one in the menu.
- Views, diagrams and charts are sorted by title everywhere.

**Fixes**
- **Tablet and phone:** a refused configuration file with a long list of errors no longer covers the
  screen: the list scrolls, the notice can be closed, and the menu opens over it to choose another file.
- **Tablet:** the Loxone page no longer slides up now and then, hiding its header.

## 1.0.0

The first version for everyone: the downloads are now freely available on
[www.housevis.de](https://www.housevis.de/download/), and the Windows installer and app are signed
(publisher "Martin Korndörfer"). The Android app is in testing on Google Play: sign up on the
download page. The tablet app offers the demo house on its first start and, like the Windows
app, under **Playbacks …** at any time. New since the beta 0.9.5:

**Important for the tablet:** a configuration with a dormer, a half-hip roof, a room open
through two storeys, an interior door, stairs, railings, a room a few steps down, a sloped terrain or a shape at an angle outside the house does not load in an app from before 1.0.0. Update the Android app together with the Windows app
before you export such a configuration.

**Rooms**
- **Interior doors, passages and glass walls:** doors between rooms, open passages without a door,
  glass partitions and glass doors, also frameless (a sauna's glass front), shown in both rooms'
  walls when either is cut open; the skill reads them from the floor plans.
- **Double-height rooms:** a room can be open through the storeys above (a Luftraum over the
  living room, a two-storey hall or bay): no floor above it, its walls up to the ceiling or roof
  of the highest storey, windows as tall as the elevation shows. A view showing only the lower
  storey shows it as an ordinary room; its indicators stay at the usual height. The model check
  crosses it out on the upper plan; the skill and the assistant know it.
- **Stairs:** stairs between storeys, written by their walking line as the floor plan draws it
  (straight, L or U, turning on a landing or on winders), shown as solid steps when their room
  is opened, with their opening cut into the storey above. The model check prints rises and
  goings like a plan's stair label and draws the stair; the skill and the assistant know it.
- **Railings:** glass, bars or a solid parapet, along a gallery's edge, round a balcony or beside
  a stair (following its slope). A gallery's railing opens the wall that stood at its edge, so the
  hall below shows through.
- **Split levels:** a room a few steps down or up (a sunken living room) with its steps; its
  ceiling stays where it is. On a slope the model check lists the walls in the ground and names
  windows or doors under the terrain without a light well, for a basement opening to the garden.
- **Outside at any angle:** terraces, paths, light wells, steps, canopies and conservatories can
  have any shape, not only rectangles, and the plot's edge may run at an angle; the terrain meets
  a turned garden house cleanly.

**Roof**
- **Half-hip roofs (Krüppelwalm):** a gable roof whose gable walls end below the ridge in a small
  hip, at one or both ends; the skill and the assistant know it.
- **Dormers:** shed and gable dormers (Schleppgaube, Giebelgaube) on a roof slope, written by their
  front; the roof is cut away under them, the room below gets their ceiling, the windows in their
  front are ordinary windows with datapoints and shades. Their roof and walls can have colours of
  their own (slate or zinc cheeks). A view's setting for the roof covers its dormers.
- **Bays:** a bay stepping out of a gable end no longer takes the gable out with it (the gable
  stayed open); the model check warns about a bay standing under the eave, where the roof is lower
  than its walls. The skill and the assistant know how to model bays and dormers.

**Surroundings**
- **Sloped plots:** the terrain can follow the site plan's spot heights instead of one level;
  terraces, drives or a seating area can be cut into the slope as flat platforms, with their
  retaining edges shown. Light wells, garden lights and the weather station's mast stand on the
  slope. The model check draws the spot heights in the plan; the skill and the assistant know it.

**Cameras and tablet**
- The still pictures beside the house no longer make the tablet app grow until Android closes it
  (a picture every 5 s used up about 57 MB a minute).
- Camera sign-ins stored with the first camera builds keep working (all cameras showed as signed
  out after an update).
- The **Loxone page stays signed in:** sign in once directly on it, and HouseVis signs it in with
  a token from then on – without a password and without the Miniserver's login mail.
- The **Loxone Intercom** needs no sign-in of its own any more: HouseVis fetches its picture with
  its own sign-in to the Miniserver, without a password. Since Loxone 17.3 the Miniserver otherwise
  sent a login mail for every picture. A stored intercom password is deleted.
- While the screen is dimmed for nobody being there, the app pauses: no redrawing, no weather
  animation, no camera pictures; it carries on at a touch.

**Demo house and assistant**
- The demo house is now a believable family house: a T-shaped plan with a basement opening onto
  the garden, an open stair, a gallery, a living room two steps down, a conservatory, a roof
  terrace over the garage and a pool. The demonstrations and pictures show the new house.
- **Playbacks …** is tidied up: without "Look around the demo house" (still on the start screen)
  and the fly-around; in the weather demo a click on the house shows the next weather type.
- The skill and the assistant keep the model calm: furniture, extra lights, stairs, railings and
  small parts only where you want them; they offer them rather than just adding them. Each such
  part gets a tag of its own ("Sofa Wohnzimmer"), so a view can hide it alone or with all of its
  kind.
- The house assistant shows the pictures Claude looks at (plan details, rendered views) in the
  conversation; its panel is wider.
- A new house gets three views with a page each on its first save: All rooms, Exterior and Glass
  model (without values), and a page with the Loxone interface.

**Loxone page**
- **Loxone page on doorbell** (device setting, on from the start): when a Loxone Intercom rings, the device shows its
  Loxone page with the door dialog and wakes a dimmed screen; after the ring it goes back to the
  page before.
- A new device in the device editor no longer starts empty: it has a page showing the house and a
  Loxone page.
- Saving in **Loxone UI sign-in …** on a device without a Loxone page adds one (Windows); the
  sign-in is tried there at once.

## 0.9.5

**Important for the tablet:** a configuration with a camera, PV panels, a roof with an L, T or U
outline, room humidity or a value on an indicator does not load in an app from before 0.9.5.
Update the Android app together with the Windows app before you export such a configuration.

**Cameras**
- **Camera pictures on a page:** beside the house a still picture renewed every few seconds, on a
  page of cameras the live picture. Reolink cameras (still and live picture), the **Loxone
  Intercom** (2nd generation) through the Miniserver, other cameras with a still picture. Set up
  under menu → **Cameras …**, put on a page with the device editor
  ([chapter 3](3-using-the-app.md#cameras)). The demo house has a camera to try.

**House model (from the beta feedback)**
- **PV panels** on the roof: Claude draws them from roof photos or drone shots; an indicator above
  each array can show what it delivers right now ([chapter 2](2-house-model.md)).
- **Roofs with an L, T or U outline** are one roof part now, with hips and valleys where they
  belong; Claude merges an older model's roof pieces into one on request.
- **Room humidity** in the small line below the temperature, beside the target temperature, both
  with an icon you can change or switch off under **Global settings …**.
- **Values on indicators:** an indicator can show a Loxone value with its unit, e.g. the pond's
  temperature or the heat pump's power.
- **All 2,030 Lucide icons** in the icon picker: the house groups first, the rest under **More
  groups …**.
- The AI assistant and the skill place labels and indicators in a view by looking at the rendered
  page.
- The model check no longer warns about the inner end of a cross gable that runs into the main
  roof.

**Fixes**
- Windows: **Alt** no longer brings up a menu bar (Alt+click in the view editor works again).
- View editor: walls an inactive room draws behind an opening (the side wall behind an open garage
  gate) can be clicked.
- Device editor: copying all pages onto a device with one orientation keeps that orientation's
  pages.
- Formats with a width (`%5.1f`, `%02d`) are shown formatted.
- Android: text fields in dialogs stay above the on-screen keyboard.

## 0.9.4

**Important for the tablet:** a configuration with a data panel or an in-ground spot does not
load in an app from before 0.9.4. Update the Android app together with the Windows app before you
export such a configuration.

**Pages and devices**
- **Data panels:** any Loxone value on a page (PV power, grid, battery …), each with icon, name and
  the format Loxone gives it; picked in the device editor from the list of the Miniserver's values,
  filtered by room and category and searchable ([chapter 3](3-using-the-app.md#tiles)).
- **Device editor tidied up:** devices, pages and panels in three columns; **+** opens a choice
  (HouseVis or Loxone page; view, clock, date or data panel); panels fold open and shut; the panel
  list is the order from front to back, arrows move one forward or back. **Separate
  orientations** is now a setting of the device.
- **AI assistant with DeepSeek:** besides an Anthropic key, the assistant takes another service
  with Anthropic's API, e.g. DeepSeek (`deepseek-flash`, its model that can see plans): tick the
  box in the key form, enter address, model and key. Not tested by us; no cost is shown then.
- **The skill for Codex, Gemini CLI and Mistral Vibe:** the house-model skill also comes as a
  plain skill folder for these agents ([chapter 2](2-house-model.md#other-ai-agents-codex-gemini-cli-mistral-vibe));
  not tested by us.
- Its commands are written for PowerShell, the shell these agents use on Windows; a `plans\`
  folder in a clone of this repository stays out of Git.

**From the first feedback**
- **In-ground spots** as a light kind of their own: set into the ground or a terrace, shining up
  (facade, pillar, tree).
- **Rooms without datapoints** are named by the model check; when the assistant is connected to
  the Miniserver (or the skill finds `loxone-inventory.json`), it warns about each one whose Loxone
  room has lights, a room controller or presence: a room that stays dark because its mapping got
  lost shows up at once.
- **AI assistant:** error messages say how to fix the problem (e.g. the lower-case id, `lightColor`
  as a list for several light controllers in a room); a change that removes datapoints says so at
  once. The test pictures no longer fail so easily at the start ("Starting the capture window did
  not finish"): more time and a second try.
- The skill asks right away which side photos without one in their name show, checks after a
  refused change that everything arrived, and combines several light controllers of a room.
- **Robot mowers, vacuum robots and cameras**: the skill offers them as an icon at their place
  (charging station, gate) showing their state: mowing, charging, error, doorbell.

## 0.9.3

**Important for the tablet:** a configuration using the new icons (from another set, with a
colour, or a page without an icon) does not load in an app from before 0.9.3. Update the Android
app together with the Windows app before you export such a configuration. Unchanged
configurations keep loading in older apps too.

**Viewing the house**
- **Playbacks …** (menu): the demo house's clips from the forum play in the app, plus your house's
  own, made by the AI assistant, with made-up or the current values; "Continuous loop" keeps one
  running. Replaces Demo, Weather demo and Showcase in the menu.
- **Room names on the floor:** views looking down on a storey put names on the floor by
  themselves where no wall shows them well; in the view editor a name can be dragged onto the
  floor and back.
- **Sloped ceilings** appear only where they are seen from inside; from above the slope no longer
  jumps from one side to the other.
- Windows and doors in solid exterior walls no longer get a shifted second frame.
- Windows and shades move equally fast at any frame rate (they were too slow on the tablet).

**Pages and settings**
- **Icons from three sets** for pages and indicators: Fluent Emoji in colour or one-colour,
  Lucide; one-colour ones in a colour of your choice; a page can do without an icon. One picker
  with groups and search for both.
- Device editor: **copy pages to another device** (right click on a page, or on a device for all
  its pages); per view on a page **hide temperatures and indicators** or change their **size**
  (30–150 %); the preview also fits portrait pages.
- **Global settings** in two pages (Options, Symbols); new: the **size of the Loxone page**
  (default 90 %), so that e.g. the Loxone app's Ambient mode has room.
- Menu in groups; "House assistant …" is now **AI assistant …**.
- **Export device …** suggests the last export's folder.

**Android tablet**
- **Full screen:** status bar and navigation buttons are hidden (a swipe from the edge shows them
  for a moment).
- **The loaded configuration file is watched:** when it changes (e.g. through a sync tool such as
  QFile Pro), the app reads it in again by itself.
  "Loading the configuration …" covers the loading.
- **Settings …** (menu): language and size of the Loxone page for this tablet only.
- Loxone UI sign-in: after saving, the Loxone page signs in at once; the password can be shown
  before it is sent.

## 0.9.2

**House model**
- **A gable roof built from two shed roofs** (the workaround for unequal overhangs before 0.9.1):
  its gables are closed again and the "gable stays open" message is gone; the skill offers to
  merge them into one gable roof. Where the message still appears, it says so: ask the skill to
  merge the two.

## 0.9.1

**House model**
- **Roofs as the plans dimension them:** different overhangs per side, eave height and pitch per
  side. Your `house.json` is converted on the first start; the old file stays beside it
  (`house.v6.json`), and older export files are still read.
- **Furniture** as simple boxes (kitchen row, cupboards, wardrobe), light strips on their edges.
- **Light strips** that rise or stand upright, also sloped along a stair; **tube pendants**.
- **Indicators at a place of their own**, e.g. the mailbox at the front door; per view movable in
  the view editor.
- **Window contacts from a "Fenster- und Türüberwachung"** (WindowMonitor), one block for many
  windows.

**Seeing the house**
- **The roof opens by itself over active rooms** where it is their ceiling (rooms under a low
  roof), down through the eave; a click on the roof makes it transparent, hidden or fully solid.
  No walls stand in the attic any more; gables under a transparent roof are transparent too.
- **Clock and date** on a page, placed like a view.
- The **badge** (top left) shows only when the values are **not** live.
- Light strips glare less in realistic mode; clouds no longer jump when the wind changes.
- Pits can be left out of a view; the ground then closes over them.

**Windows app**
- **Loxone UI sign-in …** (menu): the Loxone page can remember its login (optional, encrypted).
  On Android the password manager can fill it in.
- Device editor: the preview shows the real views; a copied view can get a page on every device.
- House assistant: the house beside the panel, with a choice of views and free to turn.

**Claude Code plugin**
- Pictures of every page (`--render`), of one device or page, also with the **live values** of
  your Miniserver.
- The plugin checks that it matches the installed HouseVis and says what to update.
- The skill learned from the first houses built with it.

## 0.9.0

The first public beta: Windows app with the view, device and global-settings editors, the house
assistant, the Android app for wall tablets, the demo house, and the house-model plugin for
Claude Code.
