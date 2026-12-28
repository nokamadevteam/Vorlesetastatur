VORLESE-TASTATUR – PWA

Inhalt:
- index.html: deine ursprüngliche Vorlese-Tastatur
- manifest.webmanifest: Name, Symbol und App-Darstellung
- service-worker.js: Offline-Cache
- icons/: App-Symbole

INSTALLATION AUF DEM IPAD
1. Den gesamten Ordner auf einen HTTPS-Webhost hochladen (z. B. GitHub Pages).
2. Die veröffentlichte HTTPS-Adresse in Safari auf dem iPad öffnen.
3. Teilen -> Zum Home-Bildschirm.
4. Falls angeboten: „Als Web-App öffnen“ aktiviert lassen.
5. Hinzufügen.

Danach startet die App über das Symbol im Home-Bildschirm. Nach dem ersten vollständigen Laden
wird die Oberfläche für die Offline-Nutzung zwischengespeichert.

HINWEISE
- Für die erstmalige Bereitstellung ist eine HTTPS-Adresse erforderlich.
- Wort-Lernstand und Einstellungen werden lokal im Browser-Speicher abgelegt.
- Die Sprachausgabe nutzt die Sprachfunktionen von iPadOS/Safari. Verfügbarkeit und Offline-
  Verhalten einzelner Stimmen hängen von iPadOS und den installierten Stimmen ab.
- Diese PWA ist eine eigenständige Vorlese-App, keine systemweite Tastatur.
