# Deployment

CVForge is hosted on GitHub Pages at https://cvforge.dawidolko.pl (domain from `CNAME`, also in `public/CNAME`).

## Workflow: `deploy.yml`

File: [.github/workflows/deploy.yml](https://github.com/dawidolko/CVForge-Platform/blob/main/.github/workflows/deploy.yml)

**Triggers**

- `push` to `main`
- `workflow_dispatch`

No scheduled run.

**Job `build`** (ubuntu-latest, Node 20, npm cache)

1. `npm ci`
2. `npm run typecheck`
3. `npm run build` (the `prebuild` hook copies pdf.js into `public/vendor/pdfjs` first)
4. Checks `out/index.html` exists and contains `main-content`.
5. Copies `CNAME` into `out/`, adds `.nojekyll`, force-pushes `out/` to the `gh-pages` branch.
6. Uploads `out/` as a Pages artifact.

**Job `deploy`** runs `actions/deploy-pages@v4` with `continue-on-error`, so the site publishes whether the Pages source is "GitHub Actions" or the `gh-pages` branch.

Concurrency group: `pages-cvforge`.

## Environment variables and secrets

- The app reads no environment variables.
- `secrets.GITHUB_TOKEN` is used to push `gh-pages`.
