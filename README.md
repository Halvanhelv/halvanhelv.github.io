# halvanhelv.github.io

Personal site of Islam Gagiev. Jekyll + Vite + Tailwind CSS 4, built by GitHub Actions and served by GitHub Pages.

## Develop

```sh
bundle install && npm install
bin/vite dev & bundle exec jekyll serve --livereload
```

## Build and check

```sh
JEKYLL_ENV=production bundle exec jekyll build
bin/validate            # links, assets, canonical URLs, RSS, sitemap
```

## Write

- Article: `_posts/YYYY-MM-DD-slug.md` with `title`, `tags`, optional `description`; images in `assets/images/posts/<slug>/`.
- Talks: `_data/talks.yml`. Own projects: `_data/projects.yml`. Contributions: `_data/contributions.yml`. Colors: `_data/tints.yml`.

## Deploy

Every push to `main` builds, validates and deploys (`.github/workflows/deploy.yml`). Pull requests only build and validate.

### Custom domain

1. Add DNS records: an `ALIAS`/`ANAME` or four `A` records for an apex domain (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153), or a `CNAME` to `halvanhelv.github.io` for a subdomain.
2. `gh api -X PUT repos/Halvanhelv/halvanhelv.github.io/pages -f cname=example.com`
3. When the certificate is issued: `gh api -X PUT repos/Halvanhelv/halvanhelv.github.io/pages -F https_enforced=true`
4. Re-run the deploy workflow. The build reads the new origin from GitHub Pages; no file changes.

No `CNAME` file is needed with Actions deployments.
