# MetalInfo – Web-App (Windows, iOS, Android, überall)

Dies ist dieselbe Werkstoff-Datenbank wie in der Android-App, aber als
**installierbare Web-App (PWA)**. Sie läuft in jedem modernen Browser und
funktioniert nach dem ersten Besuch **komplett offline**.

## Was ist drin?

```
MetalInfoWeb/
├── index.html            ← komplette App (Oberfläche + Suche + Logik)
├── materials.json         ← Werkstoffdaten (identisch zur Android-App)
├── manifest.webmanifest   ← macht die Seite "installierbar"
├── sw.js                  ← Service Worker: legt alles offline ab
└── icons/                 ← App-Icons (Platzhalter – gerne durch eigenes Design ersetzen)
```

## Online stellen (damit andere die App nutzen/installieren können)

Lade **alle Dateien dieses Ordners** (inkl. `icons/`-Unterordner, mit
gleicher Ordnerstruktur) auf einen beliebigen Webspace/Hosting hoch, z. B.:

- Dein bestehender Webspace zu `www.mattalpji.ch` (z. B. Unterordner
  `/metalinfo/`)
- Kostenlose Alternativen zum Testen: GitHub Pages, Netlify, Vercel,
  Cloudflare Pages (einfach den Ordner per Drag&Drop hochladen)

**Wichtig:** Für die "App installieren"-Funktion (Punkt unten) verlangen
Browser zwingend **HTTPS** – nicht `http://`. Praktisch jedes Hosting von
heute liefert automatisch ein HTTPS-Zertifikat mit.

Danach ist die App unter der jeweiligen URL erreichbar, z. B.
`https://www.mattalpji.ch/metalinfo/`.

## Wie Nutzer die App "installieren"

Nach dem Hochladen können Besucher die Seite wie eine normale App auf ihr
Gerät holen – ganz ohne App Store:

- **Android (Chrome):** Seite öffnen → Chrome zeigt automatisch einen
  Banner "Zum Startbildschirm hinzufügen" bzw. über das Drei-Punkte-Menü
  → "App installieren".
- **iPhone/iPad (Safari):** Seite öffnen → Teilen-Symbol (Quadrat mit
  Pfeil nach oben) → **"Zum Home-Bildschirm"**. Die App taucht danach mit
  eigenem Icon auf dem Home-Bildschirm auf, startet ohne Browser-Rahmen
  und funktioniert offline.
- **Windows/Mac (Chrome oder Edge):** Seite öffnen → Symbol in der
  Adressleiste (meist ein kleiner Bildschirm mit Pfeil, "App
  installieren") → bestätigen. Die App bekommt ein eigenes Fenster und
  einen Eintrag im Startmenü, wie ein normales installiertes Programm.

Man **muss** die App nicht installieren, um sie zu nutzen – ein einfacher
Website-Besuch reicht auch, dann läuft sie eben im Browser-Tab.

## Offline-Verhalten

Beim allerersten Öffnen braucht es einmalig eine Internetverbindung, damit
der Browser die Dateien (App + Werkstoffdaten) herunterlädt und im
Hintergrund zwischenspeichert (`sw.js` übernimmt das automatisch). Danach
funktioniert Suche und Anzeige ohne Internetverbindung – auch im Flugmodus.

## Eigenes App-Icon einsetzen

Die mitgelieferten Icons (`icons/icon-192.png`, `icons/icon-512.png`,
`icons/icon-512-maskable.png`) sind ein schlichter Platzhalter. Ersetze sie
einfach durch eigene PNG-Dateien **mit identischem Dateinamen und
identischen Pixel-Maßen** (192×192 bzw. 512×512) – kein weiterer
Code-Eingriff nötig. Für "maskable" am besten das Motiv mittig mit
deutlichem Rand lassen (Android schneidet die Ecken rund/eckig ab, je nach
Gerät).

## Datenbank erweitern

Identisch zur Android-App: `materials.json` ist eine einfache Liste von
Objekten (siehe README der Android-App, Abschnitt "Die Werkstoffdatenbank
erweitern", für das genaue Format). Einfach Einträge ergänzen und die Datei
auf dem Server ersetzen – beim nächsten Besuch holen sich Nutzer, die online
sind, automatisch die aktualisierte Version (`sw.js` erkennt neue Inhalte
beim nächsten Laden).

## Unterschied zur Android-App

Technisch ist dies kein "echtes" natives Programm, sondern eine Website, die
sich wie eine App verhält (Progressive Web App). Für diesen Anwendungsfall
(Werkstoffe offline nachschlagen) ist der Unterschied im Alltag kaum
spürbar – dafür deckt eine einzige Code-Basis Windows, iOS und Android ab,
ganz ohne App Store, Entwickler-Konto oder Signierungs-Schlüssel.
