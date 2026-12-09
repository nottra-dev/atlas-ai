# Deploy

ATLAS AI non è un sito statico: è un'app mobile (React Native / Expo) che parla con un **backend FastAPI** con un browser Chromium sempre vivo. Per questo non si pubblica su un host serverless: serve una macchina accesa.

| Pezzo | Dove gira | Guida |
|---|---|---|
| Backend FastAPI + agente browser | VM sempre accesa (consigliata: Oracle Always Free) | [docs/DEPLOY_FREE.md](DEPLOY_FREE.md) |
| App Android | APK nelle release GitHub | [docs/INSTALL.md](INSTALL.md) |
| App iPhone / iPad | firma Apple o TestFlight | [docs/IOS.md](IOS.md) |
| Frontend web (facoltativo) | export statico Expo (`dist/`) | sotto |

Il repository **non include un Dockerfile**: il backend si avvia con Python e un processo sempre attivo, non con un container già pronto.

## 1. Backend

```bash
cd backend
uvicorn main:app --reload --port 8000
```

Se la porta 8000 è occupata, usa `--port 8010` e aggiorna l'URL nel client. Le variabili d'ambiente ( chiavi AI, Supabase, push, OAuth) stanno in `backend/.env`, creato da `.env.example`; non committare mai il file compilato.

Verifica veloce:

```bash
cd backend && py -3 -m compileall -q .
```

## 2. Sempre online, senza abbonamento

La guida completa è [docs/DEPLOY_FREE.md](DEPLOY_FREE.md): VM Oracle Cloud Always Free (2 OCPU, 12 GB RAM nel piano gratuito), solo porta 22 aperta, `systemd` per il riavvio automatico e **Tailscale Funnel** per l'HTTPS pubblico.

L'APK pubblicata punta al backend `https://atlas-ai.tailf30c71.ts.net`. Ultima verifica (9 dicembre 2026): quel tunnel rispondeva **502**, quindi il servizio non era attivo. Un funnel Tailscale è un processo: se la VM si spegne o il servizio cade, l'app non raggiunge il backend.

Nota onesta: nessun free tier garantisce il 100% di uptime. Oracle può recuperare VM inattive e Tailscale Funnel è in beta.

## 3. App mobile

- **Android**: APK già compilata, link in [docs/INSTALL.md](INSTALL.md).
- **iOS**: `npx expo run:ios` su Mac oppure build firmata / TestFlight, vedi [docs/IOS.md](IOS.md).
- **Frontend web**: `cd frontend && npm run export:web` genera `dist/`, pubblicabile su qualunque host statico. Il backend deve restare raggiungibile: l'export non include il server.

## 4. Controlli prima del deploy

```bash
cd backend && py -3 -m pytest -q
cd frontend && npm run typecheck
cd frontend && npm run test:e2e
```

Le stesse verifiche girano in CI: [`.github/workflows/ci.yml`](../.github/workflows/ci.yml), [`e2e.yml`](../.github/workflows/e2e.yml), [`ios-build.yml`](../.github/workflows/ios-build.yml).

## 5. Sicurezza e privacy

- Nessun segreto nel repository: `.env` e `_local_db/` sono ignorati.
- Segnalazioni private secondo [SECURITY.md](../SECURITY.md).
- Dati familiari, conservazione e cancellazione: [docs/PRIVACY.md](PRIVACY.md).
