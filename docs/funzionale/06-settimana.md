# 06 — Vista settimanale

## 1. Panoramica

Tab "Settimana": griglia ore per progetto e per giorno (lunedì → domenica), con totali di riga, di colonna e della settimana, e navigazione tra settimane.

## 2. Attori e permessi

| Attore | Cosa fa |
|---|---|
| Utente autenticato | consulta le proprie ore (sola lettura) |

## 3. Flusso utente

```
/home/week
  ├─ header: [◀]  "16 mar – 22 mar"  [▶]
  │     ◀ settimana precedente (sempre disponibile)
  │     ▶ settimana successiva (disabilitato sulla settimana corrente)
  └─ griglia
        Progetto | Lun Mar Mer Gio Ven Sab Dom | Tot
        <riga per progetto>          celle "2h", "1h30m", "-" se zero
        Totale   | totali giornalieri | totale settimana
```

## 4. Stati e transizioni

Nessuno.

## 5. Rotte principali

| Route app | Endpoint backend |
|---|---|
| `/home/week` (menu tray "Settimana") | `GET /api/v1/me/timesheet/week?week=<lunedì YYYY-MM-DD>` |

## 6. Viste

`lib/features/week/week_screen.dart` (`_Griglia` `:126`, formattazione celle `_fmt` `:19-24`); logica in `week_provider.dart`.

## 7. Dati

`WeekSummary`, `WeekProjectRow` — [tecnica/05](../tecnica/05-modelli.md).

## 8. Configurazione

Nessuna.

## 9. Notifiche e log

Nessuna.

## 10. Edge case e regole di business

| Caso | Comportamento |
|---|---|
| Settimane future | non navigabili (`week_provider.dart:64-70`, `week_screen.dart:33-34`) |
| Più registrazioni stesso progetto/giorno | sommate dal backend in un'unica cella |
| Dopo un salvataggio dal tab Registra | griglia ricaricata e riportata alla settimana corrente |
| Errore | messaggio + Riprova |
| Settimana senza ore | nessuna riga progetto e nessuna riga totale |
