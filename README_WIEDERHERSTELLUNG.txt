MAHMOUD LERNWELT – WIEDERHERSTELLUNG

ENTHALTEN
- Bestehende Lernwelt aus dem zuletzt gespeicherten Hilal-Android-Build.
- Hijri-Kalender mit Hilal-Anzeige, 12 arabisch beschrifteten Monatskugeln, goldener Auswahl, Monatswechsel und Tagesauswahl.
- Google-Anmeldung über Firebase Authentication vorbereitet.
- Bestehende lokale Anmeldung bleibt als Alternative erhalten.

WICHTIG: GOOGLE-ANMELDUNG NOCH KONFIGURIEREN
Die Firebase-Projekt-ID mahmoud-ee58a ist eingetragen. Für eine echte Anmeldung fehlen die Web-App-Werte apiKey, appId und messagingSenderId. Diese Werte wurden bewusst NICHT geraten.

1. Öffne https://console.firebase.google.com/ und wähle mahmoud-ee58a.
2. Projekteinstellungen (Zahnrad) > Allgemein > Deine Apps. Falls noch keine Web-App existiert, eine Web-App registrieren.
3. Kopiere das dort angezeigte firebaseConfig-Objekt.
4. Öffne www/firebase-config.js und ersetze die HIER_... Platzhalter durch die echten Werte. authDomain und projectId prüfen.
5. Firebase Console > Authentication > Sign-in method: Google aktivieren.
6. Authentication > Settings > Authorized domains: mahmoud-wissen.github.io hinzufügen.
7. Firestore Database erstellen, wenn Benutzerprofile und Login-Verlauf in der Cloud gespeichert werden sollen.
8. Lade den Inhalt des Ordners www in das Hauptverzeichnis deiner GitHub-Pages-Webseite hoch. Bestehende Dateien vorher sichern.

Hinweis zu Cloud-Daten: Die Anmeldung funktioniert auch dann, wenn Firestore-Schreibrechte noch nicht eingerichtet sind; Profil-/Login-Verlauf-Speicherung wird dann in der Browser-Konsole als Fehler angezeigt. Für Firestore müssen passende Sicherheitsregeln gesetzt werden.

Die ZIP-Datei wurde vorbereitet, aber NICHT automatisch auf GitHub veröffentlicht.


NEUE VERSION: LESEN, KALENDER UND APP-INSTALLATION
- „Lesen“ und „Kalender“ sind eigene Reiter in der unteren Navigationsleiste.
- Der Lesebereich enthält Lernwörter mit Fatḥa, Kasra, Ḍamma und Sukūn sowie Lautschrift, Bedeutung und Vorlesefunktion.
- „App“ startet die PWA-Installation, sofern der Browser sie anbietet. Andernfalls zeigt die App die Installationsanleitung.
- Eine APK-Datei ist in diesem ZIP noch NICHT enthalten. Dafür muss das Android-Projekt gebaut und signiert werden. Der Android-Build-Workflow liegt im separaten Android-Projekt-ZIP.
- Google-Anmeldung braucht weiterhin die echte Firebase-Web-App-Konfiguration; Platzhalter in firebase-config.js ersetzen, Google-Anbieter aktivieren und die GitHub-Pages-Domain freigeben.


ERGÄNZUNG NACH UPLOAD VON google-services.json:
- API-Key, Projekt-ID, Storage-Bucket, Projekt-Nummer und Google OAuth Client-ID
  wurden aus der Android-Konfiguration übernommen.
- Die hochgeladene Datei ist eine ANDROID-Konfiguration und enthält keine Firebase
  Web-App-ID. Deshalb bleibt appId in firebase-config.js absichtlich als
  WEB_APP_ID_NOCH_EINTRAGEN markiert und die Website blockiert den Google-Login,
  bis die echte Web-App-ID eingetragen ist.
- Firebase Console > Projekteinstellungen > Allgemein > Deine Apps:
  Falls noch keine Web-App existiert, Web-App hinzufügen (</>), danach die
  Web-App-ID (beginnt typischerweise mit 1:...) in firebase-config.js bei appId
  eintragen.
- Authentication > Sign-in method > Google aktivieren.
- Authentication > Settings > Authorized domains: mahmoud-wissen.github.io
  hinzufügen.
- Danach Website-Dateien erneut auf GitHub Pages veröffentlichen.
