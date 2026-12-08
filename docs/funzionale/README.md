# Analisi Funzionale — Maelstrom Companion

Una scheda per area funzionale: cosa vede e fa l'utente nella app menubar. Per il dettaglio tecnico vedi [`/docs/tecnica`](../tecnica/README.md).

## Indice per modulo

| # | File | Modulo |
|---|---|---|
| 01 | [Accesso](01-accesso.md) | Login con email/password, URL server, logout |
| 02 | [Selezione progetto](02-progetti.md) | Elenco progetti assegnati, progetto attivo |
| 03 | [Timer](03-timer.md) | Avvio, stop, conferma con tipo attività |
| 04 | [Registrazione manuale](04-registrazione-manuale.md) | Inserimento ore a posteriori per oggi |
| 05 | [Oggi](05-oggi.md) | Registrazioni del giorno e totale |
| 06 | [Settimana](06-settimana.md) | Griglia progetto × giorno, navigazione settimane |
| 07 | [Menubar e finestra](07-menubar.md) | Icona, menu contestuale, popover, titolo timer |

## Glossario sintetico

| Termine | Significato |
|---|---|
| **Maelstrom** | Backend Laravel di W Tech per timesheet, progetti e assenze. |
| **Companion** | Questa app macOS, client personale di Maelstrom. |
| **Progetto attivo** | Progetto scelto nel tab Progetto, usato da timer e inserimento manuale. Non persiste ai riavvii. |
| **Timer** | Cronometro lato backend (uno per utente); non è una registrazione finché non viene confermato. |
| **Registrazione (TimeEntry)** | Blocco di ore su un progetto in una data, con tipo attività e descrizione. |
| **Tipo attività** | Sviluppo, Analisi, Supporto, Meeting, Formazione, Altro. |
| **Struttura** | Organizzazione del backend a cui l'utente deve essere associato per accedere. |

## Convenzioni di scheda

Ogni scheda segue questo schema (adattato da Flow a un'app client senza database proprio):

1. **Panoramica** — cosa fa il modulo, perché esiste.
2. **Attori e permessi** — chi lo usa e con quali limiti.
3. **Flusso utente** — passo per passo.
4. **Stati e transizioni** (dove applicabile).
5. **Rotte principali** — route dell'app ed endpoint backend.
6. **Viste** — file Dart delle schermate.
7. **Dati** — modelli e dati backend coinvolti (al posto delle tabelle DB).
8. **Configurazione**.
9. **Notifiche e log**.
10. **Edge case e regole di business**.

## Aggiornamento

Quando cambia il comportamento di una schermata aggiornare la scheda relativa. Le analisi storiche restano in [`../archivio/`](../archivio/README.md). Nuove analisi: `NN-<modulo>.md` partendo da [`../templates/TEMPLATE-analisi-funzionale.md`](../templates/TEMPLATE-analisi-funzionale.md).
