# 3 – Die App benutzen

[← Übersicht](README.md) · [English](../en/3-using-the-app.md)

## Wo was ist

![Menü](../images/de/menu.jpg)

- **Seitenleiste** (oben): ein Knopf pro Seite. Eine Seite zeigt eine oder mehrere Ansichten oder
  die Loxone-Oberfläche.
- **Schalter** (oben im Bild): Teile des Hauses beim Anschauen ein- und ausblenden, z. B. das Dach
  oder alles Äußere.
- **Statusfeld** (oben links): nur wenn die Werte nicht live vom Miniserver kommen (Verbindung
  wird aufgebaut oder ist getrennt, simulierte Daten, Demo).
- **Menü ☰** (oben links):

| Menüpunkt | Wofür |
|---|---|
| Mit Miniserver verbinden | anmelden, Miniserver wechseln |
| Loxone-UI-Anmeldung … | wie sich die Loxone-Seite anmeldet. Am besten meldest du dich einmal direkt auf der Loxone-Seite an (**Zur Loxone-Seite** führt hin und legt sie in der Desktop-App an, wenn das Gerät noch keine hat): HouseVis merkt sich nur ein Token, dein Kennwort bleibt privat, und die Seite bleibt angemeldet – ohne Anmelde-Mail des Miniservers. HouseVis erneuert das Token selbst; nur wenn die App längere Zeit nicht genutzt wird, kann es ablaufen. Wahlweise lassen sich Benutzer und Kennwort auch in HouseVis speichern (verschlüsselt; ein kleines zusätzliches Risiko). Nur bei verschlüsselter Verbindung |
| Kameras … | Kameras anlegen und einrichten (Reolink, Loxone Intercom, andere), Benutzer und Kennwort einer Kamera speichern, ein Testbild ansehen ([Kameras](#kameras)); am Tablet nur die Anmeldung |
| Stats4Lox … | Stats4Lox auf dem LoxBerry als zweite Quelle für Zeitreihen einrichten ([Werte aus Stats4Lox](#werte-aus-stats4lox)); auf jedem Gerät einmal |
| Haus-Assistent (KI) … | das Modell mit Claude ändern ([Kapitel 2](2-hausmodell.md)) und mehr: Vorführungen anlegen, Zuordnungen zu Loxone prüfen |
| Ansichten bearbeiten … | von wo du schaust, welche Räume offen sind, was ausgeblendet ist |
| Schaubilder … | deine Schaubilder (Energiefluss, Warmwasser) mit Vorschau und auf welchen Seiten sie stehen; umbenennen, löschen, mit dem Assistenten ändern ([Schaubilder](#schaubilder)) |
| Zeitreihen … | deine Zeitreihen (Werte über die Zeit) mit Vorschau und auf welchen Seiten sie stehen; umbenennen, löschen, mit dem Assistenten ändern ([Zeitreihen](#zeitreihen)) |
| Geräte / Seiten bearbeiten … | welche Seiten PC, Tablet oder Handy zeigen; pro Gerät auch einfache Beleuchtung und reduzierte Bildrate für langsamere Geräte; Export fürs Tablet |
| Globale Einstellungen … | zwei Seiten, links gewählt. **Optionen**: Sprache der App (sonst die des Geräts); Größe der Loxone-Seite (kleiner passt mehr hinein, z. B. für den Ambient-Modus der Loxone-App; Standard 90 %); **Schriftart** des Hauses ([Schriften](#schriften)). **Symbole**: das Symbol für Heizung, Musik, … aus drei Sätzen: **Fluent Emoji** (farbig), **Fluent Emoji (High Contrast)** (dieselben einfarbig) und **Lucide** (schlichte Linien); zuerst Vorschläge, sonst nach Gruppe oder mit der Suche, z. B. „Lautsprecher“ oder „Waschmaschine“. Einfarbige Symbole bekommen eine **Farbe** (Standard, eine aus der Palette oder „Eigene …“; Farbe wählen, dann das Symbol). Ein Zustand lässt sich auch ganz ausblenden („Nicht anzeigen“, z. B. pausierte Musik) |
| Konfigurationsordner … | welches Hausmodell die App zeigt |
| Konfiguration laden … | nur Tablet: eine exportierte Datei laden ([Kapitel 1](1-installation.md)) |
| Konfiguration entfernen … | nur Tablet: die geladene Konfiguration vom Gerät nehmen, zurück zum Startbildschirm; die Anmeldung bleibt |
| Einstellungen … | nur Tablet: Sprache der App und Größe der Loxone-Seite für dieses Gerät, abweichend von den Globalen Einstellungen |
| Gerät: … | ausprobieren, wie die Seiten eines anderen Geräts aussehen; die Geräte stehen im Untermenü |
| Vorführungen … | was die App von selbst zeigt. **Demo-Haus**: das Haus selbst mit seinen Werten, zum Umschauen („Demo beenden“ im Menü bringt deins zurück); alle Wettertypen nacheinander (Wetter-Demo; ein Klick aufs Haus zeigt den nächsten); ein ganzer Tag in zwei Minuten, die Seiten wechseln von selbst (Vorführung, für einen Bildschirm, der einfach läuft); dazu kurze Filme (Licht am Abend, …). **Dein Haus**: deine eigenen Vorführungen, die der Haus-Assistent dir anlegt, z. B. „Mach eine Vorführung wie ‚Ein Tag in zwei Minuten‘ für mein Haus“, mit ausgedachten oder mit den aktuellen Werten. Esc oder ein Klick beendet eine Vorführung; „Dauerschleife“ lässt sie endlos laufen. |
| **Forum: Hilfe und Feedback** | öffnet [forum.housevis.de](https://forum.housevis.de) im Browser: Fragen, Fehler melden, Ideen (nur Desktop-App) |

## Ansichten: was du siehst

Eine **Ansicht** ist eine Kameraposition plus die Wahl, was offen ist. **Aktive Räume** sind
aufgeschnitten: du siehst hinein, mit Temperatur, Lichtfarbe und Anzeigen. Alle anderen Räume sind
geschlossene Wände.

![Ansichten bearbeiten](../images/de/view-editor.jpg)

Menü → **Ansichten bearbeiten …**. Links stehen die Ansichten, die Kamera und die Einstellungen;
was du dort wählst, erscheint in der Spalte daneben. Dann:

- **Aktive Räume** – die Räume anhaken, in die du hineinsehen willst. Keiner angehakt: das
  geschlossene Haus von außen.
- **Kamera** – im Bild ziehen dreht, Mausrad zoomt, rechte Maustaste verschiebt.
- **Angezeigte Elemente** – nur einzelne Stockwerke zeigen; bei Gruppen wie Dach oder Garten den
  Haken unter **Anzeigen** entfernen; einer Gruppe einen **Schalter** auf der Seite geben. Eine
  Wand im Bild anklicken, um sie durchsichtig zu machen oder auszublenden. Das **Dach** ist von
  sich aus über den aktiven Räumen offen, soweit es dort ihre Decke bildet (Räume unter einem
  niedrigen Dach, Kniestock); ein Klick aufs Dach macht es durchsichtig, verborgen oder ganz fest.
- **Zustandsanzeigen** – wie die Ansicht den Zustand des Hauses zeigt, mit der Ansicht
  gespeichert. Unter **Temperatur**: das **Klimapanel** mit Zahlen (Temperatur, Soll, Feuchte,
  Heizen und Kühlen, dazu das Wetter der Wetterstation), ein **Balken** oder ein **Thermometer**
  (Füllstand und Farbe von Blau um 15 °C bis Rot ab 26 °C, ein weißer Strich beim Soll; daneben ein
  bis zur Luftfeuchte gefüllter Tropfen: Bernstein unter 40 %, Hellblau bis 60 %, Violett darüber) oder
  **Boden einfärben** (jeder Raum in der Farbe seiner Temperatur; für Ansichten von oben, das Licht
  zeigen dann nur die Wände). Balken, Thermometer oder Boden antippen öffnet das Klimapanel,
  nochmals tippen schließt es; hat der Raum eine Steuerung (siehe *Steuern*), öffnet es stattdessen
  die. Dazu je für sich abschaltbar: **Klimasymbole** (Modus, Heizen,
  Kühlen) und **Statussymbole** (Musik, offene Fenster und andere Anzeigen). Unter **Offene Fenster
  und Türen** ihre Farbe, Stärke und ob sie pulsieren; unter **Anwesenheit**, wie stark der Boden
  eines Raums pulsiert, in dem jemand ist (ganz links aus). Klimapanel und Symbole im Bild an
  ihren Platz ziehen (auch ein Symbol an einem eigenen Ort, etwa der Briefkasten an der Haustür;
  nur für diese Ansicht). Mit Umschalt beim Ziehen hebt oder senkt man es; ein Doppelklick setzt
  es zurück.
- **Darstellung** – wie deckend Glas ist, wie kräftig die Kanten sind, und die **Raumnamen**. Einen
  Namen zieht man auf eine andere Wand des Raums oder auf seinen Boden – passend für eine Ansicht,
  die von oben auf ein Stockwerk schaut; solche Ansichten legen Namen von selbst auf den Boden, wo
  keine Wand sie gut zeigt. **Schrift …** ändert, wie sie geschrieben sind ([Schriften](#schriften)).
- **Ansichten** – **+** legt eine neue Ansicht an (alle Räume offen, von Südwesten); das
  Kopiersymbol neben einer Ansicht beginnt eine neue aus ihr, der Papierkorb löscht sie. Beim
  ersten **Speichern** (Strg+S) einer neuen Ansicht fragt HouseVis, ob sie auf jedem Gerät eine
  eigene Seite bekommen soll. Strg+Z macht rückgängig.

### Steuern

**Ein Tippen auf ein Fenster** mit Beschattung oder eigenem Antrieb (ein Dachfenster, ein
Garagentor) zeigt seine Steuerung als Symbole (ihr Name erscheint beim Darüberfahren): Öffnen,
Schließen, Spalt und Stopp für das Fenster selbst, ein Tor fragt vor dem Öffnen und Schließen noch
einmal nach; das Fenster leuchtet dabei auf, damit du siehst, dass du das richtige getroffen hast.
Für die Beschattung Ab und Auf (die Pfeile), Stopp (das Quadrat), Beschatten (die Sonne) und **A**
für Loxones Automatik nach dem Sonnenstand: Das A leuchtet, solange sie aktiv ist, und jeder Befehl
von Hand schaltet sie aus. Oben steht, wie weit die Beschattung geschlossen ist und ob sie fährt. Ein
Befehl zeigt ein Drehsymbol im Knopf, bis der Miniserver ihn ausgeführt hat. Ein Tippen daneben (es löst sonst nichts aus), **✕** oder Esc schließt
die Steuerung; nach einer halben Minute ohne Berührung schließt sie von selbst.

![Die Beschattung eines Fensters steuern](../images/de/shade-control.jpg)

**Ein Tippen auf einen Raum** (seinen Boden oder eine seiner Wände) zeigt seine Steuerung, der Raum ist dabei umrandet: das
**Licht** mit seinen Stimmungen und **Aus**, das **Klima** mit Ist- und Soll-Temperatur, **−**
und **+** (je 0,5°) und **Komfort** (für zwei Stunden), die **Anwesenheit** mit **Raum
verlassen** (schaltet auch das Licht aus), die **Musik** (Abspielen oder Pause, nächster Titel, leiser, lauter), die **Fenster** zusammen, wenn es in Loxone eine Zentrale für die Fenster des Raums
gibt, und die **Beschattung** aller Fenster des Raums zusammen. Unter **Weiteres** stehen
Schalter und Taster, die du für den Raum haben möchtest (z. B. eine Vitrinenbeleuchtung): Sag dem
Haus-Assistenten, was dazukommen soll; er sucht den Baustein in Loxone und trägt ihn ein.

![Einen Raum steuern](../images/de/room-control.jpg)

Eine **Sauna** steht in der Steuerung ihres Raums, sobald eine Anzeige des Raums sie zeigt:
**Einschalten**, **Ausschalten (Trocknen)** (startet die Trocknungsphase; während Trocknung oder
Lüften heißt der Knopf **Sofort aus**), die Soll-Temperatur mit **−** und **+** (je 1°) und der
**Timer**; mit Verdampfer auch die Feuchte (je 5 %) und das Programm. Ein Tippen auf die Anzeige
einer **Wallbox** wählt ihren Lademodus: die in Loxone benannten Modi und **Manuell**. Der
Haus-Assistent legt die Anzeigen dafür an.

![Eine Sauna steuern](../images/de/sauna-control.jpg)

![Den Lademodus einer Wallbox wählen](../images/de/wallbox-control.jpg)

**Ein Tippen auf das Haus selbst** (ein Dach, eine Deckenkante, ein Nebengebäude; nicht auf einen
Raum, ein Fenster oder den Garten) öffnet die Steuerung für das ganze Haus: z. B. das **Licht**
(wie viele Räume leuchten, **Alles aus**), die **Musik** in allen Zonen, die zentrale
**Beschattung** und Schalter wie **Haus verlassen**. Was dort steht, legt der Haus-Assistent auf
Wunsch an, aus den Zentral-Bausteinen deiner Loxone-Konfiguration; „Haus verlassen“ schaltet
deinen eigenen Loxone-Schalter dafür (z. B. „Abwesend“). Die Alarmanlage bleibt in der Loxone-App.

![Das ganze Haus steuern](../images/de/house-control.jpg)

Dieselbe Steuerung öffnet auch eine Taste auf einer Kachel, z. B. auf einem Tablet, das in dem Raum
hängt ([Kacheln](#kacheln)).

Steuern lässt sich nur, was im Loxone-Mapping steht, und nur, wenn der Miniserver-Benutzer von
HouseVis das Recht dazu hat; sonst sagt die Steuerung, dass der Miniserver ablehnt. Im
Geräte-Editor schaltet **Haussteuerung zulassen** (ganz oben in den Einstellungen) es für ein Gerät aus (z. B. für eine Anzeige im Flur,
die nur zeigen soll). In den Vorführungen geht jeder Befehl an das Demo-Haus, nie an deinen
Miniserver.

## Seiten und Geräte

![Geräte und Seiten](../images/de/device-editor.jpg)

Menü → **Geräte / Seiten bearbeiten …**: jedes Gerät (PC, Tablet, Handy) hat seine Seiten. Das
**+** neben **Seiten** fügt eine **HouseVis-Seite** hinzu (Ansichten, Uhr, Datum und Kacheln,
in der Vorschau platziert; die Vorschau zeigt die Ansichten selbst) oder eine **Loxone-UI**-Seite
mit der Loxone-Oberfläche. Pro Seite: der **Titel**, davor ihr Symbol in der Seitenleiste (ein
Klick darauf wählt es aus denselben Sätzen wie die Anzeigen, einfarbige mit Farbe, oder „Kein
Symbol zeigen“), **Aktuelles Wetter anzeigen** und **Zeitreihen verknüpfen**. Das **+** neben **Panele** fügt hinzu, was auf
der Seite liegt: eine **Ansicht** (daneben die Ansichten, die noch nicht auf der Seite sind),
**Uhr**, **Datum** (Uhrzeit und langes Datum mit Wochentag und Monat, so wie die
Systemeinstellungen des Geräts sie schreiben, z. B. 12 oder 24 Stunden), **Kachel** und
**Kamera** ([Kameras](#kameras)). Nur das
gewählte Panel ist aufgeklappt und in der Vorschau markiert; ein Klick auf seinen Namen klappt es
auf oder zu. Die Liste ist auch die Reihenfolge von vorn nach hinten: was oben steht, liegt vorn
und verdeckt alles darunter; die Pfeile rechts oben an jedem Panel schieben es eine Ebene nach vorn
oder hinten, der Papierkorb entfernt es.

![Hinzufügen auf der Seite](../images/de/device-add-menu.jpg)

**Panele kopieren:** **Strg+Klick** in der Vorschau oder in der Liste wählt mehrere Panele aus,
**Strg+A** alle (Strg+Klick nimmt einzelne wieder heraus); sie
lassen sich zusammen verschieben, kopieren und löschen. Mit den üblichen Tasten oder per Rechtsklick:

- **Kopieren**, **Ausschneiden**, **Einfügen** (Strg+C, X, V): auf eine andere Seite, ein anderes Gerät
  oder in ein zweites geöffnetes HouseVis mit demselben Haus. Was die Seite schon hat, wird
  dabei ersetzt, mit allen Einstellungen: dieselbe Ansicht, Kamera, Zeitreihe, dasselbe Schaubild, Uhr
  und Datum, bei Kacheln und Wettervorhersagen die mit demselben **Namen**. Alles andere kommt dazu.
- **Einfügen, Position behalten** (Strg+Umschalt+V): Ein ersetztes Panel bleibt, wo es auf der Seite
  liegt, und behält seine Größe, z. B. auf einem Gerät mit anderem Seitenverhältnis.
- **Duplizieren** (Strg+D): eine zweite Kachel oder Wettervorhersage, leicht versetzt.
- **Übernehmen auf**: gleich auf die Seite mit demselben Titel auf einem oder allen anderen Geräten.
  Fehlt dort etwas, fragt HouseVis, ob es dazukommen soll.

Kacheln und Wettervorhersagen heißen zunächst „Kachel 1“, „Kachel 2“ usw.; unter **Name** änderst du
das. Der Name erscheint nur im Editor. Gib gleichen Kacheln auf allen Geräten denselben Namen: Eine
umbenannte Kachel ist für die anderen Geräte eine neue. Haben zwei Kacheln nur einen solchen automatischen
Namen gemeinsam und zeigen Verschiedenes, fragt HouseVis, bevor es die eine durch die andere ersetzt.

Mit zwei geöffneten HouseVis: erst in dem einen speichern, dann im anderen weiter ändern. Sind in
beiden Änderungen offen, bleiben nur die von einem.

Pro Ansicht auf der Seite: **Mit Rahmen und Titel**, **Klimapanel und Statussymbole
ausblenden** (nur das Haus, z. B. für eine kleine Nebenansicht) und **Größe von Klimapanel und
Statussymbolen** (30 bis 150 %, Doppelklick auf den Regler: 100 %).

Pro Gerät (das **+** neben **Geräte** legt eins an, mit einer Seite mit dem Haus und einer
Loxone-Seite; die Symbole in seiner Zeile duplizieren oder löschen es): **Name**, **Plattform** und **Seitenverhältnis**. **Quer/Hoch getrennt** gibt dem
Gerät eigene Seiten für Quer- und Hochformat (sonst dieselben in beiden); dann wählen zwei kleine
Symbole neben **Seiten**, welche Liste du bearbeitest, und neben **Vorschau** siehst du die Seite
in beiden Formen. Unter **Einstellungen**: **Sleepmodus erlauben** (für Wandtablets aus),
**Automatische Präsenz-Erkennung** (dunkel, solange niemand im Raum ist; der Bildschirm bleibt dann
ohnehin an), **Bei Türklingel zur Loxone-Seite** (von Anfang an ein; klingelt es an einer Loxone Intercom, zeigt das
Gerät seine Loxone-Seite mit dem Türdialog, weckt einen abgedunkelten Bildschirm und kehrt nach dem
Klingeln, nach einer Minute, zur vorigen Seite zurück), **Einfache Beleuchtung** und **Reduzierte
Bildrate** (beide für schwächere Geräte) sowie **Standardschrift …** ([Schriften](#schriften)).
Ein Rechtsklick auf ein Gerät macht es zum **Standard** (das Gerät, das der PC ohne eigene Wahl
zeigt) oder kopiert alle seine Seiten auf ein anderes Gerät; ein Rechtsklick auf eine Seite kopiert
sie. Hat das Ziel getrennte Seiten für Quer- und Hochformat, wählst du, wohin: **Querformat**,
**Hochformat** oder beides; so wird aus einer Querformat-Seite auch eine Hochformat-Seite, auf
einem anderen Gerät oder unter **Dieses Gerät** auf demselben. Hat das Ziel schon eine Seite
gleichen Namens, wird nach einer Rückfrage diese ersetzt; die Rückfrage nennt das Format.

![Rechtsklick auf ein Gerät](../images/de/device-menu.jpg)

**Gerät exportieren …** schreibt die Datei fürs Android-Tablet
([Kapitel 1](1-installation.md#android-tablet)); bei ungespeicherten Änderungen fragt es, ob
vorher gespeichert werden soll. Jedes Gerät merkt sich die Datei, in die es zuletzt exportiert
wurde: **Alle Geräte exportieren** schreibt alle diese Geräte ohne Nachfrage wieder dorthin. Die
Datei eines anderen Geräts überschreibt der Export nicht: Ein Tablet, das sie lädt, zeigte sonst
das falsche Gerät.

### Schriften

![Der Dialog für die Schrift der Raumnamen](../images/de/text-style.jpg)

**Schrift …** ändert, wie ein Text geschrieben ist: **Schriftart** (Neutral, Rund, Schmal, Mit Serifen,
Technisch oder die Systemschrift), **Stärke**, **Kursiv** und **Farbe**. Die Schriftarten bringt HouseVis mit,
sie sehen auf jedem Gerät gleich aus. Den Knopf gibt es

- im Ansichten-Editor unter **Darstellung** für die **Raumnamen**, je Ansicht und auch mit **Größe**
  (50 bis 200 %). Ihre Farbe ist von selbst hell in dunklen und dunkel in beleuchteten Räumen; eine
  feste Farbe kann in einem der beiden schwer lesbar sein.
- im Geräte-Editor für **Uhr**, **Datum**, **Kachel** und **Wettervorhersage**. Ihre Größe folgt aus
  der Fläche: größer ziehen macht den Text größer. Eine Kachel hat zwei: **Schrift der Werte …** und
  **Schrift der Namen …**; die Namen folgen den Werten, bis du sie änderst, nur ihre Farbe ist immer eine eigene.

**Globale Einstellungen → Schriftart** gilt für alles, was keine eigene hat, und für Temperaturen,
Zustandsanzeigen, Schaubilder und Zeitreihen. Ein Gerät kann davon abweichen: im Geräte-Editor unter
**Einstellungen → Standardschrift …**. Es gilt also die eigene Schriftart, sonst die des Geräts, sonst die
globale. Der erste Eintrag der Liste („Standardschrift“, beim Gerät „Wie global“) nimmt eine eigene
Schriftart wieder zurück, **Zurücksetzen** alles.

### Kacheln

![Eine Kachel im Geräte-Editor](../images/de/data-panel.jpg)

Eine **Kachel** zeigt beliebige Werte aus Loxone auf einer Seite, z. B. die Leistung der PV-Anlage, den
Netzbezug oder den Ladestand der Batterie: je Wert ein Symbol, ein Name und die Zahl im Format,
das Loxone für sie angibt (z. B. „%.2f kW“). Sie kann auch Schalter enthalten und Tasten, die
die Bedienung eines Raums öffnen. **+** → **Kachel** legt eine an (ganz vorn); sie wird platziert und in der
Größe geändert wie die Uhr, eine Seite kann mehrere haben. Pro Kachel:
**Anordnung** (nebeneinander oder untereinander; jeder Eintrag bekommt gleich viel Platz, die Schrift
wird so groß, wie es passt) und der **Hintergrund**: seine Farbe und seine **Deckkraft** (0 %: kein
Hintergrund und kein Rand; Doppelklick auf den Regler: der Standard).

Das **+** neben **Einträge** fügt einen Eintrag hinzu und fragt, was es sein soll.
**Datenpunkt …** öffnet die Liste aller Werte des verbundenen Miniservers, nach **Raum** und **Kategorie** gefiltert und nach Namen durchsuchbar,
jeder mit seinem aktuellen Wert:

![Datenpunkt wählen](../images/de/value-picker.jpg)

Ein Klick nimmt den Wert mit dem Namen des Bausteins, seinem Format und einem passenden Symbol.
Fehlt ein Baustein, den du gerade in Loxone Config angelegt hast, holt **Neu vom Miniserver laden**
die Liste neu.
Danach lässt sich alles ändern: das **Symbol** (oder „Kein Symbol zeigen“), der **Name** (leer: nur
Symbol und Wert) und das **Format** (`%.1f` eine Nachkommastelle, `%d` keine, `%%` ein
Prozentzeichen, dahinter die Einheit; **Aus Loxone** holt es neu). Die Liste braucht eine Verbindung
zum Miniserver; sie zeigt nur, was der angemeldete Benutzer in Loxone sehen darf.

**Zeigen** bestimmt, wann ein Wert erscheint: **Immer**, oder nur solange der Wert selbst **=**,
**≠**, **>** oder **<** dem Eingetragenen ist (ein Text wie „Ok“, Groß- und Kleinschreibung egal,
oder eine Zahl). Ein Wert, der noch nicht angekommen ist, erscheint nicht. Eine Kachel, in der gerade
kein Eintrag erscheint, verschwindet ganz; so zeigt sich eine Warnung nur, wenn sie nötig ist: z. B.
ein Loxone-Baustein **Status**, der „Ok“, „Notstrom“ oder „Stromsparen“ schreibt, in einer Kachel oben
auf der Seite mit rotem Hintergrund und **Zeigen** „Nur wenn Wert ≠ Ok“. In der Vorschau des
Editors sind gerade versteckte Einträge blass.

Dasselbe **+** fügt auch etwas zum Antippen hinzu:

- **Schalter oder Taster …** nimmt einen Baustein **Schalter** (zeigt **An** oder **Aus**, ein Tippen
  schaltet um) oder **Taster** (löst einmal aus) aus Loxone. **Erst nachfragen** stellt vorher eine
  Frage; empfohlen für alles, was nicht aus Versehen passieren darf, z. B. ein Tor.
- **Bedienung eines Raums** öffnet die Steuerung dieses Raums, wie ein Tippen auf den Raum im Bild.
  Ohne eigenen Namen zeigt die Taste den Namen des Raums.
- **Bedienung des Hauses** öffnet die Steuerung für das ganze Haus.

![Bedienelemente auf einer Kachel](../images/de/panel-controls.jpg)

Blasse Bedienelemente lassen sich gerade nicht benutzen: ohne Verbindung zum Miniserver, oder weil
**Haussteuerung zulassen** für das Gerät aus ist. Mit dem Visualisierungs-Kennwort geschützte
Bausteine stehen nicht zur Wahl.

**Vorhersage** (ebenfalls im **+**) nimmt stattdessen einen Wert aus den Vorhersagen des Miniservers: je
Spotpreis-Optimierer die **günstigste Stunde**, die noch kommt, ihren **Preis** und die **nächste
geplante Stunde**; je PV-Produktionsvorhersage die **PV der nächsten Stunde** und **heute noch**;
vom Wetter die **Temperatur in einigen Stunden**, den **Regen der nächsten Stunden** und wann der
**Regen beginnt**. Eine Uhrzeit zählt für **Zeigen** als die Stunden bis dahin: „Regen ab“ mit „Nur
wenn Wert < 2“ erscheint nur, wenn in den nächsten zwei Stunden Regen kommt.

### Wettervorhersage

![Eine Wettervorhersage im Geräte-Editor](../images/de/weather-forecast.jpg)

Eine **Wettervorhersage** zeigt die kommenden Stunden oder Tage des Loxone-Wetterdiensts auf einer
Seite: je Stunde oder Tag ein Symbol für das Wetter, die Temperatur (für einen Tag die höchste und
die tiefste) und den Regen in mm. **+** → **Wettervorhersage** legt eine oben auf der Seite an;
**Zeigt** wählt **Stunden** (bis 24, ab der aktuellen) oder **Tage** (bis 4, ab heute), **Anzahl**
wie viele, **Anordnung** nebeneinander oder untereinander, dazu der Hintergrund wie bei einer
Kachel. Sie braucht den Loxone-Wetterdienst auf dem Miniserver; ohne Vorhersage bleibt das
Panel unsichtbar.

**Ein Tippen** auf die Wettervorhersage zeigt sie im Vollbild: oben die aktuelle Stunde mit gefühlter
Temperatur, Niederschlag, Luftfeuchte, Luftdruck, Taupunkt, Sonneneinstrahlung und Wind, daneben
**Hinweise** wie „Frost ab 23:00, bis -3,4°“ oder „Regen ab Mi 15:00“ (Regen, Schnee, Gewitter,
Frost, starker Wind, Hitze). Darunter der ganze Verlauf (Temperatur, gefühlt gestrichelt,
Niederschlag als Fläche, die Nächte dunkler): **ein Tippen** darauf zeigt diese Stunde oben. Unten
ein Feld je Tag; ein Tippen zeigt nur diesen Tag, ein zweites wieder alle. Im Geräte-Editor lassen
sich dafür die **PV-Prognose** (der erwartete Ertrag je Tag) und der **Strompreis** ankreuzen (seine
geplanten Stunden grün hinterlegt); gibt es davon mehrere in Loxone, wählst du darunter, welche.

![Die Wettervorhersage im Vollbild](../images/de/weather-fullscreen.jpg)

### Schaubilder

![Energie und Heizung](../images/de/diagram-live.jpg)

Ein **Schaubild** zeigt, wohin die Energie fließt: das Haus in der Mitte, PV, Netz, Batterie,
Wallbox und Wärmepumpe drumherum. Oder Heizung und Warmwasser: die Wärmepumpe mit Heizkreis und
Warmwasserspeicher, je über Vor- und Rücklauf mit ihren Temperaturen verbunden; es fließt nur, was
die Wärmepumpe gerade versorgt, und dazu zeigt sie Volumenstrom, Wärmeleistung und COP. Die Räume
erscheinen zusammengefasst („5 von 14 heizen“). Die Punkte auf den Linien laufen in
Flussrichtung, schneller, je mehr fließt; was gerade stillsteht, bewegt sich nicht. Das Haus zeigt, was es insgesamt verbraucht (aus PV,
Netz und Batterie gerechnet); **Sonstiges** daneben, was davon übrig bleibt, wenn die gemessenen
Verbraucher abgezogen sind. Auf der Seite zeigt ein Schaubild immer die Live-Werte; **ein Tippen**
darauf zeigt es im Vollbild über das ganze Fenster. Dort wählen die Knöpfe oben statt **Live**, was in den
letzten **24 Stunden**, **7 Tagen**, **30 Tagen** und **12 Monaten** geflossen ist, aus der
Statistik des Miniservers (Zähler-Bausteine mit Statistik); **✕**, Esc oder ein Tippen daneben
kehrt zur Seite zurück.

![Die letzten 24 Stunden](../images/de/diagram-history.jpg)

Schaubilder legt der **Haus-Assistent** an (Desktop-App), z. B. „Mach mir ein Energiefluss-Schaubild“:
er sucht die passenden Zähler in Loxone und fragt nach, wenn eine Richtung unklar ist. Auf eine
Seite kommt es im Geräte-Editor mit **+** → **Schaubild**, verschoben und in der Größe geändert wie eine
Kachel; an den Griffen gezogen behält es seine Form (mit gedrückter **Umschalttaste** nicht). Wie
bei der Kachel **Hintergrund** und **Deckkraft**, und unabhängig davon **Mit Titel**.
**Schaubilder …** im Menü zeigt alle mit Vorschau; **Neues Schaubild …** dort öffnet den
Assistenten für ein weiteres:

![Schaubilder](../images/de/diagrams.jpg)

Ein Tippen auf eine Vorschau zeigt das Schaubild im Vollbild wie auf einer Seite, mit denselben Knöpfen
für die Zeiträume; **✕** (oder Esc) kehrt zur Liste zurück:

![Ein Schaubild im Vollbild](../images/de/diagram-enlarged.jpg)

### Zeitreihen

![Strom und Temperaturen](../images/de/chart.jpg)

Eine **Zeitreihe** zeigt Werte über die Zeit: die Raumtemperaturen der letzten Woche, die Leistung von
PV, Netz und Batterie über den Tag. Jeder Wert ist eine Linie in seiner Farbe, eine Fläche oder ein
**Balken** je Stunde, Tag, Woche, Monat oder Jahr (z. B. kWh pro Tag); Flächen und Balken auch
übereinander gestapelt (z. B. zwei PV-Anlagen), andere Balken stehen nebeneinander. Werte mit
anderer Einheit stehen an einer zweiten Skala rechts, eine dritte und vierte Einheit an einer
weiteren Skala außen daneben. Ein Wert kann sich auch **nach seiner Höhe färben**, z. B. der
Strompreis von Dunkelblau (günstig) über Grün und Gelb bis Rot (teuer) oder die Außentemperatur von
Violett bis Rot; der Assistent richtet das auf Wunsch mit deinen Schwellen ein. Die Werte kommen aus der **Statistik des Miniservers**: nur was dort
aufgezeichnet wird, lässt sich zeigen (in Loxone Config die Eigenschaft „Statistik“ des Bausteins).

- **Stunde**, **Tag**, **Woche**, **Monat** oben rechts wählen die Einheit der Zeitachse und damit
  den Zeitraum: Stunden über 2 Tage, Tage über 2 Wochen, Wochen über 2 Monate, Monate über 2 Jahre,
  so steht der aktuelle Tag (Monat …) immer neben dem vorigen. Eine Zeitreihe mit Balken bietet
  auch **Jahr**: Jahre über 10 Jahre.
- **Wischen** verschiebt den Zeitraum in die Vergangenheit und zurück; **Jetzt** springt wieder zu
  den aktuellen Werten.
- Eine Zeitreihe bis jetzt **aktualisiert sich selbst**: Stunden alle 5 Minuten, Tage alle
  15 Minuten, Wochen, Monate und Jahre stündlich. Eine Seite, die gerade nicht zu sehen ist, wartet
  damit, bis sie wieder gezeigt wird.
- **Ein Tippen** zeigt die Werte zu diesem Zeitpunkt; ein zweites Tippen an derselben Stelle blendet
  sie aus.
- **Doppeltippen** vergrößert auf den nächstkürzeren Zeitraum um diese Stelle (aus den Monaten die
  Wochen, aus den Wochen die Tage, aus den Tagen die Stunden).
- **Mausrad** und **zwei Finger** (auseinander, zusammen) zeigen weniger oder mehr Zeit in derselben
  Einheit, um die Stelle unter dem Mauszeiger oder zwischen den Fingern (Stunden z. B. über 6 Stunden
  bis 7 Tage); ein Knopf oben rechts stellt den Zeitraum der Einheit wieder her.
- **Das Lupen-Symbol** oben rechts zeigt die Zeitreihe im Vollbild über das ganze Fenster, im selben
  Zeitraum; dort geht alles wie auf der Seite. Verknüpfte Zeitreihen der Seite bleiben dabei stehen
  und übernehmen beim Schließen (**✕** oder Esc) den Zeitraum des Vollbilds.

Eine Zeitreihe kann auch **vorausschauen**, mit dem, was der Miniserver erwartet: den **Strompreis**
eines Spotpreis-Optimierers (heute, morgen ab etwa 13 Uhr, und die Stunden, in denen er einschalten
will), die **PV-Erzeugung** einer PV-Produktionsvorhersage und das **Wetter** des Loxone-Wetterdiensts
(Temperatur, Regen, Wind, Sonne, etwa dreieinhalb Tage). Ihr Zeitraum reicht dann über jetzt hinaus,
eine Linie markiert **jetzt**: links Gemessenes, rechts Erwartetes. Der Hausassistent legt solche
Zeitreihen an („zeig mir den Strompreis bis morgen“); nichts geht dafür ins Internet, der
Miniserver hat alles schon.

![Die Werte zu einem Zeitpunkt](../images/de/chart-crosshair.jpg)

Eine Zeitreihe mit **Balken** zeigt ganze Zeiträume: der letzte Balken ist der heutige Tag (die
laufende Stunde, der laufende Monat) bis jetzt, und beim Wischen bleibt der Zeitraum an ganzen Tagen
(Monaten, Jahren) stehen. Ein Tippen markiert den Tag und zeigt seine Mengen. Wie viel ein Balken
ist, rechnet HouseVis aus einem Zähler (z. B. dem Zählerstand eines Energiezählers: genau wie in
der Loxone-App) oder aus einer Leistung über die Zeit (kW zu kWh).

![Balken: Energie pro Tag](../images/de/chart-bars.jpg)

![Eine Zeitreihe im Vollbild](../images/de/chart-fullscreen.jpg)

Zeitreihen legt der **Haus-Assistent** an (Desktop-App), z. B. „Mach mir eine Zeitreihe der
Raumtemperaturen“: er sucht in Loxone, was der Miniserver aufzeichnet, und sagt, wo die Statistik
fehlt. Auf eine Seite kommt eine Zeitreihe im Geräte-Editor mit **+** → **Zeitreihe**, mit
**Hintergrund**, **Deckkraft** und **Mit Titel** wie ein Schaubild. Mit **Zeitreihen verknüpfen**
in den Einstellungen der Seite gehen ihre Zeitreihen gemeinsam: ein anderer Zeitraum, Wischen,
**Jetzt** und ein Tippen wirken auf alle, und untereinander stehende Zeitreihen zeigen denselben
Zeitpunkt an derselben Stelle (z. B. Strompreis, PV und Heizung über denselben Tag). Bietet eine
den gewählten Zeitraum selbst nicht an, geht sie trotzdem mit; schaut eine weiter voraus, bleibt
die andere rechts von jetzt leer. Ihre Skalen bleiben jeweils ihre eigenen. **Zeitreihen …** im
Menü zeigt alle mit Vorschau; ein Tippen auf eine zeigt sie im Vollbild, **Neue Zeitreihe …** öffnet
den Assistenten für eine weitere:

![Zeitreihen](../images/de/charts.jpg)

#### Werte aus Stats4Lox

Zeichnet dein LoxBerry mit dem Plugin **Stats4Lox** auf, kann eine Zeitreihe auch diese Werte zeigen –
oft mehr und länger als die Statistik des Miniservers. Einmal pro Gerät im Menü **Stats4Lox …**:

1. Die **Adresse des LoxBerry** eingeben (z. B. `loxberry.home`) und **Zertifikat prüfen**.
2. HouseVis zeigt das Zertifikat der Datenbank auf dem LoxBerry. Bestätige **Das ist mein
   LoxBerry**: ab jetzt verbindet sich HouseVis nur noch mit genau diesem Zertifikat.
3. Entweder **Benutzer und Passwort der LoxBerry-Weboberfläche und die SecurePIN** eingeben –
   HouseVis holt sich damit das Passwort der Datenbank von Stats4Lox – oder, wenn du es kennst, das
   **Passwort der InfluxDB** direkt.
4. **Einrichten**: HouseVis legt sich einen eigenen Benutzer an, der nur lesen darf, und speichert
   nur dessen Passwort, verschlüsselt auf diesem Gerät. Deine Anmeldung am LoxBerry und die PIN
   werden nicht gespeichert.

![Stats4Lox einrichten](../images/de/stats4lox.jpg)

Welche Werte eine Zeitreihe aus Stats4Lox nimmt, sagst du dem Haus-Assistenten („nimm die
Batterieleistung aus Stats4Lox“). Nach sechs falschen PINs sperrt der LoxBerry die PIN für fünf
Minuten.

### Kameras

![Kameras](../images/de/cameras.jpg)

HouseVis zeigt Kamerabilder auf einer Seite: als **Standbild**, das sich alle paar Sekunden
erneuert (neben dem Haus reicht das und schont das Tablet), oder als **Livebild**.

**Kamera anlegen:** Menü → **Kameras …** → **Neue Kamera …**, einen **Namen** geben und die
**Art** wählen:

- **Reolink (Standbild und Livebild)** – die **Adresse** der Kamera (Name oder IP-Adresse,
  wahlweise mit :Port). An der Kamera unter *Netzwerk → Erweitert → Servereinstellungen* **HTTP**
  und **RTMP** einschalten und dort speichern; das Livebild kommt über RTMP, RTSP braucht es nicht.
  **Stream für das Livebild**: **Flüssig (Fluent)** passt fürs Tablet; *Ausgewogen* hat nicht jedes
  Modell; *Klar* ist die volle Auflösung, oft in H.265, das nicht jedes Gerät abspielt. Für den
  Stream „Flüssig“ in der Reolink-App H.264 und eine niedrige Bildrate wählen (z. B. 4 fps), das
  läuft ruckelfrei. **Kanal** nur bei einem Rekorder (NVR), sonst 0.
- **Loxone Intercom (über den Miniserver)** – die **Intercom** (2. Generation) aus der Liste wählen;
  HouseVis findet sie im Miniserver, eine Adresse braucht es nicht. Das Bild kommt verschlüsselt über
  den Miniserver; dafür muss HouseVis mit der Einstellung **Verschlüsselte Verbindung (TLS)**
  angemeldet sein.
  Eine eigene Anmeldung braucht die Intercom nicht: HouseVis holt das Bild mit seiner Anmeldung am
  Miniserver, ohne Kennwort. Der Miniserver schickt dafür also keine Anmelde-Mail (seit Loxone 17.3
  kommt eine bei jeder Anmeldung mit Kennwort). Der Benutzer, mit dem HouseVis angemeldet ist,
  braucht das Recht für die Intercom.

  ![Kameras: eine Loxone Intercom](../images/de/cameras-intercom.jpg)
- **Andere Kamera (nur Standbild)** – die **Adresse** und den **Pfad des Standbilds** aus dem
  Handbuch der Kamera, z. B. `/cgi-bin/snapshot.cgi?channel=1`.

Unter **Anmeldung** **Benutzer** und **Kennwort** eintragen und **Speichern**. Das Kennwort liegt
verschlüsselt auf diesem Gerät und nur dort: Am Tablet trägt man es unter **Kameras …** noch
einmal ein (die Kameras selbst stehen dort schon, sie kommen mit der Konfiguration). Am besten
einen Kamera-Benutzer nehmen, der nur zuschauen darf. **Testbild anzeigen** zeigt, ob alles stimmt,
und holt alle paar Sekunden ein neues Bild. Eine Kamera, die noch auf einer Seite liegt, lässt sich
nicht entfernen; der Dialog nennt die Seiten.

**Auf eine Seite legen:** Menü → **Geräte / Seiten bearbeiten …**, bei der Seite **+** →
**Kamera** → die Kamera. Pro Kamera: welche **Kamera**, **Livebild** (sonst ein Standbild,
**Aktualisierung (Sekunden)** sagt, wie oft ein neues kommt, ohne Angabe 30) und **Mit Rahmen und Titel**. Die Vorschau zeigt immer ein Standbild.

![Eine Kamera auf einer eigenen Seite](../images/de/camera-page.jpg)

**Ein Tippen** auf eine Kamera zeigt sie im Vollbild über das ganze Fenster, als Livebild, wenn die Kamera
eines hat (auch wenn die Seite ein Standbild zeigt); sonst erneuert sich das Standbild alle zwei
Sekunden. **✕**, Esc oder ein Tippen daneben kehrt zur Seite zurück.

![Eine Kamera im Vollbild](../images/de/camera-fullscreen.jpg)

Das Livebild läuft am besten auf einer Seite nur mit Kameras; neben einer 3D-Ansicht genügt meist
ein Standbild. Ein Livebild ist etwa eine Sekunde hinter der Wirklichkeit. Zum Ausprobieren hat das
Demo-Haus eine Kamera „Haustür“: klein neben dem Haus und live auf der Seite **Haustür**.

Wie man an das Bild der Loxone Intercom kommt, beschreibt Loxone nirgends. Es beruht auf der Arbeit
von Markus Laube: [loxone-intercom2](https://github.com/markuslaube/loxone-intercom2). Danke!

## Ideen: so kannst du HouseVis nutzen

**Das ganze Haus in 3D** – eine Ansicht von Südwesten mit allen Wohnräumen aktiv, eine zweite
kleine von Nordosten für die Rückseite. Gut als Hauptseite am PC.

![Ganzes Haus](../images/de/house.jpg)

**Geschossmodelle** – eine Seite pro Geschoss: eine Ansicht mit nur diesem Stockwerk (**Angezeigte
Elemente**), Dach ausgeblendet, Kamera steil von oben. Liest sich wie ein lebender Grundriss:
welcher Raum warm ist, wo Licht brennt, welches Fenster offen ist.

![Obergeschoss von oben](../images/de/storey.jpg)

**Das Haus von außen** – kein aktiver Raum: Fassaden, Dach, Terrasse, Gartenbeleuchtung, das Wetter
über dem Haus. Schön fürs Handy oder als „Gute-Nacht"-Seite, die offene Fenster zeigt.

![Von außen](../images/de/outside.jpg)

**Wandtablet** – ein Gerät ohne **Sleepmodus erlauben** und mit **Automatische Präsenz-Erkennung**
(es wird dunkel, wenn der Präsenzmelder niemanden sieht), eine Geschossseite pro Etage und
eine Loxone-Seite zum Schalten.

**Schalter statt vieler Ansichten** – eine Ansicht des ganzen Hauses mit Schaltern für Dach und
Obergeschoss: antippen, und du schaust ins Erdgeschoss.

Weiter: [4 – Probleme lösen](4-probleme-loesen.md)
