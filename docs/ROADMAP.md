# VAVOPLAY — Roadmap

> Zdroj pravdy: [`KB-VAVOLAB/platforma/ROADMAP.md`](../../KB-VAVOLAB/platforma/ROADMAP.md).
> Tento soubor je implementační verze — záznamy o tom, co bylo hotovo, kde jsme teď, co je dál.

---

## Fáze 0 — Základ projektu (aktuální)

Cíl: funkční monorepo, dev prostředí, design systém.

- [ ] Doménové jméno (`vavoplay.cz` nebo alternativa)
- [ ] GitHub repo + Vercel propojení
- [ ] Supabase Cloud projekt (dev instance)
- [ ] Apple Developer Program ($99)
- [ ] Google Play Console ($25)
- [ ] Stripe účet (pro web platby)
- [ ] VAVOLAB brand identita — finální paleta, typografie, VAVO mascot design
- [ ] Next.js 15 scaffolding (TypeScript, Tailwind, shadcn/ui)
- [ ] Supabase CLI setup + lokální dev stack
- [ ] DB migrace — základní schema (profiles, games, game_packs)
- [ ] CI/CD pipeline (GitHub Actions → Vercel)
- [ ] CLAUDE.md + agentní tým + git hooks
- [ ] Design system (VAVOLAB tokeny v Tailwind, shadcn/ui theme)

**Výstup:** monorepo s funkčním dev prostředím, design systémem a prázdným Next.js appem.

---

## Fáze 1 — MVP web (4–6 týdnů)

Cíl: hratelná verze Otázky kvíz v prohlížeči s účty.

- [ ] Auth — Google OAuth + Email magic link
- [ ] Onboarding — výběr přezdívky
- [ ] Profile UI (nick, avatar)
- [ ] Katalog her (statický, 1 hra)
- [ ] Hra **Otázky kvíz** — sólo režim
  - [ ] Import otázkových JSONů do Supabase
  - [ ] Výběr balíčku, otázka → odpověď → vysvětlení → body
  - [ ] Konec hry, výsledek, sdílení
- [ ] Anti-abuse: 1×/IP+FP/den (Edge Function)
- [ ] Sdílení výsledku (share token + OG karta)
- [ ] Žebříček (top 10, all-time)
- [ ] VAVO mascot — základní verze na obrazovce
- [ ] Hosting na Vercelu, custom doména

**Výstup:** v1.0-mvp — veřejná verze na webu, 1 hra, login, leaderboard.

---

## Fáze 1b — Skládačka pravidel (2–3 týdny po Fázi 1)

- [ ] Editor pravidel (drag & drop komponenty)
- [ ] Runtime sólo režim
- [ ] Katalog s oběma hrami

**Výstup:** v1.1-mvp — 2 hry.

---

## Fáze 2 — Skupiny a multiplayer (3–4 týdny)

- [ ] CRUD skupin (rodina, přátelé, třída)
- [ ] Pozvánky přes link/QR/nick
- [ ] Skupinový žebříček
- [ ] Multiplayer 1v1 (turn-based) přes Supabase Realtime
- [ ] Lobby UI, join code (6 znaků)
- [ ] Server-authoritative scoring
- [ ] Multiplayer kooperace

**Výstup:** v1.2 — sociální hraní.

---

## Fáze 3 — Mobilní aplikace (3–4 týdny)

- [ ] Capacitor setup, ikony, splash screen
- [ ] Native build pipeline (GitHub Actions)
- [ ] iOS: TestFlight beta
- [ ] Android: Internal Testing beta
- [ ] Apple Sign In (povinné pokud Google Sign In)
- [ ] Network detection + offline UI banner
- [ ] Sentry mobile

**Výstup:** v1.3 — beta v TestFlight a Play Console.

---

## Fáze 4 — IAP a offline mode (3–4 týdny)

- [ ] RevenueCat setup, products v App Store / Play
- [ ] IAP UI (obchod uvnitř aplikace)
- [ ] Stažení offline balíčku po nákupu
- [ ] Offline gameplay (jen pro nakoupené balíčky)
- [ ] Sync výsledků offline → online
- [ ] Stripe / GoPay checkout pro web
- [ ] Webhooks RevenueCat + Stripe

**Výstup:** v1.4 — komercializovaná aplikace.

---

## Fáze 5 — Public launch (2 týdny)

- [ ] App Store + Google Play submission
- [ ] Marketing landing page
- [ ] Onboarding tutorial / video
- [ ] Bug bash, performance tuning
- [ ] Stress test (1000 současných multiplayer her)
- [ ] GDPR / privacy policy / terms of service

**Výstup:** v1.0 production.

---

## Fáze 6+ — Po launchi

- [ ] Live arena (paralelní multiplayer pro 4–8 hráčů)
- [ ] Galerie sběratelských karet (N-003 z KB-VAVOLAB)
- [ ] Učitelský režim (třída, dashboard)
- [ ] AI generátor otázek (Claude API) pro doplnění balíčků
- [ ] UGC: sdílené sady pravidel
- [ ] Týdenní turnaje + achievementy
- [ ] Jazykové mutace (EN, DE)
- [ ] Vzdělávací karty Vavo & Vivi (QR vrstva)

---

## Časová osa (optimistická, sólový developer)

```
Měsíc:    1   2   3   4   5   6   7   8
Fáze 0:   ██
Fáze 1:     ████████
Fáze 1b:            ████
Fáze 2:                 ████████
Fáze 3:                         ████████
Fáze 4:                                 ████
Fáze 5:                                     ██
                                              ↑
                                      Public release v1.0
```

**Realistický odhad:** 6–8 měsíců do plné v1.0 (web + mobil + IAP) při sólovém vývoji.

---

## Definice "hotovo" pro v1.0

- [ ] 2 hry plně hratelné (sólo + multiplayer)
- [ ] Auth Google + Apple + Email
- [ ] Skupiny a multiplayer 1v1 + coop
- [ ] Mobilní app v App Store + Google Play
- [ ] Offline IAP funkční
- [ ] Sdílení výsledků (share token + OG)
- [ ] Žebříček (global + skupinový, all-time + týdenní)
- [ ] VAVO mascot funkční
- [ ] Admin dashboard (uživatelé, nákupy, logy)
- [ ] Onboarding tutorial
- [ ] GDPR / privacy policy / terms
- [ ] 80 % test coverage na server-authoritative logiku
- [ ] Sentry napojený, error rate < 1 %
