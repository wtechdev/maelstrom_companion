# 07 — Menubar e finestra

## 1. Panoramica

L'app vive solo nella menubar di macOS (nessuna icona nel Dock né in Cmd+Tab). La finestra si comporta come un popover: compare sotto l'icona e si nasconde quando perde il focus.

## 2. Attori e permessi

| Attore | Cosa fa |
|---|---|
| Utente del Mac | apre/chiude la finestra, naviga dal menu, esce dall'app |

## 3. Flusso utente

```
Icona menubar
  ├─ click sinistro → mostra/nasconde la finestra sotto l'icona (allineata a destra)
  └─ click destro   → menu
        Progetti · Registra · Oggi · Settimana   → apre la finestra sulla sezione
        ─────
        Esci                                     → chiude l'app

Finestra
  ├─ perde il focus → si nasconde
  ├─ ridimensionabile (minimo 480×580)
  ├─ tema chiaro/scuro come il sistema, sfondo effetto vetro
  └─ tab bar in basso: Progetto · Registra · Oggi · Settimana
```

## 4. Stati e transizioni

```
NASCOSTA ⇄ VISIBILE        (click icona, voce menu, perdita focus)
```

Con il timer attivo, accanto all'icona compare `● HH:MM:SS`.

## 5. Rotte principali

| Voce menu | Route |
|---|---|
| Progetti | `/home/projects` |
| Registra | `/home/timer` |
| Oggi | `/home/today` |
| Settimana | `/home/week` |

Senza credenziali ogni voce porta comunque a `/setup` (redirect).

## 6. Viste

`lib/shared/tray/tray_manager_service.dart`, `lib/main.dart:45-84`, `lib/features/shell/home_shell.dart`.

## 7. Dati

Nessuno.

## 8. Configurazione

`macos/Runner/Info.plist` (`LSUIElement`), dimensioni in `lib/shared/theme/app_theme.dart` — [tecnica/06](../tecnica/06-integrazione-macos.md).

## 9. Notifiche e log

Nessuna notifica di sistema.

## 10. Edge case e regole di business

| Caso | Comportamento |
|---|---|
| Posizione icona non disponibile | la finestra compare dove si trovava |
| "Esci" con timer attivo | l'app termina, il timer continua sul backend |
| Avvio dell'app | la finestra parte nascosta: va aperta dall'icona |
