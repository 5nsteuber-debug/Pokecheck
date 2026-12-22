# PokéCheck

Android-App zum Abhaken der Pokémon-Arten. Die Pokémon-Namensliste wird beim GitHub-Actions-Build eingebettet; nach der Installation funktioniert die App offline.

## APK bauen
GitHub Actions startet automatisch nach einem Push auf `main`. Alternativ im Tab **Actions** den Workflow **Build PokéCheck APK (offline)** manuell starten. Danach im erfolgreichen Lauf unter **Artifacts** das Paket `PokeCheck-Offline-APK` herunterladen und `app-debug.apk` entpacken.
