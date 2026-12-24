# Deployment

The site is a static export on GitHub Pages at https://cvforge.dawidolko.pl. The address comes from `CNAME`.

[`deploy.yml`](https://github.com/dawidolko/CVForge-Platform/blob/main/.github/workflows/deploy.yml) runs on every push to `main` and by hand. It checks types and code style, runs the unit tests, builds the export and checks its SEO, links and main pages. Then it publishes `out/`: to the `gh-pages` branch and as a Pages artifact, so the site comes up with either setting of the repository.

## Another host

Run `npm ci && npm run build` and serve `out/` as static files over HTTPS. No environment variables or secrets are needed.
