# JoCAD Viewer

Schreibgeschützter Viewer für Projektdateien (.json) aus JoCAD 26: Modellbereich, Blattbereich und Drucklayouts.
Installierbare Web-App (PWA) für iPhone, iPad und Mac.

## Hosten mit GitHub Pages

1. Alle Dateien dieses Ordners in das Repository laden, ohne Unterordner dazwischen.
2. Im Repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, Branch **main**, Ordner **/ (root)**, speichern.
3. Nach ein bis zwei Minuten ist die App unter `https://BENUTZERNAME.github.io/REPOSITORY/` erreichbar.

Soll der Viewer in einem Repository liegen, in dem schon eine andere App liegt (zum Beispiel JoCAD 26), lade die Dateien in einen Unterordner wie `viewer/`. So bleibt die vorhandene `index.html` unangetastet. Die Adresse lautet dann `…/REPOSITORY/viewer/`.

## Auf den Home-Bildschirm

iPhone/iPad: Adresse in Safari öffnen → Teilen → **Zum Home-Bildschirm** → Hinzufügen.
Die App startet dann im Vollbild mit eigenem Symbol und nach dem ersten Start auch offline.

## Aktualisieren

Neue `index.html` hochladen und in `jocad-viewer-sw.js` die Versionsnummer in `CACHE` erhöhen (zum Beispiel `jocad-viewer-v2`).
Die App lädt die neue Fassung beim nächsten Start mit Internetverbindung.

## Dateien

| Datei | Zweck |
| --- | --- |
| `index.html` | die App |
| `jocad-viewer.webmanifest` | Name, Farben und Symbole für die Installation |
| `jocad-viewer-sw.js` | Offline-Start |
| `jocad-viewer-*.png` | App-Symbole |
