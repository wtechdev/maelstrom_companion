# Maelstrom Companion App

App macOS companion per il backend [Maelstrom](https://github.com/wtechdev/maelstrom) (Laravel 12).
Vive nella menubar macOS come popover compatto — nessuna icona nel dock.

## Funzionalità

- **Timer** — avvia e ferma il timer su un progetto, con aggiornamento in tempo reale nella menubar
- **Registrazione ore manuale** — inserimento ore a posteriori con tipo attività e descrizione
- **Timesheet oggi** — lista delle registrazioni del giorno corrente con totale ore
- **Vista settimanale** — griglia ore lun–dom per progetto con navigazione tra settimane
- **Frosted glass** — interfaccia con effetto vetro nativo macOS

## Requisiti

- macOS 13+
- Flutter 3.x
- Backend Maelstrom attivo e raggiungibile

## Avvio rapido

```bash
flutter pub get
flutter run -d macos
```

Al primo avvio, inserire l'URL del backend (icona ingranaggio) e le credenziali di accesso.

## Comandi utili

```bash
flutter run -d macos          # sviluppo con hot reload
flutter build macos           # build release
flutter analyze               # analisi statica
dart format lib/ test/        # formattazione codice
flutter test                  # esegui test
```

## Documentazione

La documentazione è in [`docs/`](docs/README.md) (indice per ruolo e attività in [`docs/INDEX.md`](docs/INDEX.md)):

| Sezione | Contenuto |
|---------|-----------|
| [docs/tecnica/](docs/tecnica/README.md) | Architettura, stato Riverpod, autenticazione, API client, modelli, integrazione macOS, build e release, debito tecnico |
| [docs/funzionale/](docs/funzionale/README.md) | Accesso, progetti, timer, registrazione manuale, oggi, settimana, menubar |
| [docs/archivio/](docs/archivio/README.md) | Documentazione storica (read-only) |

## Stack

- **Flutter** / **Dart** — UI e logica
- **Riverpod** 2.6 — state management
- **go_router** 14.6 — navigazione
- **tray_manager** / **window_manager** — integrazione macOS
- **macos_window_utils** — effetto frosted glass
- **http** — client HTTP
- **intl** — localizzazione italiana
- **path_provider** — persistenza credenziali
