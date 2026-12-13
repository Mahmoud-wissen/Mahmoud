MAHMOUD LERNWELT – WEBSEITE & INSTALLIERBARE APP

DATEIEN
- index.html: die Website / App
- manifest.webmanifest: App-Name und Installationsdaten
- service-worker.js: Offline-Grundgerüst für die App-Oberfläche
- icons/: App-Symbole für Android und iPhone

SO ÖFFNEST DU DIE WEBSITE
Lade den gesamten Ordner auf einen Webhost hoch, der HTTPS unterstützt. Die Startseite ist index.html. Alle Dateien und Ordner müssen zusammenbleiben.

INSTALLATION
- Android/Chrome: Website öffnen und „App installieren“ wählen (wenn der Browser es anbietet).
- iPhone/iPad: in Safari öffnen → Teilen → „Zum Home-Bildschirm“.

WICHTIG
Die installierbare Web-App benötigt eine HTTPS-Adresse (oder localhost zum Testen). Der Service Worker speichert die App-Oberfläche für einen späteren Aufruf. Qur’an-Audio, Gebetszeiten und andere externe Inhalte benötigen weiterhin eine Internetverbindung.

GOOGLE PLAY / APP STORE
Diese Version ist eine installierbare Web-App (PWA), noch kein veröffentlichter Store-Eintrag. Für Google Play kann sie z. B. mit einem vertrauenswürdigen TWA-Verfahren verpackt werden; für Apple ist ein iOS-App-Projekt bzw. eine geeignete Web-App-Einreichung nötig. Entwicklerkonten, Store-Materialien, Datenschutzangaben und die Prüfung durch die Stores bleiben erforderlich.

DIE ORIGINALE EINZELDATEI
Die HTML-Datei liegt zusätzlich separat neben diesem Paket als mahmoud_lernwelt_ultimate_verbessert.html.


FIREBASE-ANMELDUNG UND ADMINBEREICH
Siehe ANLEITUNG_FIREBASE_UND_UPLOAD.txt und firestore.rules.


UPDATE v3: Wochen-Duas mit erhaltener Merkliste, animierte Dhikr-Sprungreise mit Perlen-/Band- und 33/100/Unendlich-Modus, 5-Minuten-Gebetserinnerung, Wort-für-Wort-Koran-Audio und feststehender Audio-Leiste unten. Details siehe ANLEITUNG_FIREBASE_UND_UPLOAD.txt.


PWA-Update: Die Lernwelt zeigt jetzt einen sichtbaren „Als App installieren“-Knopf. Android/Chrome/Edge können den nativen Installationsdialog öffnen; iPhone/iPad erhalten die Anleitung für Safari > Teilen > Zum Home-Bildschirm. Siehe WEBAPP_INSTALLIEREN.txt.
