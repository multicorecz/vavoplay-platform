# TODO — vavoplay-platform

> Aktuální stav projektu a fronta úkolů.
> Detailní roadmap: [`docs/ROADMAP.md`](./docs/ROADMAP.md)

---

## Fáze 0 — Základ projektu [AKTUÁLNÍ]

### Dokumentace a plánování
- [x] Analýza KB-VAVOLAB + japla-portal
- [x] `docs/KONCEPT.md` — co je VAVOPLAY
- [x] `docs/ARCHITEKTURA.md` — tech stack + monorepo struktura
- [x] `docs/STACK.md` — local vs prod setup
- [x] `docs/ROADMAP.md` — fáze 0–5+
- [x] `CLAUDE.md` — projekt instrukce pro agenty
- [ ] Design návrh — `/huashu-design` session (vizuální identita, layout)

### Infrastruktura
- [ ] Next.js 15 scaffolding (TypeScript, Tailwind, shadcn/ui)
- [ ] Supabase CLI setup + lokální stack (`supabase init`)
- [ ] `.env.example` s dokumentovanými proměnnými
- [ ] `.gitignore` (Next.js standard + Supabase + env soubory)
- [ ] GitHub Actions CI (`lint`, `typecheck`, `build`)
- [ ] Git hooks (`.githooks/pre-commit`, `commit-msg`)
- [ ] Skripty (`scripts/ship.sh`, `bump-version.sh`, `nova-vetev.sh`)
- [ ] Agenti (`.claude/agents/developer.md`, `design.md`, `qa-security.md`, `devops.md`)
- [ ] Příkazy (`.claude/commands/ship.md`, `review.md`, `nova-vetev.md`, `hotfix.md`)

### Design system
- [ ] VAVOLAB brand tokeny (barvy, typografie) v Tailwind config
- [ ] shadcn/ui základní komponenty (Button, Card, Input, Dialog…)
- [ ] VAVO mascot — první verze komponenty
- [ ] Základní layout (header, nav, page wrapper)

### DB základ
- [ ] `supabase/migrations/001_initial_schema.sql` (profiles, games, game_packs)
- [ ] `supabase/seed.sql` (katalog her: otazky-kviz, skladacka-pravidel)

---

## Fáze 1 — MVP web [ČEKÁ]

- [ ] Auth — Google OAuth + Email magic link
- [ ] Onboarding — výběr přezdívky
- [ ] Katalog her (1 hra)
- [ ] Hra Otázky kvíz — sólo
- [ ] Anti-abuse Edge Function
- [ ] Sdílení výsledků (OG karta)
- [ ] Žebříček
- [ ] Vercel deploy + doména

---

## Hotovo

_(zatím nic produkčního)_

---

## Blokující otázky

| Otázka | Priorita |
|---|---|
| Jaká je finální doménová adresa? (vavoplay.cz?) | Před Fází 1 |
| Jaká je finální brand paleta a typografie? | Před design systemem |
| Stripe nebo GoPay pro web platby? | Před Fází 4 |
