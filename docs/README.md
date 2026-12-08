# Documentazione Maelstrom Companion

App Flutter per macOS che vive nella menubar e fa da client personale al backend **Maelstrom**: timer, inserimento ore, registrazioni di oggi e vista settimanale. Per l'indice operativo vedi [`INDEX.md`](INDEX.md).

## Struttura

```
docs/
├── README.md                 questo file
├── INDEX.md                  mappa di navigazione per ruolo/attività
├── tecnica/                  analisi tecnica (8 capitoli)
├── funzionale/               analisi funzionale per modulo (7 schede)
├── templates/                TEMPLATE-analisi-funzionale.md, TEMPLATE-TODO.md
├── archivio/                 documentazione storica (read-only)
│   ├── deprecati/  (10)      doc del 2026-03-22 sostituiti da tecnica/ + funzionale/
│   └── piani/       (1)      piano UI iniziale
└── superpowers/              plan/spec gestiti da superpowers (ignorati da git, non toccare)
```

Nessuna cartella `reference/`: le mappe automatiche di Flow sono script PHP per Laravel, non applicabili a un progetto Flutter. Con 26 file Dart la consultazione diretta di `lib/` è sufficiente.

## Convenzioni

- **Lingua:** italiano.
- **Stile:** tabelle, blocchi codice, diagrammi ASCII; riferimenti al codice `file:linea`.
- **Nuove analisi:** in `funzionale/` come `NN-<modulo>.md`, partendo da `templates/TEMPLATE-analisi-funzionale.md`.
- **TODO di implementazione:** `templates/TEMPLATE-TODO.md`; a lavoro concluso spostarli in `archivio/piani/` con prefisso `TODO-`.

## Quick start

| Voglio… | Vedi |
|---|---|
| Avviare l'app in sviluppo | [`tecnica/07-build-release.md`](tecnica/07-build-release.md) (`flutter run -d macos`) |
| Capire l'architettura | [`tecnica/01-architettura.md`](tecnica/01-architettura.md) |
| Capire cosa fa una schermata | [`funzionale/README.md`](funzionale/README.md) |
| Sapere quali API del backend usa l'app | [`tecnica/04-api-client.md`](tecnica/04-api-client.md) |
| Sapere dove sta il token | [`tecnica/03-autenticazione.md`](tecnica/03-autenticazione.md) |
| Fare una release (DMG) | [`tecnica/07-build-release.md`](tecnica/07-build-release.md) |
| Conoscere i problemi aperti | [`tecnica/08-qualita-debito-tecnico.md`](tecnica/08-qualita-debito-tecnico.md) |

## Aggiornamento

- **`tecnica/` e `funzionale/`** — manuali: aggiornarli nello stesso commit che cambia il comportamento o l'architettura, e aggiornare la sezione "Stato di aggiornamento" in [`tecnica/README.md`](tecnica/README.md).
- **`archivio/`** — read-only: non modificare i file storici.

## CHANGELOG

CHANGELOG principale: `/CHANGELOG.md` (root). Changelog di branch: `/CHANGELOG-<branch>.md`. Convenzioni di versioning in `/CLAUDE.md`; le note di release GitHub vengono estratte dal CHANGELOG (vedi [`tecnica/07-build-release.md`](tecnica/07-build-release.md)).
