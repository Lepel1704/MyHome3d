# MyHome3D

Een interactieve 3D-verkenning van de woning op basis van de aangeleverde plattegronden.

## Lokaal bekijken

Open `index.html` via een lokale webserver (ES modules en import maps werken niet betrouwbaar via `file://`):

```bash
python -m http.server 8000
```

Open daarna http://localhost:8000.

## GitHub Pages publiceren

1. Zet de repository op **Public** als je GitHub Free gebruikt en de site publiek wilt publiceren.
2. Ga naar **Settings → Pages**.
3. Kies bij **Build and deployment → Source** voor **GitHub Actions**.
4. De workflow in `.github/workflows/deploy.yml` publiceert automatisch bij iedere push naar `main`.
5. De site komt op https://lepel1704.github.io/MyHome3d/.

GitHub Pages-sites zijn publiek toegankelijk. Publiceer hier dus geen foto's of informatie die je niet openbaar wilt delen.

## Bediening

- Sleep om het model te draaien.
- Scroll of pinch om in en uit te zoomen.
- Versleep met de rechtermuisknop om te pannen.
- Gebruik de knoppen om tussen de begane grond, eerste verdieping en beide verdiepingen te wisselen.

## Status

Concept 0.1: eerste interactieve 3D-volumes op basis van de twee plattegronden. De geometrie is indicatief en nog niet bouwkundig ingemeten. De maatvoering, wandposities, deuropeningen en trapdetails moeten we samen verder valideren.

## Volgende stappen

- Plattegronden nauwkeuriger reconstrueren, inclusief wanddiktes en deuropeningen.
- Verdiepingshoogtes, kozijnen, ramen en trappen controleren.
- Daarna meubels en afwerkingen als losse 3D-objecten toevoegen op basis van foto's.
