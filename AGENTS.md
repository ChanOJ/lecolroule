# Le Col Roulé: agent instructions

Read `README.md` first: it documents the site, deployment and infrastructure. Keep it up to date in
the same pull request as the change it describes, rather than this file. `TODO.md` lists what is
left to do: do not start its items without an explicit request.

## Map

- `content/`, `i18n/`: the texts, per language. Edit here for any wording change.
- `layouts/`, `assets/css/site.css`, `assets/js/main.js`: templates, shortcodes, styles, in-site
  navigation. Edit here for any behaviour or layout change.
- `assets/js/visit3d.js` and `assets/3d/`: the 3D visit of the flat.
- `hugo.toml`: languages, Brevo forms, structured data, newsletter and Airbnb settings.
- `scripts/`: deployment, smoke tests, link check, newsletter, Google Business Profile, reviews.
- `infra/`: bunny.net and DNS as code (OpenTofu). `.github/workflows/`: CI and deployments.
- `docs/`: long guides (3D visit, DNS migration).

## Before changing

- The 3D model, its textures or its furniture: read `docs/3d-visit.md` (never edit the generated
  `visit3d-textures.js` and `visit3d-models.js`).
- DNS records or name servers: read README "DNS (Bunny DNS)" and `docs/dns-migration.md`; mail
  records break mail delivery.
- Edge rules, headers or the Content-Security-Policy: README "Infrastructure" and "How it works".
- Page loading or the in-site navigation: README "How it works (do not break)".
- Reviews, newsletter, Google Business Profile: the matching README sections (they run on the
  owners' Mac or in manual workflows, with secrets that stay in Proton Pass and GitHub).

## Rules

- **Infrastructure**: never run `tofu apply` (nor the apply workflow). Run the plan locally
  (`cd infra && pass-cli run --env-file secrets.env -- tofu plan`), open the PR, and let the owner
  merge and run the apply. Say when a change only works, or a check only passes, after the apply.
- **Build like the deployment workflow** before proposing a site change: `hugo --panicOnWarning`
  (warnings such as deprecations fail the CI), plus `python3 scripts/textures.py --check` and
  `python3 scripts/models.py --check` for the 3D visit.
- **Deployments**: a merge to `main` deploys to test (not for Markdown-only or infra-only
  changes); prod is deployed by the owner (deploy workflow, `prod`). Remind them after a merge that
  changes the site.
- **Content-Security-Policy**: no inline script or event handler, scripts in files. No third-party
  request that would need the visitor's consent (cookies, fonts or scripts from a CDN, video
  embeds loaded at once): the site has no consent banner and must not need one.
- **Photos**: of the flat only, never people; `3d-sources/` is never committed.
- **Languages**: French is the reference; the other languages follow it, with their deliberate
  differences listed in `translationNotes` (README, "Editing content"). Site texts follow the
  skill `inclusive-writing` (README, "Inclusive language").
- **Public repository**: never commit a secret value, only references (README, "Infrastructure").
