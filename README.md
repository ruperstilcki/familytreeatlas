# Family Tree Atlas Web

Sajt aplikacije Family Tree Atlas: početna strana i politika privatnosti. U fazi 7 ovde dolazi i web aplikacija (PWA).

Sajt: https://familytreeatlas.pages.dev (kasnije `familytreeatlas.app`)

## Šta je gde

| Deo | Gde |
|---|---|
| **Sajt i politika privatnosti** | ovaj repo, `public/`; objavljuje ga Cloudflare Pages |
| **Android aplikacija, `core`, specifikacija** | repo `FamilyTreeAtlas` (roditeljski folder), na GitHub-u `ruperstilcki/familytreeatlas-android` |
| **Web aplikacija (faza 7)** | ovaj repo: React, TypeScript, Vite |

```
FamilyTreeAtlas/            Android repo (GitHub ruperstilcki/familytreeatlas-android): app/, core/, spec/, store/, tools/
└── web/                    ovaj repo → GitHub → Cloudflare Pages
    └── public/             statični fajlovi: index.html, privacy/, _headers
```

## Deploy

`git push` na `main` pokreće Cloudflare Pages i nova verzija je na sajtu za minut-dva.

Podešavanja na Cloudflare-u (Workers & Pages › projekat `familytreeatlas` › Settings › Build), kao kod Saldo-a:

- build komanda: prazno (sajt nema build);
- izlaz (build output directory): `public`;
- root directory: prazno.

`public/_headers` zabranjuje skripte i spoljne resurse. Kad stigne web aplikacija, to se menja zajedno sa build-om.

## Pravila

- Bez Android koda, ključeva i ličnih podataka. Stabla (`.ged`, `.fta.zip`) ne ulaze ovde ni kao primeri.
- Politika privatnosti (`public/privacy/`) mora da prati aplikaciju: svaka nova funkcija koja šalje podatke sa telefona prvo se upiše ovde.
- Ikonica `public/icon.png` se pravi sa `tools/make_icons.py` u Android repo-u.

## Faza 7: web aplikacija

Plan, da se ništa ne piše dva puta:

- Logika (GEDCOM, raspored stabla, spajanje) je u Kotlin modulu `core` u Android repo-u. Gradle je prevodi u JavaScript sa TypeScript tipovima.
- Prevedeni `core` se kopira ovde (npr. `vendor/familytreeatlas-core/`) i commit-uje. Tako Cloudflare gradi samo `npm run build`, bez Jave i Gradle-a.
- Vite projekat koristi `public/` kao i sada, pa početna strana i politika ostaju na istim adresama.
- Cloudflare podešavanja se tada menjaju u `npm run build` i izlaz `dist`.
