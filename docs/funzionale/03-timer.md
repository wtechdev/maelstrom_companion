# 03 — Timer

## 1. Panoramica

Tab "Registra". L'utente avvia un timer sul progetto attivo; il tempo scorre anche nella menubar. Allo stop l'app chiede tipo attività e descrizione e solo alla conferma crea la registrazione ore sul backend.

## 2. Attori e permessi

| Attore | Cosa fa |
|---|---|
| Utente autenticato | avvia/ferma il proprio timer (uno solo per utente, gestito dal backend) |

## 3. Flusso utente

```
/home/timer (nessun timer attivo)
  ├─ nessun progetto → [Seleziona un progetto] → /home/projects
  ├─ progetto attivo (con link "Cambia")
  ├─ [Avvia timer]  → timer attivo
  └─ [Inserisci ore] → vedi 04-registrazione-manuale

Timer attivo
  ├─ nome progetto (o "Timer attivo") + tempo HH:MM:SS grande
  ├─ menubar: ● HH:MM:SS aggiornato ogni secondo
  └─ [Ferma e salva] → vista di conferma

Conferma
  ├─ ore calcolate dal backend (es. 1h 30m)
  ├─ Tipo attività (obbligatorio): Sviluppo · Analisi · Supporto · Meeting · Formazione · Altro
  ├─ Descrizione (opzionale, 2 righe)
  ├─ [Annulla] → registrazione scartata
  └─ [Salva]   → registrazione creata con la data di oggi → "Oggi" e "Settimana" ricaricate
```

## 4. Stati e transizioni

```
INATTIVO ──Avvia──▶ ATTIVO ──Ferma──▶ IN CONFERMA ──Salva──▶ INATTIVO (registrazione creata)
                                           └──────Annulla──▶ INATTIVO (nessuna registrazione)
```

All'apertura del tab lo stato viene letto dal backend: un timer avviato altrove (o prima di un riavvio) viene ritrovato attivo.

## 5. Rotte principali

| Route app | Endpoint backend |
|---|---|
| `/home/timer` (menu tray "Registra") | `GET /api/v1/me/timer/status`, `POST /api/v1/me/timer/start`, `POST /api/v1/me/timer/stop`, `POST /api/v1/me/timesheet` |

## 6. Viste

`lib/features/timer/timer_screen.dart`: `_TimerIdleView` (`:129`), `_TimerAttivoView` (`:79`), `_ConfermaView` (`:442`). Logica in `timer_provider.dart`.

## 7. Dati

`TimerStatus`, `PendingTimerEntry`, `TipoAttivita` — [tecnica/05](../tecnica/05-modelli.md). Sul backend il timer in corso non è una registrazione: la registrazione nasce solo con il salvataggio.

## 8. Configurazione

Nessuna. I tipi attività sono fissi nell'app e devono coincidere con l'enum del backend.

## 9. Notifiche e log

Nessuna notifica di sistema. Unico segnale: titolo nella menubar durante il timer attivo.

## 10. Edge case e regole di business

| Caso | Comportamento |
|---|---|
| Annulla dopo lo stop | il timer è già fermo sul backend: le ore **non** vengono registrate e non si recuperano |
| Timer a cavallo della mezzanotte | la registrazione prende la data del giorno di conferma |
| Timer avviato dall'app | il nome progetto può non comparire (mostrato "Timer attivo"), vedi [tecnica/08](../tecnica/08-qualita-debito-tecnico.md) #4 |
| App chiusa con timer attivo | il timer continua sul backend; alla riapertura viene ritrovato |
| Errore API | messaggio rosso sotto i pulsanti; i pulsanti sono disabilitati durante le chiamate |
