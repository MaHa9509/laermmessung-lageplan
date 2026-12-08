# Hinweise für Claude

## Arbeitsweise mit Git / GitHub

- Nie direkt auf `main` pushen. Jede Änderung auf einem eigenen Branch und als Pull Request.
- **Vor jeder neuen Änderung prüfen, ob der letzte PR bereits gemerged ist**
  (`gh api "repos/MaHa9509/laermmessung-lageplan/pulls?state=all&per_page=5"`, Feld `merged_at`).
  - Gemerged: neuen Branch vom aktuellen `main` anlegen.
  - Noch offen: Den Nutzer darauf hinweisen und fragen, ob auf dem offenen PR weitergearbeitet oder gewartet werden soll.
  - Geschlossen ohne Merge: Den Nutzer darauf hinweisen.
- **Am Ende jeder Antwort mit Änderungen den Link zum PR angeben.**

## Projekt

- Das Tool ist eine einzelne Datei `index.html`, kein Build. Leaflet 1.9.4 liegt lokal unter `vendor/leaflet/`.
- Kartengrundlagen: basemap.de (Standard) und OSM. Projektdaten-Format v2: Messort (`mp`) und Pegel (`lm`) je Maschine; ältere Stände werden in `migrate()` umgestellt.
- Sprache der Oberfläche und Doku: Deutsch.
