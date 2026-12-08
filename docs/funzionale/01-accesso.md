# 01 — Accesso (login, server, logout)

## 1. Panoramica

Al primo avvio, o dopo un logout, l'app mostra la schermata di accesso: l'utente inserisce email e password del proprio account Maelstrom e ottiene un token personale che resta salvato sul Mac. Agli avvii successivi l'accesso è automatico.

## 2. Attori e permessi

| Attore | Cosa fa |
|---|---|
| Utente Maelstrom | accede con le proprie credenziali; deve essere associato a una struttura (altrimenti il backend risponde 403) |

Nessun ruolo applicativo lato app: i permessi sono applicati dal backend sui dati `/me`.

## 3. Flusso utente

```
Apertura dal tray (senza credenziali)
  └─ /setup
       ├─ [ingranaggio in alto a destra] → dialog "Server": URL backend (default http://localhost:8080) → Salva
       ├─ Email + Password (occhio per mostrare/nascondere)
       └─ [Accedi]
            ├─ ok   → token salvato → /home/projects
            └─ ko   → messaggio d'errore sotto il form

Header dell'app (/home/*)
  └─ [icona logout] → credenziali cancellate → /setup
```

## 4. Stati e transizioni

```
NON AUTENTICATO ──login ok──▶ AUTENTICATO ──logout──▶ NON AUTENTICATO
```

Lo stato deriva dalla presenza di URL e token nel file credenziali (`authStateProvider`).

## 5. Rotte principali

| Route app | Endpoint backend |
|---|---|
| `/setup` | `POST /api/v1/companion/login` |

## 6. Viste

| File | Contenuto |
|---|---|
| `lib/features/setup/setup_screen.dart` | form, `_ServerDialog` (`:200-265`) |
| `lib/features/shell/home_shell.dart:62-89` | header con logo e pulsante logout |

## 7. Dati

| Dato | Dove |
|---|---|
| URL server + token | file `maelstrom_credentials.json` in Application Support (vedi [tecnica/03](../tecnica/03-autenticazione.md)) |
| Account, struttura, token | backend Maelstrom |

## 8. Configurazione

- URL del server: dialog "Server" nella schermata di accesso. Cambiarlo ha effetto al login successivo.
- Server remoto: deve essere HTTPS (HTTP consentito solo verso la rete locale).

## 9. Notifiche e log

Nessuna notifica. Errori di lettura del file credenziali solo in console (`debugPrint`).

## 10. Edge case e regole di business

| Caso | Comportamento |
|---|---|
| Credenziali errate | "Email o password non validi." (401) |
| Utente senza struttura | "Utente non associato a nessuna struttura." (403) |
| Server irraggiungibile / URL errato | "Impossibile raggiungere il server." + dettaglio tecnico |
| Token scaduto o revocato | nessun rilevamento automatico: le schermate mostrano errori; serve logout e nuovo login |
| Logout | il token non viene revocato sul server, solo cancellato dal Mac |
