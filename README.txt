MAHMOUD LERNWELT – ANDROID-PROJEKT

Enthalten: aktualisierte Lernwelt mit eigenem Lesen-Tab, eigenem Hijri-Kalender-Tab, Harakat-Wortschatz, Hilal-Anzeige, Google-Login-Vorbereitung und PWA-Installation.

APK ERSTELLEN:
1. Projekt in ein GitHub-Repository hochladen.
2. GitHub Actions öffnen.
3. Workflow „Build Mahmoud Lernwelt APK“ auswählen und „Run workflow“ starten.
4. Nach erfolgreichem Lauf das Artefakt „Mahmoud-Lernwelt-APK“ herunterladen.

WICHTIG: Dieses ZIP enthält den Android-Quellcode und den Build-Workflow, aber noch keine fertige APK. Eine APK wird erst durch den Build erzeugt.

GOOGLE-ANMELDUNG:
Die Datei www/firebase-config.js enthält absichtlich Platzhalter für die Firebase-Web-App-Konfiguration. Echte Werte aus Firebase Console > Projekteinstellungen > Allgemein > Deine Apps eintragen. In Firebase Authentication Google aktivieren und mahmoud-wissen.github.io als autorisierte Domain eintragen. Firestore muss für Profil-/Login-Historie separat aktiviert und passend abgesichert werden.
