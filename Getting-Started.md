# Getting Started

You need Node 22.15 or newer.

```bash
git clone https://github.com/dawidolko/CVForge-Platform.git
cd CVForge-Platform
npm ci
npm run dev        # http://localhost:3000
```

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Static export into `out/` |
| `npm run serve` | Serves the export |
| `npm run lint`, `npm run typecheck`, `npm test` | Single checks |
| `npm run test:export` | Checks the SEO and links of the export |
| `npm run verify` | All of them, as in CI |
| `npm run images` | Redraws the pictures of templates from a build |

The README says which programs `npm run images` and the browser walk-through need.

![The home page with a working sample sheet](https://raw.githubusercontent.com/dawidolko/CVForge-Platform/main/docs/screenshots/home.webp)
