# Moon Mama Holland app

Installeerbare webapp (PWA) voor moonmamaholland.com. Geen build-stap, geen dependencies.

- **Data**: live uit de publieke Shopify-feeds (`/products.json`, `/collections/<handle>/products.json`).
  Laatste catalogus wordt 15 minuten gecached en dient als offline-terugval.
- **Mandje**: lokaal op het toestel. **Afrekenen** opent de Shopify-winkelmandlink
  `moonmamaholland.com/cart/<variant>:<aantal>,…`, dus betaling, voorraad en verzending lopen via de bestaande shop.
- **Aanpassen**: constanten bovenaan het `<script>` in `index.html` (`BASE`, gratis-verzendgrens, categorieën, bestsellers).
- **Draaien**: `python3 -m http.server` in deze map, open `http://localhost:8000`.
  Hosten kan op elke statische host met HTTPS (GitHub Pages, Netlify, Shopify-bestanden is niet geschikt voor een SW).
