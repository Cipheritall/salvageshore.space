# Salvage Shore, the public site

The home page at <https://salvageshore.space>. Every play button goes to the game at <https://app.salvageshore.space>, which lives in its own repository.

`site/` is plain HTML and CSS: no build step, no scripts, no cookies, nothing loaded from other sites. Any static host can serve it.

- `site/index.html`: the home page
- `site/news/index.html`: What's new. Copy an `<article>` to add an update, newest first
- `site/trailer.mp4`: the 27-second trailer, filmed in the game's engine with the game's own music
- `site/img/logo.svg`, `logo-light.svg` (dark backgrounds), `mark.svg` (no name), `icon.svg` (app icon)

## Look at it locally

```sh
npx serve site
```

## Publish on Vercel

1. Import this repository as a new project. `vercel.json` holds the settings.
2. Under **Settings > Domains**, add `salvageshore.space`, and `www.salvageshore.space` redirecting to it. Vercel shows the DNS records.
3. Add those records in Cloudflare with the proxy off (grey cloud). Leave the `app` record alone: it belongs to the game's tunnel.
4. Add the site in Google Search Console and submit `https://salvageshore.space/sitemap.xml`.

## When the game changes

The page states facts about the game. Check these after an update: day length (6 minutes), first raid (21:00, about 4 minutes in), crew size (8), players per island (24), recipe costs, no guns, five languages, login needed online but not for solo, and the names Friendly Bay and Raider Coast.

After a real change to a page, update its `lastmod` in `site/sitemap.xml`.

## Pictures

All pictures are rendered with the game's own engine. The six maps are the real islands for those words and sizes.

The font is Saira, under the SIL Open Font License (`site/fonts/Saira-OFL.txt`).

## Terms, privacy and legal notice

`site/terms/`, `site/privacy/` and `site/legal/` must match what the game really does. Update them, and their date, when the game stores something new, adds a service, moves to another host or starts selling anything. `contact@salvageshore.space` must reach a person.

Browsers keep pictures for a week. When you replace one, raise the `?v=` number after the picture names in the pages, so everyone gets the new one.
