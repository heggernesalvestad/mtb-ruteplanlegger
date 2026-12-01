# MTB-ruteplanlegger Kristiansand (prototype)

Prototype laget for IS-930 (UiA), prosjektoppgaven. Frontend-only kartapp: én HTML-fil + én datafil, ingen backend.

- `index.html` – appen (Leaflet fra CDN, ruting-motor inline)
- `sykkelgraf.json` – vegnett/sti-graf med scorer (generert fra OpenStreetMap og Kartverket DTM 10 i en Colab-notebook)

Flyt- og teknisk score er en grov heuristikk, ikke validert mot ekte turer.

Kilder: Veinett © OpenStreetMap-bidragsytere (ODbL). Høydedata: Kartverket DTM 10. Bakgrunnskart: © Kartverket (åpne data).
Kun åpne data. Ingen personopplysninger.

Lokal kjøring: `python -m http.server 8000` og åpne http://localhost:8000 (fetch fungerer ikke fra file://).

## Funksjoner (v1.1)
- Start, stopp og via-punkter med buffer, flyt/teknisk, grus/asfalt, unngå lyskryss og trafikkerte kryss
- Oransje striper og vendepil der samme vei sykles tilbake
- GPX-eksport av ruten (uten høydedata)
- «Beregn lysforhold»: solhøyde for dato og tid, med skyfritt/delvis skyet/overskyet (enkel tommelfingerregel)
- Fargefokus: farge kun på ruten, ruten og tilstøtende strekninger, eller alle

## Lisens og kilder
- `sykkelgraf.json` er en avledet database basert på OpenStreetMap-data og er tilgjengelig under [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/). Kilde: © OpenStreetMap-bidragsytere, se https://www.openstreetmap.org/copyright. Scorene (flyt og teknisk) er egne beregninger og er en grov heuristikk.
- Høydedata: Kartverket DTM 10. Bakgrunnskart: © Kartverket (åpne data).
- Koden i `index.html` har foreløpig ingen egen lisens (prototype for IS-930 ved UiA).
