# MyHome3D

Een interactieve 3D-verkenning van de woning, gestart vanuit de aangeleverde plattegronden.

## Lokaal bekijken

Open `index.html` via een lokale webserver (ES modules en import maps werken niet betrouwbaar via `file://`). Bijvoorbeeld:

```bash
python -m http.server 8000
```

Open daarna http://localhost:8000.

## GitHub Pages

1. Ga naar **Settings → Pages**.
2. Kies **Deploy from a branch**.
3. Selecteer branch `main` en folder `/ (root)`.
4. Sla op. De site verschijnt op https://lepel1704.github.io/MyHome3d/.

## Status

Concept 0.1: beide verdiepingen als ruwe 3D-volumes met orbit-, zoom- en pan-bediening. De geometrie is een benadering van de plattegronden en is nog niet bouwkundig ingemeten.

## Volgende verbeteringen

- Wandsegmenten en deuropeningen nauwkeuriger uitwerken.
- Exacte hoogtes, kozijnen en trapgeometrie toevoegen.
- Meubels en afwerkingen als losse objecten toevoegen op basis van foto's.
