# 05 — Registrazioni di oggi

## 1. Panoramica

Tab "Oggi": elenco delle registrazioni ore del giorno corrente con il totale.

## 2. Attori e permessi

| Attore | Cosa fa |
|---|---|
| Utente autenticato | consulta le proprie registrazioni (sola lettura) |

## 3. Flusso utente

```
/home/today
  ├─ titolo "Oggi" + data estesa in italiano (es. "martedì 8 dicembre")
  ├─ badge totale (es. "3h 15m") se ci sono registrazioni
  ├─ lista: nome progetto, durata (a destra in evidenza)
  └─ trascinamento verso il basso → ricarica
```

## 4. Stati e transizioni

Nessuno.

## 5. Rotte principali

| Route app | Endpoint backend |
|---|---|
| `/home/today` (menu tray "Oggi") | `GET /api/v1/me/timesheet?da=<oggi>&a=<oggi>` |

## 6. Viste

`lib/features/timesheet/timesheet_screen.dart`, riga lista `lib/shared/widgets/entry_tile.dart`.

## 7. Dati

`TimesheetEntry` — [tecnica/05](../tecnica/05-modelli.md).

## 8. Configurazione

Nessuna.

## 9. Notifiche e log

Nessuna.

## 10. Edge case e regole di business

| Caso | Comportamento |
|---|---|
| Nessuna registrazione | "Nessuna registrazione oggi" |
| Errore | messaggio + Riprova |
| Dopo un salvataggio dal tab Registra | lista ricaricata automaticamente |
| Modifica / eliminazione registrazioni | non disponibili nell'app |
| App aperta oltre la mezzanotte | la lista resta quella del giorno precedente fino a una ricarica |
| Riga lista | la seconda riga ripete la durata (l'API non fornisce orari di inizio/fine); la descrizione non è mostrata |
