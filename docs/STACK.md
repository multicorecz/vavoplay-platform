# VAVOPLAY — Stack a prostředí

## Dvě prostředí

| | Lokální vývoj | Produkce |
|---|---|---|
| **Next.js** | `npm run dev` (port 3000) | Vercel (edge deploy) |
| **Databáze** | Supabase local (`supabase start`) | Supabase Cloud |
| **Auth** | Supabase local auth (emailová verifikace vypnutá) | Supabase Cloud + Google/Apple OAuth |
| **Storage** | Supabase local storage | Supabase Cloud Storage |
| **Edge Functions** | `supabase functions serve` | Supabase Cloud Edge |
| **Env** | `.env.local` | Vercel environment variables |
| **Docker** | Nutný pro `supabase start` (Supabase CLI) | Ne — Vercel + Supabase Cloud |

> **Pozor:** Docker se v tomto projektu nepoužívá pro hostování aplikace. Slouží výhradně jako základ pro Supabase CLI lokální stack.

---

## Lokální vývoj — setup od nuly

### Požadavky

- Node.js 20+
- npm 10+ (nebo pnpm)
- Docker Desktop (pro Supabase local)
- Supabase CLI: `npm install -g supabase`

### Kroky

```bash
# 1. Naklonuj repo
git clone <repo-url>
cd vavoplay-platform

# 2. Nainstaluj závislosti
npm install

# 3. Zkopíruj env soubor
cp .env.example .env.local

# 4. Spusť lokální Supabase stack
supabase start
# → vypíše local API URL, anon key, service_role key, studio URL

# 5. Doplň klíče do .env.local
#    NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
#    NEXT_PUBLIC_SUPABASE_ANON_KEY=<z kroku 4>

# 6. Spusť migrace
supabase db reset
# → aplikuje supabase/migrations/*.sql + supabase/seed.sql

# 7. Spusť vývojový server
npm run dev
# → http://localhost:3000
```

### Supabase Studio (lokální)

```
http://127.0.0.1:54323
```

Vizuální DB editor, RLS tester, Edge Functions, Storage — vše lokálně.

### Edge Functions lokálně

```bash
supabase functions serve
```

Funkce dostupné na `http://127.0.0.1:54321/functions/v1/<název>`.

---

## Produkce — deploy workflow

### Vercel

1. Propoj GitHub repo s Vercelem (`vercel link`)
2. Nastav env proměnné v Vercel dashboardu (viz `.env.example`)
3. Každý push na `main` = automatický produkční deploy
4. Každý PR = automatický preview deploy (unikátní URL)

### Supabase Cloud

1. Vytvoř projekt na `supabase.com`
2. Spusť migrace: `supabase db push` (nebo přes Supabase dashboard)
3. Nastav Auth providers (Google, Apple) v Supabase dashboardu
4. Nastav RLS politiky (jsou součástí migrací)

### GitHub Actions CI

Při každém PR a push na `main`:
- `npm run lint`
- `npm run typecheck`
- `npm run build`
- (volitelně) Supabase DB test na ephemeral instanci

---

## Env proměnné

Viz [`.env.example`](../.env.example) pro kompletní seznam.

| Proměnná | Popis |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon (public) key |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role key (jen server, nikdy do klienta) |
| `NEXT_PUBLIC_APP_URL` | Veřejná URL aplikace (pro OG tagy, share links) |
| `FINGERPRINT_SECRET_KEY` | FingerprintJS server secret (anti-abuse) |
| `STRIPE_SECRET_KEY` | Stripe secret (web platby) |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret |
| `REVENUECAT_WEBHOOK_SECRET` | RevenueCat webhook secret |
| `SENTRY_DSN` | Sentry error tracking |

---

## Mobilní build (Capacitor)

Spouští se až od Fáze 3. Základní příkazy pro budoucnost:

```bash
# Web build pro Capacitor
npm run build
npm run export   # next export (pokud static)

# Sync do nativních projektů
npx cap sync

# iOS build (vyžaduje Mac + Xcode)
npx cap open ios

# Android build
npx cap open android
```

IAP přes RevenueCat vyžaduje nativní build (Capacitor plugin `@revenuecat/purchases-capacitor`).

---

## Nákladový přehled (měsíčně, ~500 aktivních uživatelů)

| Položka | Free tier | Nad rámec |
|---|---|---|
| Vercel (Hobby) | Ano | $20/měs Pro |
| Supabase Free | 500 MB DB, 2 GB transfer | $25/měs Pro |
| RevenueCat | Free do $2,5k MTR | 1 % transakcí |
| Stripe | Jen poplatky | 1,4 % + 0,25 € (EU karty) |
| Apple Developer | — | $99/rok |
| Google Play | — | $25 jednorázově |
| Doména | — | ~300 Kč/rok |

**MVP do produkce: ~$0/měs + $99 Apple + $25 Google.**
