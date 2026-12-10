# Changelog

Vollständiger Versionsverlauf aus der App.

## 2.8.5 – 2026-12-10

### Neu

- Aktuelle Neuerungen direkt in der App unter Einstellungen → Version & Roadmap sowie beim ersten Öffnen.
- Update-Datei (update.json) für veröffentlichte Versionen mit Download-Link und Changelog.
- Roadmap 2.9.0: Theme-Favoriten, Geräte-Diagnose und Automatisierungs-Testlauf als weitere Vorschläge.

### Geändert

- Vollständiger Versionsverlauf seit 2.0.0, mit aktuellen Versionen zuerst; README und Changelog entsprechen den App-Einträgen.
- Geplante Funktionen werden ausdrücklich als noch nicht verfügbar gekennzeichnet.

### Behoben

- Update-Suche nutzt bei gehosteten Versionen die Update-Datei der eigenen Website.

## 2.8.4 – 2026-12-10

### Neu

- Theme & Farb-Studio nach GitHub-Vorlage: Obsidian, Midnight, Aurora, Espresso, Ceramic und Sandstone
- Sieben Farbpaletten, drei Glas-Optiken (Klar, Liquid, Frost) und Zufalls-Look
- Eigener Farbwähler und lokal gespeicherte Theme-Auswahl

### Geändert

- Augenfarbe bleibt eine kurze Vorschau; bestehende Demo-Funktionen bleiben erhalten

## 2.8.3 – 2026-12-10

### Neu

- Farb-Themes: zehn Farbtöne, Original und eigene Farbe, kombinierbar mit Hell- und Dunkelmodus
- Ayvos Augen leuchten bei Farbvorschau und Auswahl kurz in der jeweiligen Farbe

### Geändert

- Farbwahl wird lokal gespeichert; nach der Vorschau kehren Ayvos Augen automatisch zur normalen Farbe zurück

## 2.8.2 – 2026-12-10

### Neu

- 120 neue Bluetooth-Demo-Geräte in 12 Kategorien mit Suche, Filter und Mehrfachauswahl
- Bluetooth-Demo: mehrere Geräte gleichzeitig verbinden, Räumen zuordnen und wieder trennen
- Kompakte Ayvo-Statusleiste am Anfang der App: An, Aus, hört zu, schläft, denkt nach und weitere Zustände
- Founder-Bereich: Shiggy

### Geändert

- Musik-Visualizer mit geglätteten Frequenzbalken, ruhender Anzeige bei Pause und Unterstützung für reduzierte Bewegung
- Developer-Liste: Christoph S. korrigiert, Shiggy als Founder separat aufgeführt
- Roadmap 2.9.0 um Geräteverwaltung, Verbindungsstatus und Datenschutz ergänzt

### Behoben

- Bluetooth-Demo funktioniert ohne Browser-Bluetooth, Berechtigungen oder echte Hardware
- Mehrfachverbindungen erhalten eindeutige Geräte-IDs und vermeiden doppelte Katalog-Einträge

## 2.8.1 – 2026-12-10

### Geändert

- Roadmap aktualisiert: nächste Version ist 2.9.0 mit Automatisierungs-Vorschau, Energie-Verlauf in kWh und Erinnerung für „Ich geh raus“

### Behoben

- Roadmap zeigte noch 2.4.0 als nächste Version

## 2.8.0 – 2026-12-10

### Neu

- „Ich geh raus“: Ayvo prüft Wetter, Termine von heute und die Mitnehmen-Liste (Schlüssel, Geldbörse, Handy …)
- Kleidungsempfehlung nach Wetter: warm, Regen, Wind, Schnee
- Wetterfragen wie „Wie wird das Wetter?“ oder „Muss ich eine Jacke anziehen?“
- Wetter über Open-Meteo, der Wohnort wird im Profil gespeichert (ersatzweise Standort, wenn erlaubt)
- Kalender-Import über .ics-Datei, lokal im Browser
- Eigene Karte „Kalender & Wetter“ in den Einstellungen mit KI-Verbindungstest

### Geändert

- Die KI bekommt Wetter, Termine und Mitnehmen-Liste als Text. Ohne KI antwortet Ayvo mit denselben Daten über feste Regeln
- Fehlt die lokale KI, nennt Ayvo den genauen Grund: Adresse, Modell fehlt oder Ollama nicht erreichbar

### Behoben

- Die KI reagierte nicht, wenn Ollama nicht erreichbar war. Jetzt kommt eine konkrete Anleitung

## 2.7.1 – 2026-12-10

### Geändert

- Die Profilabfrage „Willkommen zurück“ erscheint nur beim Öffnen der App, nicht direkt nach dem Anmelden

## 2.7.0 – 2026-12-10

### Neu

- Discord-Webhook pro Nutzer in den Einstellungen unter Updates, lokal gespeichert
- Benachrichtigung in den eigenen Discord-Kanal bei neuen Updates und Changelog nach dem Update
- Test-Button, um den Webhook gleich auszuprobieren

## 2.6.0 – 2026-12-10

### Neu

- Beim Öffnen der App fragt Ayvo auch angemeldete Nutzer, ob Persönlichkeit und Anrede noch passen
- Schalter „Beim Öffnen der App anzeigen“ im Profil, um das abzuschalten

## 2.5.3 – 2026-12-10

### Behoben

- Senden-Button im Assistenten reagierte auf manchen Android-Geräten nicht. Tippen, Enter und Senden nutzen jetzt denselben Weg

## 2.5.2 – 2026-12-10

### Geändert

- Chat mit Ayvo: während die KI antwortet, erscheint sofort ein Platzhalter, und die Wartezeit ist auf 12 Sekunden begrenzt

### Behoben

- Senden im Assistenten schien ohne Reaktion zu bleiben, wenn die lokale KI nicht erreichbar war

## 2.5.1 – 2026-12-10

### Neu

- Updates in den Einstellungen: nach neuen Versionen suchen und die neue Datei herunterladen
- Willkommensseite „Herzlich willkommen bei v…“ mit allen Neuerungen, beim ersten Öffnen jeder neuen Version

## 2.5.0 – 2026-12-10

### Neu

- Freie Nachrichten an Ayvo: die lokale KI antwortet über Ollama (Endpunkt in den Einstellungen)
- Die KI kennt dein Profil: Spitzname, Anrede, Persönlichkeit und „Über mich“
- Befehle wie Licht, Szenen oder Temperatur laufen weiterhin direkt über die App

### Geändert

- Ist die lokale KI nicht erreichbar, antwortet Ayvo mit den eingebauten Antworten und sagt dazu, was fehlt

## 2.4.5 – 2026-12-10

### Geändert

- Beat-Punkt in der oberen Zeile des Players entfernt

## 2.4.4 – 2026-12-10

### Geändert

- BPM-Anzeige im Player und in der Wiedergabe-auf-Karte entfernt

## 2.4.3 – 2026-12-10

### Neu

- Quellen-Logo im Player und in der Wiedergabe-auf-Karte (vorerst Platzhalter in der Markenfarbe)

### Geändert

- Beat sitzt jetzt in der Mitte der oberen Zeile des Players, zwischen Quelle und BPM

## 2.4.2 – 2026-12-10

### Neu

- Wiedergabe-Quelle im Player: Spotify, Apple Music, YouTube Music oder Ayvo Ambient Synth
- Die Quelle wechselt automatisch mit jedem neuen Titel. Ein Tipp auf die Quelle schaltet weiter

### Geändert

- Beat in der Mitte des Players: pulsiert im Tempo des Titels
- Die Wiedergabe-auf-Karte zeigt die aktuelle Quelle

## 2.4.1 – 2026-12-10

### Neu

- Wiedergabe-auf-Karte: zeigt, in welchen Räumen gerade Musik läuft, mit animiertem Equalizer
- Beat im Musik-Player: Kick im Tempo des Titels und Puls im Visualizer
- Beat-Anzeige neben dem BPM-Wert, im Rhythmus des Titels

### Geändert

- Visualizer mit stärkerer Gewichtung der Bässe und Leuchteffekt bei jedem Schlag
- Lautsprecher, die gerade spielen, zeigen statt des Symbols einen Equalizer

## 2.4.0 – 2026-12-10

### Neu

- Bluetooth-Geräte in den Einstellungen: Gerät in der Nähe suchen, Verbindung testen und als Gerät mit Raum und Typ hinzufügen
- Gefundene Geräte werden lokal gespeichert

### Geändert

- Steuerung von Bluetooth-Geräten folgt erst mit dem Protokoll des jeweiligen Herstellers. Bis dahin sind sie Einträge in der App

## 2.3.9 – 2026-12-10

### Neu

- Konto im Profil: E-Mail ändern und Passwort festlegen oder ändern
- Ist ein Passwort gesetzt, fragt der Login danach

### Geändert

- Schieberegler im Profil im Glas-Design mit gefüllter Leiste

## 2.3.8 – 2026-12-10

### Behoben

- Profil war für bereits angemeldete Nutzer leer und nicht bearbeitbar. Es wird jetzt automatisch angelegt

## 2.3.7 – 2026-12-10

### Geändert

- Timer-Umschalter Timer, Stoppuhr und Uhrzeit mit gleitender Liquid-Glass-Animation wie in der Navigation

## 2.3.6 – 2026-12-10

### Neu

- Profil-Symbol oben in der Kopfzeile nach dem Login
- Profil bearbeiten (inklusive Persönlichkeit, Ausprägung und Feinabstimmung) direkt über das Symbol

## 2.3.5 – 2026-12-10

### Neu

- Timer-Ansicht mit drei Bereichen: Timer, Stoppuhr und Uhrzeit
- Stoppuhr mit Start, Pause, Runden und Zurücksetzen (Hundertstelsekunden)
- Uhrzeit mit Sekunden und Datum

## 2.3.4 – 2026-12-10

### Geändert

- Widgets aus der App entfernt. Sie kommen als Startbildschirm-Widgets in einer nativen App (siehe Roadmap)

## 2.3.3 – 2026-12-10

### Geändert

- Discord-Leisten: offizielles Discord-Logo statt Symbol, ohne Link-Zeichen

## 2.3.2 – 2026-12-10

### Neu

- Community-Bereich unter Einstellungen: Discord-Leisten für den offiziellen Server und den Support-Server
- Entwickler-Liste: oleandroxxx, Christoph. S, !Syntax, Luca und Shiggy (weitere folgen)

## 2.3.1 – 2026-12-10

### Geändert

- Roadmap: Widgets auf dem Startbildschirm des Handys sind für später vorgemerkt. Dafür braucht es eine native App (iPhone und Android)

## 2.3.0 – 2026-12-10

### Neu

- Profil pro Nutzer: wird lokal und getrennt nach Name und E-Mail gespeichert
- Persönlichkeit wählen: Freundlich, Sachlich, Humorvoll, Fürsorglich oder Knapp
- Ausprägung-Regler und Feinabstimmung für Wärme, Humor, Förmlichkeit und Ausführlichkeit
- Anrede (Du oder Sie), Spitzname und ein Feld „Über mich“
- Profil-Einrichtung nach dem ersten Login, jederzeit änderbar in den Einstellungen
- Neu-Hinweis beim Öffnen: zeigt die Änderungen einer neuen Version genau einmal

### Geändert

- Begrüßung und Assistenten-Antworten richten sich nach Profil und Persönlichkeit
- Roadmap: Automatisierungs-Vorschau und Energie-Verlauf sind jetzt für 2.4.0 geplant

## 2.2.0 – 2026-12-10

### Neu

- Widgets auf dem Home: Energie, Szene, Gerät, Klima und Verlauf
- Bearbeiten-Modus: Widgets hinzufügen, entfernen, verschieben und das Ziel ändern
- Verlauf-Widget zeigt alle gespeicherten Aktivitäten, scrollbar
- Widgets werden lokal gespeichert

### Geändert

- Roadmap in der App aktualisiert, „Widgets“ ist nicht mehr zurückgestellt

### Behoben

- Anmelden ohne Namen: Hinweis erscheint direkt am Namensfeld, das Feld wird markiert

## 2.1.0 – 2026-12-10

### Neu

- Favoriten: Geräte in der Detailansicht anpinnen, sie erscheinen zuerst
- Hub-Hinweis, wenn der Hub nicht verbunden ist; Steuerung ist dann pausiert
- Barrierefreiheit: Bewegung reduzieren, hoher Kontrast, Schriftgröße

### Geändert

- Demo Reset ist nur noch mit ?dev in der URL sichtbar

## 2.0.0 – 2026-12-10

### Neu

- Liquid Glass 2.0 Design mit Obsidian- und Ceramic-Modus
- Räume, Geräte, Szenen, Automatisierungen und Timer mit Editoren
- Musik-Hub mit Web-Audio-Synthesizer und Multiroom-Gruppierung
- KI-Assistent mit Sprachsteuerung und lokalen Schnittstellen

