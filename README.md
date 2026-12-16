# bergenfest-redesign

Konsept for ny bergenfest.no — én statisk side (HTML/CSS/JS) med GSAP, ScrollTrigger og Lenis fra CDN. Ingen build-steg: Vercel serverer `index.html` direkte.

## Struktur
- `index.html` — hele siden
- `assets/img/` — logo, illustrasjon, festningsfoto og partnerlogoer fra bergenfest.no
- `assets/img/artister/` — legg inn offisielle pressebilder her (se under)

## Artistbilder
Kortene viser bildet automatisk hvis filen finnes, ellers brukes mønsteret:

| Artist | Fil |
|---|---|
| Alex Warren | `alex-warren.jpg` |
| Sondre Lerche | `sondre-lerche.jpg` |
| Åge og Svarttrosten | `aage-og-svarttrosten.jpg` |
| Viagra Boys | `viagra-boys.jpg` |
| Arif | `arif.jpg` |
| Delara | `delara.jpg` |
| Noga Erez | `noga-erez.jpg` |
| Geordie Kieffer | `geordie-kieffer.jpg` |
| 9 Grader Nord | `9-grader-nord.jpg` |

Kvadratiske bilder, ca. 900×900 px. Samme bilde brukes automatisk i artistkort, nyheter, Instagram-innlegg, plakater og dagspanel.

Hero: `sondre-lerche-hero.png` — utklipt headliner med gjennomsiktig bakgrunn (som på dagens forside), ca. 1200 px høy.

## Lokalt
`npx serve .` og åpne http://localhost:3000
