# VAVOPLAY — Koncept platformy

> Centrální hub a CRM pro hry VAVOLAB. Uživatel se přihlásí jednou, hraje víc her, sleduje svůj pokrok, nakupuje obsah, hraje s přáteli.

---

## Vize jednou větou

> Jeden účet, jedna komunita — **více her pod VAVOLAB značkou**, dostupných na webu, mobilu, online i offline — s AI kamarádem VAVO vždy po boku.

---

## Co je VAVOPLAY

VAVOPLAY je **zastřešující platforma** pod značkou VAVOLAB. Není to jen jedna hra — je to **rozcestník, CRM a obchod** pro celý herní ekosystém VAVOLAB.

Co platforma obsahuje:
- **Katalog her** — přehled dostupných her a jejich balíčků
- **Uživatelské účty** — profil, přezdívka, nastavení, historie her
- **Skupiny** — rodina, přátelé, třída — sdílené žebříčky a obsah
- **Obchod** — nákup offline balíčků přes IAP (mobil) a Stripe (web)
- **Žebříčky** — globální, skupinové, týdenní/měsíční/all-time
- **Sdílení výsledků** — veřejné OG-friendly stránky se skóre
- **Admin dashboard** — správa her, uživatelů, nákupů, logů
- **AI kamarád VAVO** — mascot s interaktivním chováním na obrazovce
- **Notifikace a bonusy** — push, e-mail, herní odměny
- **Galerie** — komunitní obsah, sběratelské karty (N-003)

---

## Hry aktuálně plánované

| Hra | Stav | Popis |
|---|---|---|
| **Otázky kvíz** | V přípravě | Sólo + multiplayer kvíz dle RVP (1. a 2. stupeň ZŠ) |
| **Skládačka pravidel** | V přípravě | Editor pravidel + runtime (český pravopis, gramatika) |
| Více her | V konceptu | Matematické hry, mapy, jazykové hry (V2+) |

---

## Klíčové požadavky

1. **Web** + **nativní mobilní aplikace** (iOS, Android přes Capacitor)
2. **Realtime multiplayer** (Supabase Realtime)
3. **Sdílení výsledků** (link, leaderboard, sociální karty)
4. **Účet uživatele** (uložené hry, výsledky, nastavení)
5. **OAuth login** — Google, Apple, e-mail magic link
6. **Skupiny** (rodina, kamarádi, třída) — sdílené žebříčky
7. **Unikátní přezdívka** — zobrazuje se všude místo jména
8. **Anti-abuse**: 1× zdarma z dané IP/den bez loginu, pak login povinný
9. **Offline režim** — placený doplněk konkrétní hry (IAP)
10. **Multi-game** — platforma hostuje více her, ne jen jednu
11. **VAVOLAB brand** — barvy, fonty, AI mascot VAVO na obrazovce
12. **Admin** — správa platby, obsahu, uživatelů, logů

---

## Zdroj pravdy

Veškeré business specifikace, datový model a roadmap jsou zdrojem pravdy v:
- [`KB-VAVOLAB/platforma/KONCEPT.md`](../../KB-VAVOLAB/platforma/KONCEPT.md)
- [`KB-VAVOLAB/platforma/DATOVY_MODEL.md`](../../KB-VAVOLAB/platforma/DATOVY_MODEL.md)
- [`KB-VAVOLAB/platforma/ROADMAP.md`](../../KB-VAVOLAB/platforma/ROADMAP.md)

Při nesouladu platí KB-VAVOLAB jako autorita. Tento soubor je implementační interpretace.

---

## Otevřené otázky před MVP

| Otázka | Možnosti | Priorita |
|---|---|---|
| Doménové jméno | `vavoplay.cz` / `vavolab.cz/play` / jiné? | Před launch |
| Brand identita | Finální paleta, fonty, VAVO mascot design | Před design system |
| Cenová strategie offline | Jednorázově 49–99 Kč/hra? Měsíční? | Před store submit |
| Platební brána (web) | Stripe / GoPay (pro CZK bez poplatku za konverzi) | MVP |
| Moderace UGC obsahu | Manuální / AI / komunitní hlasování | V1 |

---

## Dokumenty v této složce

| Soubor | Obsah |
|---|---|
| [`ARCHITEKTURA.md`](./ARCHITEKTURA.md) | Tech stack, monorepo struktura, architekturní diagram |
| [`STACK.md`](./STACK.md) | Lokální vývoj vs produkce, setup guide |
| [`ROADMAP.md`](./ROADMAP.md) | Fáze MVP → v1.0, milníky, odhady |
