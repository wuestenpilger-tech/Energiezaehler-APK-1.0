# Energiezähler – APK 1.0 GitHub-Build

## Inhalt

- Eigenständige App-Version 1.0.0
- App-ID: `de.waltercremer.energiezaehler`
- Web-App vollständig im Ordner `www`
- Capacitor 8.4.2
- Automatischer GitHub-Actions-Build für eine Debug-APK

## APK über GitHub bauen

1. Den **Inhalt dieses Ordners** in ein eigenes neues GitHub-Repository hochladen.
2. Auf GitHub den Reiter **Actions** öffnen.
3. Workflow **APK 1.0 bauen** auswählen.
4. **Run workflow** anklicken.
5. Nach erfolgreichem Lauf unter **Artifacts** die APK herunterladen.

Die erzeugte Datei heißt intern `app-debug.apk`. Sie ist für den Installationstest gedacht und noch keine signierte endgültige Play-Store-Release-APK.

## Wichtig

Dieses Projekt in ein eigenes Repository laden und nicht mit einer anderen App vermischen.
