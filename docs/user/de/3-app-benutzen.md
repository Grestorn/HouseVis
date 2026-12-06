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
| Loxone-UI-Anmeldung … | wie sich die Loxone-Seite anmeldet. Am besten meldest du dich einmal direkt auf der Loxone-Seite an (**Zur Loxone-Seite** führt hin und legt sie unter Windows an, wenn das Gerät noch keine hat): HouseVis merkt sich nur ein Token, dein Kennwort bleibt privat, und die Seite bleibt angemeldet – ohne Anmelde-Mail des Miniservers. HouseVis erneuert das Token selbst; nur wenn die App längere Zeit nicht genutzt wird, kann es ablaufen. Wahlweise lassen sich Benutzer und Kennwort auch in HouseVis speichern (verschlüsselt; ein kleines zusätzliches Risiko). Nur bei verschlüsselter Verbindung |
| Kameras … | Kameras anlegen und einrichten (Reolink, Loxone Intercom, andere), Benutzer und Kennwort einer Kamera speichern, ein Testbild ansehen ([Kameras](#kameras)); am Tablet nur die Anmeldung |
| Stats4Lox … | Stats4Lox auf dem LoxBerry als zweite Quelle für Zeitreihen einrichten ([Werte aus Stats4Lox](#werte-aus-stats4lox)); auf jedem Gerät einmal |
| KI-Assistent … | das Modell mit Claude ändern ([Kapitel 2](2-hausmodell.md)) und mehr: Vorführungen anlegen, Zuordnungen zu Loxone prüfen |
| Ansichten bearbeiten … | von wo du schaust, welche Räume offen sind, was ausgeblendet ist |
| Schaubilder … | deine Schaubilder (Energiefluss, Warmwasser) mit Vorschau und auf welchen Seiten sie stehen; umbenennen, löschen, mit dem Assistenten ändern ([Schaubilder](#schaubilder)) |
| Zeitreihen … | deine Zeitreihen (Werte über die Zeit) mit Vorschau und auf welchen Seiten sie stehen; umbenennen, löschen, mit dem Assistenten ändern ([Zeitreihen](#zeitreihen)) |
| Geräte / Seiten bearbeiten … | welche Seiten PC, Tablet oder Handy zeigen; pro Gerät auch einfache Beleuchtung und reduzierte Bildrate für langsamere Geräte; Export fürs Tablet |
| Globale Einstellungen … | zwei Seiten, links gewählt. **Optionen**: Sprache der App (sonst die des Geräts); Größe der Loxone-Seite (kleiner passt mehr hinein, z. B. für den Ambient-Modus der Loxone-App; Standard 90 %). **Symbole**: das Symbol für Heizung, Musik, … aus drei Sätzen: **Fluent Emoji** (farbig), **Fluent Emoji (High Contrast)** (dieselben einfarbig) und **Lucide** (schlichte Linien); zuerst Vorschläge, sonst nach Gruppe oder mit der Suche, z. B. „Lautsprecher“ oder „Waschmaschine“. Einfarbige Symbole bekommen eine **Farbe** (Standard, eine aus der Palette oder „Eigene …“; Farbe wählen, dann das Symbol). Ein Zustand lässt sich auch ganz ausblenden („Nicht anzeigen“, z. B. pausierte Musik) |
| Konfigurationsordner … | welches Hausmodell die App zeigt |
| Konfiguration laden … | nur Tablet: eine exportierte Datei laden ([Kapitel 1](1-installation.md)) |
| Einstellungen … | nur Tablet: Sprache der App und Größe der Loxone-Seite für dieses Gerät, abweichend von den Globalen Einstellungen |
| Gerät: … | ausprobieren, wie die Seiten eines anderen Geräts aussehen; die Geräte stehen im Untermenü |
| Vorführungen … | was die App von selbst zeigt. **Demo-Haus**: das Haus selbst mit seinen Werten, zum Umschauen („Demo beenden“ im Menü bringt deins zurück); alle Wettertypen nacheinander (Wetter-Demo; ein Klick aufs Haus zeigt den nächsten); ein ganzer Tag in zwei Minuten, die Seiten wechseln von selbst (Vorführung, für einen Bildschirm, der einfach läuft); dazu kurze Filme (Licht am Abend, …). **Dein Haus**: deine eigenen Vorführungen, die der Haus-Assistent dir anlegt, z. B. „Mach eine Vorführung wie ‚Ein Tag in zwei Minuten‘ für mein Haus“, mit ausgedachten oder mit den aktuellen Werten. Esc oder ein Klick beendet eine Vorführung; „Dauerschleife“ lässt sie endlos laufen. |
| **Forum: Hilfe und Feedback** | öffnet [forum.housevis.de](https://forum.housevis.de) im Browser: Fragen, Fehler melden, Ideen (nur Windows) |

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
  (Füllstand und Farbe von Blau um 15 °C bis Rot ab 26 °C, ein weißer Strich beim Soll) oder
  **Boden einfärben** (jeder Raum in der Farbe seiner Temperatur; für Ansichten von oben, das Licht
  zeigen dann nur die Wände). Balken, Thermometer oder Boden antippen öffnet das Klimapanel,
  nochmals tippen schließt es. Dazu je für sich abschaltbar: **Klimasymbole** (Modus, Heizen,
  Kühlen) und **Statussymbole** (Musik, offene Fenster und andere Anzeigen). Unter **Offene Fenster
  und Türen** ihre Farbe, Stärke und ob sie pulsieren; unter **Anwesenheit**, wie stark der Boden
  eines Raums pulsiert, in dem jemand ist (ganz links aus). Klimapanel und Symbole im Bild an
  ihren Platz ziehen (auch ein Symbol an einem eigenen Ort, etwa der Briefkasten an der Haustür;
  nur für diese Ansicht). Mit Umschalt beim Ziehen hebt oder senkt man es; ein Doppelklick setzt
  es zurück.
- **Darstellung** – wie deckend Glas ist, wie kräftig die Kanten sind, und die **Raumnamen**. Einen
  Namen zieht man auf eine andere Wand des Raums oder auf seinen Boden – passend für eine Ansicht,
  die von oben auf ein Stockwerk schaut; solche Ansichten legen Namen von selbst auf den Boden, wo
  keine Wand sie gut zeigt.
- **Ansichten** – **+** legt eine neue Ansicht an (alle Räume offen, von Südwesten); das
  Kopiersymbol neben einer Ansicht beginnt eine neue aus ihr, der Papierkorb löscht sie. Beim
  ersten **Speichern** (Strg+S) einer neuen Ansicht fragt HouseVis, ob sie auf jedem Gerät eine
  eigene Seite bekommen soll. Strg+Z macht rückgängig.

## Seiten und Geräte

![Geräte und Seiten](../images/de/device-editor.jpg)

Menü → **Geräte / Seiten bearbeiten …**: jedes Gerät (PC, Tablet, Handy) hat seine Seiten. Das
**+** neben **Seiten** fügt eine **HouseVis-Seite** hinzu (Ansichten, Uhr, Datum und Datenpanels,
in der Vorschau platziert; die Vorschau zeigt die Ansichten selbst) oder eine **Loxone-UI**-Seite
mit der Loxone-Oberfläche. Pro Seite: der **Titel**, davor ihr Symbol in der Seitenleiste (ein
Klick darauf wählt es aus denselben Sätzen wie die Anzeigen, einfarbige mit Farbe, oder „Kein
Symbol zeigen“), und **Aktuelles Wetter anzeigen**. Das **+** neben **Panele** fügt hinzu, was auf
der Seite liegt: eine **Ansicht** (daneben die Ansichten, die noch nicht auf der Seite sind),
**Uhr**, **Datum** (Uhrzeit und langes Datum mit Wochentag und Monat, so wie die
Systemeinstellungen des Geräts sie schreiben, z. B. 12 oder 24 Stunden), **Datenpanel** und
**Kamera** ([Kameras](#kameras)). Nur das
gewählte Panel ist aufgeklappt und in der Vorschau markiert; ein Klick auf seinen Namen klappt es
auf oder zu. Die Liste ist auch die Reihenfolge von vorn nach hinten: was oben steht, liegt vorn
und verdeckt alles darunter; die Pfeile rechts oben an jedem Panel schieben es eine Ebene nach vorn
oder hinten, der Papierkorb entfernt es.

![Hinzufügen auf der Seite](../images/de/device-add-menu.jpg)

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
Bildrate** (beide für schwächere Geräte).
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

### Datenpanels

![Ein Datenpanel im Geräte-Editor](../images/de/data-panel.jpg)

Ein **Datenpanel** zeigt beliebige Werte aus Loxone auf einer Seite, z. B. die Leistung der
PV-Anlage, den Netzbezug oder den Ladestand der Batterie: je Wert ein Symbol, ein Name und die Zahl
im Format, das Loxone für sie angibt (z. B. „%.2f kW“). **+** → **Datenpanel** legt eins an (ganz vorn); es wird
platziert und in der Größe geändert wie die Uhr, eine Seite kann mehrere haben. Pro Panel:
**Anordnung** (nebeneinander oder untereinander; jeder Wert bekommt gleich viel Platz, die Schrift
wird so groß, wie es passt) und der **Hintergrund**: seine Farbe und seine **Deckkraft** (0 %: kein
Hintergrund und kein Rand; Doppelklick auf den Regler: der Standard). **+ Datenpunkt** öffnet die Liste aller Werte
des verbundenen Miniservers, nach **Raum** und **Kategorie** gefiltert und nach Namen durchsuchbar,
jeder mit seinem aktuellen Wert:

![Datenpunkt wählen](../images/de/value-picker.jpg)

Ein Klick nimmt den Wert mit dem Namen des Bausteins, seinem Format und einem passenden Symbol.
Fehlt ein Baustein, den du gerade in Loxone Config angelegt hast, holt **Neu vom Miniserver laden**
die Liste neu.
Danach lässt sich alles ändern: das **Symbol** (oder „Kein Symbol zeigen“), der **Name** (leer: nur
Symbol und Wert) und das **Format** (`%.1f` eine Nachkommastelle, `%d` keine, `%%` ein
Prozentzeichen, dahinter die Einheit; **Aus Loxone** holt es neu). Die Liste braucht eine Verbindung
zum Miniserver; sie zeigt nur, was der angemeldete Benutzer in Loxone sehen darf.

### Schaubilder

![Energie und Heizung](../images/de/diagram-live.jpg)

Ein **Schaubild** zeigt, wohin die Energie fließt: das Haus in der Mitte, PV, Netz, Batterie,
Wallbox und Wärmepumpe drumherum. Oder Heizung und Warmwasser: die Wärmepumpe mit Heizkreis und
Warmwasserspeicher, je über Vor- und Rücklauf mit ihren Temperaturen verbunden; es fließt nur, was
die Wärmepumpe gerade versorgt, und dazu zeigt sie Volumenstrom, Wärmeleistung und COP. Die Räume
erscheinen zusammengefasst („5 von 14 heizen“). Die Punkte auf den Linien laufen in
Flussrichtung, schneller, je mehr fließt; was gerade stillsteht, bewegt sich nicht. Das Haus zeigt, was es insgesamt verbraucht (aus PV,
Netz und Batterie gerechnet); **Sonstiges** daneben, was davon übrig bleibt, wenn die gemessenen
Verbraucher abgezogen sind. **Ein Tippen** aufs Schaubild zeigt statt der Live-Werte, was in den letzten **24 Stunden**,
**7 Tagen**, **30 Tagen** und **12 Monaten** geflossen ist, aus der Statistik des Miniservers
(Zähler-Bausteine mit Statistik); nach dem letzten Zeitraum kommen wieder die Live-Werte.

![Die letzten 24 Stunden](../images/de/diagram-history.jpg)

Schaubilder legt der **Haus-Assistent** an (Windows-App), z. B. „Mach mir ein Energiefluss-Schaubild“:
er sucht die passenden Zähler in Loxone und fragt nach, wenn eine Richtung unklar ist. Auf eine
Seite kommt es im Geräte-Editor mit **+** → **Schaubild**, verschoben und in der Größe geändert wie ein
Datenpanel; an den Griffen gezogen behält es seine Form (mit gedrückter **Umschalttaste** nicht). Wie
beim Datenpanel **Hintergrund** und **Deckkraft**, und unabhängig davon **Mit Titel**.
**Schaubilder …** im Menü zeigt alle mit Vorschau; **Neues Schaubild …** dort öffnet den
Assistenten für ein weiteres:

![Schaubilder](../images/de/diagrams.jpg)

Ein Tippen auf eine Vorschau zeigt das Schaubild groß über das ganze Fenster; dort führt ein Tippen
wie auf einer Seite durch die Zeiträume, **✕** (oder Esc) kehrt zur Liste zurück:

![Ein Schaubild groß](../images/de/diagram-enlarged.jpg)

### Zeitreihen

![Strom und Temperaturen](../images/de/chart.jpg)

Eine **Zeitreihe** zeigt Werte über die Zeit: die Raumtemperaturen der letzten Woche, die Leistung von
PV, Netz und Batterie über den Tag. Jeder Wert ist eine Linie in seiner Farbe, eine Fläche oder ein
**Balken** je Stunde, Tag, Woche, Monat oder Jahr (z. B. kWh pro Tag); Flächen und Balken auch
übereinander gestapelt (z. B. zwei PV-Anlagen), andere Balken stehen nebeneinander. Werte mit
anderer Einheit stehen an einer zweiten Skala rechts, eine dritte und vierte Einheit an einer
weiteren Skala außen daneben. Die Werte kommen aus der **Statistik des Miniservers**: nur was dort
aufgezeichnet wird, lässt sich zeigen (in Loxone Config die Eigenschaft „Statistik“ des Bausteins).

- **Tag**, **Woche**, **Monat**, **Jahr** oben rechts wählen den Zeitraum: die letzten 24 Stunden,
  7 Tage, 30 Tage oder 12 Monate; eine Zeitreihe mit Balken bietet auch **5 Jahre**.
- **Wischen** verschiebt den Zeitraum in die Vergangenheit und zurück; **Jetzt** springt wieder zu
  den aktuellen Werten.
- Eine Zeitreihe bis jetzt **aktualisiert sich selbst**: der Tag alle 5 Minuten, die Woche alle
  15 Minuten, Monat, Jahr und 5 Jahre stündlich. Eine Seite, die gerade nicht zu sehen ist, wartet
  damit, bis sie wieder gezeigt wird.
- **Ein Tippen** zeigt die Werte zu diesem Zeitpunkt; ein zweites Tippen an derselben Stelle blendet
  sie aus.
- **Doppeltippen** vergrößert auf den nächstkürzeren Zeitraum um diese Stelle (aus dem Jahr der
  Monat, aus dem Monat die Woche, aus der Woche der Tag).

![Die Werte zu einem Zeitpunkt](../images/de/chart-crosshair.jpg)

Eine Zeitreihe mit **Balken** zeigt ganze Zeiträume: der letzte Balken ist der heutige Tag (die
laufende Stunde, der laufende Monat) bis jetzt, und beim Wischen bleibt der Zeitraum an ganzen Tagen
(Monaten, Jahren) stehen. Ein Tippen markiert den Tag und zeigt seine Mengen. Wie viel ein Balken
ist, rechnet HouseVis aus einem Zähler (z. B. dem Zählerstand eines Energiezählers: genau wie in
der Loxone-App) oder aus einer Leistung über die Zeit (kW zu kWh).

![Balken: Energie pro Tag](../images/de/chart-bars.jpg)

Zeitreihen legt der **Haus-Assistent** an (Windows-App), z. B. „Mach mir eine Zeitreihe der
Raumtemperaturen“: er sucht in Loxone, was der Miniserver aufzeichnet, und sagt, wo die Statistik
fehlt. Auf eine Seite kommt eine Zeitreihe im Geräte-Editor mit **+** → **Zeitreihe**, mit
**Hintergrund**, **Deckkraft** und **Mit Titel** wie ein Schaubild. **Zeitreihen …** im
Menü zeigt alle mit Vorschau; ein Tippen auf eine zeigt sie groß, **Neue Zeitreihe …** öffnet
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
**Kamera** → die Kamera. Pro Kamera: welche **Kamera**, **Livebild** (sonst **Standbild alle …
Sekunden**, ohne Angabe 30) und **Mit Rahmen und Titel**. Die Vorschau zeigt immer ein Standbild.

![Eine Kamera auf einer eigenen Seite](../images/de/camera-page.jpg)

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
