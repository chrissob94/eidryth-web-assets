# Eidryth Web Assets

Web-optimised artwork and public catalog data for the Eidryth website by Toadstool Studios.

## CDN

Base URL:

`https://cdn.jsdelivr.net/gh/chrissob94/eidryth-web-assets@main`

URL pattern:

`https://cdn.jsdelivr.net/gh/chrissob94/eidryth-web-assets@main/<relative-path>`

For example, `cards/radiant-warden.webp` resolves to
https://cdn.jsdelivr.net/gh/chrissob94/eidryth-web-assets@main/cards/radiant-warden.webp

| Content | Path |
| --- | --- |
| 154 card illustrations (512×720 WebP) | `cards/<slug>.webp` |
| 6 faction portraits (512×1024 WebP) | `factions/<faction-slug>.webp` |
| Official transparent logo (1024×1024) | `branding/eidryth_logo_transparent.webp` and `branding/eidryth_logo_transparent.png` |
| Card, faction, and lore data | `data/eidryth_cards_foundations.json`, `data/eidryth_codex_factions.json`, `data/eidryth_codex_lore.json` |

## Using the data

- Each card in `data/eidryth_cards_foundations.json` has an `artUrl` (full CDN URL) and an `artPath` (relative path). Both are empty strings for the test-only cards Loop Wisp and Paradox Scribe; render the faction-coloured Art Pending placeholder for those.
- Each faction in `data/eidryth_codex_factions.json` has `portraitUrl` and `portraitPath`.
- Card illustrations are the artwork only. Render the gameplay card frame, title, Essence cost, stats, and rules text from the card data around the illustration.
- jsDelivr caches `@main` files. After replacing files, purge the affected URLs or use a versioned reference if the previous version is still served.
