# MTB-ruteplanlegger Kristiansand (prototype)

Prototype laget for IS-930 (UiA), prosjektoppgaven. Frontend-only kartapp: én HTML-fil + én datafil, ingen backend.

- `index.html` – appen (Leaflet fra CDN, ruting-motor inline)
- `sykkelgraf.json` – vegnett/sti-graf med scorer (generert fra OpenStreetMap og Kartverket DTM 10 i en Colab-notebook)

Flyt- og teknisk score er en grov heuristikk, ikke validert mot ekte turer.

Kilder: Veinett © OpenStreetMap-bidragsytere (ODbL). Høydedata: Kartverket DTM 10. Bakgrunnskart: © Kartverket (åpne data).
Kun åpne data. Ingen personopplysninger.

Lokal kjøring: `python -m http.server 8000` og åpne http://localhost:8000 (fetch fungerer ikke fra file://).
