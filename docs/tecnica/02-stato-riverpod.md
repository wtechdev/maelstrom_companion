# 02 — Stato applicativo (Riverpod)

## Mappa dei provider

| Provider | Tipo | File | Dipende da | Consumato da |
|---|---|---|---|---|
| `tokenStorageProvider` | `Provider<TokenStorage>` | `lib/core/auth/auth_provider.dart:5` | — | auth, setup, logout |
| `authStateProvider` | `FutureProvider<bool>` | `auth_provider.dart:7-10` | `tokenStorageProvider` | redirect router (`app_router.dart:18`) |
| `apiClientProvider` | `FutureProvider<ApiClient?>` | `auth_provider.dart:12-18` | `tokenStorageProvider` | tutti i provider di feature |
| `selectedProjectProvider` | `StateProvider<Project?>` | `lib/core/providers/selected_project_provider.dart:5` | — | `ProjectsScreen` (scrive), `TimerScreen` (legge) |
| `_projectsProvider` | `FutureProvider<List<Project>>` (privato) | `lib/features/projects/projects_screen.dart:8-12` | `apiClientProvider` | `ProjectsScreen` |
| `timerProvider` | `StateNotifierProvider<TimerNotifier, TimerState>` | `lib/features/timer/timer_provider.dart:158-162` | `apiClientProvider` | `TimerScreen` |
| `timesheetProvider` | `StateNotifierProvider<TimesheetNotifier, TimesheetState>` | `lib/features/timesheet/timesheet_provider.dart:45-49` | `apiClientProvider` | `TimesheetScreen` |
| `weekProvider` | `StateNotifierProvider<WeekNotifier, WeekState>` | `lib/features/week/week_provider.dart:73-78` | `apiClientProvider` | `WeekScreen` |

Nessun provider è `autoDispose`: lo stato sopravvive al cambio di tab e alla chiusura del popover (la finestra viene solo nascosta).

## Pattern StateNotifier

Tutti i notifier seguono lo stesso schema:

```dart
// stato immutabile con copyWith e flag di reset esplicito
TimesheetState copyWith({List<TimesheetEntry>? voci, bool? loading, String? errore, bool clearErrore = false})

// il costruttore del notifier lancia subito il caricamento
TimesheetNotifier(this._client) : super(const TimesheetState()) { carica(); }

// il provider lancia un'eccezione se il client non è ancora pronto
final client = ref.watch(apiClientProvider).valueOrNull;
if (client == null) throw Exception('ApiClient non disponibile');
```

| Stato | Campi | File |
|---|---|---|
| `TimerState` | `status: TimerStatus`, `loading`, `errore`, `pendingEntry: PendingTimerEntry?` | `timer_provider.dart:10-37` |
| `TimesheetState` | `voci`, `loading`, `errore` + getter `totaleMinuti`, `totaleFormattato` | `timesheet_provider.dart:6-26` |
| `WeekState` | `summary`, `settimanaCorrente` (lunedì), `loading`, `errore` | `week_provider.dart:6-32` |

## Metodi dei notifier

| Notifier | Metodo | Effetto |
|---|---|---|
| `TimerNotifier` | `carica()` | `getTimerStatus`; se attivo avvia il tick (`:47-56`) |
| | `avviaTimer(projectId)` | `startTimer` + tick (`:58-69`) |
| | `fermaTimer()` | `stopTimer`, ferma tick, svuota titolo tray, imposta `pendingEntry` (`:71-87`) |
| | `confermaSalvataggio(tipoAttivita, descrizione)` | `salvaTimeEntry` con `data: DateTime.now()`, poi `clearPending` (`:89-110`) |
| | `annullaSalvataggio()` | scarta `pendingEntry` ed errore (`:112-114`) |
| | `registraOreManuale(...)` | `salvaTimeEntry` per la data odierna (`:116-137`) |
| | `_avviaTick()` | `Timer.periodic(1s)`: aggiorna titolo tray `● HH:MM:SS` e forza il rebuild (`:139-147`) |
| `TimesheetNotifier` | `carica()` | `getTimesheetOggi` (`:34-42`) |
| `WeekNotifier` | `carica()` | `getTimesheetWeek(weekStart: settimanaCorrente)` (`:46-55`) |
| | `settimanaPrec()` / `settimanaSucc()` | ±7 giorni; `succ` bloccato se il lunedì successivo è nel futuro (`:57-70`) |

## Invalidazioni incrociate

```
login riuscito (setup_screen.dart:60-62)
  ref.invalidate(authStateProvider)
  ref.invalidate(apiClientProvider)      → ricrea timer/timesheet/week provider
  await ref.read(authStateProvider.future)

salvataggio manuale riuscito (timer_screen.dart:271-275)
salvataggio da conferma timer (timer_screen.dart:473-478, ref.listen pending → null senza errore)
  ref.invalidate(timesheetProvider)      → ricarica "Oggi"
  ref.invalidate(weekProvider)           → ricarica "Settimana" (torna alla settimana corrente)

logout (home_shell.dart:19-24)
  storage.cancella()
  ref.invalidate(authStateProvider)      → NB: apiClientProvider non viene invalidato
  context.go('/setup')
```

## Gestione errori

| Layer | Meccanismo |
|---|---|
| HTTP | `_parseResponse` lancia `ApiException(statusCode, message)` per status non 2xx (`api_client.dart:43-54`) |
| Notifier timer | `on ApiException` → `e.message`; altri errori → messaggio fisso ("Impossibile avviare/fermare/salvare…") |
| Notifier timesheet/week, `carica` timer | `catch (e)` → `'Errore caricamento: $e'` (testo tecnico mostrato all'utente) |
| UI | campo `errore` non nullo → testo rosso + pulsante "Riprova" (Oggi, Settimana, Progetti) |
