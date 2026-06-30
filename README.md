# Kassenbuch – Wochenbudget-Tracker

Ein einfacher, eigenständiger Wochenbudget-Tracker. Läuft komplett im Browser,
keine Server, keine Datenbank – alle Daten bleiben lokal auf dem jeweiligen Gerät.

## Online stellen mit GitHub Pages

1. Auf [github.com](https://github.com) ein neues, öffentliches Repository anlegen
   (z. B. `kassenbuch`).
2. Alle Dateien aus diesem Ordner (`index.html`, `manifest.json`, `icon-192.png`,
   `icon-512.png`) in das Repository hochladen – entweder per Drag & Drop im
   Browser ("Add file" → "Upload files") oder per Git:
   ```
   git init
   git add .
   git commit -m "Kassenbuch hinzufügen"
   git branch -M main
   git remote add origin https://github.com/DEIN-NUTZERNAME/kassenbuch.git
   git push -u origin main
   ```
3. Im Repository zu **Settings → Pages** gehen.
4. Unter "Build and deployment" als Source **Deploy from a branch** wählen,
   Branch **main** und Ordner **/ (root)** auswählen, speichern.
5. Nach ein bis zwei Minuten ist die Seite erreichbar unter:
   ```
   https://DEIN-NUTZERNAME.github.io/kassenbuch/
   ```

## Auf dem Handy zum Homescreen hinzufügen

**iPhone (Safari):**
Seite öffnen → Teilen-Symbol → "Zum Home-Bildschirm" → Hinzufügen.

**Android (Chrome):**
Seite öffnen → Menü (drei Punkte) → "Zum Startbildschirm hinzufügen" →
Hinzufügen.

Danach liegt ein eigenes Icon auf dem Homescreen und die App öffnet sich
ohne Browser-Leiste, wie eine normale App.

## Wichtig zu wissen

- Alle Daten (Budget, Buchungen, Verlauf) werden **lokal im Browser**
  gespeichert (localStorage), nicht in der Cloud. Telefon und PC haben
  also jeweils ihren eigenen, getrennten Stand.
- Ein Zurücksetzen der Browserdaten oder das Löschen der Website-Daten
  löscht auch den Kassenbuch-Verlauf.
- Es findet keine Synchronisierung zwischen Geräten statt.
