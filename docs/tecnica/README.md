# Analisi Tecnica — Maelstrom Companion

Documentazione tecnica della app Flutter macOS. Per il comportamento lato utente vedi [`/docs/funzionale`](../funzionale/README.md).

## Indice

| # | File | Argomento |
|---|---|---|
| 01 | [Architettura](01-architettura.md) | Stack, layout `lib/`, avvio, routing, flusso dati, punti di estensione |
| 02 | [Stato (Riverpod)](02-stato-riverpod.md) | Provider, notifier, invalidazioni incrociate, gestione errori |
| 03 | [Autenticazione e credenziali](03-autenticazione.md) | Login companion, TokenStorage, percorsi file, sicurezza token, logout |
| 04 | [API client](04-api-client.md) | Endpoint usati, parsing, tolleranza formati backend, limiti |
| 05 | [Modelli dati](05-modelli.md) | Project, TimesheetEntry, TimerStatus, PendingTimerEntry, TipoAttivita, WeekSummary |
| 06 | [Integrazione macOS](06-integrazione-macos.md) | Menubar, finestra popover, effetto vetro, tema, Info.plist, entitlements |
| 07 | [Build e release](07-build-release.md) | Comandi, CI GitHub Actions, DMG, script installer, versioning |
| 08 | [Qualità e debito tecnico](08-qualita-debito-tecnico.md) | Test (assenti), lint, anomalie rilevate |

Capitoli non previsti perché non applicabili: database (nessuna persistenza locale oltre al file credenziali), multi-tenancy, jobs, comandi, logging (solo `debugPrint` in `token_storage.dart:25`).

## Convenzioni di lettura

- Path relativi alla root del progetto `/Users/wayne/Code/maelstrom-companion`.
- Citazioni nel formato `file:linea` (es. `lib/core/api/api_client.dart:43`); `:N` da solo si riferisce al file citato nella stessa riga o sezione.
- Riferimenti al backend: repository Maelstrom (`/Users/wayne/Code/maelstrom`).

## Stato di aggiornamento

Generato il **2026-12-08** (overhaul: sostituisce i 10 documenti in `docs/` del 2026-03-22, ora in [`../archivio/deprecati/`](../archivio/deprecati/)). Allineato al commit `50e1e5c` (ultimo commit sul codice: `85fc3b8`, 2026-03-23, release 1.0.0).

Conteggi al 2026-12-08: 26 file Dart in `lib/` (~2.475 righe), 6 schermate, 8 provider (3 StateNotifier), 6 modelli + 1 enum, 9 metodi API, 0 test.
