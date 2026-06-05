# VAVOPLAY — Architektura

## Tech stack

| Vrstva | Technologie | Proč |
|---|---|---|
| **Frontend** | Next.js 15 (App Router) + React 19 + TypeScript | SSR pro SEO sdílených odkazů, App Router pro React Server Components |
| **Styling** | Tailwind CSS + shadcn/ui + custom VAVOLAB design tokens | Rychlý vývoj + konzistentní brand |
| **State** | Zustand (client state) + TanStack Query (server data) | Minimální boilerplate |
| **Backend** | Supabase (Postgres + Auth + Realtime + Storage + Edge Functions) | All-in-one, RLS, generous free tier |
| **Auth** | Supabase Auth — Google OAuth, Apple OAuth, Email magic link | Hotové providery, JWT, PKCE flow |
| **Realtime** | Supabase Realtime (Postgres CDC + Channels) | Multiplayer lobby, sdílení skóre, "kdo je online" |
| **Mobilní app** | Capacitor 6 (wraps Next.js → iOS + Android) | Jeden kód, nativní shell, plug-in pro IAP |
| **PWA / Offline** | Service Worker + IndexedDB (Workbox) | Web offline; mobil přes Capacitor Filesystem |
| **IAP / platby** | RevenueCat (mobil) + Stripe nebo GoPay (web) | RevenueCat sjednocuje App Store + Google Play |
| **Hosting web** | Vercel | Nejlepší DX pro Next.js, edge network, zero-config |
| **Hosting DB** | Supabase Cloud | Managed Postgres, 500 MB free, škáluje |
| **CDN / Storage** | Supabase Storage | Cover obrázky, sdílené výsledkové karty |
| **Analytika** | PostHog (cloud nebo self-hosted) | Privacy-friendly, feature flags |
| **Error tracking** | Sentry | Frontend + Edge Functions |
| **CI/CD** | GitHub Actions → Vercel preview/prod | Lint, typecheck, test, deploy |

---

## Architekturní diagram

```
┌──────────────────────────────────────────────────┐
│   Klient (Web prohlížeč / iOS / Android)         │
│   ────────────────────────────────────           │
│   Next.js App Router + Capacitor wrap            │
│   • landing / katalog her                        │
│   • auth (login, onboarding)                     │
│   • profil, skupiny, nastavení                   │
│   • herní engine (per-game routes)               │
│   • žebříčky, sdílení výsledků                   │
│   • admin dashboard                              │
│   • AI mascot VAVO (client component)            │
└──────────────┬───────────────────────────────────┘
               │ HTTPS / WebSocket (wss) / IAP
               ▼
┌──────────────────────────────────────────────────┐
│              Supabase Cloud                      │
│   ───────────────────────                        │
│   • Postgres (data + RLS)                        │
│   • Auth (OAuth, JWT, magic link)                │
│   • Realtime (multiplayer, leaderboard live)     │
│   • Storage (cover images, result share cards)   │
│   • Edge Functions (anti-abuse, IAP webhook,     │
│     leaderboard aggregation)                     │
└──────────────┬───────────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────────┐
│   Externí služby                                 │
│   • RevenueCat (IAP iOS/Android)                 │
│   • Stripe / GoPay (web platby)                  │
│   • Google OAuth / Apple Sign In                 │
│   • Sentry, PostHog                              │
│   • FingerprintJS (anti-abuse)                   │
└──────────────────────────────────────────────────┘
```

---

## Monorepo struktura projektu

```
vavoplay-platform/
├── docs/                          ← plán, architektura, roadmap (tato složka)
├── src/
│   ├── app/                       ← Next.js App Router pages
│   │   ├── (auth)/                ← login, signup, onboarding
│   │   ├── (platform)/            ← katalog her, profil, skupiny
│   │   │   ├── catalog/
│   │   │   ├── profile/
│   │   │   ├── groups/
│   │   │   └── leaderboard/
│   │   ├── (games)/               ← herní routes
│   │   │   ├── otazky-kviz/
│   │   │   └── skladacka-pravidel/
│   │   ├── (admin)/               ← admin dashboard (protected)
│   │   ├── r/[token]/             ← sdílené výsledky (public, OG)
│   │   ├── layout.tsx
│   │   └── page.tsx               ← landing page
│   ├── components/
│   │   ├── ui/                    ← shadcn/ui + VAVOLAB tokens
│   │   ├── vavo/                  ← AI mascot VAVO komponenty
│   │   ├── games/                 ← sdílené herní komponenty
│   │   └── layout/                ← header, nav, footer
│   ├── lib/
│   │   ├── supabase/              ← klient, server, middleware
│   │   ├── auth/                  ← auth helpers
│   │   ├── games/                 ← game manifest loader, engine interface
│   │   └── utils/
│   ├── hooks/                     ← custom React hooks
│   ├── stores/                    ← Zustand stores
│   └── types/                     ← globální TypeScript typy
├── games/                         ← herní moduly (izolované)
│   ├── otazky-kviz/
│   │   ├── manifest.json          ← popis hry, balíčky, modes
│   │   ├── engine/                ← React komponenty hry
│   │   └── data/                  ← otázkové JSONy (nebo link na Supabase)
│   └── skladacka-pravidel/
│       ├── manifest.json
│       └── engine/
├── supabase/
│   ├── migrations/                ← SQL migrace (verzované)
│   ├── functions/                 ← Edge Functions
│   │   ├── anti-abuse/
│   │   ├── iap-webhook/
│   │   └── leaderboard-update/
│   ├── seed.sql                   ← výchozí data (games, game_packs)
│   └── config.toml
├── mobile/
│   ├── capacitor.config.ts
│   ├── ios/                       ← Xcode projekt (generovaný)
│   └── android/                   ← Gradle projekt (generovaný)
├── .claude/
│   ├── agents/                    ← developer, design, qa-security, devops
│   └── commands/                  ← /ship, /review, /nova-vetev, /hotfix
├── scripts/
│   ├── bump-version.sh
│   ├── nova-vetev.sh
│   └── ship.sh
├── .githooks/
│   ├── pre-commit                 ← lint + typecheck
│   └── commit-msg                 ← format check
├── .github/
│   └── workflows/
│       └── ci.yml                 ← lint, typecheck, build, supabase test
├── CLAUDE.md
├── TODO.md
├── CHANGELOG.md
├── VERSION
├── .env.example
├── .gitignore
├── next.config.ts
├── package.json
├── tailwind.config.ts
└── tsconfig.json
```

---

## Multi-game architektura

Platforma je **kontejner pro hry**. Každá hra je izolovaný modul v `games/`:

```
games/otazky-kviz/manifest.json:
{
  "id": "otazky-kviz",
  "name": "Otázky kvíz",
  "icon": "/games/otazky-kviz/icon.png",
  "modes": ["solo", "1v1", "coop", "live_arena"],
  "packs": ["1_stupen_3_matematika", ...],
  "offline_packs": ["otazky-kviz_offline_1_stupen"],
  "min_platform": "1.0.0"
}
```

Domovská obrazovka = **katalog her**. Kliknutím uživatel vstoupí do hry. Účet, skupiny, leaderboardy a UI rámec (včetně VAVO mascota) jsou sdílené mezi hrami.

---

## Bezpečnost a soukromí

- **RLS** na všech tabulkách (Row Level Security v Postgres)
- **GDPR**: děti pod 13 → souhlas rodiče; e-mail nikdy v UI, jen přezdívky
- **Anti-abuse**: IP hash + FingerprintJS, Edge Function, 1× hra/den bez loginu
- **Edge Functions** pro citlivé operace (IAP webhook validace, anti-abuse check)
- **Rate limiting**: Supabase + Vercel WAF

---

## Datový model

Plný Postgres schema viz [`KB-VAVOLAB/platforma/DATOVY_MODEL.md`](../../KB-VAVOLAB/platforma/DATOVY_MODEL.md).

Klíčové tabulky:
- `profiles` — veřejný profil (nick, avatar, locale)
- `groups` / `group_members` — skupiny s rolemi
- `games` / `game_packs` — katalog her a balíčků
- `purchases` — nákupy (IAP + Stripe)
- `play_sessions` / `session_players` / `player_answers` — herní data
- `leaderboard_entries` — agregát pro žebříčky
- `shared_results` — veřejné výsledky (share tokeny)
- `ip_play_attempts` — anti-abuse log
- `user_settings` — notifikace, přístupnost, privacy
