# 04 — Registrazione manuale delle ore

## 1. Panoramica

Dal tab "Registra", senza usare il timer, l'utente inserisce a posteriori un blocco di ore sul progetto attivo per la giornata odierna.

## 2. Attori e permessi

| Attore | Cosa fa |
|---|---|
| Utente autenticato | registra ore sui propri progetti |

## 3. Flusso utente

```
/home/timer (timer inattivo, progetto attivo selezionato)
  └─ [Inserisci ore]
       ├─ riquadro progetto + "Oggi"
       ├─ stepper ore: − / + a passi di 15 minuti (default 1h, minimo 15m, massimo 24h)
       ├─ Tipo attività (obbligatorio)
       ├─ Descrizione (opzionale, 2 righe)
       ├─ [Annulla] → torna alla vista timer
       └─ [Salva]   → registrazione creata → "Oggi" e "Settimana" ricaricate → torna alla vista timer
```

## 4. Stati e transizioni

Nessuno stato di workflow: la registrazione è creata direttamente.

## 5. Rotte principali

| Route app | Endpoint backend |
|---|---|
| `/home/timer` | `POST /api/v1/me/timesheet` `{project_id, data, ore, tipo_attivita, descrizione?}` |

## 6. Viste

`lib/features/timer/timer_screen.dart`: `_RegistrazioneManuale` (`:218-416`), `_StepBtn` (`:418`). Salvataggio in `TimerNotifier.registraOreManuale` (`timer_provider.dart:116-137`).

## 7. Dati

Registrazione ore (TimeEntry) sul backend; `TipoAttivita` — [tecnica/05](../tecnica/05-modelli.md).

## 8. Configurazione

Nessuna.

## 9. Notifiche e log

Nessuna; errori mostrati nel form.

## 10. Edge case e regole di business

| Caso | Comportamento |
|---|---|
| Nessun progetto attivo | pulsante "Inserisci ore" disabilitato |
| Tipo attività non scelto | "Salva" disabilitato |
| Giorno diverso da oggi | non supportato: la data è sempre quella odierna |
| Errore backend (es. validazione) | messaggio del backend sotto il form; il form resta aperto |
| Descrizione vuota o solo spazi | non inviata |
