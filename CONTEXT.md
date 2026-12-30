# CONTEXT.md — CV (peterhang.se)

**Peter Hangs personliga CV/portfoljosajt** — en sida-resume med drag & drop-
sortering, en projekts-showcase och ett kontaktformulär. Live: **www.peterhang.se**
via GitHub Pages (CNAME).

## Teknik (verifierat)

- **Ren vanilla HTML + CSS + JS.** Inget ramverk, ingen package.json, ingen
  build, ingen runtime. Statisk hosting räcker.
- Delade resurser: `styles.css` + `script.js`. Projektsidan `projects/index.html`
  är en enda fil med inline-stil + inline-JS (projekt-korten renderas ur
  en hårdkodad `const projects = [...]`).

## Struktur

```
index.html            — CV-sidan (header, Om mig, Erfarenhet, artiklar, kompetenser,
                        egenutvecklat, kontakt)
styles.css, script.js  — delad styling + drag&drop/kontakt-/parallax-logik
mitt-namn.jpg         — porträtt
projects/index.html   — "Mina projekt": 8 kort i två grupper (hårdkodat JS-array)
projects/assets/thumbnails/ — skärmbilder i 16:9, helst 1280 × 720
rattstavare.html, kommunprotokoll.html, postlistebot.html, thanks.html — undersidor
CNAME                 — www.peterhang.se
```

## Funktioner & data

- Sektioner: Om mig, Erfarenhet (Sjöbo kommun / BLT / Gota Media / SVT Morgonstudion),
  Publicerade artiklar (externa länkar), Kompetenser, Egenutvecklat med
  knappar till "Mina verktyg och appar" och "Mina spel".
- Egenutvecklat har överst en stor ruta med bild som länkar direkt till spelet
  Vilket parti? (`.program-featured` i `styles.css`).
- `projects/index.html` har två grupper med var sin adress: `projects/#verktyg`
  (förvald) och `projects/#spel`. Kortets fält `group` styr var det hamnar och
  ordningen i arrayen styr ordningen på sidan. Grupperna definieras i `groups`.
  - Verktyg och appar: Tidningssimulator, Kommungranskaren [Intern], Kommunkoll
    [Intern], Simaja.
  - Spel: Vilket parti?, Press or Perish, Cold Zero, Logopedia Rush [Prototyp].
- "Uppdaterad X sedan" hämtas klientside från `api.github.com/repos/{repo}`.
  Sajten har inga nycklar.
- Kontaktformulär → **FormSubmit** (`formsubmit.co/...`), redirect till
  `thanks.html`. Inga DB-uppgifter.

## Köra / deploya

- Lokalt: `python3 -m http.server 8000`.
- Deploy: push till `main` → GitHub Pages (reporot). `.fabrik`-rad:
  `git add -A && git commit -m 'uppdatering' && git push origin main`.

## Gotchas

- `postlistebot.html` är **död kod** — ingen sida länkar till den.
- Formulärets `_next` pekar på rå-domen `peterhangse.github.io/CV/thanks.html`,
  inte `www.peterhang.se` (fungerar, men inkonsekvent med CNAME).
- Unga grenar på remoten (`origin/copilot/*`) — bara local `main` är aktiv.