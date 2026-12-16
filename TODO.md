# TODO

Dated items; remove an item once done (the history is in git).

## Site

- **Val'Form** (spa & gym in Valloire): closed for works on 2026-11-10, expected to reopen in
  winter 2026-2027. Its valloire.net page no longer exists, so its entries in `content/ski.*.md` and
  `content/summer.*.md` link to the station's wellness page (`/profiter-de-valloire/bien-etre/`,
  EN under `/en/`). Once it reopens, look for a Val'Form page in https://www.valloire.net/sitemap.xml
  ("valform") and point every language to it (the link check, `scripts/check_links.py`, will not
  notice by itself).

## External listings

- December 2027: on the Tourist Office listing (Uska form of Valloire Tourisme), add the 2028
  opening period and check the rates. A validated form is locked: ask the office for a new one.
- December 2030: renew the 3-star classification (dated 2025-12-31, valid 5 years), then update
  its date on the Locations de France listing.

## Infrastructure

- 2026-12-07: Google Search Console reported a 404 on https://www.lecolroule.fr/images/vue,
  discovered (not via the sitemap) from the scraped listing page
  https://fr.geoview.info/le_col_roule,8755123217n, whose `image` field is
  "https://www.lecolroule.fr/images/vue ete3.jpg" (space instead of the underscore, so
  Googlebot crawls the URL truncated at the space). E-mail sent to contact@geoview.info on
  2026-12-07 pointing them to the fixed cover image https://www.lecolroule.fr/cover.jpg (200).
  The 404 is harmless and needs no action on our side; check whether geoview.info fixed its page.
- After the Infomaniak provider was dropped (PR #116, 2026-11-17): the owner deletes the
  `INFOMANIAK_TOKEN` GitHub secret and Proton Pass item and revokes the token at Infomaniak
  (check it is done).
- Remove the temporary 301s of `infra/legacy_redirects.json` (every `/valloire/...` URL except
  `/valloire`, `/valloire/`, `/valloire/index.html` and `/valloire/indexfr.html`, which keep
  pointing to `/fr/`) once search engines no longer list them (Google Search Console and Bing
  Webmaster Tools, a few weeks after the switch of 2026-11-10).
- Cache: purge only changed URLs instead of the whole pull zone (assets are already fingerprinted).

## Repository

- Clean up unused files now that automated deployment is validated.
- PR checks for the website (parity of the languages with FR).
