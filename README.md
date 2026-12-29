# pokemon-binder

A single-file, browser-based planner for Pokémon TCG binders. Search cards, drop them into binder pages, mark each one as owned or wanted, and export your binder as JSON.

Fan project. Pokémon and its trademarks belong to Nintendo, Game Freak, Creatures and The Pokémon Company. This project is not affiliated with or endorsed by them.

## What is in the repo

- `index.html`: the binder planner, in Spanish, with two tabs: Binder and Komiya (a checklist of 261 cards illustrated by Tomokazu Komiya). No build step, no dependencies.
- `komiya/index.html`: Komiya Hunt List, in English. 250 cards, one per artwork, with Japanese and Korean numbers where checked. Its marks are separate from the binder's.
- `manifest.webmanifest`, `icon.png`, `sw.js`: let you install the page on a phone and open it offline.
- `card-picker.html`: a small picker that shows a curated card list grouped by Pokémon and exports a binder file the planner can import. It ships with a 12-card example list. Replace the `CARDS` array to use your own.

## Data sources

The planner loads card data and images at runtime from public APIs. The Komiya lists and their small thumbnails are bundled.

- [TCGdex](https://tcgdex.dev) (`api.tcgdex.net`, `assets.tcgdex.net`): default source.
- [Pokémon TCG API](https://pokemontcg.io) (`api.pokemontcg.io`, `images.pokemontcg.io`): used when TCGdex finds nothing.
- Prices and links come from the card data (Cardmarket, TCGplayer). Search links point to Cardmarket and TCGplayer.

Check each provider's terms of use and give attribution if you publish a site built on this. Card images are the property of their respective owners. Be polite with request rates.

## Run

Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000

Then visit http://localhost:8000. Your binder is stored in the browser's localStorage. Use the ⋯ menu, "Guardar una copia", to save a JSON backup.

## Limitations

- Needs internet access to search cards and load full images.
- Data stays in one browser unless you export it.
- Third-party APIs can change or rate-limit without notice.

## License

MIT for the code. See `LICENSE`. This does not cover Pokémon names, card art or data.
