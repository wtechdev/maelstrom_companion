# 04 — API client

`ApiClient` (`lib/core/api/api_client.dart`) è l'unico punto di accesso HTTP. Costruito da `apiClientProvider` con `baseUrl` e `token` letti da `TokenStorage`; accetta un `http.Client` iniettabile (`:15-19`) per i test.

## Header e parsing

```dart
'Authorization': 'Bearer $token', 'Accept': 'application/json', 'Content-Type': 'application/json'   // :21-25
```

`_parseResponse` (`:43-54`): 2xx → `jsonDecode` come `Map` (body vuoto → `{}`); altrimenti `ApiException(statusCode, body['message'] ?? 'Errore <status>')`.

`ApiException` (`lib/core/api/api_exception.dart`): `statusCode: int?`, `message: String`.

## Endpoint usati

| Metodo Dart | HTTP | Path | Risposta attesa | Riga |
|---|---|---|---|---|
| `ApiClient.login` (statico) | POST | `/api/v1/companion/login` body `{email, password}` | `{data: {token, …}}` | `:58-79` |
| `getProfilo` | GET | `/api/v1/me` | mappa grezza — **mai chiamato** dall'app | `:81` |
| `getProjects` | GET | `/api/v1/me/projects` | `{data: [{id, name}]}` | `:83-87` |
| `getTimesheetOggi` | GET | `/api/v1/me/timesheet?da=<oggi>&a=<oggi>` | `{data: [TimesheetEntry]}` | `:89-94` |
| `getTimesheetWeek` | GET | `/api/v1/me/timesheet/week[?week=<lunedì>]` | `{weekStart, weekEnd, days, projects, grid, dayTotals, weekTotal}` senza wrapper `data` | `:96-104` |
| `getTimerStatus` | GET | `/api/v1/me/timer/status` | `{active, timer:{project_id, started_at}}`, con o senza wrapper `data` | `:106-111` |
| `startTimer` | POST | `/api/v1/me/timer/start` body `{project_id}` | `{success, timer:{project_id, started_at}}` | `:113-125` |
| `stopTimer` | POST | `/api/v1/me/timer/stop` | `{project_id, ore, started_at, stopped_at}` | `:127-130` |
| `salvaTimeEntry` | POST | `/api/v1/me/timesheet` body `{project_id, data: YYYY-MM-DD, ore, tipo_attivita, descrizione?}` | ignorata | `:132-146` |

Note sul backend (dal codice client e dalla documentazione storica, `archivio/deprecati/timer.md`):

- `timer/stop` non crea la registrazione: restituisce i dati e la registrazione nasce solo con `POST /timesheet` alla conferma.
- `week` deve essere il lunedì; il `grid` contiene ore già sommate per (progetto, giorno).

Endpoint documentati in `CLAUDE.md` ma non implementati nel client: `timesheet/stats`, `absences`.

## Tolleranza sui formati

| Variazione | Gestione | Dove |
|---|---|---|
| nome progetto in `name` o `nome` | `json['name'] ?? json['nome']` | `project.dart:6` |
| `ore` numero o stringa | `num` → `toDouble`, altrimenti `double.tryParse` (fallback 0) | `timesheet_entry.dart:39`, `week_summary.dart:46,59` |
| `ore` di `timer/stop` | **solo** `num` (`as num`): una stringa genera eccezione | `pending_timer_entry.dart:21` |
| `active` o `running` | `json['active'] ?? json['running']` | `timer_status.dart:14` |
| dati timer annidati o piatti | `timerMap?[...] ?? json[...]` | `timer_status.dart:16-20` |
| `grid` / `dayTotals` vuoti serializzati da PHP come `[]` | controllo `is Map` | `week_summary.dart:34-37,42` |
| chiavi `grid` stringa vs `id` intero | `pMap['id'].toString()` | `week_summary.dart:41` |
| `startTimer` senza `active` | `TimerStatus(attivo: true, …)` costruito a mano; `started_at` mancante → `DateTime.now()` | `api_client.dart:117-124` |

## Limiti noti

- Nessun timeout esplicito sulle richieste, nessun retry, nessuna gestione centralizzata del 401 (token scaduto/revocato → errori nelle singole schermate, nessun ritorno automatico al login).
- `getTimesheetOggi` e `getTimesheetWeek` usano la data locale del dispositivo.
