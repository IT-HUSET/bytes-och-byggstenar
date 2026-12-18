---
on:
  workflow_dispatch:
  schedule: weekly on monday

permissions:
  contents: read
  issues: read

engine:
  id: claude
  model: haiku

tools:
  github:
    toolsets: [repos, issues]

network: defaults

safe-outputs:
  create-issue:
    max: 1
    title-prefix: "[länkkontroll] "
    labels: [automation]
---

# Länkkontroll av sajten

Repot innehåller den byggda sajten för podden Bytes och Byggstenar
(HTML-filer i roten och bilder under `avsnitt/`). Kontrollera att sajten
inte har trasiga interna referenser.

## Instruktioner

1. Gå igenom alla `.html`-filer i repot.
2. Hitta alla lokala referenser: `src`, `href`, `srcset` och `url(...)` i CSS
   som pekar på filer i repot (hoppa över externa `http(s)://`-länkar,
   `mailto:` och rena ankare `#...`).
3. Kontrollera att varje refererad fil finns, med exakt rätt skiftläge i
   sökvägen (GitHub Pages skiljer på stora och små bokstäver).
4. Notera även bildfiler under `avsnitt/` som inte används av någon HTML-fil.

## Resultat

- Om du hittar trasiga referenser: skapa **en** issue på svenska med en tabell
  över HTML-fil, referens och problem, följt av en lista över oanvända filer.
- Om allt är i ordning: skapa ingen issue, utan avsluta med noop och en kort
  sammanfattning.
- Kolla först om det redan finns en öppen issue med prefixet `[länkkontroll]`;
  skapa i så fall ingen ny.
