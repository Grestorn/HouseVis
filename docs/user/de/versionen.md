# Versionen

[← Übersicht](README.md) · [English](../en/versions.md)

Was sich in jeder Version für dich geändert hat. Das Plugin mit der App zusammen aktualisieren
(`/plugin marketplace update housevis`, [Kapitel 2](2-hausmodell.md)).

## 1.3.0

- **Kacheln mit Bedienelementen:** Ein Datenpanel heißt jetzt **Kachel**. Sie kann auch **Schalter** und
  **Taster** aus Loxone enthalten (auf Wunsch mit Nachfrage) und Tasten, die die Steuerung eines Raums
  oder des ganzen Hauses öffnen, z. B. für ein Tablet in diesem Raum: im Geräte-Editor über das **+** neben **Einträge**
  ([Kapitel 3](3-app-benutzen.md#kacheln)). Die App auf Tablet und Handy braucht dafür ebenfalls 1.3.0.
- **Schriften:** Schriftart, Stärke, Kursiv und Farbe lassen sich ändern: für die **Raumnamen** im
  Ansichten-Editor unter **Darstellung** (dort auch die Größe), für **Uhr**, **Datum**, Kachel (Werte und Namen getrennt) und
  Wettervorhersage im Geräte-Editor, jeweils über **Schrift …**. Eine Schriftart für das ganze Haus
  steht in den **Globalen Einstellungen**, eine für ein einzelnes Gerät im Geräte-Editor unter
  **Standardschrift …** ([Kapitel 3](3-app-benutzen.md#schriften)). Die App auf Tablet und Handy braucht dafür ebenfalls 1.3.0.
- **Panele kopieren:** Im Geräte-Editor lassen sich mehrere Panele auswählen (Strg+Klick), kopieren,
  ausschneiden, einfügen, duplizieren und auf andere Geräte übernehmen, auch zwischen zwei geöffneten
  HouseVis mit demselben Haus. Kacheln und Wettervorhersagen haben dafür einen **Namen**; eine Kamera
  lässt sich pro Seite nur noch einmal hinzufügen ([Kapitel 3](3-app-benutzen.md#seiten-und-geräte)).
- **Desktop-App und Tablet müssen nicht mehr zusammen aktualisiert werden:** Ab dieser Version lädt
  die App auf Tablet und Handy auch Dateien einer neueren Desktop-App. Was sie noch nicht kennt,
  lässt sie weg und sagt es; nach ihrem Update erscheint alles, ohne die Datei neu zu laden.
- **Ansichten-Editor:** Zweimal kurz nacheinander gespeichert, konnte ein veralteter Stand der Ansicht
  zurückkommen.
- **Hinweis „wall … does not exist (any more)“:** Seit 1.2.3 konnte er ohne Änderung am Haus erscheinen.
  Die Einstellung einer solchen Wand wirkt jetzt wieder.
- **Ein Haus, das seit 1.2.3 nicht mehr geladen wurde:** Reichte ein Fenster oder Durchgang über die Ecke des
  Raums hinter seiner Wand hinaus, wurde das Haus abgelehnt („start“ und „end“ lie on no edge …). Es lädt wieder.
- **Raumnamen an einer Wand**, die nur auf einem Teil ihrer Länge an einen anderen Raum grenzt, bleiben,
  wo du sie hingesetzt hast; seit 1.2.3 konnten sie an ihren automatischen Platz zurückspringen.
- **Haus-Assistent:** Ein eingegebener Schlüssel wird geleert, wenn du einen anderen Anbieter wählst.
  Eine abgebrochene Antwort von Gemini oder OpenAI wird als solche gemeldet.
- **iPad und iPhone, beobachtete Konfigurationsdatei:** Die App konnte eine Datei, die eine Sync-App
  wie QFile Pro ersetzt, bis zum Neustart verlieren; eine wahrscheinliche Ursache ist behoben. Der
  Hinweis kommt jetzt nur, wenn die Datei länger fehlt, nennt den Grund und geht von selbst, sobald
  sie wieder da ist.
- **Android-App im offenen Test bei Google Play:** Jeder kann mitmachen, ohne Anmeldung per Mail
  ([Kapitel 1](1-installation.md#android-tablet)).
- **Die Apps für Mac, iPad und iPhone sind keine Beta mehr:** Der Hinweis neben der Version unter
  **Über HouseVis …** entfällt.

## 1.2.3

- **Haus-Assistent mit einem lokalen Modell:** Mit Ollama auf deinem Rechner (Adresse
  `http://localhost:11434`) bleibt das Schlüsselfeld leer; nichts verlässt den Rechner
  ([Kapitel 2](2-hausmodell.md)).
- Der Menüpunkt heißt jetzt **Haus-Assistent (KI) …**.
- **Claude Sonnet 5.6 ist das empfohlene Modell des Haus-Assistenten:** Am Demo-Haus so genau wie Opus,
  zu einem Drittel der Kosten (ca. €2,50 für das Haus aus seinen Plänen) und doppelt so schnell.
- **Fenster in einer teils außen liegenden Wand:** Ein Fenster in einer Wand, die nur auf einem Teil
  ihrer Länge außen liegt (daneben grenzt ein anderer Raum an), war von außen nicht zu sehen.
- **Andere Anbieter für den Haus-Assistenten zur Auswahl:** OpenAI, Google Gemini, OpenRouter, Moonshot (Kimi), Z.ai (GLM),
  MiniMax, Alibaba (Qwen), DeepSeek und Ollama, mit vorgegebener Adresse und Link zur Schlüsselseite.
- **Ein zu langes Gespräch wird verständlich gemeldet:** Passt es mit allen angesehenen Plänen nicht mehr
  in das Kontextfenster des Modells (etwa eines lokalen), sagt der Assistent das, statt einer
  technischen Fehlermeldung.
- **Ein abgelehnter API-Schlüssel wird gemeldet:** Der Assistent fragt dann gleich nach einem neuen,
  statt nur das Modell nicht wählen zu lassen.
- **Luftfeuchte neben Balken und Thermometer:** ein bis zur Feuchte gefüllter Tropfen, Bernstein bei
  zu trocken, Hellblau bei gut, Violett bei zu feucht ([Kapitel 3](3-app-benutzen.md)).
- **HouseVis für iPad und iPhone gibt es im App Store:** ohne Anmeldung bei TestFlight
  ([Kapitel 1](1-installation.md#ipad-und-iphone)).
- **Die Desktop-App ohne Hausmodell verlinkt die Website** www.housevis.de mit der Anleitung (auf
  Tablet und Handy seit 1.2.1).

## 1.2.2 (nur Tablet und Handy)

- **Konfiguration entfernen …** im Menü von Tablet und Handy: zurück zum Startbildschirm, ohne die
  App zurückzusetzen; die Anmeldung am Miniserver und die Einstellungen bleiben.

## 1.2.1 (nur Tablet und Handy)

- **Ohne Konfiguration führt die App zur Website:** Startet die App auf Tablet oder Handy noch ohne
  Haus, zeigt sie groß einen Link zu www.housevis.de mit der Anleitung und der Desktop-App, mit der
  du die Konfiguration anlegst; die Desktop-App ohne Hausmodell verlinkt dort die Anleitung.
- **Das Demo-Haus zuerst:** Der Startbildschirm von Tablet und Handy sagt in einem Satz, was
  HouseVis tut, und bietet das Demo-Haus als Hauptknopf an; das Laden einer eigenen Konfiguration
  folgt darunter.

## 1.2.0

**Wichtig fürs Tablet:** eine Konfiguration mit einem Datenpanel-Wert, der nur unter einer Bedingung
erscheint oder aus einer Vorhersage kommt, einer Zeitreihe mit Prognose, mehr als 8 Werten oder
einem Zeitraum mit neuem Namen oder Farben nach Wert (vom Assistenten ab 1.2.0),
einer Wettervorhersage, einer Seite mit verknüpften Zeitreihen, einem Gerät mit ausgeschalteter
**Haussteuerung zulassen**, einem Raum mit Schaltern oder einer Steuerung fürs ganze Haus lädt nicht
in einer App vor 1.2.0. Aktualisiere die App auf dem Tablet zusammen mit der Desktop-App, bevor du
sie exportierst.

**Neu: Mac und iPad (Beta)**
- **HouseVis für macOS:** die Desktop-App wie unter Windows, mit Editoren und Haus-Assistent, für
  Apple Silicon und Intel ([Kapitel 1](1-installation.md#macos)). Signiert und von Apple
  geprüft. Noch Beta: bisher nur auf einem gemieteten Mac in der Cloud ausprobiert.
- **HouseVis fürs iPad:** die Tablet-App wie unter Android, über TestFlight
  ([Kapitel 1](1-installation.md#ipad-und-iphone)). Noch Beta.

**Haussteuerung**
- Ein Tippen auf ein Fenster mit Beschattung bietet Auf, Ab, Stopp, Beschatten und Loxones
  Automatik an, eines mit eigenem Antrieb (Dachfenster, Garagentor) Öffnen und Schließen; das
  Fenster leuchtet dabei auf.
- Ein Tippen auf einen Raum (Boden, Wand oder Temperatur) zeigt dessen Licht, Klima, Anwesenheit,
  Musik und Beschattung, dazu Schalter, die der Assistent auf Wunsch einträgt; „Raum verlassen“
  schaltet auch das Licht aus.
- Eine Sauna (Ein, Aus mit Trocknung, Temperatur, Timer, mit Verdampfer Feuchte und Programm) und
  per Tippen auf ihre Anzeige der Lademodus einer Wallbox.
- Ein Tippen auf das Haus selbst zeigt die Steuerung für das ganze Haus (Licht, Musik, Beschattung,
  Schalter wie „Haus verlassen“).
- Im Geräte-Editor **Haussteuerung zulassen** je Gerät.

**Groß anzeigen**
- **Schaubilder:** ein Tippen zeigt ein Schaubild über das ganze Fenster; die Zeiträume
  (24 Stunden bis 12 Monate) wählen dort Knöpfe, auf der Seite bleibt es live.
- **Wettervorhersage:** ein Tippen zeigt den ganzen Verlauf, jede Stunde im Detail, Hinweise auf
  Regen, Frost, Wind und Hitze und je Tag auch den erwarteten PV-Ertrag.
- **Kameras:** ein Tippen zeigt eine Kamera über das ganze Fenster, live, wenn sie ein Livebild hat.
- **Zeitreihen:** das Lupen-Symbol zeigt eine Zeitreihe über das ganze Fenster, mit Zeitraum,
  Wischen und Tippen wie auf der Seite.

**Zeitreihen**
- **Verknüpfen:** auf einer Seite gehen alle Zeitreihen gemeinsam – Zeitraum, Wischen, **Jetzt**
  und das Tippen auf einen Zeitpunkt; untereinander stehende zeigen denselben Zeitpunkt an
  derselben Stelle (Einstellung der Seite im Geräte-Editor).
- **Zeiträume nach Einheit:** **Stunde**, **Tag**, **Woche**, **Monat**, **Jahr** zeigen je zwei
  davon (Stunden über 2 Tage … Monate über 2 Jahre, Jahre über 10 Jahre), so steht heute neben
  gestern und dieser Monat neben dem vorigen. Vorhandene Zeitreihen übernehmen das von selbst.
- **Zoomen** mit dem Mausrad und mit zwei Fingern: mehr oder weniger Zeit in derselben Einheit.
- **Farbe nach Wert:** ein Wert färbt sich nach seiner Höhe, z. B. der Strompreis von Dunkelblau
  bis Rot oder die Außentemperatur von Violett bis Rot (über den Assistenten).
- **Skalen mit Mindestbereich:** eine Skala mit Wert und „automatisch“ zeigt mindestens diesen
  Bereich und wächst nur, wenn die Werte darüber hinausgehen (z. B. außen -10 bis 35 °C).
- **Bis zu 10 Werte** in einer Zeitreihe (bisher 8).

**Prognosen und Datenpanels**
- **Prognosen in Zeitreihen:** Strompreis (und die vom Optimierer geplanten Stunden),
  PV-Erzeugung und die Vorhersage des Loxone-Wetterdiensts, vom Miniserver; der Zeitraum reicht
  über jetzt hinaus, eine Linie markiert jetzt. Das Demohaus zeigt sie auf einer Seite „Prognose“.
- **Wettervorhersage auf einer Seite:** die kommenden Stunden oder Tage des Loxone-Wetterdiensts,
  je mit Symbol, Temperatur und Regen.
- **Vorhersagewerte in Datenpanels:** die günstigste Stunde, die noch kommt, die nächste geplante
  Stunde, PV für den Rest des Tages, die Temperatur in einigen Stunden, wann der Regen beginnt.
- **Datenpanels zeigen Werte nur, wenn nötig:** je Wert **Zeigen** „Immer“ oder nur solange er =,
  ≠, > oder < einem Text oder einer Zahl ist, z. B. nur, wenn in den nächsten zwei Stunden Regen
  kommt; ein Panel ohne sichtbaren Wert verschwindet, z. B. eine rote Warnung, solange Loxone einen
  Notstrom-Betrieb meldet.

**Behoben**
- Die Wettervorhersage zeigte mit einem echten Miniserver nur die aktuelle Stunde.
- Die Farbe des Hintergrunds war im Geräte-Editor kaum zu sehen.
- Eine Ansicht mit vielen Lichtquellen war auf manchen Tablets ganz durchsichtig: sie zeichnet dort
  jetzt einfache Beleuchtung und sagt es.

## 1.1.0

**Wichtig fürs Tablet:** eine Konfiguration mit einem Schaubild, einer Zeitreihe oder einer Ansicht mit Balken, Thermometer oder eingefärbtem Boden lädt nicht in einer App vor 1.1.0.
Aktualisiere die Android-App zusammen mit der Windows-App, bevor du sie exportierst.

**Schaubilder und Zeitreihen**
- **Energiefluss, Heizung und Warmwasser als Schaubild:** das Haus in der Mitte mit PV, Netz,
  Batterie, Wallbox und Wärmepumpe, die Flüsse in Bewegung, den Verbrauch des Hauses rechnet
  HouseVis selbst aus; oder die Wärmepumpe mit Heizkreis und Warmwasserspeicher über Vor- und
  Rücklauf, mit Volumenstrom, Wärmeleistung und COP. Ein Tippen zeigt, was in 24 Stunden, 7 und 30 Tagen und 12 Monaten
  geflossen ist, aus der Statistik des Miniservers. Der Haus-Assistent legt sie an, im
  Geräte-Editor kommen sie auf eine Seite, **Schaubilder …** im Menü zeigt alle, ein Tippen auf
  eines zeigt es groß. Das Demo-Haus hat
  eine Seite „Energie“.
- **Mehr in den Schaubildern:** bis zu 24 Verbraucher, auch in Gruppen (z. B. zwei Wallboxen unter
  „Laden“); was die gemessenen Verbraucher nicht erklären, zeigt ein Knoten „Sonstiges“. Die
  Wärmepumpe leuchtet rot, solange sie läuft, und das Heizungs-Schaubild zeigt auch die Lüftung mit
  Luftmenge und Lüfterstufe.
- **Zeitreihen:** Werte über die Zeit aus der Statistik des Miniservers, als Linien oder gestapelte
  Flächen an bis zu zwei Skalen, z. B. die Raumtemperaturen oder PV, Netz und Batterie. Tag, Woche,
  Monat oder Jahr wählen, wischen geht in der Zeit zurück, Doppeltippen vergrößert, Tippen zeigt die
  Werte. Der Haus-Assistent legt sie an, **Zeitreihen …** im Menü zeigt alle; das Demo-Haus hat eine
  Seite „Zeitreihen“.
- **Werte aus Stats4Lox:** Zeitreihen zeigen auch, was Stats4Lox auf dem LoxBerry aufzeichnet.
  Einmal pro Gerät unter **Stats4Lox …** einrichten; HouseVis speichert nur das Passwort eines
  eigenen Benutzers, der nur lesen darf.
- **Balken in Zeitreihen:** Mengen je Stunde, Tag, Woche, Monat oder Jahr, z. B. kWh pro Tag aus
  den Zählern, gestapelt oder nebeneinander, mit Umriss und wahlweise gefüllt; dazu der Zeitraum
  **5 Jahre**. Das Demo-Haus hat eine Seite „Bilanz“.
- **Berechnete Reihen und gestrichelte Linien in Zeitreihen:** eine Reihe kann mehrere Zähler
  zusammenzählen (die Haushaltsgeräte als eine) oder von einer Summe abziehen (den Verbrauch, den
  kein Zähler misst), wie in Grafana; ein Sollwert lässt sich gestrichelt neben dem Istwert zeichnen; eine dritte und vierte Einheit
  bekommt eine eigene Skala außen neben der ersten.

**Geräte-Editor**
- **Gerät exportieren …** ist auch bei ungespeicherten Änderungen bedienbar und fragt, ob vorher
  gespeichert werden soll.
- **Alle Geräte exportieren:** jedes schon einmal exportierte Gerät mit einem Klick wieder in seine
  Datei.
- Der Export überschreibt nicht mehr die Datei eines anderen Geräts; auf dem Tablet zeigt das Menü
  unter **Konfiguration laden …**, welches Gerät aus welcher Datei geladen ist.
- Elemente auf einer Seite dürfen bis zu 2 % der Seite klein sein (bisher 5 %), z. B. ein flaches Datenpanel.
- **Neu vom Miniserver laden** in der Datenpunkt-Liste: gerade in Loxone Config angelegte Bausteine,
  ohne neu zu verbinden.
- **Hintergrund nach Wahl:** Datenpanels, Schaubilder und Zeitreihen mit eigener Farbe und Deckkraft des
  Hintergrunds; der Titel lässt sich unabhängig davon ein- und ausschalten.
- **Schaubilder behalten ihre Form,** wenn sie an den Griffen größer oder kleiner gezogen werden; mit
  der Umschalttaste frei.
- **Seiten ins Hochformat kopieren:** beim Kopieren auf ein Gerät mit getrennten Seiten für Quer- und
  Hochformat wählst du das Format (oder beide), auch auf demselben Gerät; die Rückfrage vor dem
  Überschreiben nennt es.

**Ansichten-Editor**
- **Aufgebaut wie der Geräte-Editor:** links Ansichten, Kamera und Einstellungen, daneben die
  gewählte Einstellung, die Knöpfe über die ganze Breite unten.
- **Neue Ansicht** mit **+**; Kopieren und Löschen direkt neben jeder Ansicht in der Liste.
- **Klimapanel, Statussymbole und Raumnamen** lassen sich je Ansicht ausblenden (die ersten beiden
  unter **Zustandsanzeigen**, die Namen unter **Darstellung**) und werden mit der Ansicht
  gespeichert (bisher ein Schalter nur für den Editor).
- **Temperatur ohne Zahlen:** je Ansicht als **Balken**, **Thermometer** oder **eingefärbter
  Boden** statt des Klimapanels, auf einer festen Skala von Blau bis Rot, der Strich beim Soll;
  antippen zeigt das Klimapanel. Die Symbole für Modus, Heizen und Kühlen lassen sich getrennt
  ausblenden.
- **Pulsieren bei Anwesenheit** je Ansicht stärker, schwächer oder aus; es steht wie die Farbe offener Fenster und Türen unter **Zustandsanzeigen**.

**Haus-Assistent**
- Der Bereich des Assistenten steht jetzt links, seine Knöpfe laufen wie in den Editoren über die
  ganze Breite unten; das Hauptmenü ist ausgeblendet, solange er offen ist.

**Menü**
- Die Geräte stehen in einem Untermenü unter **Gerät: …** statt einzeln im Menü.
- Ansichten, Schaubilder und Zeitreihen sind überall nach Titel sortiert.

**Korrekturen**
- **Tablet und Handy:** eine abgelehnte Konfigurationsdatei mit langer Fehlerliste verdeckt nicht mehr
  den Bildschirm: die Liste scrollt, der Hinweis lässt sich schließen, und das Menü öffnet sich darüber,
  um eine andere Datei zu wählen.
- **Tablet:** die Loxone-Seite rutscht nicht mehr gelegentlich nach oben, sodass ihre Kopfzeile verschwand.

## 1.0.0

Die erste Version für alle: die Downloads liegen jetzt frei zugänglich auf
[www.housevis.de](https://www.housevis.de/download/), und Installer und App für Windows sind
signiert (Herausgeber „Martin Korndörfer"). Die Android-App ist im Google Play Store im Test:
anmelden auf der Download-Seite. Die Tablet-App bietet das Demo-Haus beim ersten Start an und, wie
die Windows-App, jederzeit unter **Vorführungen …**. Neu seit der Beta 0.9.5:

**Wichtig fürs Tablet:** Eine Konfiguration mit einer Gaube, einem Krüppelwalmdach, einem Raum,
der über zwei Geschosse offen ist, einer Innentür, einer Treppe, einem Geländer, einem Raum ein paar Stufen tiefer, einem Gelände am Hang oder einer schrägen Form außerhalb des Hauses lädt nicht in einer App vor 1.0.0. Die Android-App zusammen mit der Windows-App
aktualisieren, bevor du so eine Konfiguration exportierst.

**Räume**
- **Innentüren, Durchgänge und Glaswände:** Türen zwischen Räumen, offene Durchgänge ohne Tür,
  Glaswände und Glastüren, auch rahmenlos (die Glasfront einer Sauna), in den Wänden beider Räume,
  sobald einer davon aufgeschnitten ist; der Skill liest sie aus den Grundrissen.
- **Räume über zwei Geschosse:** Ein Raum kann bis in die Geschosse darüber offen sein (ein
  Luftraum über dem Wohnzimmer, eine zweigeschossige Diele oder ein Erker): kein Boden darüber,
  seine Wände bis zur Decke oder zum Dach des obersten Geschosses, Fenster so hoch wie in der
  Ansicht. Eine Ansicht nur mit dem unteren Geschoss zeigt ihn als gewöhnlichen Raum; seine
  Anzeigen bleiben in der üblichen Höhe. Die Modellprüfung streicht ihn im oberen Plan durch;
  Skill und Assistent kennen ihn.
- **Treppen:** Treppen zwischen Geschossen, beschrieben über ihre Lauflinie wie im Grundriss
  (gerade, L- oder U-förmig, mit Podest oder gewendelt), als massive Stufen gezeigt, wenn ihr Raum
  aufgeschnitten ist, mit ihrem Treppenauge im Geschoss darüber. Die Modellprüfung gibt Steigung
  und Auftritt wie die Treppenbeschriftung eines Plans aus und zeichnet die Treppe; Skill und
  Assistent kennen sie.
- **Geländer:** aus Glas, mit Stäben oder als geschlossene Brüstung, an der Kante einer Galerie,
  um einen Balkon oder an einer Treppe (ihrer Steigung folgend). Ein Galeriegeländer öffnet die
  Wand, die an der Kante stand, sodass man in die Diele darunter sieht.
- **Versetzte Ebenen:** ein Raum ein paar Stufen tiefer oder höher (ein abgesenktes Wohnzimmer)
  mit seinen Stufen; seine Decke bleibt, wo sie ist. Am Hang listet die Modellprüfung die Wände im
  Erdreich und nennt Fenster und Türen unter dem Gelände ohne Lichtschacht, für ein Hanggeschoss.
- **Außen in jedem Winkel:** Terrassen, Wege, Lichtschächte, Stufen, Vordächer und Wintergärten
  können jede Form haben, nicht nur Rechtecke, und die Grundstücksgrenze darf schräg verlaufen;
  das Gelände schließt sauber an ein gedrehtes Gartenhaus an.

**Dach**
- **Krüppelwalmdächer:** Ein Satteldach, dessen Giebelwände unterhalb des Firsts in einem kleinen
  Walm enden, an einem oder beiden Enden; Skill und Assistent kennen es.
- **Gauben:** Schlepp- und Giebelgauben auf einer Dachfläche, beschrieben über ihre Front; das Dach
  ist unter ihnen ausgeschnitten, der Raum darunter bekommt ihre Decke, die Fenster in ihrer Front
  sind gewöhnliche Fenster mit Datenpunkten und Beschattung. Dach und Wände können eigene Farben
  haben (Wangen in Schiefer oder Zink). Die Einstellung einer Ansicht fürs Dach gilt auch für
  seine Gauben.
- **Erker:** Ein Erker vor einem Giebel nimmt den Giebel nicht mehr mit nach außen (der Giebel
  blieb offen); die Modellprüfung warnt vor einem Erker unter der Traufe, wo das Dach niedriger
  ist als seine Wände. Skill und Assistent wissen, wie Erker und Gauben modelliert werden.

**Außenanlagen**
- **Grundstücke am Hang:** Das Gelände kann den Höhenkoten des Lageplans folgen statt einer Höhe;
  Terrasse, Zufahrt oder ein Sitzplatz lassen sich als ebene Flächen in den Hang setzen, mit
  sichtbaren Stützkanten. Lichtschächte, Gartenleuchten und der Mast der Wetterstation stehen auf
  dem Hang. Die Modellprüfung zeichnet die Höhenkoten in den Plan; Skill und Assistent kennen es.

**Kameras und Tablet**
- Die Standbilder neben dem Haus lassen die Tablet-App nicht mehr wachsen, bis Android sie
  schließt (ein Bild alle 5 s kostete etwa 57 MB pro Minute).
- Kamera-Anmeldungen aus den ersten Kamera-Versionen gelten weiter (nach einem Update standen alle
  Kameras als abgemeldet da).
- Die **Loxone-Seite bleibt angemeldet:** einmal direkt auf ihr anmelden, danach meldet HouseVis
  sie mit einem Token selbst an – ohne Kennwort und ohne Anmelde-Mail des Miniservers.
- Die **Loxone Intercom** braucht keine eigene Anmeldung mehr: HouseVis holt ihr Bild mit seiner
  Anmeldung am Miniserver, ohne Kennwort. Seit Loxone 17.3 schickte der Miniserver sonst bei jedem
  Bild eine Anmelde-Mail. Ein gespeichertes Intercom-Kennwort wird gelöscht.
- Solange der Bildschirm abgedunkelt ist, weil niemand da ist, pausiert die App: kein Neuzeichnen,
  keine Wetteranimation, keine Kamerabilder; bei Berührung geht es weiter.

**Demohaus und Assistent**
- Das Demohaus ist jetzt ein glaubwürdiges Familienhaus: ein T-förmiger Grundriss mit Keller zum
  Garten hin, offener Treppe, Galerie, Wohnzimmer zwei Stufen tiefer, Wintergarten, Dachterrasse
  über der Garage und Pool. Die Vorführungen und Bilder zeigen das neue Haus.
- **Vorführungen …** ist aufgeräumt: ohne „Demo-Haus ansehen“ (bleibt auf dem Startbildschirm) und
  Rundflug; in der Wetter-Demo zeigt ein Klick aufs Haus den nächsten Wettertyp.
- Skill und Assistent halten das Modell ruhig: Möbel, zusätzliche Leuchten, Treppen, Geländer und
  Kleinteile nur, wo du sie willst; sie bieten sie an, statt sie einfach hinzuzufügen. Jedes
  solche Teil bekommt eine eigene Markierung („Sofa Wohnzimmer“), damit du es in einer Ansicht
  einzeln oder mit allen seiner Art ausblenden kannst.
- Der Haus-Assistent zeigt im Gespräch die Bilder, die Claude sich ansieht (Planausschnitte,
  gerenderte Ansichten); sein Bereich ist breiter.
- Ein neues Haus bekommt beim ersten Speichern drei Ansichten mit je einer Seite: Alle Räume,
  Außenansicht und Glasmodell (ohne Werte), dazu eine Seite mit der Loxone-Oberfläche.

**Loxone-Seite**
- **Bei Türklingel zur Loxone-Seite** (Geräteeinstellung, von Anfang an ein): klingelt es an einer Loxone Intercom,
  zeigt das Gerät seine Loxone-Seite mit dem Türdialog und weckt einen abgedunkelten Bildschirm;
  nach dem Klingeln geht es zur vorigen Seite zurück.
- Ein neues Gerät im Geräte-Editor beginnt nicht mehr leer: mit einer Seite mit dem Haus und einer
  Loxone-Seite.
- Wer bei **Loxone-UI-Anmeldung …** speichert und auf dem Gerät noch keine Loxone-Seite hat,
  bekommt eine (Windows); die Anmeldung wird dort gleich ausprobiert.

## 0.9.5

**Wichtig fürs Tablet:** Eine Konfiguration mit einer Kamera, PV-Modulen, einem Dach mit L-, T-
oder U-Umriss, Raumfeuchte oder einem Wert an einem Indikator lädt nicht in einer App vor 0.9.5.
Die Android-App zusammen mit der Windows-App aktualisieren, bevor du so eine Konfiguration
exportierst.

**Kameras**
- **Kamerabilder auf einer Seite:** neben dem Haus ein Standbild, das alle paar Sekunden erneuert
  wird, auf einer Seite mit Kameras das Livebild. Reolink-Kameras (Stand- und Livebild), die
  **Loxone Intercom** (2. Generation) über den Miniserver, andere Kameras mit Standbild.
  Eingerichtet unter Menü → **Kameras …**, mit dem Geräte-Editor auf eine Seite gelegt
  ([Kapitel 3](3-app-benutzen.md#kameras)). Das Demohaus hat eine Kamera zum Ausprobieren.

**Hausmodell (aus dem Beta-Feedback)**
- **PV-Module** auf dem Dach: Claude zeichnet sie nach Dachfotos oder Drohnenaufnahmen; ein
  Indikator über jedem Feld kann zeigen, was es gerade liefert ([Kapitel 2](2-hausmodell.md)).
- **Dächer mit L-, T- oder U-Umriss** sind jetzt ein Dachteil, mit Graten und Kehlen, wo sie
  hingehören; die Dachstücke eines älteren Modells fasst Claude auf Wunsch zu einem zusammen.
- **Raumfeuchte** in der kleinen Zeile unter der Temperatur, neben der Solltemperatur, beide mit
  einem Symbol, das du unter **Globale Einstellungen …** ändern oder abschalten kannst.
- **Werte an Indikatoren:** Ein Indikator kann einen Wert aus Loxone mit Einheit zeigen, z. B. die
  Temperatur des Teichs oder die Leistung der Wärmepumpe.
- **Alle 2.030 Lucide-Symbole** in der Symbolauswahl: die Hausgruppen zuerst, der Rest unter
  **Weitere Gruppen …**.
- Der KI-Assistent und der Skill platzieren Beschriftungen und Indikatoren in einer Ansicht nach
  Augenschein der gerenderten Seite.
- Die Modellprüfung warnt nicht mehr beim inneren Ende eines Zwerchgiebels, das ins Hauptdach
  läuft.

**Korrekturen**
- Windows: **Alt** blendet keine Menüleiste mehr ein (Alt+Klick im Ansichten-Editor geht wieder).
- Ansichten-Editor: Wände, die ein inaktiver Raum hinter einer Öffnung zeichnet (die Seitenwand
  hinter dem offenen Garagentor), lassen sich anklicken.
- Geräte-Editor: Alle Seiten auf ein Gerät mit nur einer Ausrichtung kopieren behält die Seiten
  dieser Ausrichtung.
- Formate mit Breite (`%5.1f`, `%02d`) werden formatiert angezeigt.
- Android: Textfelder in Dialogen bleiben über der Bildschirmtastatur.

## 0.9.4

**Wichtig fürs Tablet:** Eine Konfiguration mit einem Datenpanel oder einem Bodeneinbaustrahler
lädt nicht in einer App vor 0.9.4. Die Android-App zusammen mit der Windows-App aktualisieren,
bevor du so eine Konfiguration exportierst.

**Seiten und Geräte**
- **Datenpanels:** beliebige Werte aus Loxone auf einer Seite (PV-Leistung, Netzbezug, Batterie
  …), je Wert mit Symbol, Name und dem Format, das Loxone angibt; im Geräte-Editor aus der Liste
  der Werte des Miniservers gewählt, nach Raum und Kategorie gefiltert und durchsuchbar
  ([Kapitel 3](3-app-benutzen.md#kacheln)).
- **Geräte-Editor aufgeräumt:** Geräte, Seiten und Panele in drei Spalten; das **+** öffnet eine
  Auswahl (HouseVis- oder Loxone-Seite; Ansicht, Uhr, Datum oder Datenpanel); Panele klappen auf
  und zu; die Panel-Liste ist die Reihenfolge von vorn nach hinten, Pfeile schieben eins nach vorn
  oder hinten. **Quer/Hoch getrennt** ist jetzt eine Einstellung des Geräts.

**Hausmodell mit anderen KI-Modellen**
- **KI-Assistent mit DeepSeek:** Neben einem Anthropic-Schlüssel nimmt der Assistent auch einen
  anderen Dienst mit Anthropics API, z. B. DeepSeek (`deepseek-flash`, sein Modell, das Pläne sehen
  kann): im Schlüssel-Formular das Häkchen setzen, Adresse, Modell und Schlüssel eintragen. Von uns
  nicht getestet; Kosten werden dann nicht angezeigt.
- **Der Skill für Codex, Gemini CLI und Mistral Vibe:** Den Hausmodell-Skill gibt es auch als
  einfachen Skill-Ordner für diese Agenten ([Kapitel 2](2-hausmodell.md#andere-ki-agenten-codex-gemini-cli-mistral-vibe));
  von uns nicht getestet.
- Seine Befehle stehen in PowerShell-Schreibweise, der Shell dieser Agenten unter Windows; ein
  Ordner `plans\` in einer Kopie dieses Repositorys bleibt aus Git heraus.

**Aus den ersten Rückmeldungen**
- **Bodeneinbaustrahler** als eigene Leuchtenart: in Boden oder Terrasse eingelassen, strahlt nach
  oben (Fassade, Säule, Baum).
- **Räume ohne Datenpunkte** nennt die Prüfung des Modells; ist der Assistent mit dem Miniserver
  verbunden (oder liegt beim Skill die `loxone-inventory.json` dabei), warnt sie bei jedem, dessen
  Loxone-Raum Licht, Raumregler oder Präsenz hat: ein Raum, der dunkel bleibt, weil seine
  Verknüpfung verloren ging, fällt so sofort auf.
- **KI-Assistent:** Fehlermeldungen sagen, wie es richtig geht (z. B. die kleingeschriebene Id,
  `lightColor` als Liste für mehrere Lichtsteuerungen eines Raums); eine Änderung, die Datenpunkte
  entfernt, meldet das sofort. Die Testbilder brechen beim Start nicht mehr so leicht ab
  („Starting the capture window did not finish"): mehr Zeit und ein zweiter Versuch.
- Der Skill fragt bei Fotos ohne Seitenangabe gleich nach Seite und Standort, prüft nach einer
  abgelehnten Änderung, ob alles angekommen ist, und nimmt mehrere Lichtsteuerungen eines Raums
  zusammen.
- **Mähroboter, Saugroboter und Kameras** bietet der Skill als Symbol an ihrem Platz an (Ladestation,
  Tor), mit ihrem Zustand: mäht, lädt, Störung, Klingel.

## 0.9.3

**Wichtig fürs Tablet:** Eine Konfiguration mit den neuen Symbolen (aus einem anderen Satz, mit
Farbe, oder eine Seite ohne Symbol) lädt nicht in einer App vor 0.9.3. Die Android-App zusammen mit
der Windows-App aktualisieren, bevor du so eine Konfiguration exportierst. Unveränderte
Konfigurationen laden weiter auch in älteren Apps.

**Das Haus ansehen**
- **Vorführungen …** (Menü): die Filme des Demo-Hauses aus dem Forum laufen in der App, dazu
  eigene für dein Haus, die der KI-Assistent anlegt, mit ausgedachten oder den aktuellen Werten;
  „Dauerschleife" lässt sie endlos laufen. Ersetzt Demo, Wetter-Demo und Vorführung im Menü.
- **Raumnamen auf dem Boden:** Ansichten, die von oben auf ein Stockwerk schauen, legen Namen von
  selbst auf den Boden, wo keine Wand sie gut zeigt; im Ansichten-Editor lässt sich ein Name auf
  den Boden ziehen und zurück.
- **Dachschrägen** erscheinen nur noch, wo man sie von innen sieht; von oben springt die Schräge
  nicht mehr von einer Seite auf die andere.
- Fenster und Türen in massiven Außenwänden haben keinen verschobenen zweiten Rahmen mehr.
- Fenster und Rollläden bewegen sich bei jeder Bildrate gleich schnell (auf dem Tablet waren sie
  zu langsam).

**Seiten und Einstellungen**
- **Symbole aus drei Sätzen** für Seiten und Anzeigen: Fluent Emoji farbig oder einfarbig, Lucide;
  einfarbige in einer Farbe deiner Wahl; eine Seite kann ohne Symbol auskommen. Ein Auswahlfenster
  mit Gruppen und Suche für beides.
- Geräte-Editor: **Seiten auf ein anderes Gerät kopieren** (Rechtsklick auf eine Seite, oder auf
  ein Gerät für alle seine Seiten); je Ansicht auf einer Seite **Temperaturen und Anzeigen
  ausblenden** oder ihre **Größe** (30–150 %) ändern; die Vorschau passt auch für Hochformat-Seiten.
- **Globale Einstellungen** in zwei Seiten (Optionen, Symbole); neu: die **Größe der
  Loxone-Seite** (Standard 90 %), damit z. B. der Ambient-Modus der Loxone-App Platz hat.
- Menü in Gruppen; „Haus-Assistent …" heißt jetzt **KI-Assistent …**.
- **Gerät exportieren …** schlägt den Ordner des letzten Exports vor.

**Android-Tablet**
- **Vollbild:** Statusleiste und Navigationstasten sind ausgeblendet (ein Wisch vom Rand zeigt sie
  kurz).
- **Die geladene Konfigurationsdatei wird beobachtet:** ändert sie sich (z. B. durch ein
  Sync-Programm wie QFile Pro), liest die App sie von selbst neu ein. „Konfiguration wird
  geladen …" deckt das Laden ab.
- **Einstellungen …** (Menü): Sprache und Größe der Loxone-Seite nur für dieses Tablet.
- Loxone-UI-Anmeldung: nach dem Speichern meldet sich die Loxone-Seite gleich an; das Kennwort
  lässt sich vor dem Senden anzeigen.

## 0.9.2

**Hausmodell**
- **Satteldach aus zwei Pultdächern** (der Behelf für ungleiche Überstände vor 0.9.1): die Giebel
  sind wieder geschlossen, die Meldung „gable stays open" kommt nicht mehr; der Skill bietet an,
  sie zu einem Satteldach zusammenzufassen. Wo die Meldung noch erscheint, sagt sie das: den Skill
  bitten, die beiden zusammenzufassen.

## 0.9.1

**Hausmodell**
- **Dächer so, wie die Pläne sie bemaßen:** je Seite eigener Überstand, eigene Traufhöhe und
  Neigung. Deine `house.json` wird beim ersten Start umgewandelt; die alte Datei bleibt daneben
  (`house.v6.json`), ältere Export-Dateien werden weiter gelesen.
- **Möbel** als einfache Kästen (Küchenzeile, Schränke, Kleiderschrank), Lichtleisten an ihren
  Kanten.
- **Lichtleisten**, die ansteigen oder senkrecht stehen, auch schräg entlang einer Treppe;
  **Röhren-Pendelleuchten**.
- **Anzeigen an einem eigenen Ort**, etwa der Briefkasten an der Haustür; je Ansicht im
  Ansichten-Editor verschiebbar.
- **Fensterkontakte aus einer „Fenster- und Türüberwachung"** (WindowMonitor), ein Baustein für
  viele Fenster.

**Das Haus ansehen**
- **Das Dach öffnet sich von selbst über aktiven Räumen**, wo es ihre Decke ist (Räume unter der
  Schräge), bis durch die Traufe; ein Klick aufs Dach macht es durchsichtig, ausgeblendet oder ganz
  geschlossen. Im Spitzboden stehen keine Wände mehr; Giebel unter einem durchsichtigen Dach sind
  ebenfalls durchsichtig.
- **Uhr und Datum** auf einer Seite, platziert wie eine Ansicht.
- Das **Statusfeld** oben links erscheint nur noch, wenn die Werte **nicht** live sind.
- Lichtleisten blenden im realistischen Modus weniger; Wolken springen nicht mehr, wenn der Wind
  wechselt.
- Gruben lassen sich in einer Ansicht weglassen; das Gelände schließt sich dann darüber.

**Windows-App**
- **Loxone-UI-Anmeldung …** (Menü): die Loxone-Seite kann sich ihre Anmeldung merken (freiwillig,
  verschlüsselt). Auf Android kann der Passwort-Manager sie ausfüllen.
- Geräte-Editor: die Vorschau zeigt die echten Ansichten; eine kopierte Ansicht kann auf jedem
  Gerät eine Seite bekommen.
- Haus-Assistent: das Haus neben dem Panel, mit Auswahl der Ansicht und frei drehbar.

**Claude-Code-Plugin**
- Bilder aller Seiten (`--render`), eines Geräts oder einer Seite, auch mit den **Live-Werten**
  deines Miniservers.
- Das Plugin prüft, ob es zum installierten HouseVis passt, und sagt, was zu aktualisieren ist.
- Der Skill hat aus den ersten damit gebauten Häusern gelernt.

## 0.9.0

Die erste öffentliche Beta: Windows-App mit den Editoren für Ansichten, Geräte und globale
Einstellungen, dem Haus-Assistenten, die Android-App fürs Wandtablet, das Demo-Haus und das
Hausmodell-Plugin für Claude Code.
