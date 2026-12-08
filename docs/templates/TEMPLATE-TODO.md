# TODO: [Nome Implementazione] — Maelstrom Companion

**Data Creazione**: [YYYY-MM-DD]
**Ultima Modifica**: [YYYY-MM-DD]
**Stato**: [In Corso / Completato / In Attesa]
**Priorità**: [Alta / Media / Bassa]

---

## Obiettivo dell'Implementazione

Descrizione chiara e concisa di cosa si vuole implementare e perché.

## Contesto

Background e motivazioni. Quale problema risolve? Richiede modifiche al backend Maelstrom?

## Prerequisiti

- [ ] Endpoint backend disponibile: `[METODO] /api/v1/...`
- [ ] Prerequisito 2

## Task List

### Fase 1: Analisi e Planning
- [ ] Analizzare codice esistente (`lib/`)
- [ ] Verificare il contratto API sul backend (`/Users/wayne/Code/maelstrom`, `routes/api.php`)
- [ ] Identificare provider e schermate coinvolti
- [ ] Identificare test cases

### Fase 2: Core (API e modelli)
- [ ] Modelli
  - [ ] `lib/core/models/[modello].dart` - [Descrizione]
- [ ] API client
  - [ ] `lib/core/api/api_client.dart` - [Nuovo metodo / endpoint]
- [ ] Provider condivisi
  - [ ] `lib/core/providers/[provider].dart` - [Descrizione]

### Fase 3: Feature (stato e UI)
- [ ] Stato
  - [ ] `lib/features/[feature]/[feature]_provider.dart` - [State + Notifier]
- [ ] Schermate
  - [ ] `lib/features/[feature]/[feature]_screen.dart` - [Descrizione]
- [ ] Navigazione
  - [ ] `lib/app_router.dart` - [Route / branch]
  - [ ] `lib/features/shell/home_shell.dart` - [Tab]
  - [ ] `lib/shared/tray/tray_manager_service.dart` - [Voce menu tray]

### Fase 4: Integrazione macOS (se necessario)
- [ ] `macos/Runner/Info.plist` - [Chiave]
- [ ] `macos/Runner/*.entitlements` - [Permesso]

### Fase 5: Testing
- [ ] Unit test
  - [ ] `test/[percorso]_test.dart` - [Descrizione test]
- [ ] Widget test
  - [ ] `test/[percorso]_test.dart` - [Descrizione test]
- [ ] Eseguire `flutter test`
- [ ] Verifica manuale con `flutter run -d macos`

### Fase 6: Documentazione
- [ ] Aggiornare CHANGELOG.md (sezione versionata, mai `[Unreleased]`)
- [ ] Aggiornare `docs/tecnica/` e `docs/funzionale/`
- [ ] Commenti nel codice in italiano

### Fase 7: Code Quality
- [ ] `flutter analyze` senza warning
- [ ] `dart format lib/ test/`
- [ ] Code review
- [ ] Type hints espliciti, `final` e pattern immutabili

### Fase 8: Finalizzazione
- [ ] Test finale in locale
- [ ] Preparare commit con tutte le modifiche
- [ ] Attendere approvazione utente per commit e push

## File da Modificare

### Nuovi File
- `[path/to/file]` - [Descrizione]

### File Esistenti da Modificare
- `[path/to/file]:[line]` - [Cosa modificare]

## Dipendenze

### Package Necessari
- **[package-name]**: [Versione e scopo] (`pubspec.yaml`)

### Modifiche Backend Richieste
- `[METODO] /api/v1/...` - [Formato richiesta/risposta]

## Rischi e Considerazioni

- **Rischio 1**: [Descrizione rischio e mitigazione]
- **Rischio 2**: [Descrizione rischio e mitigazione]

## Decisioni Tecniche

### Decisione 1: [Titolo]
- **Problema**: [Descrizione problema]
- **Opzioni considerate**:
  1. [Opzione A] - Pro: [...] / Contro: [...]
  2. [Opzione B] - Pro: [...] / Contro: [...]
- **Decisione**: [Opzione scelta]
- **Motivazione**: [Perché questa scelta]

## Note Implementazione

### [Data] - [Autore]
[Note o osservazioni durante l'implementazione]

## Blocchi e Problemi Incontrati

### Problema 1
- **Descrizione**: [Cosa è successo]
- **Risoluzione**: [Come è stato risolto]
- **File coinvolti**: `[path]:[line]`

## Test Cases

### Test Case 1: [Descrizione]
- **Precondizioni**: [Setup necessario]
- **Input**: [Dati di test]
- **Expected Output**: [Risultato atteso]
- **Status**: [ ] Pass / [ ] Fail

## Verifica Finale

Prima di considerare completa l'implementazione:

- [ ] Tutti i task completati
- [ ] `flutter test` passa
- [ ] `flutter analyze` senza problemi
- [ ] CHANGELOG.md aggiornato
- [ ] Documentazione aggiornata
- [ ] Commenti in italiano
- [ ] Verifica manuale nella menubar
- [ ] Approvazione utente ricevuta

## Commit Message Proposto

```
<type>: [descrizione breve in italiano]

[Descrizione dettagliata delle modifiche]

- Modificato: [file1]
- Aggiunto: [file2]
- Rimosso: [file3]
```
