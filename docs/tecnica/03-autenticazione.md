# 03 — Autenticazione e credenziali

## Componenti

| File | Responsabilità |
|---|---|
| `lib/features/setup/setup_screen.dart` | form email/password, dialog URL server, chiamata login |
| `lib/core/api/api_client.dart:58-79` | `ApiClient.login` statico (senza Bearer) |
| `lib/core/auth/token_storage.dart` | persistenza URL + token su file JSON |
| `lib/core/auth/auth_provider.dart` | `tokenStorageProvider`, `authStateProvider`, `apiClientProvider` |
| `lib/features/shell/home_shell.dart:19-24` | logout |

## Flusso di login

```
SetupScreen.initState → _caricaUrlSalvato()                   setup_screen.dart:31-35
   URL salvato oppure default 'http://localhost:8080'

_connetti()                                                   setup_screen.dart:47-75
 1. validazione form (email non vuota, password non vuota)    :113, :128
 2. url = trim + rimozione '/' finale                         :51
 3. ApiClient.login(baseUrl, email, password)                 :52-56
      POST {url}/api/v1/companion/login  {email, password}
 4. token = risposta['data']['token']                         :57
 5. TokenStorage.salva(url, token)                            :59
 6. invalidate authStateProvider + apiClientProvider          :60-61
 7. await authStateProvider.future                            :62   ← evita il rimbalzo su /setup
 8. context.go('/home/projects')                              :63
```

| Errore | Messaggio (`setup_screen.dart:64-71`) |
|---|---|
| `ApiException` 401 | "Email o password non validi." |
| `ApiException` 403 | "Utente non associato a nessuna struttura." |
| altra `ApiException` | "Errore: {message}" |
| eccezione di rete / parsing | "Impossibile raggiungere il server.\n{eccezione}" |

Lato backend la rotta è `routes/api.php:51-53` del repository Maelstrom (`CompanionLoginController`), che emette un token personale con scadenza (`CompanionLoginController.php:95`). Il backend espone anche un flusso OAuth `/api/v1/companion/oauth/*` (`routes/api.php:167-171`) **non usato** dall'app.

## TokenStorage

File JSON `maelstrom_credentials.json` nella directory restituita da `getApplicationSupportDirectory()` (`token_storage.dart:10-15`):

```json
{ "url": "https://<server>", "token": "<token personale>" }
```

| Metodo | Comportamento |
|---|---|
| `getUrl()` / `getToken()` | legge il file; se assente o illeggibile restituisce `null` (errore solo in `debugPrint`) |
| `salva({url, token})` | sovrascrive il file; `trimRight` + rimozione `/` finale sull'URL, `trim` sul token |
| `haCredenziali()` | `true` se url e token sono non vuoti |
| `cancella()` | elimina il file |

Percorso effettivo:

| Build | Sandbox | Percorso |
|---|---|---|
| Debug/Profile | no (`DebugProfile.entitlements`) | `~/Library/Application Support/com.example.maelstromCompanion/` |
| Release | sì (`Release.entitlements`: `app-sandbox`) | `~/Library/Containers/com.example.maelstromCompanion/Data/Library/Application Support/com.example.maelstromCompanion/` |

## Sicurezza del token

| Aspetto | Stato attuale |
|---|---|
| Cifratura a riposo | **nessuna**: token in chiaro su file, protetto solo dai permessi utente (commento `token_storage.dart:7-8`: scelta per evitare il code signing richiesto dal Keychain) |
| Keychain | `flutter_secure_storage` in `pubspec.yaml` e `keychain-access-groups` in `Release.entitlements`, ma non usati; `CLAUDE.md` indica ancora il Keychain come convenzione |
| Trasporto | ATS consente HTTP solo verso la rete locale (`Info.plist:33-36`, `NSAllowsLocalNetworking`); un server remoto deve essere HTTPS |
| Logout | cancella il file; il token **non** viene revocato lato server |

## Logout

`HomeShell._logout` (`home_shell.dart:19-24`): `TokenStorage.cancella()` → `ref.invalidate(authStateProvider)` → `context.go('/setup')`. Pulsante nell'header (icona `Icons.logout`, `home_shell.dart:78-84`).
