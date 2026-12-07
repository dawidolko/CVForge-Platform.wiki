# Getting Started

## Prerequisites

- Node.js 20 or newer (README; the deploy workflow uses Node 20)
- npm

## Clone and install

```bash
git clone https://github.com/dawidolko/CVForge-Platform.git
cd CVForge-Platform
npm install
```

## Commands

From [package.json](https://github.com/dawidolko/CVForge-Platform/blob/main/package.json):

```bash
npm run dev        # runs predev (copies pdf.js into public/vendor/pdfjs), then next dev on http://localhost:3000
npm run build      # runs prebuild (same copy), then next build into out/
npm run serve      # npx --yes serve out
npm run start      # next start
npm run typecheck  # tsc --noEmit
npm run verify     # typecheck + build, the pair CI runs
```

There is no test suite. A `lint` script (`next lint`) exists, see the [[FAQ]].

## Configuration

The app reads no environment variables.
