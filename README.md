# ksnf

## Offline PMTiles Viewer

Dieses Repository enthält eine ausführliche HTML-Datei, mit der du `.pmtiles` lokal/offline im Browser öffnen kannst:

- `offline-pmtiles-viewer.html`

### Kurzstart

1. Lege die benötigten JS/CSS-Bibliotheken lokal ab:
   - `vendor/maplibre-gl.js`
   - `vendor/maplibre-gl.css`
   - `vendor/pmtiles.js`
2. Starte im Repo einen lokalen Server:
   - `python -m http.server 8080`
3. Öffne im Browser:
   - `http://localhost:8080/offline-pmtiles-viewer.html`
4. PMTiles-Datei auswählen und auf **Datei öffnen** klicken.

### Features

- Dateiauswahl + Drag&Drop
- Offline-fähig (mit lokalen Abhängigkeiten)
- Auto/Vector/Raster-Modus
- Optionaler MapLibre-Style per JSON-Editor
- Statusmeldungen und Fehlerhinweise
