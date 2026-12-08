# 07 — Build, release e distribuzione

## Comandi di sviluppo

```bash
flutter pub get
flutter run -d macos            # sviluppo con hot reload
flutter analyze                 # lint (analysis_options.yaml → package:flutter_lints/flutter.yaml)
dart format lib/
flutter build macos --release   # .app in build/macos/Build/Products/Release/Maelstrom Companion.app
```

## Pipeline CI — `.github/workflows/release.yml`

Trigger: push su `master` e tag `v*.*.*` (`:3-6`). Runner `macos-latest`, Flutter 3.38.9 stable.

```
checkout → setup Flutter → brew install create-dmg → pip3 install Pillow
 → flutter pub get → flutter build macos --release
 → python3 installer/generate_background.py              sfondo DMG 1200×800
 → nome DMG (:40-52)
      tag:    Maelstrom-Companion-<version pubspec>.dmg
      master: Maelstrom-Companion-nightly-<sha>.dmg
 → create-dmg (:54-67) → verifica esistenza (:69-77)
 → master: upload artifact, retention 30 giorni (:79-85)
 → tag:    installer/extract_changelog.py <versione> → gh release create con note (:87-100)
```

Nessuno step di `flutter analyze` o `flutter test` in CI. Nessuna firma/notarizzazione: il DMG non è firmato con Developer ID.

## Script `installer/`

| File | Uso |
|---|---|
| `build_dmg.sh` | build release + sfondo + `create-dmg` in locale (prerequisiti `create-dmg`, Pillow) |
| `generate_background.py` | ridimensiona `dmg_background_source.png` → `dmg_background.png` (ignorato da git) |
| `extract_changelog.py` | estrae da `CHANGELOG.md` la sezione della versione indicata, per le note della release GitHub |
| `dmg_background_source.png` | immagine brandizzata W Tech sorgente |

## Versioning

| Dove | Valore |
|---|---|
| `pubspec.yaml:5` | `version: 1.0.0+1` — usato dalla CI per il nome del DMG |
| `CHANGELOG.md` | sezioni `[X.Y.Z] — data`; schema X manuale, Y giornata, Z progressivo (vedi `CLAUDE.md`) |
| Tag | `v<X.Y.Z>`: deve coincidere con una sezione del CHANGELOG perché `extract_changelog.py` trovi le note |

Per una release: allineare `pubspec.yaml` e `CHANGELOG.md`, poi creare il tag `v<versione>` (push solo su istruzione esplicita dell'utente).
