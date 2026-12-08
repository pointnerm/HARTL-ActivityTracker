# HARTL | ActivityTracker

Schlichter Tracker für Routinen und Gewohnheiten, als Web-App für den iPhone-Home-Bildschirm.
Tages- und Wochenziele, eigene Aktivitäten, Auswertung mit Kalender und Balkendiagrammen.
Funktioniert offline. Alle Daten bleiben auf dem Gerät.

## Online stellen (GitHub Pages)

1. Im Repository: **Settings → Pages**
2. Unter *Build and deployment*: Source **Deploy from a branch**, Branch **main**, Ordner **/ (root)** → **Save**
3. Nach 1–2 Minuten läuft die App unter
   **https://pointnerm.github.io/HARTL-ActivityTracker/**

## Auf dem iPhone installieren

1. Die Adresse in **Safari** öffnen
2. **Teilen** → **Zum Home-Bildschirm**
3. HARTL ab jetzt nur über das Icon starten. Safari und die Home-Bildschirm-App haben getrennte Speicher.

## Gut zu wissen

- **Backup:** Unter *Aktivitäten → Exportieren* ab und zu eine Sicherung speichern, z. B. in iCloud Drive.
- **Updates:** Geänderte Dateien hochladen und in `sw.js` die Version erhöhen (`hartl-v1` → `hartl-v2`). Die App lädt das Update beim nächsten Start.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die komplette App |
| `manifest.webmanifest` | Name, Icon und Vollbild-Modus für den Home-Bildschirm |
| `sw.js` | Offline-Cache |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | App-Icons |
