MAHMOUD LERNWELT – ANDROID BUILD

Was enthalten ist:
- Die aktualisierte Lernwelt-Weboberfläche unter www/index.html.
- Fester Qur'an-Player am unteren Bildschirmrand mit Play/Pause und Stopp.
- Islamischer Hijri-Kalender mit 12 arabischen Monatskugeln, golden markiertem aktuellem Monat und Tagesauswahl.
- Android-Projektvorlage mit Capacitor. Die Oberfläche wird lokal in der Android-App geladen; sie öffnet nicht einfach Chrome.
- GitHub Actions Workflow zum Erstellen einer APK.
- Offline-App-Shell (Startseite/HTML/Manifest wird lokal mitgeliefert und gecacht).

SO ERHÄLTST DU DIE APK:
1. Lade den Inhalt dieses ZIP in das Hauptverzeichnis des GitHub-Repositories Mahmoud-wissen/Mahmoud hoch (Ordnerstruktur beibehalten).
2. Öffne im Repository den Reiter Actions.
3. Wähle „Build Mahmoud Lernwelt APK“ und klicke „Run workflow“ (oder warte auf den automatischen Build nach einem Push auf main/master).
4. Nach erfolgreichem Build öffne den abgeschlossenen Workflow-Lauf und lade unter Artifacts „Mahmoud-Lernwelt-APK“ herunter.
5. Entpacke das Artifact und installiere app-debug.apk auf Android. Android kann vor der Installation die Erlaubnis für Apps aus dieser Quelle verlangen.

WICHTIG:
- Dies ist eine Android-Buildvorlage, noch keine fertige APK. In dieser Arbeitsumgebung ist kein Android SDK/Gradle installiert; deshalb konnte hier keine APK kompiliert oder getestet werden.
- Der GitHub-Workflow muss erfolgreich laufen, bevor eine APK existiert.
- Die Oberfläche und der App-Shell-Cache sind lokal enthalten. Qur'an-Audio, Firebase/Google-Anmeldung und andere Online-Dienste benötigen weiterhin Internet; Audio wird nicht vollständig vorab offline gespeichert.
- Für eine Veröffentlichung im Play Store braucht es später einen signierten Release-Build (AAB/APK) und passende Schlüssel. Die hier erzeugte Debug-APK ist zum Testen.
- Die Live-Webseite wurde nicht automatisch geändert oder veröffentlicht.

Zusatz: Die App enthält nun einen Hijri-Kalender mit Mondphasenanzeige und arabischen Monatsnamen (ohne deutsche Monatsnamen). Die Mondphase ist eine astronomische Näherung.
