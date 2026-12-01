# Golden City 金城 — website

Website for Golden City, Chinese & English hot meals to take away, Unit 4, The Shops, Teagues Crescent, Trench, Telford TF2 6RX.

Live at <https://goldencitycuisine.com>.

## What's here

```
publish/          ← the whole website: upload this folder's contents
  index.html      ← every page (home, menu, find us, FAQ, privacy) in one file
  404.html
  _headers        ← Cloudflare security and caching headers
  fonts/          ← self-hosted fonts (OFL licence), so no requests to Google
  favicon / icons / og images, robots.txt, sitemap.xml, site.webmanifest
```

It's a plain static site: no build step, no server, no database, no cookies or analytics.

## Editing content

Everything lives in `publish/index.html`. Near the bottom, in the `<script>` block, are plain data blocks you can edit without touching the layout:

| Block | What it controls |
|---|---|
| `TRADER` | Legal owner details for the footer and Privacy page. **Must be filled in.** |
| `REVIEWS` | The quotes on the home page. Genuine Google reviews only, copied word for word. |
| `HOURS` | Opening hours (24-hour UK time). Drives the hours table and the "Open now / Closed" message. |
| `CLOSURES` | Holiday closures, e.g. `{ from: "2026-12-25", to: "2026-12-26", label: "Christmas" }`. Shown on the site 3 weeks ahead. |
| `ALLERGENS`, `FAQ` | Allergy panel and FAQ answers |
| `MENU`, `SETS` | Menu items, prices and set dinners (from the paper menu) |

## Putting changes live

The site is hosted on Cloudflare as a Worker serving static files. Upload the **contents** of `publish/`, not the folder itself, as a new deployment. Cloudflare keeps previous deployments, so you can roll back from the dashboard. Pushing to this repository does not change the live site by itself.

## History

Before December 2026 this repository held an earlier React/Stripe draft. That code is still in the git history.
