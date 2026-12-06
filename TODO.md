# TODO

Dated items; remove an item once done (the history is in git).

## Site

- **Val'Form** (spa & gym in Valloire): closed for works on 2026-11-10, expected to reopen in
  winter 2026-2027. Its valloire.net page no longer exists, so its entries in `content/ski.*.md` and
  `content/summer.*.md` link to the station's wellness page (`/profiter-de-valloire/bien-etre/`,
  EN under `/en/`). Once it reopens, look for a Val'Form page in https://www.valloire.net/sitemap.xml
  ("valform") and point every language to it (the link check, `scripts/check_links.py`, will not
  notice by itself).

## Infrastructure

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
