# 02 — Selezione progetto

## 1. Panoramica

Tab "Progetto", schermata iniziale dopo l'accesso. Elenca i progetti a cui l'utente è assegnato e permette di scegliere il progetto attivo, usato dal timer e dall'inserimento manuale delle ore.

## 2. Attori e permessi

| Attore | Cosa fa |
|---|---|
| Utente autenticato | vede solo i propri progetti (filtro applicato dal backend su `/me/projects`) |

## 3. Flusso utente

```
/home/projects
  ├─ caricamento → spinner
  ├─ lista progetti (radio: pieno = selezionato)
  └─ tap su un progetto → diventa "attivo" → passaggio automatico al tab Registra (/home/timer)
```

## 4. Stati e transizioni

Nessuno stato persistente: il progetto selezionato vive in memoria (`selectedProjectProvider`) e **si perde alla chiusura dell'app**.

## 5. Rotte principali

| Route app | Endpoint backend |
|---|---|
| `/home/projects` (menu tray "Progetti") | `GET /api/v1/me/projects` |

## 6. Viste

`lib/features/projects/projects_screen.dart`

## 7. Dati

Modello `Project` (`id`, `nome`) — [tecnica/05](../tecnica/05-modelli.md).

## 8. Configurazione

Nessuna lato app; l'assegnazione ai progetti si gestisce nel backend Maelstrom.

## 9. Notifiche e log

Nessuna.

## 10. Edge case e regole di business

| Caso | Comportamento |
|---|---|
| Errore di caricamento | "Errore caricamento progetti" + Riprova |
| Nessun progetto assegnato | lista vuota, senza messaggio dedicato |
| Elenco cambiato sul backend | la lista non si aggiorna da sola (provider non `autoDispose`): serve riavviare l'app o un errore + Riprova |
| Timer avviato con altro progetto | il cambio progetto non influisce sul timer già in corso |
