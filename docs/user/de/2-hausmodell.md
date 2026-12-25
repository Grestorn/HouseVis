# 2 – Das Hausmodell erstellen

[← Übersicht](README.md) · [English](../en/2-house-model.md)

> [!TIP]
> **Hängst du fest, oder ist das Modell fertig?** Im Forum hilft man dir unter
> [Hausmodell & Pläne](https://forum.housevis.de/c/hausmodell), und unter
> [Haus-Assistent & Skill-Feedback](https://forum.housevis.de/c/skill-feedback) erzählst du, wie es gelaufen ist
> ([mehr dazu](#hilfe-und-feedback)).

HouseVis braucht ein Modell deines Hauses: Geschosse, Räume, Wände, Fenster und Türen, Dach,
Terrasse, Garage – und welche Loxone-Bausteine zu welchem Raum und Fenster gehören. Du zeichnest
es nicht selbst: **Claude baut es mit dir aus deinen Bauplänen und Fotos**, fragt nach, was die
Pläne offenlassen, und zeigt dir das Ergebnis Schritt für Schritt.

## Welcher Weg?

| | **A: der Haus-Assistent in der App** (empfohlen) | **B: Claude Code mit dem HouseVis-Plugin** |
|---|---|---|
| Du brauchst | einen API-Schlüssel von Anthropic, nach Verbrauch abgerechnet | ein **Claude-Pro**-Abo (oder Max) |
| Kosten | ein Haus aus seinen Plänen **ca. €2,50** mit dem empfohlenen Modell (gemessen am Demo-Haus; ein großes, verwinkeltes Haus mehr, voraussichtlich unter €10); eine kleine Änderung wenige Cent | dein Abo, nichts extra |
| Warten | nicht nötig: das Haus in einem Rutsch bauen | mit Pro stößt ein Haus mehrmals an das **5-Stunden-Limit**; du wartest und machst dann weiter |
| Du siehst | das Haus **wächst in der 3D-Ansicht**, während Claude es baut | Grundrisszeichnungen und Bilder von Claude; HouseVis zeigt jeden gespeicherten Schritt |
| Pläne kommen | als Anhang in den Chat | in einen Ordner auf deinem PC |

Beide nutzen dasselbe Wissen und erzeugen dieselben Dateien; du kannst jederzeit wechseln.
**Nimm Weg A** – außer du zahlst schon für Claude Pro oder Max und wartest lieber, als für die API
zu bezahlen.

## 1. Material sammeln

Leg alles in einen Ordner pro Haus, z. B. `C:\Users\<du>\HouseVis-Projekte\plans\mein-haus\`.

| Material | Nötig? |
|---|---|
| Grundriss jedes Geschosses (auch Keller) | **ja** |
| Mindestens ein Schnitt | **ja** |
| Nordrichtung (Nordpfeil, Lageplan oder einfach Claude sagen) | **ja** |
| Ansichten (eine pro Seite) | sehr empfohlen |
| Fotos jeder Fassade | sehr empfohlen |
| Was anders gebaut wurde als geplant, als Textdatei `plan-changes.txt` („Garage 70 cm nach Norden versetzt") | sehr empfohlen |
| Lageplan (mit seinen Höhenkoten, wenn das Grundstück abfällt), eigene Skizze von Terrasse und Wegen | empfohlen |
| Elektroplan, Fotos in der Dämmerung (für Außen- und besondere Leuchten) | optional |
| Fotos oder Drohnenaufnahmen vom Dach (für die PV-Module) | optional |

- **Der PDF-Plansatz des Architekten kommt unverändert hinein**, unter beliebigem Namen. Claude
  findet selbst heraus, welche Seite was zeigt.
- **Fotos nach dem benennen, was sie zeigen**: `photo-north-1.jpg` ist die Nordfassade (du stehst
  nördlich vom Haus). Innen: `photo-inside-wohnzimmer.jpg`.
- Formate: PDF, JPG, PNG; Notizen als Textdatei (TXT, MD). Pläne und Fotos bleiben auf deinem PC (siehe [Datenschutz](#datenschutz)).

## 2. Weg A: der Haus-Assistent in der App (empfohlen)

### Einmal einrichten

1. Melde dich auf [platform.claude.com](https://platform.claude.com) an; ohne Konto bei Anthropic
   legst du dort eines an und hinterlegst unter **Billing** ein Zahlungsmittel. Erstelle unter
   **API Keys** einen Schlüssel; er beginnt mit `sk-ant-`. Die Kosten jedes Gesprächs zeigt die
   App oben im Fenster, nach jedem Schritt aktualisiert.
2. HouseVis: Menü → **Haus-Assistent (KI) …**. Ist noch kein Miniserver verbunden, fragt die App
   zuerst danach: Mit Verbindung liest der Assistent die Räume und Bausteine deines Miniservers,
   um das Haus mit Loxone zu verknüpfen; **Ohne Miniserver weiter** geht auch, verbinden kannst
   du später.
3. Schlüssel einfügen. Er wird nur auf diesem PC verschlüsselt gespeichert.

**Ein anderer Anbieter statt Anthropic:** Oben im Formular wählst du, womit der Assistent arbeitet:
**Claude (Anthropic)**, **OpenAI**, **Google Gemini** oder **Anderer Anbieter**; unter jedem steht
kurz, was er kann und was ein Haus aus Plänen etwa kostet (siehe *Welcher Anbieter?* unten). Bei
Claude, OpenAI und Gemini genügt der Schlüssel; das Formular sagt in zwei Schritten, wie du ihn
bekommst (Anmeldung auf platform.claude.com, platform.openai.com bzw. aistudio.google.com, dann
einen Schlüssel anlegen; bei Gemini zusätzlich die Abrechnung einrichten); das Modell wählst du
danach im Menü des Assistenten. Unter **Anderer Anbieter** wählst du OpenRouter, Moonshot (Kimi),
Z.ai (GLM), MiniMax, Alibaba (Qwen), DeepSeek oder Ollama und trägst das Modell ein (eines, das
Bilder sieht; ohne das kann der Assistent keine Pläne lesen und seine Arbeit nicht prüfen; bei
OpenRouter z. B. `qwen/qwen4-max`, dort vorher Guthaben kaufen). Für
jeden anderen Dienst, im Netz oder auf deinem Rechner (z. B. LM Studio), nimmst du **Eigene
Adresse**: Adresse, Modell und Schlüssel eintragen; die App erkennt selbst, ob dort Anthropics API
oder OpenAIs Responses API antwortet, und entfernt ein mitkopiertes „/v1“. Ein Dienst, der nur „Chat
Completions“ kennt, reicht nicht: Dort gehen keine Bilder aus den Werkzeugen mit. Andere Anbieter
als Claude sind von uns weniger gründlich getestet; dein Hausmodell, deine Nachrichten, Pläne und
Fotos gehen an den gewählten Anbieter, zu dessen Bedingungen (DeepSeek z. B. verarbeitet sie in
China; kostenlose Modelle dürfen Eingaben oft zum Training verwenden). Die App zeigt die Kosten nur
bei Claude, OpenAI und Gemini (nach deren Preislisten, ohne Steuer).

**Mit Gemini öfter nachhaken.** Gemini (Flash) baut aus Plänen günstig einen ersten Entwurf, aber
gröber als Claude: Rechne damit, dass Fenster, Türen, Gauben oder die Lage von Pool und Anbauten
fehlen oder nicht stimmen, auch wenn Gemini das Haus für fertig erklärt. Schau dir das Haus nach
jedem Schritt an und sag konkret, was fehlt oder falsch ist (z. B. „Im Erdgeschoss fehlen die
Fenster nach Süden, siehe Ansicht Süd im Plan“); so kommst du auch mit Gemini ans Ziel, nur mit mehr
Runden. Für ein Haus aus Plänen ist Claude genauer.

**Ein lokales Modell mit Ollama:** derselbe Haken, Anbieter **Ollama (auf diesem Rechner)**, das
Modell, wie `ollama list` es nennt (eines, das Bilder sieht); ein Schlüssel ist nicht nötig. Dann
verlässt nichts deinen Rechner. Stell Ollamas Kontextlänge hoch genug ein (Umgebungsvariable
`OLLAMA_CONTEXT_LENGTH`, mindestens `65536`): Die Anleitung des Assistenten allein ist rund 50.000
Tokens lang, und ein zu kleiner Kontext schneidet sie stillschweigend ab. `ollama ps` zeigt, ob das
Modell dann noch ganz in den Grafikspeicher passt.

**Welcher Anbieter?** Gemessen am Demo-Haus „Haus Sonnenhang“ (Plansatz mit 11 Seiten, Raumnamen,
Planänderungen, Wintergarten-Plan), ein Durchgang bis zum fertigen Haus mit Umgebung, ohne
Loxone-Zuordnung, Preise vom Dezember 2026 ohne Steuer. Das Tempo ist ein grober Eindruck aus einem
Durchgang und schwankt mit der Auslastung des Anbieters:

| Anbieter und Modell | Kosten | Tempo | Ergebnis | Deine Daten |
|---|---|---|---|---|
| **Claude Sonnet 5.6** (Anthropic, empfohlen) | ca. €2,50 | schnell | sehr genau; fragt nach, findet Planfehler; wusste selbst, wann das Haus fertig ist | nicht zum Training verwendet |
| **Claude Opus 5.5** (Anthropic; Opus 5.6 kostet gleich viel) | ca. €7 | mittel | sehr genau; fragt nach, findet Planfehler | nicht zum Training verwendet |
| **GPT-6.2 Sol** (OpenAI) | ca. €8; lange Sitzungen werden überproportional teurer: eine Anfrage über 272.000 Tokens kostet das Doppelte (im Test am Ende ca. 250.000) | schnell | genau, nah an Claude; fragt nach, fand denselben Planfehler | nicht zum Training verwendet |
| **Gemini 3.6 Flash** (Google, bezahlt) | ca. €1 | schnell | grober Entwurf: Fenster, Gauben, Lage von Pool und Anbauten fehlen oder stimmen nicht; öfter nachhaken | bezahlt nicht zum Training verwendet |
| Gemini kostenlos | €0 | – | praktisch nicht nutzbar: meist überlastet, reicht für wenige Anfragen | zur Verbesserung von Googles Produkten verwendet |
| **Qwen4-Max** über OpenRouter | ca. €1,50 | langsam | gut: alle Räume mit Flächenvergleich, Dach mit Zwerchgiebel und Gaube, vollständige Umgebung; braucht für Fenster mehrere Anläufe; fand den Planfehler nicht | zu den Bedingungen von OpenRouter und des Rechenzentrums, das das Modell betreibt |
| **Ollama** auf deinem Rechner | nur Strom | je nach Grafikkarte | für ein ganzes Haus aus Plänen reicht das Kontextfenster noch nicht: ein lokales Qwen 3.8 las die Pläne gut und baute Keller und Erdgeschoss, dann war das Gespräch zu lang; braucht eine starke Grafikkarte (ca. 32 GB) | bleiben auf deinem Rechner |
| andere Modelle über OpenRouter, Kimi, GLM, MiniMax, Qwen, DeepSeek | – | – | von uns nicht getestet | zu den Bedingungen des Anbieters |

Jeder Plan, den der Assistent ansieht, bleibt bis zum Ende im Gespräch und wird mit jeder Anfrage
erneut geschickt; ein größerer Plansatz und lange Gespräche kosten daher mehr, bei OpenAI
überproportional. Ein neues Gespräch für einen neuen Abschnitt (z. B. die Loxone-Zuordnung) hält die
Kosten niedrig.

### Das Haus bauen

1. **Anhängen …** für Pläne, Fotos und Notizen (z. B. `plan-changes.txt`), oder sie auf das
   Fenster ziehen; das Haus in ein paar Worten beschreiben, senden.
2. Claude liest die Pläne, sagt, was da ist und was fehlt, und stellt seine Fragen. „Weiß ich
   nicht" ist eine gute Antwort, dann schätzt Claude.
3. Claude baut das Modell Schritt für Schritt; die 3D-Ansicht folgt jeder Änderung. **Speichern**
   schreibt es; bis dahin nehmen **Rückgängig** und **Verwerfen** Änderungen zurück.

Oben im Fenster stehen die bisherigen Kosten des Gesprächs. Eine kleine Änderung kostet Cent; das
Demo-Haus aus seinem Plansatz kostete mit Claude Sonnet 5.6 ca. €2,50, ein großes, verwinkeltes
Haus kostet mehr (mit Claude Opus unter €20, mit Sonnet etwa ein Drittel davon). Wer eine feste Obergrenze will, setzt in der Console ein monatliches
Ausgabenlimit.

### Mit Loxone verbinden

1. HouseVis muss mit deinem Miniserver verbunden sein ([Kapitel 1](1-installation.md)).
2. Bitte: *„Ordne Räume, Fenster und Lichter Loxone zu."* Claude liest die Bausteine deines
   Miniservers (nur lesend) und schlägt vor, was wohin gehört; die Live-Werte erscheinen schon vor
   dem Speichern in der 3D-Ansicht. Bestätige oder korrigiere. Fenster können eigene Kontakte
   haben oder alle aus einer **Fenster- und Türüberwachung** kommen.
3. Auf Wunsch setzt Claude auch **Leuchten** (Wegeleuchten, Wandleuchten, eine Pendelleuchte über
   dem Esstisch), **Möbel** als einfache Kästen (Küchenzeile, Oberschränke, Kleiderschrank;
   Lichtleisten sitzen an ihren Kanten, z. B. *„eine Lichtleiste unter den Oberschränken"*) und deine
   **Wetterstation**.
4. **Anzeigen** zeigen einen Zustand als Symbol: Musik läuft oder pausiert, die Waschmaschine
   läuft, Post im Briefkasten. Ein Gerät bekommt eine Anzeige mit einem Symbol je Zustand (*„zeig
   den Briefkasten: ein Brief für Post, ein Paket für ein Paket"*). Sie sitzt entweder in der
   Reihe ihres Raums, neben den anderen Symbolen (Musik …), oder schwebt an einem eigenen Ort (*„zeig
   den Briefkasten an der Haustür"*, *„den Herd über dem Kochfeld"*); bei einem Gerät in einem Raum
   fragt Claude, was dir lieber ist.
5. Eine Anzeige kann auch einen **Wert** aus Loxone mit seiner Einheit zeigen, z. B. *„zeig die
   Teichtemperatur im Garten"* oder *„die Leistung der Wärmepumpe"*: im Format, das Loxone für den Wert
   angibt (z. B. „21,4°“, „55%“), Temperaturen in ihrer Farbe. Soll nur der Wert ohne Symbol
   erscheinen, stell das Symbol seiner Art unter **Globale Einstellungen …** auf „Nicht anzeigen“.
   Werte, die zu keinem Ort gehören (PV-Leistung der ganzen Anlage, Energie des Tages), kommen als
   [Datenpanel](3-app-benutzen.md#datenpanels) auf eine Seite.
   **PV-Module** zeichnet Claude aus Dachfotos oder Drohnenaufnahmen aufs Dach (*„die PV-Module
   auf dem Süddach, 5 × 2"*), ein Feld je Modulblock. Misst Loxone die Felder einzeln (ein Zähler je
   Dachseite), zeigt eine Anzeige über jedem Feld, was es gerade liefert (*„zeig die Leistung
   jedes PV-Felds"*). In Ansichten, die das Dach aufschneiden, werden die Module mit aufgeschnitten;
   dort bleibt nur ihr Umriss.
6. Die **Luftfeuchte eines Raums** kennt meist der Raumregler, sonst misst sie der Loxone-Taster
   (Touch, T5) mit; Claude nimmt wie bei der Temperatur zuerst den Raumregler. Sag *„zeig die
   Luftfeuchte bei den Raumtemperaturen"*, dann steht sie in der kleinen Zeile unter der
   Temperatur, neben der Solltemperatur: „→| 21,0° 💧 48%“. Die beiden Symbole (Pfeil an einen
   Strich, Tropfen) änderst du unter **Globale Einstellungen …** („Heizung: Solltemperatur“,
   „Luftfeuchte“), oder stellst sie auf „Nicht anzeigen“ für die bloßen Zahlen.

### Spätere Änderungen

Öffne den Haus-Assistenten und sag, was falsch ist, z. B. *„Das Badfenster liegt 20 cm zu weit
rechts"* oder *„Die Garage hat ein Flachdach."* Claude ändert nur das. Ein Erker gehört zu seinem Raum und bekommt ein eigenes kleines Dach: *„Die
Küche hat nach Norden einen Erker, 1 m tief und 2,30 m breit, mit Pultdach an der Wand."* Auch
Gauben: *„Auf der Südseite eine Schleppgaube, Front 1,60 m breit ab 7,10 m, 1 m hinter der Traufe,
Frontwand 2,40 m hoch, mit zweiflügeligem Fenster."* Ein Raum, der über zwei Geschosse offen ist
(ein Luftraum über dem Wohnzimmer, eine zweigeschossige Diele), ist ein Raum, der nach oben
reicht, seine Fenster so hoch wie in der Ansicht: *„Das Wohnzimmer ist bis ins Obergeschoss
offen, mit einem Fenster in der Südwand von 0,50 m bis 4,80 m."* Türen zwischen Räumen, offene
Durchgänge und Glaswände gehen genauso: *„Eine Glastür von der Diele ins Wohnzimmer, 90 cm breit"*,
*„Die Sauna hat eine rahmenlose Glasfront mit Glastür zum Bad."* Ebenso Treppen und Geländer:
*„Eine Treppe in der Diele hinauf zur Galerie, 16 Steigungen, mit Podest nach links"*, *„Ein
Glasgeländer an der Galerie"* (es tritt an die Stelle der Wand, die dort stand), *„Ein
Stabgeländer an der offenen Seite der Treppe"*. Ein Raum ein paar Stufen tiefer: *„Das Wohnzimmer
liegt zwei Stufen tiefer als die Diele."* Ein abfallendes Grundstück folgt den Höhenkoten des
Lageplans (*„Der Garten fällt nach Süden um 1,30 m ab"*), mit einer Terrasse oder einem Sitzplatz,
der in den Hang gesetzt ist; Terrassen, Wege, Lichtschächte und Wintergärten dürfen jede Form
haben, auch schräg. Links
neben dem Assistenten
siehst du das Haus mit jeder Änderung: oben wählst du unter **Ansichten** eine deiner Ansichten,
solange ein neuer Raum noch in keiner Ansicht offen ist auch **Ganzes Haus** (alle Räume offen),
unter **Schaubilder** ein Schaubild oder unter **Zeitreihen** eine Zeitreihe (neue zeigt der Assistent sofort); ziehen dreht, das
Mausrad zoomt, **Zurück zur Ansicht** stellt die Kamera zurück. Gespeichert wird dabei nichts an
den Ansichten. Bilder, die Claude sich ansieht (Planausschnitte, gerenderte Ansichten), stehen im
Gespräch unter der Zeile; ein Klick vergrößert sie. Beim ersten Speichern eines neuen Hauses legt
die App drei Ansichten mit je einer Seite an: **Alle Räume** (alle Räume offen, mit Werten),
**Außenansicht** (das Haus geschlossen) und **Glasmodell** (alle Räume offen, ohne Werte), dazu
eine Seite **Loxone** mit der Loxone-Oberfläche.

## 3. Weg B: Claude Code

Für dich, wenn du schon ein Claude-Pro- oder Max-Abo hast und nicht zusätzlich für die API zahlen
willst.

> [!IMPORTANT]
> **Ein Pro-Abo ist das Minimum.** Mit dem kostenlosen Plan reicht das Nutzungslimit für ein Haus
> bei Weitem nicht. Auch mit Pro stößt der Hausbau mehrmals an das 5-Stunden-Limit: Claude hält an
> und sagt, wann es weitergeht. **Einfach warten** und dann fortsetzen – nichts geht verloren,
> Claude führt Notizen und macht dort weiter, wo es aufgehört hat. Wer nicht warten will, nimmt
> Weg A.

### Einmal einrichten

1. Installiere **Claude Code**: am einfachsten die **Claude-Desktop-App**, Reiter **Code**. (Auch
   möglich: im Terminal, siehe [Claude-Code-Schnellstart](https://code.claude.com/docs/en/quickstart),
   oder in VS Code.) Melde dich mit dem Konto an, das das Abo hat.
2. Installiere HouseVis auf demselben PC ([Kapitel 1](1-installation.md)). Claude prüft und
   zeichnet das Modell damit.
3. Installiere das **HouseVis-Plugin** in Claude Code. Das sind **zwei** Befehle, beide sind nötig:

   ```
   /plugin marketplace add Grestorn/HouseVis
   /plugin install house-model@housevis
   ```

   Der erste sagt Claude Code nur, wo das Plugin liegt; erst der zweite installiert es. Prüfe mit
   `/plugin`, dass **house-model** als installiert erscheint, und starte dann eine neue Sitzung.

   **Updates:** Claude Code aktualisiert das Plugin nicht von selbst. Nach einer neuen
   HouseVis-Version also auch `/plugin marketplace update housevis` ausführen und eine neue Sitzung
   starten. Vergisst du es, merkt Claude, dass Plugin und HouseVis verschiedene Versionen haben, und
   erinnert dich daran.

### Das Haus bauen

1. Öffne Claude Code auf dem Ordner, in dem `plans\` liegt (z. B. `HouseVis-Projekte`).
2. Schreib zum Beispiel: *„Erstelle das Hausmodell aus plans/mein-haus."*
3. Claude fragt zuerst, **wohin das Modell kommt**. Normalerweise in den Ordner, den HouseVis zeigt
   (`Dokumente\HouseVis`), dann siehst du das Haus sofort in der App. Liegt dort schon ein Haus,
   überschreibt Claude es nie und schlägt einen anderen Ordner vor; den öffnest du dann in HouseVis
   (Menü → **Konfigurationsordner …**).
4. Claude liest die Pläne, sagt, was da ist und was fehlt, und stellt seine Fragen – alle auf
   einmal. Beantworte sie; „weiß ich nicht" ist eine gute Antwort, dann schätzt Claude und notiert
   es.
5. Claude baut das Haus **Block für Block**: Geschosse und Räume, Wände, Fenster und Türen, Dach,
   Umgebung. Nach jedem Block zeigt es dir Grundrisszeichnungen oder 3D-Bilder und **wartet auf
   dein OK**. Schau genau hin – Fehler in den Räumen ziehen sich durch alles danach.
6. HouseVis zeigt jede gespeicherte Änderung sofort. Lass es neben Claude offen.

Pause gemacht oder ans Limit gestoßen? Schreib einfach *„Mach mit plans/mein-haus weiter."* Claude
führt seine Notizen in `plans/mein-haus/model-notes.md`.

### Mit Loxone verbinden

1. HouseVis muss mit deinem Miniserver verbunden sein ([Kapitel 1](1-installation.md)).
2. Bitte Claude: *„Ordne Räume, Fenster und Lichter Loxone zu."* Claude liest alle Bausteine deines
   Miniservers (nur lesend) und schlägt vor, was wohin gehört. Bestätige oder korrigiere.
3. Auf Wunsch setzt Claude auch **Leuchten** und deine **Wetterstation**.

### Spätere Änderungen

Sag, was falsch ist, z. B. *„Das Badfenster in plans/mein-haus liegt 20 cm zu weit rechts."* Claude
ändert nur das und zeigt dir das Ergebnis. *„Zeig mir die Seiten mit den Live-Werten"* liefert
Bilder deiner Seiten, wie die App sie gerade zeigt.

### Andere KI-Agenten (Codex, Gemini CLI, Mistral Vibe)

Denselben Skill gibt es auch als einfachen Skill-Ordner für Agenten, die Skills (`SKILL.md`)
lesen: **OpenAI Codex**, **Gemini CLI**, **Mistral Vibe**. **Von uns nicht getestet:** Der Skill
ist mit Claude gebaut und gemessen; wie gut ein anderes Modell Baupläne liest, hängt von diesem
Modell ab. Es muss Bilder ansehen können; kann es das nicht, sagt es das.

1. Installiere HouseVis auf demselben PC ([Kapitel 1](1-installation.md)).
2. Lade [dieses Repository](https://github.com/Grestorn/HouseVis) herunter (**Code → Download
   ZIP**) und kopiere seinen Ordner `skills\house-model` in den Skill-Ordner deines Agenten:

   | Agent | Skill-Ordner |
   |---|---|
   | OpenAI Codex | `%USERPROFILE%\.codex\skills\` |
   | Gemini CLI | `%USERPROFILE%\.gemini\skills\` |
   | Mistral Vibe | `%USERPROFILE%\.vibe\skills\` |

3. Starte den Agenten in dem Ordner, in dem `plans\` liegt, und mach weiter wie oben unter
   [Das Haus bauen](#das-haus-bauen-1).

**Updates:** Nach einer neuen HouseVis-Version kopierst du den Ordner neu. Der Skill merkt eine
andere Version und sagt es dir. **Datenschutz:** Deine Pläne und Fotos gehen dann an den Anbieter
dieses Agenten, zu dessen Bedingungen.

## 4. Nach dem Modell: Ansichten und Seiten

Das Modell allein zeigt noch nichts – eine **Ansicht** legt fest, von wo du schaust und welche Räume
offen sind. Klick auf dem Startbildschirm auf **Ansichten anlegen**, dann weiter in
[Kapitel 3](3-app-benutzen.md).

## Hilfe und Feedback

- **Du kommst nicht weiter?** Frag im Forum unter [Hausmodell & Pläne](https://forum.housevis.de/c/hausmodell).
  Poste dort **keine kompletten Baupläne**, nur den Ausschnitt, um den es geht, und schwärze im
  Plankopf Adresse und Namen.
- **Erzähl, wie es gelaufen ist:** Unter [Haus-Assistent & Skill-Feedback](https://forum.housevis.de/c/skill-feedback)
  sammeln wir, was auf Anhieb stimmte, wo Claude danebenlag, was es gekostet und wie lange es
  gedauert hat. Daraus wird der Skill besser, für alle.
- **Zeig dein Haus** unter [Eure Häuser](https://forum.housevis.de/c/eure-haeuser), ohne Adresse und Namen auf den
  Bildern.

## Datenschutz

- Weg A schickt das Modell, deine Nachrichten und die Teile von Plänen und Fotos, die Claude ansieht,
  an Anthropic; Weg B schickt, was Claude Code liest (Pläne, Fotos, Dateien deines Arbeitsordners),
  unter deinem Abo. HouseVis selbst hat keinen Server und schickt nichts woandershin.
- **Weg A (API):** Anthropic trainiert seine Modelle nicht mit Daten, die über die API kommen, und
  löscht sie nach 30 Tagen. Dafür musst du nichts einstellen.
- **Weg B (Pro- oder Max-Abo):** Ob deine Sitzungen ins Training gehen, entscheidest du selbst in
  den [Datenschutz-Einstellungen von claude.ai](https://claude.ai/settings/data-privacy-controls)
  (Schalter zur Modellverbesserung). Ausgeschaltet bleiben sie 30 Tage gespeichert, eingeschaltet
  bis zu 5 Jahre. Prüf die Einstellung, bevor du Pläne hineingibst.
- **Bewertungen können immer ins Training gehen:** Daumen hoch/runter oder `/feedback` in Claude
  Code schicken das ganze Gespräch mit, samt Plänen; Anthropic hebt es bis zu 5 Jahre auf und darf
  damit trainieren – egal, wie die Einstellung steht. Erzähl lieber im [Forum](#hilfe-und-feedback), wie es gelaufen ist.
- Pläne sind persönliche Daten und meist urheberrechtlich geschützt (Architekt): nicht in
  öffentliche Repositorys oder geteilte Ordner legen.
- Stand November 2026; maßgeblich sind Anthropics
  [Datenschutzseiten](https://privacy.claude.com).

Weiter: [3 – Die App benutzen](3-app-benutzen.md)
