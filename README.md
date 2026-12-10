MAHMOUD LERNWELT – ZUSAMMENGEFÜHRTE GITHUB-VERSION

Diese Version vereint:
- die vollständige Mahmoud Lernwelt / Web-App aus dem ZIP
- die neuere HTML-Version mit dem festen Qur'an-Audioplayer und Stop-Steuerung

DATEIEN
- index.html: vollständige Website und App
- manifest.webmanifest: Installationsdaten der PWA
- service-worker.js: Offline-Grundgerüst; Cache auf v2 aktualisiert
- icons/: App-Symbole

GITHUB PAGES
Alle Dateien und den Ordner icons direkt in das Stammverzeichnis (Root) des GitHub-Repositorys hochladen.
In GitHub unter Settings > Pages als Quelle „Deploy from a branch“, Branch „main“ und Ordner „/(root)“ auswählen.
Danach die veröffentlichte Pages-Adresse öffnen.

WICHTIG
Die installierbare Web-App benötigt HTTPS (GitHub Pages stellt HTTPS bereit). Qur'an-Audio, Gebetszeiten und andere externe Inhalte benötigen weiterhin eine Internetverbindung.
Dies ist eine PWA, keine native App im Play Store oder App Store.
