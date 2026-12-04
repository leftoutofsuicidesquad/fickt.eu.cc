# fickt.eu.cc

Eine kompromisslos minimalistische Website unter einer phonetisch fragwürdigen Subdomain der Kokosinseln (`.cc`).

Inspiriert von [thebestmotherfucking.website](https://thebestmotherfucking.website) und [motherfuckingwebsite.com](https://motherfuckingwebsite.com).

## Was ist das hier?

Ein digitaler Mittelfinger an das moderne Web:
- **0 KB JavaScript**
- **0 Tracker, 0 Cookies, 0 Analytics**
- **~1,8 KB Gesamtgröße** (lädt schneller als ein durchschnittlicher Cookie-Banner)
- **Automatischer Dark Mode** über `@media (prefers-color-scheme: dark)`
- **Responsive** ohne 400-KB-CSS-Framework

## Tech-Stack

- `index.html` (pures HTML + inline CSS)
- Gehostet über **GitHub Pages**
- DNS via **Cloudflare**

## Lokal ansehen

Kein `npm install`, kein Webpack, kein Docker-Compose nötig:

```bash
xdg-open index.html
