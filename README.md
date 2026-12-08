# Lageplan Baulärmmessung

Browser-Tool zum Erstellen von Lageplänen für Protokolle von Baulärmmessungen (Immissionsschutz auf Baustellen).

**Direkt nutzen:** `index.html` herunterladen und im Browser öffnen (Internetverbindung nötig für Karte und Bibliothek). Bei aktivierten GitHub Pages läuft es auch online.

## Funktionen

- OpenStreetMap-Karte mit Adresssuche
- Punkte setzen und verschieben: Baumaschine (A), Immissionsort (I), Messort (M)
- Entfernungslinien Quelle → M / I mit Beschriftung in m
- Entfernungskorrektur je Immissionsort: ΔL = k·lg(s_I / s_M), k = 20 (Punktquelle) oder 10 (Linienquelle); L_I = L_M − ΔL
- Immissionsrichtwerte nach AVV Baulärm Nr. 3.1.1 (tags/nachts) mit Über-/Unterschreitung, Hinweis bei > 5 dB (Nr. 4.1)
- Blatt im Format A4 quer mit Legende, Nordpfeil, Maßstab
- **Bildexport für das Protokoll:** „Bild speichern (PNG)“ (2200 × 1556 px, doppelte Auflösung) oder „Bild kopieren“ und direkt in Word einfügen; zusätzlich Drucken / PDF
- Tabelle in die Zwischenablage (für Excel/Word), Projekt als JSON speichern/laden, Autospeicherung im Browser
- Start mit Deutschlandkarte; „Alles zurücksetzen“ (Sicherheitsabfrage per zweitem Klick) löscht Punkte, Titel, Einstellungen und den Browser-Speicher

## Hinweise

- Fundstelle der Abstandsumrechnung im Originaltext der AVV Baulärm (19.08.1970) vor Verwendung im Protokoll prüfen. Für genauere Prognosen: DIN ISO 9613-2.
- Kartendaten © OpenStreetMap-Mitwirkende (ODbL). Nutzung der Kachel- und Nominatim-Server gemäß OSM-Nutzungsrichtlinien (geringes Volumen).
