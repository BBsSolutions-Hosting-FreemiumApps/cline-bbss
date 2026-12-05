# cline-bbss

Verkooppagina en klikbare demo van **AI Lead Engine**: een offerte-widget (prijscalculator, foto-upload, OTP-verificatie) die op een bestaande website kan draaien, plus een ROI-rekenvoorbeeld en de pakketten.

Live: <https://bbssolutions-hosting-freemiumapps.github.io/cline-bbss/>

## Wat er in de repo staat

- `index.html`: de hele pagina in één bestand (HTML, CSS en JavaScript inline).
- Tailwind wordt via de Play CDN (`cdn.tailwindcss.com`) in de browser gegenereerd; het lettertype Inter komt van Google Fonts. Er is geen build-stap.

## Demo, geen werkend formulier

De widget is een simulatie. Er wordt niets verstuurd of opgeslagen:

- de prijsindicatie komt uit `CONFIG.services` in het script onderaan `index.html` (voorbeeldklant "KlimaTech Installaties B.V.");
- de OTP-code is vast `4829` en staat zichtbaar op de pagina;
- de foto-upload en "rapport verzonden" zijn alleen UI.

## Lokaal bekijken

Open `index.html` in een browser, of start een simpele server in de repo-map:

```sh
python3 -m http.server 8000
```

en ga naar <http://localhost:8000/>.

## Publiceren

GitHub Pages publiceert de `main`-branch (map `/`) automatisch. Wijzigingen op `main` staan na een paar minuten live. GitHub Pages ondersteunt geen eigen HTTP-headers (zoals CSP).
