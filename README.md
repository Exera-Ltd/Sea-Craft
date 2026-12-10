# Sea Craft — e-commerce homepage preview

A static preview of a shop front for a Mauritian artisan craft studio:
shells, model ships, resin and island wood.

## Viewing it

**The preview is not published.** It was live on GitHub Pages at
`https://exera-ltd.github.io/Sea-Craft/` and has been taken down, so that URL no
longer serves. Any copy of the link that is still circulating is dead.

To put it back up: Settings → Pages, then either run
`.github/workflows/pages.yml` by hand from the Actions tab or uncomment its
`push` trigger. The workflow still assembles the whole site; only its automatic
trigger is switched off.

Or open `index.html` straight off disk. No server, no build step, no network
calls — the one thing that needs a server is `compare.html`, which measures the
previews inside it and falls back to a fixed height over `file://`.

Three palettes ship on the same layout:

- `?theme=client` — blue & grey, as briefed
- `?theme=balanced` — blue, grey & sand (recommended)
- `?theme=lagoon` — lagoon & driftwood, from the reference photo

Add `&ui=0` to hide the switcher for clean screenshots.

Both pages carry `noindex, nofollow`: this is unreleased client work and should
not turn up in a search for the client's name.

## What's in here

```
index.html              the homepage
compare.html            all three palettes side by side
assets/css/style.css    all styling; palettes are at the top
assets/css/fonts.css    self-hosted Fraunces + Jost
assets/js/preview.js    sticky header + palette switcher (preview only)
assets/img/             product photography, turtle watermark, logo
previews/               rendered screenshots (not deployed)
.github/workflows/      GitHub Pages deploy
WORDPRESS-NOTES.md      how this maps onto a WordPress + WooCommerce build
```

## Status

This is a design preview, not a shop. The product photographs are the client's
own, but nothing is wired up: the cart, the prices, the stock counts, the
review quotes and the product descriptions are all placeholder.

Two images carried the old "Sea Power" branding (the storefront neon and one
product shot) and have been cropped to remove it, since the business is being
rebranded as Sea Craft Ltd. See WORDPRESS-NOTES.md section 5.
