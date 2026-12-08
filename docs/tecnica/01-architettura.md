# 01 — Architettura

## Stack tecnologico

| Layer | Tecnologia | Versione (`pubspec.yaml`) |
|---|---|---|
| Linguaggio | Dart | SDK `^3.10.8` |
| Framework UI | Flutter (Material 3) | CI: 3.38.9 stable (`.github/workflows/release.yml:23`) |
| State management | `flutter_riverpod` | `^2.6.1` |
| Navigazione | `go_router` | `^14.6.2` |
| HTTP | `http` | `^1.2.2` |
| Menubar | `tray_manager` | `^0.2.3` |
| Finestra | `window_manager` | `^0.3.9` |
| Effetto vetro | `macos_window_utils` | `^1.4.0` |
| Date in italiano | `intl` | `^0.19.0` |
| Percorso credenziali | `path_provider` | `^2.1.5` |
| Keychain | `flutter_secure_storage` | `^9.2.2` — **dichiarato ma non usato** (vedi [03](03-autenticazione.md)) |
| Lint / test | `flutter_lints ^6.0.0`, `flutter_test`, `mocktail ^1.0.4` | nessun test presente (vedi [08](08-qualita-debito-tecnico.md)) |

Target primario: **macOS**. Le cartelle `android/`, `ios/`, `linux/`, `windows/`, `web/` sono lo scaffold standard di Flutter e non sono usate (il codice dipende da API solo macOS: tray, `NSVisualEffectView`).

Backend: **Maelstrom** (Laravel, repository separato `/Users/wayne/Code/maelstrom`). L'app consuma solo le API REST `/api/v1/companion/login` e `/api/v1/me/*` (vedi [04](04-api-client.md)).

## Pattern architetturali

| Pattern | Dove | Note |
|---|---|---|
| Feature-first | `lib/features/<feature>/` | ogni feature ha `*_screen.dart` e, se ha stato, `*_provider.dart` |
| Core condiviso | `lib/core/` | API client, auth, modelli, provider globali |
| StateNotifier + stato immutabile | `timer_provider.dart`, `timesheet_provider.dart`, `week_provider.dart` | `copyWith` con flag `clearErrore` / `clearPending` |
| Client HTTP unico | `lib/core/api/api_client.dart` | nessun repository intermedio: i notifier chiamano direttamente `ApiClient` |
| Servizio statico per la menubar | `lib/shared/tray/tray_manager_service.dart` | metodi `static`, usa il router globale `routerInstance` |
| App solo menubar | `macos/Runner/Info.plist:31` (`LSUIElement`) | nessuna icona nel Dock né in Cmd+Tab |

## Layout directory `lib/`

```
lib/                                   26 file, ~2.475 righe
├── main.dart                          entry point, init finestra/tray, MaelstromApp (listener tray+window)
├── app_router.dart                    GoRouter + redirect auth, routerInstance globale
├── core/
│   ├── api/       api_client.dart, api_exception.dart
│   ├── auth/      auth_provider.dart (3 provider), token_storage.dart (file JSON)
│   ├── models/    project, timesheet_entry, timer_status, pending_timer_entry (+ enum TipoAttivita), week_summary
│   └── providers/ selected_project_provider.dart
├── features/
│   ├── setup/     setup_screen.dart          login + dialog server
│   ├── shell/     home_shell.dart            header logo/logout + tab bar a 4 voci
│   ├── projects/  projects_screen.dart       lista progetti (provider privato _projectsProvider)
│   ├── timer/     timer_screen.dart (598 righe, 4 viste), timer_provider.dart
│   ├── timesheet/ timesheet_screen.dart, timesheet_provider.dart
│   └── week/      week_screen.dart, week_provider.dart
└── shared/
    ├── theme/     app_theme.dart             dimensioni finestra, tema chiaro/scuro
    ├── tray/      tray_manager_service.dart  icona, menu contestuale, titolo timer
    └── widgets/   entry_tile.dart, frosted_container.dart, wtech_logo.dart
```

Asset: `assets/images/tray_icon.png` (icona menubar) e `assets/images/logo/` (logo e brandmark W Tech, versioni chiara e `_w` per tema scuro).

## Sequenza di avvio (`lib/main.dart`)

```
main()                                               main.dart:12
 ├─ WidgetsFlutterBinding.ensureInitialized()         :13
 ├─ initializeDateFormatting('it')                    :14
 ├─ WindowManager.instance.ensureInitialized()        :15
 ├─ WindowManipulator.initialize(enableWindowDelegate: false)  :16
 ├─ WindowOptions(480×580, min 480×580, skipTaskbar, TitleBarStyle.hidden, title 'Maelstrom')  :18-26
 ├─ waitUntilReadyToShow → setResizable(true) + hide()          :28-31   ← parte nascosta
 ├─ WindowManipulator.setMaterial(sidebar)            :33     ← frosted glass
 ├─ TrayManagerService.init()                         :34     ← icona + menu contestuale
 └─ runApp(ProviderScope(MaelstromApp))               :36

MaelstromApp (ConsumerStatefulWidget, TrayListener + WindowListener)
 ├─ onTrayIconMouseDown      → TrayManagerService.gestisciClick()      :62
 ├─ onTrayIconRightMouseDown → trayManager.popUpContextMenu()          :65
 ├─ onTrayMenuItemClick      → TrayManagerService.gestisciMenuClick()  :68-70
 ├─ onWindowBlur             → windowManager.hide()                    :73   ← comportamento popover
 └─ MaterialApp.router(theme light/dark, ThemeMode.system, appRouter(ref))  :77-83
```

## Routing (`lib/app_router.dart`)

```
initialLocation: /home/projects                                   :16

redirect (async)                                                  :17-26
  autenticato = await ref.read(authStateProvider.future)
  !autenticato && !/setup  → /setup
   autenticato &&  /setup  → /home/projects

/setup                        SetupScreen                         :28
StatefulShellRoute.indexedStack → HomeShell(shell)                :29-37
  branch 0  /home/projects    ProjectsScreen   tab "Progetto"
  branch 1  /home/timer       TimerScreen      tab "Registra"
  branch 2  /home/today       TimesheetScreen  tab "Oggi"
  branch 3  /home/week        WeekScreen       tab "Settimana"
```

- `routerInstance` (`app_router.dart:12`) è una variabile globale assegnata a ogni chiamata di `appRouter`: serve a `TrayManagerService` per navigare da fuori dall'albero dei widget.
- Il redirect usa `await ...future` (fix CHANGELOG 1.0.0): evita la race condition che mostrava il login con sessione valida.
- `appRouter(ref)` è chiamato dentro `build` di `MaelstromApp` (`main.dart:82`): a ogni rebuild viene creato un nuovo `GoRouter`. Vedi [08](08-qualita-debito-tecnico.md).

## Flusso dati end-to-end

```
 Widget (Screen)                Provider (Riverpod)             Core                    Backend
 ───────────────                ───────────────────             ────                    ───────
 SetupScreen ── login ────────────────────────────────────────▶ ApiClient.login ──────▶ POST /api/v1/companion/login
      └── salva(url, token) ──▶ tokenStorageProvider ─────────▶ TokenStorage (file JSON)
 ProjectsScreen ── watch ─────▶ _projectsProvider ──────────────▶ getProjects ─────────▶ GET /api/v1/me/projects
      └── tap ────────────────▶ selectedProjectProvider (StateProvider<Project?>)
 TimerScreen ──── watch ──────▶ timerProvider ──────────────────▶ timer status/start/stop, POST timesheet
 TimesheetScreen ─ watch ─────▶ timesheetProvider ──────────────▶ GET /api/v1/me/timesheet?da&a
 WeekScreen ───── watch ──────▶ weekProvider ───────────────────▶ GET /api/v1/me/timesheet/week?week
```

Dettaglio provider e invalidazioni: [02-stato-riverpod.md](02-stato-riverpod.md).

## Punti di estensione

| Voglio aggiungere… | Dove |
|---|---|
| Un endpoint | metodo in `ApiClient` (`lib/core/api/api_client.dart`) + modello in `lib/core/models/` |
| Una schermata/tab | `lib/features/<nome>/`, nuovo `StatefulShellBranch` in `app_router.dart:31-36`, voce in `HomeShell._tabs` (`home_shell.dart:12-17`) e, se serve, voce nel menu tray (`tray_manager_service.dart:15-22`) |
| Stato condiviso | provider top-level in `lib/core/providers/` |
| Endpoint già previsti dal backend ma non usati | `GET /api/v1/me/timesheet/stats`, `GET/POST /api/v1/me/absences` (elencati in `CLAUDE.md`) |
