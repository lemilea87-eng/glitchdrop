# GlitchDrop

**GlitchDrop — Global price errors, deep drops & tech deals radar**

Live site: <https://deals.lemilealab.cloud>

GlitchDrop is a lightweight, static, editorial-style deal blog in English. It tracks public deal feeds (CamelCamelCamel, Slickdeals, 9to5Toys, HotUKDeals, mydealz, OzBargain) and publishes verified price errors and unusually deep tech/appliance drops.

## Stack

- Pure static HTML / CSS / a tiny bit of vanilla JavaScript — **no build step, no framework, no dependencies**.
- Designed to deploy as-is on **Cloudflare Pages** or **Cloudflare Workers Static Assets**.

## Project structure

```
.
├── index.html                  # Home — hero, category filter, deal cards
├── styles.css                  # Full stylesheet (light + dark via prefers-color-scheme)
├── about.html                  # About GlitchDrop
├── contact.html                # Contact (lemilea.87@gmail.com)
├── privacy.html                # Privacy Policy (includes AdSense/cookie sections)
├── disclosure.html             # FTC affiliate disclosure (Amazon Associates etc.)
├── deals/
│   ├── lg-instaview-gsxe81pybe-uk-price-error.html
│   └── samsung-odyssey-g8-27-5k-dual-mode.html
├── robots.txt
├── sitemap.xml
├── wrangler.jsonc              # Cloudflare Workers Static Assets config
└── README.md
```

## Cloudflare deployment

### Option A — Cloudflare Pages (Git integration)

In the Cloudflare dashboard: **Workers & Pages → Create → Pages → Connect to Git**, choose `lemilea87-eng/glitchdrop`, then use:

| Setting | Value |
| --- | --- |
| Framework preset | None |
| Build command | *(leave empty)* |
| Build output directory | `.` (repository root) |
| Production branch | `main` |

Then add the custom domain **`deals.lemilealab.cloud`** under the project's *Custom domains* tab.

### Option B — Cloudflare Workers Static Assets

The repository ships `wrangler.jsonc`:

```jsonc
{
  "name": "glitchdrop",
  "compatibility_date": "2026-12-01",
  "assets": { "directory": "." }
}
```

Deploy with `npx wrangler deploy` (Cloudflare dashboard *Workers & Pages → Create* can also connect the repo directly).

## Adding a new deal

1. Create `deals/<slug>.html` (copy an existing deal page for structure).
2. Add a matching card to `index.html` with a `data-categories` value (`price-errors`, `tech`, `appliances`).
3. Add the URL to `sitemap.xml`.
4. Commit — Cloudflare redeploys automatically.

## Notes

- All prices/stock are verified on the date shown on each deal. Price errors can be cancelled by retailers.
- Affiliate links are disclosed on every page and in `disclosure.html`.
- Contact: `lemilea.87@gmail.com`
