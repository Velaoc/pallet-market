<!-- foundation:identity -->
# Pallet Market

Guest-first Pokmon card storefront selling real singles from the CC0 rarebox-data catalog with server-side market prices imported at build time, so the demo serves everything from Postgres with no req

- Site: https://pallet-market.api.holode.xyz
- Support: support@pallet-market.api.holode.xyz
<!-- /foundation:identity -->

## What this is

Guest-first Pokémon card storefront selling real singles from the CC0 rarebox-data catalog with server-side market prices imported at build time, so the demo serves everything from Postgres with no request-time fetching.

## Who it is for

- Shopper (guest: browse, search, cart, checkout with email only, signed receipt link)
- Staff (signed-in staff role: adjust card stock)

## Main features

- **Browse by set** — Shoppers browse imported sets and see each set's cards with market price and stock state
- **Search cards** — Shoppers search card names across the catalog
- **Guest checkout** — Add cards to cart, checkout with email only, pay through the app's local test simulator, receive a signed expiring receipt link
- **Staff stock admin** — Staff adjust stock per card and see low/out-of-stock views

## Core entities

- PokemonSet
- Card
- CartItem
- Order
- OrderItem
- User

## Included foundation modules

- storefront

## Run locally

```bash
bundle install
bin/rails db:prepare
bin/dev
```

Requires Ruby, PostgreSQL, and the usual Rails toolchain. See `bin/setup` if present.

## Demo

Import 4 sets from rarebox-data at build time: sv3pt5 (151), sv8 (Surging Sparks), me1 (Mega Evolution), base1 (Base Set), with real latest.json market prices; seed a few chase cards with zero stock to demonstrate out-of-stock states; staff demo account seeded.

## Deploy notes

Production `config.hosts` is derived from `domain` in `config/foundation.yml`. Keep that value aligned with the real host or every request will 403.
