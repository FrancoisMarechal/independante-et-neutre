# independante-et-neutre.ch

Quarto website for the **ENERGY** topic, extracted from the blog of [francoismarechal.ch](https://francoismarechal.ch) and served on **https://independante-et-neutre.ch** via GitHub Pages.

Theme: `yeti` + `custom.scss` (from the local `IndependentAndNeutral` project).

## Structure

| Path | Role |
|---|---|
| `_quarto.yml` | Website configuration, `site-url: https://independante-et-neutre.ch` |
| `index.qmd` | Home page: listing of `posts/*/index.qmd`, sorted by date, with RSS feed |
| `posts/` | Blog posts (one directory per post, each with an `index.qmd`) |
| `about.qmd` | About page |
| `custom.scss` | Custom theme |
| `CNAME` | Custom domain for GitHub Pages (`independante-et-neutre.ch`) |
| `.github/workflows/publish.yml` | Renders and deploys the site to GitHub Pages on every push to `main` |
| `.github/workflows/import-energy-posts.yml` | One-shot import of the energy posts from MyPersonalPages (manual dispatch) |

## Deployment

1. Every push to `main` triggers `.github/workflows/publish.yml`: Quarto is installed, the site is rendered and deployed to GitHub Pages.
2. The `CNAME` file is declared as a project resource in `_quarto.yml`, so GitHub Pages keeps the custom domain on every deployment.
3. Repo Settings -> Pages -> Source must be **GitHub Actions**, with custom domain `independante-et-neutre.ch` and Enforce HTTPS enabled.
4. DNS (Infomaniak) for `independante-et-neutre.ch`:
   - Apex `A`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Apex `AAAA`: `2606:50c0:8000::153` ... `2606:50c0:8003::153`
   - `www` `CNAME` -> `FrancoisMarechal.github.io.`
   - Mail records (MX, SPF, DKIM, DMARC, autoconfig/autodiscover) untouched.

## Status

GitHub Pages: enabled, source GitHub Actions, custom domain independante-et-neutre.ch.

## First-time setup

1. Run the workflow **Import energy posts from MyPersonalPages** (Actions tab -> Run workflow). It copies `my-website/blog/01.energy/*` from [FrancoisMarechal/MyPersonalPages](https://github.com/FrancoisMarechal/MyPersonalPages) into `posts/` and commits.
2. The import commit triggers the publish workflow automatically.

## Writing a new post

```bash
 quarto create post posts/DD.MM.YYYYMyPostName
```

New posts land in `posts/`; the home listing picks them up automatically (sorted by date). Push to `main` to publish.

## Sovereignty note

The whole chain is portable: static output, Git repository, Actions workflow. The site can be migrated at any time to Codeberg Pages (EU) or Infomaniak hosting (Swiss) by mirroring the repo and repointing the DNS.
