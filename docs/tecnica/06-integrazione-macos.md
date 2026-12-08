# 06 — Integrazione macOS (menubar, finestra, tema)

## Menubar — `lib/shared/tray/tray_manager_service.dart`

Classe con soli metodi statici.

| Metodo | Comportamento | Riga |
|---|---|---|
| `init()` | icona `assets/images/tray_icon.png` + menu contestuale | `:10-13` |
| `_buildMenu()` | Progetti · Registra · Oggi · Settimana · ─ · Esci | `:15-22` |
| `aggiornaTitolo(testo)` | testo accanto all'icona (`● HH:MM:SS` col timer attivo, vuoto altrimenti) | `:24-26` |
| `gestisciClick()` | click sinistro: se visibile nasconde, altrimenti posiziona + `show` + `focus` | `:28-37` |
| `_posizionaVicinoTray()` | `x = tray.right - larghezza finestra`, `y = tray.bottom + 4`; errori ignorati | `:40-51` |
| `gestisciMenuClick(key)` | voci di navigazione → `_mostraENaviga(route)`; `quit` → `exit(0)` | `:53-66` |
| `_mostraENaviga(route)` | mostra la finestra se nascosta, poi `routerInstance?.go(route)` | `:69-77` |

| Voce menu (`key`) | Route |
|---|---|
| `projects` | `/home/projects` |
| `timer` | `/home/timer` |
| `today` | `/home/today` |
| `week` | `/home/week` |
| `quit` | termina il processo (`exit(0)`, fix CHANGELOG 1.0.0) |

Eventi collegati in `main.dart:61-73`: click sinistro, click destro (`popUpContextMenu`), click su voce, `onWindowBlur` → `hide()` (il popover si chiude quando perde il focus).

## Finestra

| Proprietà | Valore | Dove |
|---|---|---|
| Dimensione iniziale e minima | 480×580 | `app_theme.dart:4-5`, `main.dart:19-20` |
| Ridimensionabile | sì, senza massimo | `main.dart:29` |
| Barra titolo | nascosta (`TitleBarStyle.hidden`); header con 28 px di margine per i semafori | `main.dart:24`, `home_shell.dart:69-71` |
| Dock / Cmd+Tab | assente: `skipTaskbar: true` + `LSUIElement` | `main.dart:23`, `macos/Runner/Info.plist:31-32` |
| Stato all'avvio | nascosta; si apre dal tray | `main.dart:30` |

## Effetto vetro e tema

- `WindowManipulator.setMaterial(NSVisualEffectViewMaterial.sidebar)` (`main.dart:33`) + `FrostedContainer` (`lib/shared/widgets/frosted_container.dart`, wrapper di `TransparentMacOSSidebar`) usato da `HomeShell` e `SetupScreen`; gli `Scaffold` hanno sfondo trasparente.
- `AppTheme` (`lib/shared/theme/app_theme.dart`): Material 3, seed `#0A84FF`, font `.AppleSystemUIFont`, chiaro/scuro secondo il sistema (`ThemeMode.system`, `main.dart:81`). `tabBarHeight` e `paddingPagina` sono definiti ma non usati (la tab bar è alta 52, `home_shell.dart:39`).
- `WtechLogo` (`lib/shared/widgets/wtech_logo.dart`): logo orizzontale o brandmark, variante `_w` in tema scuro.

## Configurazione nativa

| File | Chiave | Effetto |
|---|---|---|
| `macos/Runner/Info.plist:31` | `LSUIElement = true` | app solo menubar |
| `macos/Runner/Info.plist:33-36` | `NSAppTransportSecurity / NSAllowsLocalNetworking` | HTTP consentito solo verso host locali |
| `macos/Runner/DebugProfile.entitlements` | `allow-jit`, `network.server`, `network.client` | debug senza sandbox |
| `macos/Runner/Release.entitlements` | `app-sandbox`, `network.client`, `keychain-access-groups` | release in sandbox |
| `macos/Runner/Configs/AppInfo.xcconfig:8,11` | `PRODUCT_NAME = Maelstrom Companion`, `PRODUCT_BUNDLE_IDENTIFIER = com.example.maelstromCompanion` | nome app; bundle id ancora quello di default |
