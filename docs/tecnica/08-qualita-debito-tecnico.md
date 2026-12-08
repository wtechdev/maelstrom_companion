# 08 — Qualità, test e debito tecnico

## Test

| Voce | Stato |
|---|---|
| Cartella `test/` | **assente**: nessun test unitario, widget o di integrazione |
| Dipendenze pronte | `flutter_test`, `mocktail` (`pubspec.yaml`, dev) |
| Iniezione per test | `ApiClient(httpClient: …)` e `ApiClient.login(httpClient: …)` accettano un `http.Client` finto |
| CI | nessuno step di test o analisi (vedi [07](07-build-release.md)) |

Candidati prioritari per i primi test (logica pura, senza UI):

| Oggetto | Cosa verificare |
|---|---|
| `WeekSummary.fromJson` | `grid`/`dayTotals` come `[]`, ore stringa, progetto senza righe |
| `TimesheetEntry.fromJson` / `durataFormattata` | ore stringa, arrotondamento minuti |
| `TimerStatus.fromJson` | formati annidato/piatto, `active`/`running` |
| `TokenStorage.salva` | normalizzazione URL e token |
| `ApiClient._parseResponse` (via metodi pubblici) | messaggio da `message`, body non JSON |

## Lint

`analysis_options.yaml` include solo `package:flutter_lints/flutter.yaml`, senza regole aggiuntive.

## Debito tecnico e anomalie rilevate (2026-12-08)

| # | Problema | Riferimento | Impatto |
|---|---|---|---|
| 1 | Token salvato in chiaro su file JSON invece che nel Keychain; `flutter_secure_storage` dichiarato ma inutilizzato; `CLAUDE.md` descrive il Keychain | `token_storage.dart:7-8`, `pubspec.yaml` | sicurezza |
| 2 | Logout invalida solo `authStateProvider`: `apiClientProvider` e i notifier restano col vecchio token fino al login successivo | `home_shell.dart:19-24` | basso (il login invalida `apiClientProvider`) |
| 3 | Il logout non revoca il token sul backend | `home_shell.dart:19-24` | sicurezza |
| 4 | `startTimer` non valorizza `progettoNome`: la vista timer attivo mostra "Timer attivo" e la conferma non ha il nome del progetto, salvo che `timer/status` restituisca `project_name` | `api_client.dart:118-124`, `timer_screen.dart:97` | UX |
| 5 | `PendingTimerEntry.fromJson` accetta `ore` solo numerico (gli altri modelli accettano anche stringhe) | `pending_timer_entry.dart:21` | crash se il backend serializza `ore` come stringa |
| 6 | La registrazione confermata usa `DateTime.now()`: un timer a cavallo della mezzanotte viene registrato nel giorno di conferma | `timer_provider.dart:100` | dato |
| 7 | `appRouter(ref)` chiamato in `build`: un nuovo `GoRouter` a ogni rebuild di `MaelstromApp` | `main.dart:82` | stato di navigazione perso se l'app root viene ricostruita |
| 8 | Nessuna gestione centralizzata del 401 (token scaduto) | `api_client.dart:43-54` | l'utente vede errori generici e deve fare logout a mano |
| 9 | Messaggi d'errore tecnici mostrati all'utente (`'Errore caricamento: $e'`) | `timesheet_provider.dart:40`, `week_provider.dart:53`, `timer_provider.dart:54` | UX |
| 10 | Bundle id di default `com.example.maelstromCompanion` | `AppInfo.xcconfig:11` | distribuzione |
| 11 | `getProfilo`, `AppTheme.tabBarHeight`, `AppTheme.paddingPagina`, `TimesheetEntry.descrizione` non usati | vari | codice morto |
| 12 | `CLAUDE.md` descrive il progetto come "skeleton" con struttura cartelle attesa diversa da quella reale (niente `features/auth`, `absences`, `profile`; c'è `setup`, `shell`, `projects`, `week`) e porta `8000` come porta dev, mentre il default in app è `8080` | `CLAUDE.md`, `setup_screen.dart:35` | documentazione |
| 13 | Nessun test, nessuna analisi in CI | — | regressioni |
