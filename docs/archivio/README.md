# Archivio Documentazione

Documentazione storica preservata per ricostruire il contesto delle decisioni. **Read-only**.

Per la documentazione corrente vedi [`/docs/INDEX.md`](../INDEX.md).

## Mappa per categoria

| Cartella | Contenuto | Quando consultare |
|---|---|---|
| [`deprecati/`](deprecati/) | 10 doc del 2026-03-22 (indice, architettura, autenticazione, api-client, modelli, progetto, timer, timesheet-oggi, settimana, tray-manager), sostituiti da `tecnica/` + `funzionale/` | Esempi di codice e schemi UI ASCII più estesi; contengono affermazioni superate (finestra non ridimensionabile, logout assente, `ore` stringa in `PendingTimerEntry`) |
| [`piani/`](piani/) | 1 piano iniziale UI (`plan_ui.md`, ex `ai_tmp/`) con setup a token e Keychain, poi cambiato in login email/password e file JSON | Ricostruire le scelte iniziali |

Piani e spec generati da superpowers (DMG installer) restano in `docs/superpowers/` (ignorata da git, gestita da superpowers).

## Politica

- **Non modificare** i file qui dentro: sono snapshot point-in-time.
- **Non aggiungere** documentazione corrente: usare `tecnica/` o `funzionale/`; qui solo nuove snapshot temporali (piani `TODO-*` conclusi, audit).
- Se un file vecchio contiene informazione ancora viva che manca nella nuova documentazione, **portarla** in `tecnica/`/`funzionale/` e lasciare il vecchio file come storico.
