# PrintBar

Avancement des imprimantes 3D Cosmyx (API CosmOS), en un coup d'œil.

| | Où | Dossier | Releases |
|---|---|---|---|
| **Windows** | barre des tâches Windows 11, entre la météo et Démarrer | [`windows/`](windows/LISEZMOI.md) | `windows-vX.Y` → `PrintBar-Windows-vX.Y.zip` |
| **Android** | une notification unique (Pixel / Android 16) | [`android/`](android/README.md) | `vX.Y.Z` → `PrintBar-vX.Y.Z.apk` |

Les deux versions affichent la même chose : un segment par machine (nom ou « IP · fin du SN », %, barre, temps restant et heure de fin), le détail par machine (fichier, couches, températures, modèle, SN, logiciel), et ouvrent `http://<ip>/mission-control-viewer/` au clic.

Ce que les deux versions savent de l'API CosmOS : [`docs/API-CosmOS.md`](docs/API-CosmOS.md).

## Builds

GitHub Actions, un workflow par plateforme, déclenché seulement par ses propres fichiers :

- `.github/workflows/windows.yml` : build sur `windows-latest` (.NET Framework 4.8) ; artefact sur chaque PR, release `windows-vX.Y` au merge sur `main` (la version vient de `windows/src/Program.cs`).
- `.github/workflows/build.yml` : APK signée ; artefact sur chaque PR, release `vX.Y.Z` (« dernière version ») au merge sur `main`.
