# 1 – Installation and first start

[← Overview](README.md) · [Deutsch](../de/1-installation.md)

## Windows

1. Download `HouseVis-Setup-<version>.exe` from the
   [download page](https://www.housevis.de/download/) (in German) and start it.
2. The installer is signed, publisher "Martin Korndörfer". While a new version has had few
   downloads, Windows SmartScreen may still warn: check the publisher under **More info**, then
   click **Run anyway**.
3. The installer installs HouseVis for your Windows user only; no administrator rights needed.

**Updating from an older version:** just run the new installer. If the new version needs a newer
format of the house model, it converts your `house.json` itself on its first start; the old file
is kept beside it (`house.v<n>.json`, `<n>` being the old format version). Export files from an older version can still be read in
on the tablet. A file from a newer version loads there too: the app leaves out what it does not know
yet and asks for its update (since 1.3.0).

## macOS

The Mac app is the same desktop app as on Windows, with the editors and the house assistant.

1. Download the matching `.dmg` file from the [download page](https://www.housevis.de/download/):
   `HouseVis-<version>-arm64.dmg` for Apple Silicon (M1 and later), `HouseVis-<version>-x64.dmg`
   for Intel. Open it and drag HouseVis into **Applications**.
2. On the first opening macOS asks whether you want to open an app downloaded from the internet:
   **Open**. The app is signed with the Developer ID "Martin Korndörfer" and checked by Apple
   (notarized).
3. On the first start macOS asks whether HouseVis may access the **Documents** folder and devices
   on the **local network**: allow both, or the app finds neither its house model nor the
   Miniserver.

Everything else works as on Windows, with ⌘ instead of Ctrl (⌘Z, ⌘S in the editors). The house
model lives in `Documents/HouseVis`, the token in the keychain. **Updating:** replace the app in
**Applications** with the new one.

## First start

![Start screen](../images/en/start.jpg)

Without a house model HouseVis shows its start screen:

- **Create it with the house assistant** – build the model inside the app (see
  [chapter 2](2-house-model.md), way A).
- **Choose another folder …** – if you already have a model (e.g. one Claude Code built).
- **Show the demo house** – look around first.
- **www.housevis.de** – the website with this guide.

The folder shown there (`Documents\HouseVis` by default) is where HouseVis keeps your house
model. You can change it any time in the menu → **Configuration folder …**; the app restarts
with it.

## Connecting the Miniserver

![Connecting](../images/en/connect.jpg)

Menu (☰ top left) → **Connect to Miniserver**:

- **Host name or IP address** of the Miniserver, e.g. `192.168.1.10` or its name in your network.
- **User name and password** of a Loxone user. Best: a user of its own (e.g. `housevis`) that may
  see **all rooms** – HouseVis only gets what this user may see.
- **Encrypted connection (TLS)**: on for a Miniserver 2 (Gen. 2), off for the first generation.

HouseVis never stores the password, only a token, encrypted for your Windows user. While the
values come live from the Miniserver, nothing shows top left; a badge appears there only when they
do not ("Connecting to the Miniserver …", "Miniserver disconnected", "Simulated data").

## Android tablet

The tablet shows what you set up on the PC; it has no editors.

1. Install the APK from the [download page](https://www.housevis.de/download/) (Android asks to allow installing from this source).
   Or from Google Play, where HouseVis is in an open test: [join the test](https://play.google.com/apps/testing/de.korndoerfer.housevis)
   with your Google account, then install it from there.
   On first start, a link leads to the website (guide and desktop app), and **Show the demo
   house** shows the demo house with its values, no Miniserver needed.
2. On the PC: menu → **Edit devices / pages …**, choose the device (e.g. "Tablet"),
   **Export device …**. This writes one `.housevis` file with the model and its pages; no
   sign-in data. The next export offers the same folder again.
3. Get the file onto the tablet (e-mail, cloud, USB) and open it with HouseVis, share it to
   HouseVis, or use the menu → **Load configuration …**. Until the pages are there, the app
   shows "Loading the configuration …"; on a tablet that takes a few seconds.
4. On the tablet: menu → **Connect to Miniserver**.

After changes on the PC, export and read in again.

**Distributing automatically:** a file chosen through **Load configuration …** is watched: when
it changes, the app reads it in again by itself (checked every 30 seconds and when you return to
the app). If the file lies in a folder that a sync app
such as QFile Pro keeps in step with the PC or a NAS, exporting there on the PC is all it takes. A
file that cannot be read in (e.g. still half copied) changes nothing; the app tries again at its
next change. Under **Load configuration …** the menu shows what is loaded: the device, the watched
file and when it was exported, e.g. "Tablet Bad · Tablet-Bad.housevis · 12/6/26, 9:22 AM". Files
shared to HouseVis or opened with it are not watched.

**Remove configuration …** in the menu takes the loaded configuration off the device again: the app
shows its start screen as after installing it. The Miniserver sign-in and the settings stay; load
the export file again and everything is as before.

## iPad and iPhone

The app for iPad and iPhone is the same tablet app as on Android.

1. Install HouseVis from the [App Store](https://apps.apple.com/gb/app/housevis/id6845551459) (free,
   iPadOS or iOS 15 or later; so far only in Europe). New versions come through the App Store too.
2. On first start, **Show the demo house** shows the demo house with its values, no Miniserver
   needed.
3. On the first connection the iPad asks whether HouseVis may find devices on the **local
   network**: allow it, or the app cannot reach the Miniserver.
4. The configuration comes from the PC as a `.housevis` file, as for the Android tablet: tap it in
   the **Files** app or give it to HouseVis through **Share**, or menu → **Load configuration …**
   (the file is then watched, see above). For an iPad device of its own, choose the platform
   **iOS** in the device editor.

Next: [2 – Creating the house model](2-house-model.md)
