# Le Col Roulé — static website

Showcase website of a holiday rental in Valloire: https://www.lecolroule.fr/, in French (the
reference), English, Dutch, German and Italian.
Generated with [Hugo](https://gohugo.io) on the "Dimension" theme by HTML5 UP (jQuery), hosted on
bunny.net (Storage Zone + Pull Zone) and Bunny DNS; the domains are registered at Infomaniak.

## Layout

- `hugo.toml`: site configuration, languages and their settings (flag, Brevo form, keywords).
- `content/`: **the texts**, one Markdown file per page and per language (see "Editing content").
- `i18n/<lang>.yaml`: interface strings (language menu, close button, map button, ...).
- `layouts/`: HTML templates shared by all languages (`baseof.html`, `page.html`, `section.html`
  for the blog, `_partials/`), Markdown render hooks (`_markup/`) and shortcodes (`_shortcodes/`).
- `static/`: files copied as is: `assets/` (theme CSS/JS/webfonts, `assets/css/site.css` for our
  additions), `webfonts/`, `images/favicon/`, `favicon.ico`, `bimi.svg` (fixed URLs).
- `dist/`: build output (`hugo`), not committed.
- `3d-sources/`: working files of the 3D model (photos of the flat, first prototype), not committed.
- `scripts/deploy.py`: deployment to bunny.net (see below).
- `scripts/smoke_test.py`: checks of a deployed environment (see below).
- `scripts/newsletter.py`: sends a blog post as the newsletter (see "Newsletter").
- `scripts/fonts.py`: Font Awesome reduced to the icons used (see "Performance and icons").
- `infra/`: bunny.net and DNS configuration as code (OpenTofu, see below).

- `docs/`: long guides, kept out of this README: `3d-visit.md` (the 3D model and its visit),
  `dns-migration.md` (moving a domain to Bunny DNS).
- `AGENTS.md`: instructions for coding agents (`CLAUDE.md` only imports it); `TODO.md`: what is left to do.

Local preview: `hugo server --renderToMemory --bind 0.0.0.0 --port 1313` (keeps `dist/` untouched; same
as the `hugo` entry of `.claude/launch.json`), then http://localhost:1313/fr/. From a phone on the same
network, add `--baseURL http://<LAN address of the Mac>:1313` (`ipconfig getifaddr en0`).

## Editing content

Each page is `content/<page>.<lang>.md` (`apartment`, `shops`, `getting-there`, `ski`, `summer`,
`booking`; `_index` is the home page). Its URL is `/<lang>/<slug>/`, the slug being set in the
front matter (the block between `---` lines), together with the title and the menu position.
Languages: `fr` (reference: other languages follow its content), `en`, `nl` (neutral Dutch, also
for Flanders), `de` (Swiss spelling, "ss" and no "ß", fine for Germany and Austria too), `it`.
External links point to the page in the visitor's language when the site has one, else to its
English version (valloire.net has no German version). The newsletter sign-up form is our own
(`layouts/_partials/newsletter.html`, texts `newsletter*` in `i18n/`, `main.js` "Newsletter
form"): it is posted to the Brevo form of the language (`brevoForm` in `hugo.toml`), which adds
the address to its list and checks the Cloudflare Turnstile captcha (`captchaKey`: our widget in
the Cloudflare dashboard, its secret key set in Brevo; allowed hostnames `lecolroule.fr` and
Brevo's `sibforms.com`, so the captcha fails on `localhost`). FR goes to the French list, the other languages to the English one.

**Translation notes.** A translation may deliberately differ from a literal one (a button label
shortened to fit on phones, a link to a site's own language version, ...). Such choices are
listed in the front matter of the translated page, under `translationNotes`, and must be kept
when the page is translated again from French. Add a note whenever you fine-tune a translation.

**Inclusive language.** Every language addresses visitors and describes people without generic
masculines (moniteurs, Skilehrer, ciclisti...): neutral wording first (« vous y êtes », « pour qui
en veut toujours plus », Skilehrpersonen, Einheimische, « chi ama la disciplina »), both forms when
needed (moniteurs et monitrices, maestre e maestri), no point médian or brackets (« inscrit·e »,
« certain(e)s »): harder to read and badly read by screen readers. Icon titles name the activity,
not the person (randonnée, Wandern, corsa). Keep it when writing or translating a page.
Exception: the Airbnb reviews (`data/reviews.yaml`) are the guests' own words: their translations
stay faithful to the original, its grammatical genders included.

Adding a language = adding it in `hugo.toml` (with a flag in `assets/images/`) and `i18n/`,
translating the files, and adding its pages to `PAGES` in `scripts/smoke_test.py`.

Text is Markdown: `**bold**`, `*italic*`, `- list item`, `### Heading`, `[link](https://...)`.
On top of it:

| Need | Write |
|---|---|
| Link to another page of the site (current language) | `[winter](/ski)` |
| External link (opens in a new tab) | `[Valloire](https://www.valloire.net/)` |
| Airbnb page of the current language (`airbnb` in `hugo.toml`) | `[Airbnb](airbnb:)`, `{{< button href="airbnb:" >}}Book{{< /button >}}` |
| Image with caption (caption = alt text by default) | `![Alt text](/images/x.jpg "Caption")`, `"-"` for no caption |
| Clickable photo, shown full screen in high definition | store it only as `assets/images/x_hd.jpg` (same name + `_hd`) and keep writing `/images/x.jpg` in the text: the page shows a 1200 px copy of it (sharp on phones and retina screens), the viewer the HD file (at most 2560 px), share image and `/cover.jpg` the 1200 px copy (`layouts/_partials/photo.html`). A photo stored as plain `x.jpg` is shown as is and is not clickable |
| Font Awesome icon ([list](https://fontawesome.com/v5/search?m=free)) | `{{< icon skiing >}}`, `{{< icon name="map" style="regular" >}}`, `style="brands"` |
| Row of buttons | `{{< buttons >}}` + `{{< button page="/booking" icon="calendar" primary=true >}}Book{{< /button >}}` + `{{< /buttons >}}` (`href="https://..."` for external links) |
| Route map (OpenStreetMap) | `{{< map route="getting-there" height="350" >}}` (route = `assets/maps/<route>.json`, see below) |
| Social network icons | `{{< social >}}` |
| 3D model of the flat with its visit (apartment page) | `{{< visit3d >}}` (see [docs/3d-visit.md](docs/3d-visit.md)) |

**Images**: an image of a page or a blog post that has an `_hd` version is clickable: it opens
full screen (`main.js`, "Image viewer"), with arrows (also keyboard and swipe) to the other
images of the page that have one. Decided at build time (`img.html`): images without `_hd` are
plain images. Photos (JPEG, PNG) are served as WebP (quality 80, made by Hugo) to the browsers that
read it, the original file to the others: a `<picture>` with a WebP `<source>`, the HD version of the
viewer likewise (`data-webp`, `hd-webp-url.html`); share images stay JPEG. The default share image (`ogImage` in `hugo.toml`) is also published at the
fixed URL `/cover.jpg` (no fingerprint, 5-minute browser cache), for listings asking for an
image URL (OpenStreetMap...).

**Home page photos**: `homeGallery` in `hugo.toml` (the first one big, the next 4 in a 2x2
grid, all 3:2; on phones the first one only), in the header (`layouts/_partials/home-gallery.html`).
A click opens the viewer on every high-definition photo of the site, with the captions their pages
give them.

**Airbnb reviews** (home page, below the menu, `layouts/_partials/reviews.html`): the rating, the
number of reviews and the latest reviews, from `data/reviews.yaml`, copied by hand from Airbnb (no
public API), with the date of the copy (`updated`). The original texts, untranslated, are in the host
back office: https://www.airbnb.fr/performance/quality/overall/reviews?ds-start=-60&ds-end=0 (the
rating and the number of reviews on the listing page). Each review keeps its original `text` (as the back-office list shows it, long ones cut with
"…": enough, as the page shortens them),
its language (`lang`) and a translation into each other language of the site (`translations`); a
page shows the text of its language, shortened to about 170 characters, after the flag of the
original language, "translated" in the byline when it is a translation. Guests' first names only,
no photo. No `aggregateRating` in the structured data: Google ignores reviews a business publishes
about itself.

**Automatic update of the reviews** (`scripts/airbnb/`, on the owners' MacBook, never on a server):
a LaunchAgent runs `reviews.py --update` every day at 20:00 (or when the Mac wakes up). It reads the
rating and the number of reviews on the public listing page (plain HTTP, no login) and stops when
they match `data/reviews.yaml`. Otherwise it opens the back office in a headless Chromium with its
own profile (`~/Library/Application Support/lecolroule-reviews/`), where Airbnb keeps the session:
the script never logs in, and when the session has ended a macOS notification asks to run
`reviews.py --login` (log in by hand; Airbnb sends a code by SMS to a new device). New or changed
reviews get their language and translations from the Claude API (credentials: the Mac's
`ant auth login`, renewed by the SDK; no API key to rotate). It then writes the YAML in a clone of
its own, checks `hugo --panicOnWarning`, opens a pull request, merges it, waits for the test
deployment and deploys to prod. A notification says what happened; log:
`~/Library/Logs/lecolroule-reviews.log`. Setup, once: `brew install anthropics/tap/ant`,
`ant auth login`, `scripts/airbnb/install.sh` (Python environment with Playwright, PyYAML and
anthropic; clone; LaunchAgent `fr.lecolroule.reviews`), then
`"~/Library/Application Support/lecolroule-reviews/venv/bin/python" scripts/airbnb/reviews.py --login`.
Test without publishing: `... reviews.py --update --dry-run --force`. The Airbnb terms do not allow
automated access: run from the owners' own Mac and account, once a day at most, the back office only
when the public listing changed.

**Route maps**: `assets/maps/<route>.json` is a GeoJSON `Feature` (a `LineString`; properties
`mode` = `car` or `foot`, `from`, `to`, `distance` in metres), computed once with the OSRM servers
of openstreetmap.de and simplified: `getting-there` (Saint-Michel → the flat by car), `walk-trail`
(flat → village centre and ESF on foot, by the footpath: summer and shops pages) and `walk-road`
(the same walk by the road, its switchbacks: winter page; computed with the car profile). E.g.
`https://routing.openstreetmap.de/routed-foot/route/v1/driving/<lon>,<lat>;<lon>,<lat>?overview=full&geometries=geojson`
(`routed-car` for the road). Option `gpx="village"` adds a "Download the track" (GPX) link under the
map (`assets/maps/village.gpx`, our own track). `main.js` loads Leaflet (`assets/vendor/`) and
draws a map when it comes into view. Below every map, links open the same route (first to last
point, by car or on foot) in OpenStreetMap, Google Maps and Apple Maps (`mapOpenIn` in `i18n/`),
to see it large or follow it.

**3D visit**: a 3D model of the flat written as code (three.js), with a first-person visit, on the
apartment page (`{{< visit3d >}}`, above the winter/summer buttons). Model, textures, furniture
models, tour, performance and test page: [docs/3d-visit.md](docs/3d-visit.md).

**Blog post**: add `content/blog/YYYY-MM-DD-name.<lang>.md` for each language:

```markdown
---
title: "Post title"
date: 2026-01-31
image: { src: /images/blog/2026-01-31-photo.jpg, alt: Alt text, caption: Optional caption }
---

Post text in Markdown.
```

Posts are listed on the blog page, newest first. The date in the file name and the `date` of the
front matter must be the same: the build fails otherwise (`layouts/section.html`).

## How it works (do not break)

- One HTML page per URL and per language. Each page holds the header (with the menu) and at most one
  `<article>`; `main.js` shows that article over the header on load.
- In-site navigation (`assets/js/main.js`, "In-site navigation"): links to pages of the current
  language are followed without reloading. The target page is fetched (and preloaded on hover),
  its article swapped in with the theme's animation, and the title, meta tags, `hreflang` links and
  language switcher are updated; back/forward work the same way. The background is never reloaded,
  so its fade-in only plays on the first page. A normal page load happens for another language, on a
  fetch error, or when the target page needs stylesheets/scripts the current one lacks.
- Language menu (top right, `layouts/_partials/language-menu.html`): the 文A button opens the list
  of the site languages as flags, each linking to the current page in that language (or that
  language's home page). Choosing one stores it in the `lcr_lang` cookie (one year, `main.js`).
  No cookie is set until a language is chosen (functional preference, no consent needed).
- Root URL `/` (`layouts/alias.html`, generated by Hugo as the alias of the default language
  home page): a page, not indexed, whose script sends the visitor to `/<lang>/`: the `lcr_lang`
  cookie first, else the first language of the browser (`navigator.languages`) that the site
  has, else English; query string and hash are kept. Without JavaScript it shows the flags.
  bunny.net edge rules cannot do it: they split `Accept-Language` at commas, so they cannot tell
  which language a browser prefers.
- Map links: Google Maps by default, Apple Maps on Apple devices (iPhone, iPad, Mac; `main.js`
  "Maps links"). The map icon of `params.social` has an `appleUrl` (the Apple Maps listing);
  Markdown links to a Google Maps search get the same search on Apple Maps. Apple Maps opens in
  the device's language; the icon's title is translated (`appleMaps` in `i18n/`).
- Every 404 is answered with `/404.html` (`content/not-found.fr.md`), through the storage zone "404 File path" setting: that
  file must not be renamed or removed.
- Edge rules (`infra/modules/site/edgerules.tf`): security headers, page cache and the 301 from
  the URLs of the former single-page site (`/valloire/...`, `infra/legacy_redirects.json`) to
  their new address. **`/valloire/` → `/fr/` stays for good**: many backlinks point to it. The
  other ones are temporary (see "Planned work").

## Deployment

The repository only holds sources; nothing generated is committed (`dist/` is ignored).
Files are deployed as is, at the same path, to the storage zone.

- `.github/workflows/deploy.yml` runs `scripts/deploy.py`:
  - on push to `main` (except infra-only or Markdown-only changes): deploys to **test**
    (https://test.lecolroule.fr/);
  - manually (Actions → Website: deploy → Run workflow): deploys to **test** or **prod**, as a dry run
    by default. The `prod` environment only accepts runs from `main`.

  Release flow: merge to `main` → automatic deployment to test → check https://test.lecolroule.fr →
  run the workflow on `main` for `prod` (dry run first, then for real).
- The script takes every file of the Hugo build (`dist/`), uploads only those whose SHA-256 differs, deletes remote
  files that are not in the build (except `PROTECTED` patterns, empty for now), then purges the
  pull zone. A guard aborts if more than 25 % of the remote files would be deleted.
- Prod only: the added, changed or deleted pages are then submitted to
  [IndexNow](https://www.indexnow.org/) (Bing, Yandex, Naver, Seznam…; Bing also feeds ChatGPT
  and Copilot search). The key is public: `static/<key>.txt` at the site root and `INDEXNOW_KEY`
  in `scripts/deploy.py`.
- Secrets, in the GitHub Environments `test` and `prod` (values from `tofu output` and the storage
  zone passwords): `BUNNY_STORAGE_ZONE` (the zone **name**, not its id), `BUNNY_STORAGE_PASSWORD`,
  `BUNNY_PULLZONE_ID`. Repository secrets shared by both: `BUNNY_API_KEY`, `BUNNY_STORAGE_ENDPOINT`
  (optional, defaults to `https://storage.bunnycdn.com` = Frankfurt). The workflow checks that the
  storage zone matches the target environment before deploying.
- Locally: export the same variables, then `python3 scripts/deploy.py --dry-run`.
- Plain Python 3, no dependencies.

## Newsletter

A blog post is sent as the newsletter by two Brevo campaigns, one per list: FR (`fr` posts) and
EN (`en` posts; Dutch, German and Italian subscribers are on the English list).

- Every post also has an e-mail version, built by Hugo but never deployed
  (`dist/<lang>/blog/<post>/email.html`, `layouts/blog/page.email.html`, the `email` output format of
  `hugo.toml`): title, text, image, a "Read on the site" button to the post on the blog page
  (`/<lang>/blog/#<post>`), logo, and the footer with the unsubscribe link (required by Brevo).
  Front matter `subject` and `preview` override the subject (default: title) and the preview text
  (default: start of the text). Images and links point to the prod site.
- Settings: `params.newsletter` in `hugo.toml` (sender, test address, list ids, postal address).
- `scripts/newsletter.py <post> [--send]` (e.g. `2026-12-01-winter`, the file name without
  language): creates or updates the draft campaigns "Blog <post> fr" and "Blog <post> en", then
  sends them as test e-mails, or with `--send` to the lists. `--send` is refused when the post is
  not on the prod blog page yet, or when one of its campaigns was already sent.
- Workflow "Newsletter: send" (`.github/workflows/newsletter.yml`, manual): post name and mode
  (`test` / `send`; `send` only from `main`). Repository secret `BREVO_API_KEY` (campaigns
  read/write; the key is in Proton Pass, `brevo-api-key`, and expires after one year).

Flow: write the post in French, preview it locally (the e-mail at
`http://localhost:1313/fr/blog/<post>/email.html`), translate it, merge, deploy to test then prod,
run the workflow in `test` mode, check the e-mails, then run it in `send` mode.

## External listings

The flat is also listed, outside this repository and updated by hand, on Airbnb, on the Valloire
Tourist Office's site (Uska form sent by Valloire Tourisme, FR/EN/DE/IT/NL descriptions) and on
Locations de France (furnished tourist rentals, owner back office). Check them when a fact about
the flat changes (beds, equipment, classification, booking URL).

## Google Business Profile

A French blog post is also published as an "Update" on the Google listing of the flat
(`scripts/gbp_post.py`, workflow "Google Business Profile: post", manual; API v4
`localPosts`). Text = the post turned into plain text (1500 characters at most, no link: the API
refuses URLs), photo = the post's first image, "Learn more" button = the post on the prod blog
page. `test` mode checks the credentials and the listing and prints the post; `send` (from `main`
only) publishes it, once the post is on prod, and skips a post whose button link is already on the
listing.

- Google Cloud project `lecolroule` (1005304165886), Business Profile APIs allowlisted on
  2026-11-22; OAuth consent screen "External", **in production** (a "Testing" app's refresh
  token expires after 7 days), without logo (a logo triggers Google's app verification), privacy
  policy = the site's `/fr/confidentialite/`. OAuth client of type "Desktop app".
- Secrets, in Proton Pass (vault `LeColRoule`: `google-client-id`, `google-client-secret`,
  `google-refresh-token`; references in `scripts/gbp.env`) and as repository secrets
  `GBP_CLIENT_ID`, `GBP_CLIENT_SECRET`, `GBP_REFRESH_TOKEN`.
- The refresh token comes from `pass-cli run --env-file scripts/gbp.env -- python3
  scripts/gbp_post.py --login` (log in as the owner of the listing, `google@lecolroule.fr`;
  "unverified app" warning: Advanced → continue). Revoked if the password changes or the app is
  deleted: run it again.
- Flow: after the newsletter, run the workflow in `test` mode, then in `send` mode.

## SEO

- Each page: `seoTitle` (<title>, ~60 characters max), `description` (~150 characters) and
  `ogImage` (share image) in its front matter; canonical URL, `hreflang` alternates (one per
  language, x-default = en), Open Graph and Twitter tags are generated (`layouts/_partials/head.html`).
- One H1 per page: the page's own title (its article, `page.html`, `section.html`); the site name in
  the header is the H1 of the home page only (elsewhere a `p.site-title` with the same look).
- Structured data (schema.org JSON-LD, `layouts/_partials/structured-data.html`) from
  `params.lodging` in `hugo.toml`: LodgingBusiness (home), Apartment (apartment page), Blog with
  its posts (blog page). They include the amenities (`amenities`) and, as `sameAs`, the Airbnb
  page of the language, the social links and the Google and Apple business profiles
  (`profiles`).
- Sitemap per language with the same `hreflang` alternates and `lastmod` from git (last commit of
  the page's file; the home page takes the `updated` date of `data/reviews.yaml` when more recent).
- Images: real width/height (no layout shift), native lazy loading (`loading="lazy"`), the first
  image of a page loaded at once.

## Privacy (no consent banner)

The site sets no cookie and calls no third party that would need the visitor's consent (EU
ePrivacy rules), so it has no cookie banner:

- Google Analytics is disabled: `googleAnalyticsID` is commented out in `hugo.toml`
  (`layouts/_partials/head.html` adds it back to every page when set; it would then need a
  consent banner, and the Content-Security-Policy of prod to allow it: `analytics = true` in
  `infra/main.tf` and its inline script in `script-src`).
- Maps are OpenStreetMap (`map` shortcode, Leaflet): no cookie; the tiles come from
  tile.openstreetmap.org (light use, within its usage policy, attribution shown).
- `lcr_lang` (language menu) only stores a choice the visitor made.
- Visits are counted without script or cookie, from bunny's access logs: the private repo
  `ChanOJ/Site-Analytics` streams the prod pull zone's logs (kept 3 days by bunny) into
  GoatCounter (site `lecolroule`) every hour, from GitHub Actions, without storing them.
  GoatCounter needs the full IP and User-Agent to tell visits apart, so the prod pull zone logs
  full IPs (`log_anonymized = false` in `infra/main.tf`, bunny DPA accepted); test keeps them
  masked. The privacy page describes it ("Journaux techniques et mesure d'audience").
- Privacy policy: `content/privacy.<lang>.md` (not in the menu; linked from the footer, `i18n` key
  `privacy`), also required by the Google OAuth consent screen. Update it when a service is added
  (newsletter, maps, analytics...).
- The 3D visit is served by the site (three.js included): no third-party request.
- The newsletter form is posted to Brevo only when the visitor subscribes; its captcha,
  Cloudflare Turnstile, sets no cookie and is loaded only when the form comes into view (blog page).

## Performance and icons

Checked with Lighthouse ([PageSpeed Insights](https://pagespeed.web.dev/), mobile and desktop).

- HTML, XML and JSON output minified (`[minify]` in `hugo.toml`); stylesheets and scripts of
  `assets/` minified and fingerprinted (`layouts/_partials/asset-url.html`, `styles.html`).
- Font Source Sans Pro served by the site (`static/webfonts/source-sans-pro-*`, `@font-face` in
  `assets/css/site.css`, latin subset, preloaded): no third-party font CDN. The theme's `@import`
  of a font CDN is removed when `main.css` is built.
- Intro (`main.js`): on the home page the theme's animations start once the page and its
  background image (preloaded for the screen size, home page only) are ready; on the other pages at
  once, so that the article and its first photo (Largest Contentful Paint) do not wait for the
  background they cover. The background is the JPEG on large screens, a 900 px WebP on phones
  (`layouts/_partials/bg.html`); photos have WebP sources at 360, 640, 800 and 1200 px (`srcset`,
  quality 75, `sizes` = their real width in an article), so phones load a smaller file. On the
  other pages than the home page the background is only fetched once the page has loaded
  (`body.bg-later`), and the home page is preloaded when the browser is idle. Font Awesome's fonts
  use `font-display: swap` (rewritten in `styles.html`). The intro never waits for window `load` (which also waits for
  analytics); the header text fades in without unfolding (an animated height moves the page: layout shift).
- Font Awesome subset (`scripts/fonts.py`, run by the deployment workflow before the build): the
  script builds the site, collects the icons its pages use (classes `fa-<name>`, their font given
  by `solid`, `brands` or neither = regular, as in the theme's CSS) and writes to `assets/fontawesome/`
  (ignored by git) the three fonts reduced to those icons (about 8 KB instead of 170 KB) and the
  Font Awesome stylesheet with their rules only; `styles.html` uses them when present, fingerprinted,
  else the full files of `static/webfonts/` (local preview). Nothing to do when adding an icon: the
  next deployment includes it. After the build, `scripts/fonts.py --check dist` fails if a page
  uses an icon missing from the subset; the script also fails on an icon absent from the font its
  classes select (a brand icon without `style="brands"`: invisible). Locally (needs
  `pip install fonttools brotli`): `python3 scripts/fonts.py`, then `hugo server`; delete
  `assets/fontawesome/` to go back to the full fonts.
- Logo resized and converted to WebP at build time (`img.html` option `resize`); language flags
  are SVG.
- Icons (`layouts/_partials/favicon.html`, also used by the 404 page): `/favicon.ico` (16 and
  32 px), a 192 px PNG (Google Search wants a multiple of 48 px), the Apple touch icon and the web
  app manifest `images/favicon/manifest.json` (`.json`: served with a JSON content type).

## Smoke tests

`scripts/smoke_test.py --env test|prod` checks a deployed environment: language home pages and a
deep page per language, the root language page, HTTP→HTTPS, the 301 of every legacy
`/valloire/...` URL listed in `infra/legacy_redirects.json` (404 for unknown ones), `404.html` on
unknown URLs, the IndexNow key file, security headers, a strict Content-Security-Policy (no inline
script, no analytics source), and the environment rules (test: `noindex`; prod: indexable). Options: `--expect-repo-content` (every page of `dist/` served
byte-identical, proving upload and purge; run `hugo` first) and `--redirect-domains`
(`lecolroule.fr`, `lecolroule.com`, `lecolroulé.com`, `lecolroulé.fr`, with and without `www`, over
HTTP and HTTPS, must answer 301 to the prod site).
Checks, and the requests of the checks fetching many URLs, run in parallel: a few seconds.

It runs:

- after every real deployment (`deploy.yml`), with `--expect-repo-content` (the pages and their
  files are retried for up to 90 s while the purge spreads), plus `--redirect-domains` for prod;
- after every infrastructure apply (`infra.yml`), on both environments, with `--after-apply`: the
  checks of the edge rules (headers, redirections) are retried for up to 90 s while bunny.net
  spreads the new rules;
- every day at 05:17 UTC (`smoke.yml`), on both environments, plus the redirect domains. A failure
  triggers GitHub's "workflow run failed" e-mail.

Locally: `python3 scripts/smoke_test.py --env prod --redirect-domains`.

## Link check

- Internal links and images: Hugo fails the build on a link to an unknown page or a missing image.
- External links: `scripts/check_links.py` (after `hugo`) requests every external link of `dist/`
  without following redirects. Broken links (4xx, or a domain that no longer
  resolves) fail; sites down (5xx, 429, timeouts, cut connections, after 3 attempts) are only listed,
  as they are almost always back within days; redirects are listed with
  the final URL to use instead; sites blocking robots or asking for a login (Facebook, LinkedIn,
  BlaBlaCar, Google Maps, ...) are only listed. Runs every Monday (`links.yml`, "Monitoring: weekly
  link check") and manually.

## Infrastructure (bunny.net, OpenTofu)

`infra/` describes the bunny.net resources of the site with the official
[`BunnyWay/bunnynet`](https://registry.terraform.io/providers/BunnyWay/bunnynet) provider:

| File | Content |
|---|---|
| `main.tf` | the environments: `module.prod` (`www.lecolroule.fr`), `module.test` (`test.lecolroule.fr`) |
| `modules/site/main.tf` | one environment: storage zone (404 → `not_found_page`), pull zone, hostname |
| `modules/site/edgerules.tf` | edge rules: security headers, legacy redirects, page cache |
| `dns_bunny.tf` | the 4 domains at Bunny DNS (zones, every record) and the redirect pull zone of the alternative hostnames (see "DNS") |
| `encryption.tf` | state/plan encryption (AES-GCM, key derived from a passphrase) |
| `secrets.env` | Proton Pass **references** to the secrets (no secret values) |

Environments are named `prod` and `test`. Each serves one page per URL under `/<lang>/`, the
root language page at `/`, and the permanent 301 from the former single-page site URLs listed in
`infra/legacy_redirects.json`. `test` is a staging copy of the site used to validate a
version before deploying it to `prod`: it sends `X-Robots-Tag: noindex, nofollow`.

Security headers (`edgerules.tf`, every environment): HSTS, a Content-Security-Policy, `nosniff`,
`X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`,
`X-XSS-Protection: 0` (the browsers' filter is obsolete). The CSP allows the site's own scripts
only, plus Cloudflare Turnstile (newsletter captcha): **no inline script**, so the pages (and the
root page, `assets/js/root.js`) must keep their scripts in files; inline styles stay allowed
(style attributes, Leaflet). Also `object-src 'none'`, `base-uri 'self'`, `frame-ancestors
'none'`, forms posted to the site or Brevo only. Analytics sources (Google) are allowed only with
the module option `analytics` (false everywhere while Google Analytics is disabled).
Its DNS record is created by `dns.tf` before the environment, so that the TLS certificate can be
issued in the same apply.
`tofu output` shows, per environment, the storage zone name, the pull zone id and the
bunny.net hostname to use as DNS CNAME target.

Caching (module option `cache`): `prod` uses `cdn`: the CDN caches every file and is purged on
each deployment; browsers keep pages (HTML, sitemap, robots.txt) 5 minutes and other files as long
as the origin says (stylesheets, scripts and images have a content fingerprint in their URL).
`test` uses `none`: nothing is cached, so every deployment is visible at once.

Other zones of the bunny.net account belong to other projects and are not managed here.

**Public repository.** The repository is public (since 2026-11-12): never commit a secret value
(API keys, passwords, tokens, unencrypted state or plan), only references (`infra/secrets.env`) and
GitHub secrets. `.gitignore` ignores the usual secret files; GitHub secret scanning with push
protection rejects a push containing a known secret format; pull requests from outside
contributors need an approval before their workflows run (and never get the secrets).

**Secrets.** The state contains secrets (storage zone passwords, pull zone token auth key), so it is
always encrypted (`enforced = true`) and the encrypted `infra/terraform.tfstate` is committed, so
it can be shared with CI. Commit it after every `tofu apply`. Two values are needed:

- `BUNNYNET_API_KEY`: bunny.net account API key;
- `TF_VAR_state_passphrase`: state encryption passphrase. **Losing it makes the state unreadable**:
  it is kept in Proton Pass (vault `LeColRoule`) as the source of truth.

**Running locally** (requires `tofu` and a logged-in Proton Pass CLI):

```bash
cd infra
pass-cli run --env-file secrets.env -- tofu plan
```

Only the pull zone settings written in `pullzone.tf` are managed; the other settings are left as
they are in the dashboard.

**CI** (`.github/workflows/infra.yml`):

- pull request touching `infra/`: `fmt -check`, `validate` and `plan`, shown in the run summary;
- push to `main` touching `infra/`: plan only (spots drift or a forgotten apply);
- manual run (Actions → Infra: bunny.net & DNS → Run workflow → `apply`, from `main`): plan,
  apply, then commit of the updated encrypted state by `github-actions[bot]`.
  Pull `main` afterwards before working on `infra/` locally.

GitHub secrets used: `BUNNY_API_KEY` (exposed as `BUNNYNET_API_KEY`) and `TF_VAR_STATE_PASSPHRASE`
(exposed as `TF_VAR_state_passphrase`).

## DNS (Bunny DNS)

The 4 domains (`lecolroule.fr`, `lecolroule.com`, `lecolroulé.com` = `xn--lecolroul-j4a.com`,
`lecolroulé.fr` = `xn--lecolroul-j4a.fr`) are fully described in `infra/dns_bunny.tf`: their Bunny
DNS zones with every record (mail included), DNSSEC on, and the redirection of the alternative
hostnames (the 4 apexes, `www` of the 3 alternative domains) to `https://www.lecolroule.fr/` by the
`le-col-roule-redirects` pull zone (301 edge rule, keeping the path: `https://lecolroule.com/fr/...`
lands on the same page). Infomaniak stays the registrar: the name servers (`kiki.bunny.net`,
`coco.bunny.net`) and the DNSSEC DS record of each domain are set there by hand.
`tofu output dns` gives both, per domain.

The mail records of `lecolroule.fr` (Proton, Brevo: MX, SPF, DKIM, DMARC, BIMI): a mistake breaks
the sending or the receiving of e-mails. After changing them, send a test e-mail (e.g.
mail-tester.com: SPF, DKIM, DMARC) and check that mail comes in.

**Moving a domain to Bunny DNS** (done for the 4 domains in November 2026): procedure in
[docs/dns-migration.md](docs/dns-migration.md).
