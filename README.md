# TMIT önlab Typst sablon

Rövid, egyszerű Typst sablon BME TMIT önálló labor / project labor beszámolóhoz.

## Mi van benne?
- `typst/template.typ` – a fő dokumentum
- `typst/macros.typ` – segédmakrók a címlaphoz
- `typst/refs.bib` – irodalomjegyzék
- `typst/figs/` – ábrák helye

## Használat
1. Töltsd ki a saját adataidat a `template.typ` elején.
2. Írd át a címet, feladatleírást és a fejezeteket.
3. Tedd a képeket a `typst/figs/` mappába.
4. Fordítsd PDF-be:
   - `typst compile typst/template.typ`

## Megjegyzés
Ez a sablon a gyors Typst-alapú szerkesztést segíti. Beadás előtt mindig ellenőrizd az aktuális hivatalos követelményeket a TMIT oldalán:
https://inflab.tmit.bme.hu/26t/lezar.shtml
