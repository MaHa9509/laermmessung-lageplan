# Lageplan Baulärmmessung

Browser-Tool zum Erstellen von Lageplänen für Protokolle von Baulärmmessungen (Immissionsschutz auf Baustellen).

**Online nutzen:** https://maha9509.github.io/laermmessung-lageplan/

**Lokal nutzen:** Repo als ZIP herunterladen (*Code → Download ZIP*), entpacken und `index.html` öffnen. Der Ordner `vendor/` muss daneben liegen. Internet wird nur für die Kartenkacheln und die Adresssuche gebraucht.

## Funktionen

- Kartengrundlage wählbar: **basemap.de** (BKG, farbig oder grau; Standard) oder OpenStreetMap; Adresssuche über Nominatim
- Punkte setzen und verschieben: Baumaschine (A), Immissionsort (I), Messort (M)
- Entfernungslinien Maschine → Messort und Maschine → IO mit Beschriftung in m (wahlweise nur von der maßgeblichen Maschine je IO)
- **Mehrere Maschinen:** je Maschine Messort und gemessener Pegel L_M
- Entfernungskorrektur je Maschine und IO: ΔL = k·lg(s_I / s_M), k = 20 (Punktquelle) oder 10 (Linienquelle); L_I = L_M − ΔL
- Energetische Summe am IO: L_I,ges = 10·lg Σ 10^(0,1·L_I,j)
- Immissionsrichtwerte nach AVV Baulärm Nr. 3.1.1 (tags/nachts) mit Über-/Unterschreitung, Hinweis bei > 5 dB (Nr. 4.1)
- Blatt im Format A4 quer mit Legende, Nordpfeil, Maßstab
- **Bildexport für das Protokoll:** „Bild speichern (PNG)“ (2200 × 1556 px, doppelte Auflösung) oder „Bild kopieren“ und direkt in Word einfügen; zusätzlich Drucken / PDF
- Tabelle in die Zwischenablage (für Excel/Word), Projekt als JSON speichern/laden, Autospeicherung im Browser
- Start mit Deutschlandkarte; „Alles zurücksetzen“ (Sicherheitsabfrage per zweitem Klick) löscht Punkte, Titel, Einstellungen und den Browser-Speicher

## Hinweise

- Fundstelle der Abstandsumrechnung im Originaltext der AVV Baulärm (19.08.1970) vor Verwendung im Protokoll prüfen. Für genauere Prognosen: DIN ISO 9613-2.
- Kartengrundlagen: © basemap.de / BKG (CC BY 4.0); © OpenStreetMap-Mitwirkende (ODbL). Nutzung der OSM-Kachel- und Nominatim-Server gemäß OSM-Nutzungsrichtlinien (geringes Volumen).
- Bildexport setzt voraus, dass der Kartendienst Zugriff aus dem Browser (CORS) erlaubt. Ist das nicht der Fall, zeigt das Tool einen Hinweis; dann andere Kartengrundlage wählen.
- Leaflet 1.9.4 liegt unter `vendor/leaflet/` (BSD-2-Clause, siehe `vendor/leaflet/LICENSE`).
