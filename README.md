# Family Tree Atlas Web

Sajt aplikacije Family Tree Atlas: početna strana i politika privatnosti. U fazi 7 ovde dolazi i web aplikacija (PWA).

Sajt: https://familytreeatlas.aleksandar-djordjevic90.workers.dev (kasnije `familytreeatlas.app`)

## Šta je gde

| Deo | Gde |
|---|---|
| **Sajt i politika privatnosti** | ovaj repo, `public/`; objavljuje ga Cloudflare (Worker sa statičnim fajlovima) |
| **Android aplikacija, `core`, specifikacija** | lokalni repo `FamilyTreeAtlas` (roditeljski folder); nije na GitHub-u |
| **Web aplikacija (faza 7)** | ovaj repo: React, TypeScript, Vite |

```
FamilyTreeAtlas/            lokalni git: Android (app/), core/, spec/, store/, tools/
└── web/                    ovaj repo → GitHub → Cloudflare
    └── public/             statični fajlovi: index.html, privacy/, _headers
```

## Deploy

`git push` na `main` pokreće build na Cloudflare-u i nova verzija je na sajtu za minut-dva.

Na Cloudflare-u je Worker `familytreeatlas` (Workers & Pages) koji služi samo statične fajlove iz `public/`, po `wrangler.jsonc`. Adresa sadrži ime Cloudflare naloga; menja se u Workers & Pages › Subdomain, ili kasnije pravim domenom.

Povezivanje sa ovim repo-om (jednom): Workers & Pages › `familytreeatlas` › Settings › Build › Git repository › Connect, repo `ruperstilcki/familytreeatlas`, grana `main`, build komanda prazna, deploy komanda `npx wrangler deploy`.

Provera pre push-a: `npx wrangler deploy --dry-run`.

`public/_headers` zabranjuje skripte i spoljne resurse. Kad stigne web aplikacija, to se menja zajedno sa build-om.

## Pravila

- Bez Android koda, ključeva i ličnih podataka. Stabla (`.ged`, `.fta.zip`) ne ulaze ovde ni kao primeri.
- Politika privatnosti (`public/privacy/`) mora da prati aplikaciju: svaka nova funkcija koja šalje podatke sa telefona prvo se upiše ovde.
- Ikonica `public/icon.png` se pravi sa `tools/make_icons.py` u lokalnom repo-u.

## Faza 7: web aplikacija

Plan, da se ništa ne piše dva puta:

- Logika (GEDCOM, raspored stabla, spajanje) je u Kotlin modulu `core` u lokalnom repo-u. Gradle je prevodi u JavaScript sa TypeScript tipovima.
- Prevedeni `core` se kopira ovde (npr. `vendor/familytreeatlas-core/`) i commit-uje. Tako Cloudflare gradi samo `npm run build`, bez Jave i Gradle-a.
- Vite projekat koristi `public/` kao i sada, pa početna strana i politika ostaju na istim adresama.
- Cloudflare podešavanja se tada menjaju u `npm run build` i izlaz `dist`.
