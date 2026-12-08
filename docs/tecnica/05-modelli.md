# 05 — Modelli dati

Tutti in `lib/core/models/`: classi con campi `final` e costruttore `const`, parsing via `factory fromJson`. Nessun `toJson` (il body delle POST è costruito in `ApiClient`).

## Project — `project.dart`

| Campo | Tipo | Sorgente JSON |
|---|---|---|
| `id` | `int` | `id` |
| `nome` | `String` | `name` oppure `nome` |

## TimesheetEntry — `timesheet_entry.dart`

| Campo | Tipo | Sorgente JSON |
|---|---|---|
| `id` | `int` | `id` |
| `progetto` | `String` | `project.name` (fallback `'-'`) |
| `data` | `DateTime` | `data` |
| `ore` | `double` | `ore` (numero o stringa) |
| `descrizione` | `String?` | `descrizione` — letto ma non mostrato in UI |

| Getter | Risultato | Riga |
|---|---|---|
| `minutiTotali` | `(ore * 60).round()` | `:18` |
| `durataFormattata` | `2h 05m` / `2h` | `:20-24` |
| `orarioFormattato` | `2h 5m` / `2h` (l'API non fornisce orari inizio/fine: duplica la durata) | `:26-31` |

## TimerStatus — `timer_status.dart`

| Campo | Tipo | Note |
|---|---|---|
| `attivo` | `bool` | `active` o `running` |
| `progettoId` | `int?` | `timer.project_id` o `project_id` |
| `progettoNome` | `String?` | solo da `project_name` della risposta; `startTimer` non lo valorizza |
| `iniziato` | `DateTime?` | `timer.started_at` o `started_at` |

`TimerStatus.inattivo()` (`:12`). `elapsed` = `now - iniziato` (zero se `iniziato` è nullo, indipendentemente da `attivo`, `:25-26`); `elapsedFormattato` = `HH:MM:SS` (`:27-33`).

## PendingTimerEntry — `pending_timer_entry.dart`

Esiste solo tra lo stop del timer e la conferma (`TimerState.pendingEntry`).

| Campo | Tipo | Sorgente |
|---|---|---|
| `projectId` | `int` | `project_id` |
| `progettoNome` | `String?` | passato dall'app (`TimerStatus.progettoNome`) |
| `ore` | `double` | `ore` (solo numerico) |
| `startedAt` / `stoppedAt` | `DateTime` | `started_at` / `stopped_at` |

Getter `oreFormattate` → `1h 30m` / `1h` (`:27-31`).

## TipoAttivita (enum) — `pending_timer_entry.dart:35-46`

Specchio dell'enum PHP del backend. `value` è il valore inviato come `tipo_attivita`.

| Valore | Etichetta |
|---|---|
| `sviluppo` | Sviluppo |
| `analisi` | Analisi |
| `supporto` | Supporto |
| `meeting` | Meeting |
| `formazione` | Formazione |
| `altro` | Altro |

## WeekSummary / WeekProjectRow — `week_summary.dart`

| Classe | Campi |
|---|---|
| `WeekProjectRow` | `progetto: String`, `minutiPerGiorno: List<int>` (7, lun→dom), `totaleMinuti: int` |
| `WeekSummary` | `inizioSettimana`, `fineSettimana`, `righe: List<WeekProjectRow>`, `totaliGiornalieri: List<int>` |

Trasformazione in `fromJson` (`:30-69`):

```
days:      ["2026-03-16", …]                → asse colonne
projects:  [{id, name}]                     → una riga per progetto
grid:      {"<id>": {"<data>": ore}}        → minutiPerGiorno = round(ore*60) per ogni day (0 se assente)
dayTotals: {"<data>": ore}                  → totaliGiornalieri
weekTotal                                   → ignorato (il totale settimana è ricalcolato in UI)
```
