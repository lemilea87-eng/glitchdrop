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
├── 404.html                    # Branded 404 page (served with HTTP 404 via not_found_handling)
├── styles.css                  # Full stylesheet (light + dark via prefers-color-scheme)
├── about.html                  # About GlitchDrop
├── contact.html                # Contact (contact@lemilealab.cloud)
├── privacy.html                # Privacy Policy (includes AdSense/cookie sections)
├── disclosure.html             # FTC affiliate disclosure (Amazon Associates etc.)
├── deals/
│   ├── amazon-fire-tv-stick-4k-2026.html
│   ├── baseus-67w-power-bank-10000mah.html
│   ├── baseus-w1-4k-window-camera.html
│   ├── beats-solo-4-very-uk.html
│   ├── blink-outdoor-4-floodlight-camera-ca.html
│   ├── dyson-supersonic-r-curly-coily-au.html
│   ├── google-nest-wifi-pro-6e-best-buy.html
│   ├── lg-instaview-gsxe81pybe-uk-price-error.html
│   ├── samsung-85-qn70h-neo-qled-tv-au.html
│   ├── samsung-odyssey-g8-27-5k-dual-mode.html
│   ├── samsung-odyssey-oled-g95sd-49-au.html
│   ├── shark-powerdetect-robot-vacuum-av2810zeukwh-uk.html
│   ├── sunlu-ams-heater-10kg-pla-bundle-uk.html
│   ├── talix-zeta-240w-power-bank.html
│   └── viewsonic-xg2536-25-280hz-ca.html
├── guides/
│   ├── best-time-to-buy-robot-vacuums-espresso-machines.html
│   ├── coupon-stacking-cashback-portal-tracking-guide.html
│   ├── cross-border-tech-import-duties-shipping-guide.html
│   ├── dual-mode-4k-5k-gaming-monitors-guide.html
│   ├── extended-warranties-credit-card-purchase-protection-guide.html
│   ├── fake-90-off-third-party-seller-scams.html
│   ├── fake-was-prices-dynamic-pricing-tech-deals-guide.html
│   ├── how-to-spot-real-amazon-price-errors.html
│   ├── mini-pc-buying-guide-worth-jumping-on.html
│   ├── price-match-retroactive-adjustment-policies-guide.html
│   ├── price-tracking-tools-compared.html
│   ├── refurbished-vs-open-box-vs-new-tech.html
│   ├── return-policies-restocking-fees-tech-deals-guide.html
│   ├── tech-voltage-plugs-warranty-importing-guide.html
│   └── why-retailers-cancel-price-mistakes.html
├── images/
│   ├── amazon-fire-tv-stick-4k-2026.jpg  # Amazon Fire TV Stick 4K (2026, newest model) (Amazon product image)
│   ├── baseus-67w-power-bank.jpg         # Baseus EnerFill FC41 67W 10,000mAh power bank (Amazon product image)
│   ├── baseus-w1-4k-window-camera.jpg    # Baseus W1 4K Window Camera, PrimeSentinel W1 (Amazon product image)
│   ├── beats-solo-4.jpg                 # Beats Solo 4, Slate Blue (Very product image)
│   ├── blink-outdoor-4-floodlight-ca.jpg  # Blink Outdoor 4 Floodlight Camera + Sync Module Core (Amazon.ca product image)
│   ├── dyson-supersonic-r-au.jpg        # Dyson Supersonic r Curly+Coily, Ceramic Pink/Rose Gold (Dyson AU product image)
│   ├── google-nest-wifi-pro-linen.jpg   # Google Nest Wifi Pro 6E, Linen (Best Buy product image)
│   ├── lg-gsxe81pybe.webp              # LG fridge (transparent, John Lewis product image)
│   ├── samsung-85-qn70h.jpg             # Samsung 85" QN70H Neo QLED 2026 (JB Hi-Fi product image)
│   ├── samsung-odyssey-g8-5k.jpg        # Samsung Odyssey G8 (9to5Toys / Samsung)
│   ├── samsung-odyssey-oled-g95sd-49-au.jpg  # Samsung 49" Odyssey OLED G95SD (Samsung AU product image)
│   ├── shark-powerdetect-robot-vacuum-av2810zeukwh-uk.jpg  # Shark PowerDetect Robot Vacuum & Mop AV2810ZEUKWH (Amazon.co.uk product image)
│   ├── sunlu-ams-heater-10kg-pla-bundle-uk.jpg  # SUNLU AMS Heater for Bambu Lab AMS Gen 1 (Amazon.co.uk product image)
│   ├── talix-zeta-240w-power-bank.jpg   # TALIX Zeta 240W power bank (Amazon product image)
│   └── viewsonic-xg2536-25-280hz-ca.jpg  # ViewSonic XG2536 25" 280Hz IPS gaming monitor (Amazon.ca product image)
├── robots.txt
├── sitemap.xml
├── feed.xml                    # RSS 2.0 feed (deals + guides)
├── wrangler.jsonc              # Cloudflare Workers Static Assets config (serves 404.html on unmatched paths)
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
  "assets": { "directory": ".", "not_found_handling": "404-page" }
}
```

Deploy with `npx wrangler deploy` (Cloudflare dashboard *Workers & Pages → Create* can also connect the repo directly).

## Home page features

- **Card / List view toggle** — persisted in `localStorage` (`glitchdrop-view`).
- **Sort** — Latest (default), Biggest Discount %, Biggest Savings (`data-savings-usd`), Price: Low to High (`data-price-usd`).
- **Category chips** — All, Price Errors, PC & Tech, Monitors, Appliances (matched against space-separated `data-category` tokens, also via `?filter=`).
- **Region filter** — All Regions, US, UK, EU, AU, CA (`data-region`).
- **Live search** — product, brand, retailer and keywords (`data-search` + card text).
- **Empty state** with a Reset filters button.

## Adding a new deal

1. Save the product photo to `images/` (local file, ~900–1200px wide; `.webp` or `.jpg`) and copy the image credit into the page caption.
2. Create `deals/<slug>.html` (copy an existing deal page for structure) and keep the `<!-- AFFILIATE_SCRIPT_SLOT ... -->` comment right before the footer.
3. Add a matching card to `index.html` with the standard `data-*` attributes: `data-category` (`price-errors`, `pc-tech`, `monitors`, `appliances` — space-separated if several), `data-region` (`uk`, `us`, `eu`, `au`, `ca`), `data-discount`, `data-savings`, `data-savings-usd`, `data-price`, `data-price-usd`, `data-date`, `data-search`.
4. Outbound retailer links carry `data-deal-link="true" rel="nofollow sponsored noopener noreferrer"` so an affiliate script pasted into the slot can rewrite them.
5. Add the URL to `sitemap.xml`.
6. Commit — Cloudflare redeploys automatically.

## Notes

- All prices/stock are verified on the date shown on each deal. Price errors can be cancelled by retailers.
- Affiliate links are disclosed on every page and in `disclosure.html`.
- Contact: `contact@lemilealab.cloud`
