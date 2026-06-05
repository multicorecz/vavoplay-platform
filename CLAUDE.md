# CLAUDE.md — vavoplay-platform

> Přečíst jako první před jakoukoliv akcí v tomto projektu.

---

## O projektu

**Název projektu:** vavoplay-platform  
**Typ:** Full-stack web aplikace + mobilní app  
**Stack:** Next.js 15 + TypeScript + Tailwind + shadcn/ui + Supabase + Vercel + Capacitor  
**Brand:** VAVOLAB — barvy, typografie, AI mascot VAVO  

### Co platforma dělá

Centrální hub pro hry VAVOLAB (Otázky kvíz, Skládačka pravidel a další). Zahrnuje:
- Uživatelské účty, profily, skupiny
- Katalog her, herní enginy
- Žebříčky, sdílení výsledků
- Obchod (IAP + Stripe/GoPay)
- Admin dashboard
- AI kamarád VAVO na obrazovce

**Zdroj pravdy (business):** [`KB-VAVOLAB/platforma/`](../../KB-VAVOLAB/platforma/)

---

## Architektura

```
vavoplay-platform/
├── src/app/          ← Next.js App Router (stránky, layouts)
├── src/components/   ← React komponenty (ui, vavo mascot, games)
├── src/lib/          ← Supabase klienti, auth helpers, utilities
├── games/            ← herní moduly (otazky-kviz, skladacka-pravidel)
├── supabase/         ← migrace SQL, Edge Functions, seed
├── mobile/           ← Capacitor config (iOS/Android)
├── .claude/          ← agenti a příkazy
├── scripts/          ← bump-version.sh, nova-vetev.sh, ship.sh
└── docs/             ← KONCEPT, ARCHITEKTURA, STACK, ROADMAP
```

Detailní architektura: [`docs/ARCHITEKTURA.md`](./docs/ARCHITEKTURA.md)

---

## Lokální vývoj

```bash
# Prerequisity: Node.js 20+, Docker Desktop, Supabase CLI
npm install
cp .env.example .env.local

# Spusť lokální Supabase stack (Docker)
supabase start
# → doplň SUPABASE_URL a ANON_KEY do .env.local

# Aplikuj migrace + seed
supabase db reset

# Spusť Next.js dev server
npm run dev
# → http://localhost:3000
```

Studio: `http://127.0.0.1:54323`

Detaily: [`docs/STACK.md`](./docs/STACK.md)

---

## Produkční deploy

- **Web:** push na `main` → automatický deploy na Vercel
- **DB:** `supabase db push` na Supabase Cloud
- **Mobilní app:** Capacitor build → TestFlight / Play Console (Fáze 3+)

---

## Konvence pro větve

```
main          → produkční kód (přímý commit zakázán)
develop       → integrační větev
feat/[název]  → nová funkce
fix/[název]   → oprava
chore/[název] → infrastruktura, deps, dokumentace
```

## Konvence pro commity

Formát: `typ(oblast): česká zpráva`

```
feat(auth): přidat Google OAuth login
feat(catalog): katalog her se statickými kartami
fix(leaderboard): opravit součet skóre u tied hráčů
chore(supabase): přidat migraci pro profiles tabulku
docs(claude): aktualizovat setup instrukce
```

---

## Co agenti NESMÍ

- Commitovat přímo na `main`
- Mazat `supabase/migrations/` bez výslovné žádosti
- Přidávat npm závislosti bez diskuze (každá závislost = vědomé rozhodnutí)
- Spouštět `supabase db push` na Cloud bez potvrzení
- Přepisovat `CLAUDE.md` bez schválení uživatelem
- Commitovat `.env.local` nebo soubory s klíči

---

## Agentní tým

Agenti jsou v `.claude/agents/`:

| Agent | Kdy spustit |
|---|---|
| `developer` | Implementace, refactoring, opravy |
| `design` | UI komponenty, VAVOLAB design system, VAVO mascot |
| `qa-security` | Code review, RLS kontrola, auth audit |
| `devops` | Supabase migrace, CI/CD, Vercel konfigurace |

---

## Inspirace z japla-portalu

Tento projekt přebírá vzory z [`japla-portal`](../../japla-portal/):
- **Agentní struktura** (`.claude/agents/`, `.claude/commands/`)
- **Git hooks** (`.githooks/pre-commit`, `commit-msg`)
- **GitHub Actions CI** pipeline
- **Skripty** (`scripts/ship.sh`, `bump-version.sh`, `nova-vetev.sh`)

Co se nepřebírá (jiný deployment model):
- nginx konfigurace → Vercel to řeší nativně
- Dockerfile pro app → Vercel nevyžaduje Docker
- docker-compose pro app stack → Docker běží jen pod Supabase CLI
