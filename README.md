# Save me a seat 🥺

Eine einzelne statische Seite (`index.html`), ohne Build und ohne Abhängigkeiten.

## Lokal testen
`index.html` einfach im Browser öffnen.

## Auf GitHub Pages hosten (gratis)
1. Neues **öffentliches** Repo auf GitHub anlegen, z. B. `save-me-a-seat`.
2. In diesem Ordner:
   ```bash
   git init -b main
   git add .
   git commit -m "Save me a seat"
   git remote add origin https://github.com/<DEIN-USER>/save-me-a-seat.git
   git push -u origin main
   ```
3. Im Repo: **Settings → Pages → Source: "Deploy from a branch" → Branch `main` / `(root)` → Save**.
4. Nach ca. 1 Minute ist die Seite hier erreichbar: `https://<DEIN-USER>.github.io/save-me-a-seat/`

## Anpassen (alles in `index.html`)
- **Namensliste**: `const NAMES = { ... }` im `<script>`, Namen als Hash. Hash erzeugen: `index.html?hash=Julia,Max` öffnen und die Zeilen hineinkopieren
  - Wert = maximale Stimmung am Barometer: `1.0` = 0–100 %, `0.5` = 0–50 %, `0.1` = 0–10 %
  - **negativ** (z. B. `-1`) = umgekehrt: Richtung „Ja“ traurig, Richtung „Nein“ fröhlich
  - nicht gelistete Namen nutzen `DEFAULT_FACTOR`
  - genauer Bereich + flüchtender Button: `[beiNein, beiJa, "nein"|"ja"|"beide"|"keiner"]`, z. B. `[0.45, 0.55, "nein"]`
  - unbekannte Namen: beide Buttons flüchten (`DEFAULT_FLEE`)
- **Name oben (Standard: Robert)**: in `const HOST` ändern, oder per Link überschreiben: `...?von=Anna`
- **Datum/Text**: im HTML-Block `.left`
