# 1 – Installation und erster Start

[← Übersicht](README.md) · [English](../en/1-install.md)

## Windows

1. Lade `HouseVis-Setup-<Version>.exe` von der
   [Download-Seite](https://www.housevis.de/download/) herunter und starte es.
2. Der Installer ist signiert, Herausgeber „Martin Korndörfer". Solange eine neue Version noch
   selten heruntergeladen wurde, kann Windows SmartScreen trotzdem warnen: prüfe unter
   **Weitere Informationen** den Herausgeber, dann **Trotzdem ausführen**.
3. Der Installer installiert HouseVis nur für deinen Windows-Benutzer, ohne Administratorrechte.

**Update von einer älteren Version:** einfach den neuen Installer starten. Braucht die neue
Version ein neueres Format für das Hausmodell, stellt sie deine `house.json` beim ersten Start
selbst um; die alte Datei bleibt daneben erhalten (`house.v<n>.json`, mit `<n>` der alten
Formatversion). Auch Export-Dateien einer älteren Version lassen sich auf dem Tablet weiter einlesen.
Eine Datei einer neueren Version lädt die App dort ebenfalls: Was sie noch nicht kennt, lässt sie weg
und bittet um ihr Update (ab 1.3.0).

## macOS

Die Mac-App ist dieselbe Desktop-App wie unter Windows, mit Editoren und Haus-Assistent.

1. Lade von der [Download-Seite](https://www.housevis.de/download/) die passende `.dmg`-Datei:
   `HouseVis-<Version>-arm64.dmg` für Apple Silicon (M1 und neuer), `HouseVis-<Version>-x64.dmg`
   für Intel. Öffne sie und zieh HouseVis in **Programme**.
2. Beim ersten Öffnen fragt macOS, ob du die aus dem Internet geladene App öffnen willst:
   **Öffnen**. Die App ist mit der Developer ID „Martin Korndörfer“ signiert und von Apple geprüft
   (notarisiert).
3. macOS fragt beim ersten Start, ob HouseVis auf den Ordner **Dokumente** und auf Geräte im
   **lokalen Netzwerk** zugreifen darf: beides erlauben, sonst findet die App ihr Hausmodell bzw.
   den Miniserver nicht.

Alles Weitere wie unter Windows; statt Strg gilt ⌘ (⌘Z, ⌘S in den Editoren). Das Hausmodell liegt
in `Dokumente/HouseVis`, das Token im Schlüsselbund. **Update:** die neue App in **Programme**
ersetzen.

## Erster Start

![Startbildschirm](../images/de/start.jpg)

Ohne Hausmodell zeigt HouseVis den Startbildschirm:

- **Mit dem Haus-Assistenten anlegen** – das Modell in der App bauen (siehe
  [Kapitel 2](2-hausmodell.md), Weg A).
- **Anderen Ordner wählen …** – wenn du schon ein Modell hast (z. B. von Claude Code gebaut).
- **Demo-Haus ansehen** – erst mal umschauen.
- **www.housevis.de** – die Website mit dieser Anleitung.

Der dort angezeigte Ordner (standardmäßig `Dokumente\HouseVis`) ist der Platz deines Hausmodells.
Du kannst ihn jederzeit über Menü → **Konfigurationsordner …** ändern; die App startet dann neu.

## Mit dem Miniserver verbinden

![Verbinden](../images/de/connect.jpg)

Menü (☰ oben links) → **Mit Miniserver verbinden**:

- **Hostname oder IP-Adresse** des Miniservers, z. B. `192.168.1.10` oder sein Name im Netz.
- **Benutzername und Passwort** eines Loxone-Benutzers. Am besten ein eigener (z. B. `housevis`),
  der **alle Räume** sehen darf – HouseVis bekommt nur, was dieser Benutzer sehen darf.
- **Verschlüsselte Verbindung (TLS)**: an für einen Miniserver 2 (Gen. 2), aus für die erste
  Generation.

HouseVis speichert nie das Passwort, nur ein Token, verschlüsselt für deinen Windows-Benutzer.
Solange die Werte live vom Miniserver kommen, steht oben links nichts; ein Feld erscheint dort nur,
wenn sie es nicht tun („Verbinde mit dem Miniserver …", „Miniserver getrennt", „Simulierte Daten").

## Android-Tablet

Das Tablet zeigt, was du am PC eingerichtet hast; Editoren hat es nicht.

1. Installiere die APK von der [Download-Seite](https://www.housevis.de/download/) (Android fragt, ob Installationen aus dieser Quelle
   erlaubt sind). Oder aus dem Google Play Store, wo HouseVis im offenen Test ist: mit deinem
   Google-Konto [am Test teilnehmen](https://play.google.com/apps/testing/de.korndoerfer.housevis), dann von dort installieren. Beim ersten Start führt ein Link zur Website (Anleitung und Desktop-App), und
   **Demo-Haus ansehen** zeigt das Demo-Haus mit seinen Werten, ohne Miniserver.
2. Am PC: Menü → **Geräte / Seiten bearbeiten …**, das Gerät wählen (z. B. „Tablet"),
   **Gerät exportieren …**. Das schreibt eine `.housevis`-Datei mit Modell und Seiten, ohne
   Anmeldedaten. Beim nächsten Export schlägt die App wieder denselben Ordner vor.
3. Die Datei aufs Tablet bringen (E-Mail, Cloud, USB) und mit HouseVis öffnen, an HouseVis
   teilen oder über Menü → **Konfiguration laden …**. Bis die Seiten da sind, zeigt die App
   „Konfiguration wird geladen …“; auf dem Tablet dauert das einige Sekunden.
4. Am Tablet: Menü → **Mit Miniserver verbinden**.

Nach Änderungen am PC erneut exportieren und einlesen.

**Automatisch verteilen:** Eine über **Konfiguration laden …** gewählte Datei beobachtet die App:
Ändert sie sich, liest sie sie von selbst neu ein (geprüft alle 30 Sekunden und beim Zurückkehren
in die App). Liegt die Datei in einem Ordner, den ein
Sync-Programm wie QFile Pro mit dem PC oder NAS abgleicht, genügt am PC das Exportieren dorthin.
Eine Datei, die sich nicht einlesen lässt (z. B. noch halb übertragen), ändert nichts; die App
versucht es bei der nächsten Änderung wieder. Unter **Konfiguration laden …** steht im Menü, was
gerade geladen ist: Gerät, beobachtete Datei und Zeit des Exports, z. B. „Tablet Bad ·
Tablet-Bad.housevis · 06.12.26, 09:22“. Geteilte oder mit HouseVis geöffnete Dateien werden
nicht beobachtet.

**Konfiguration entfernen …** im Menü nimmt die geladene Konfiguration wieder vom Gerät: Die App
zeigt ihren Startbildschirm wie nach der Installation. Die Anmeldung am Miniserver und die
Einstellungen bleiben; lädst du die Exportdatei wieder, ist alles wie vorher.

## iPad und iPhone

Die App für iPad und iPhone ist dieselbe Tablet-App wie unter Android.

1. Installiere HouseVis aus dem [App Store](https://apps.apple.com/de/app/housevis/id6845551459) (kostenlos,
   ab iPadOS bzw. iOS 15; bisher nur in Europa). Auch neue Versionen kommen über den App Store.
2. Beim ersten Start zeigt **Demo-Haus ansehen** das Demo-Haus mit seinen Werten, ohne Miniserver.
3. Beim ersten Verbinden fragt das iPad, ob HouseVis Geräte im **lokalen Netzwerk** finden darf:
   erlauben, sonst erreicht die App den Miniserver nicht.
4. Die Konfiguration kommt wie beim Android-Tablet als `.housevis`-Datei vom PC: in der App
   **Dateien** antippen oder über **Teilen** an HouseVis geben, oder Menü →
   **Konfiguration laden …** (die Datei wird dann beobachtet, siehe oben). Für ein eigenes
   iPad-Gerät im Geräte-Editor die Plattform **iOS** wählen.

Weiter: [2 – Das Hausmodell erstellen](2-hausmodell.md)
