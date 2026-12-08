# Indice Documentazione Maelstrom Companion

| Directory | Contenuto | Uso |
|---|---|---|
| [`/docs/tecnica`](tecnica/README.md) | Analisi tecnica: architettura, stato, API, modelli, macOS, build, debito tecnico | Onboarding sviluppatori, debug, release |
| [`/docs/funzionale`](funzionale/README.md) | Analisi funzionale per schermata: cosa fa l'utente | Supporto utenti, scrittura test, nuove feature |
| [`/docs/templates`](templates/) | Template per analisi funzionali e TODO | Nuovi documenti |
| [`/docs/archivio`](archivio/README.md) | Documentazione storica | Contesto delle decisioni |

## Accesso rapido

### Per ruolo

- **Nuovo sviluppatore Flutter** → [`tecnica/01-architettura.md`](tecnica/01-architettura.md), poi [`tecnica/02-stato-riverpod.md`](tecnica/02-stato-riverpod.md) e [`tecnica/04-api-client.md`](tecnica/04-api-client.md).
- **Sviluppatore backend Maelstrom** → [`tecnica/04-api-client.md`](tecnica/04-api-client.md) (endpoint e formati attesi dal client) + [`tecnica/05-modelli.md`](tecnica/05-modelli.md).
- **Supporto / product** → [`funzionale/README.md`](funzionale/README.md).
- **Security review** → [`tecnica/03-autenticazione.md`](tecnica/03-autenticazione.md) + [`tecnica/08-qualita-debito-tecnico.md`](tecnica/08-qualita-debito-tecnico.md).
- **Release manager** → [`tecnica/07-build-release.md`](tecnica/07-build-release.md).

### Per attività

| Voglio… | Vedi |
|---|---|
| Aggiungere un endpoint o una schermata | [`tecnica/01-architettura.md`](tecnica/01-architettura.md) (Punti di estensione) |
| Capire perché un dato non si aggiorna | [`tecnica/02-stato-riverpod.md`](tecnica/02-stato-riverpod.md) (Invalidazioni incrociate) |
| Debuggare il login | [`tecnica/03-autenticazione.md`](tecnica/03-autenticazione.md) + [`funzionale/01-accesso.md`](funzionale/01-accesso.md) |
| Capire il ciclo del timer | [`funzionale/03-timer.md`](funzionale/03-timer.md) |
| Cambiare il comportamento della menubar | [`tecnica/06-integrazione-macos.md`](tecnica/06-integrazione-macos.md) + [`funzionale/07-menubar.md`](funzionale/07-menubar.md) |
| Generare il DMG | [`tecnica/07-build-release.md`](tecnica/07-build-release.md) |
| Scrivere i primi test | [`tecnica/08-qualita-debito-tecnico.md`](tecnica/08-qualita-debito-tecnico.md) |

## Aggiornamento

I file in `tecnica/` e `funzionale/` sono manuali: aggiornarli contestualmente al commit che modifica il codice. Non ci sono mappe automatiche (`reference/`).

## Convenzioni

- Lingua: italiano.
- Stile: tabelle, blocchi codice, diagrammi ASCII. No prosa lunga.
- Riferimenti codice: `file:linea` (es. `lib/core/api/api_client.dart:43`).
- Riferimenti incrociati: link relativi (`../tecnica/03-autenticazione.md`).

## Archivio storico

11 documenti pre-esistenti riorganizzati in [`/docs/archivio`](archivio/README.md):

```
archivio/
├── deprecati/  (10)   doc tecnici/funzionali del 2026-03-22
└── piani/       (1)   piano UI iniziale (ex ai_tmp/plan_ui.md)
```

`docs/superpowers/` (plan e spec del DMG installer) è gestita da superpowers e ignorata da git.
