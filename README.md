# Ayvo App V2.8.5

**Website (nach erfolgreichem GitHub-Pages-Deployment):** https://leomarchnerlindinger-maker.github.io/Ayvo-App/

Smart Home & KI-Assistent im Liquid-Glass-Design. Interaktive Demo, keine echte Bluetooth-Kopplung oder Smart-Home-Steuerung.

## Start

`index.html` im Browser öffnen oder lokal mit `python -m http.server 8000` starten und `http://localhost:8000` aufrufen. Für PWA und Service Worker wird HTTPS oder localhost benötigt. Google Fonts und optionale externe Dienste benötigen Internet.

## Funktionen

- 120 Bluetooth-Demo-Geräte in 12 Kategorien, Suche, Filter und Mehrfachauswahl.
- Ayvo-Statusleiste, Musik-Visualizer und lokale Einstellungen.
- Theme-Studio: Obsidian, Midnight, Aurora, Espresso, Ceramic und Sandstone; sieben Farbpaletten, drei Glas-Optiken, Zufalls-Look und eigene Farben.
- Temporäre Augen-Farbvorschau, danach normale Augenfarbe.
- Changelog und Roadmap in der App.

## Versionsverlauf und Ausblick

In den Einstellungen unter **Version & Roadmap**: vollständiger Versionsverlauf seit 2.0.0, aktuelle Neuerungen, geplante V2.9.0 und spätere Vorschläge. Der erste Start nach einem Versionswechsel zeigt die Neuerungen und den Ausblick. Siehe [CHANGELOG.md](CHANGELOG.md) und [ROADMAP.md](ROADMAP.md).

Die Update-Suche liest `update.json` auf der eigenen Website; bei lokal geöffneter HTML-Datei nutzt sie die Datei im GitHub-Hauptbranch. Für jede Veröffentlichung müssen Versionsnummer, Changelog und Download-Link gemeinsam aktualisiert werden.

## GitHub Pages

Eigenständiger HTML-Build. Unter Settings > Pages als Quelle GitHub Actions einstellen. Der mitgelieferte Workflow veröffentlicht die App sowie eine versionierte HTML-Datei. Bei einem neuen Release Versionsnummer, Changelog, Roadmap, Update-Datei und Download-Link gemeinsam aktualisieren.

## Team

Founder: Shiggy. Developer: oleandroxxx, Christoph S., !Syntax, Luca.

Siehe [CHANGELOG.md](CHANGELOG.md). Keine neue Lizenz festgelegt; vorhandene Rechte und Lizenzhinweise bleiben unberührt.
