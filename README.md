# Cvetni trenuci — Astro sajt

Moderan, responzivan prezentacioni sajt na srpskom jeziku za dekoraciju svadbi, rođendana i drugih događaja.

## Stranice
- `/` — Početna
- `/usluge` — Usluge
- `/galerija` — Galerija inspiracije
- `/kontakt` — Kontakt forma

## Pokretanje

Potrebno je Node.js 20.3+.

```bash
npm install
npm run dev
```

Za produkcijski build:

```bash
npm run build
npm run preview
```

Gotov statički sajt nalazi se u `dist/`.

## Objavljivanje na GitHub Pages

Push na granu `main` automatski pokreće build i objavu sajta:
https://markofilipovic2762.github.io/sweetdecor/

## Pre objave obavezno prilagoditi
1. Naziv brenda „Cvetni trenuci“.
2. Telefon, e-mail, Instagram i radno vreme u `src/pages/kontakt.astro`.
3. Fotografije u stranicama — trenutno su demonstracione Unsplash fotografije.
4. Povezati kontakt formu sa Formspree, Netlify Forms ili sopstvenim API-jem. Trenutna forma priprema e-mail poruku preko `mailto:`.
5. Ako koristite sopstveni domen, ažurirati `astro.config.mjs` i GitHub Pages podešavanja.

## Tehnologije
Astro 5, HTML, CSS i minimalni vanilla JavaScript. Bez React/Vue runtime-a i bez nepotrebnih UI biblioteka.
