# FAQ

### Where is my CV stored?

Only in your browser, in `localStorage` under `cvforge:resume` and `cvforge:settings`. Clearing site data removes it. Use JSON export to keep a copy or move it to another computer.

### The printed page has extra white borders. What do I change?

The sheet carries its own margins, so set the print dialog to **no margins** (README).

### How many templates are there?

Six (Classic, Sidebar, Minimal, Timeline, Compact, Modern) in `src/components/templates/`. The GitHub repository description still says three; the code and README say six.

### PDF import does nothing in development. Why?

pdf.js is served from `public/vendor/pdfjs/`, which is git-ignored. The `predev` and `prebuild` hooks copy the files from `node_modules/pdfjs-dist`, so run `npm install` first and start with `npm run dev`, not `npx next dev`.

### Does PDF import read the whole CV?

It fills in the contact details automatically. The rest of the text is shown beside the form for you to move across by hand.

### Is the job advert I paste sent anywhere?

No. The ATS check and keyword match run in the browser (`src/components/atsCheck.ts`).

### `npm run lint` fails.

The script calls `next lint`, which Next.js 16 no longer provides, and there is no ESLint config in the repo. CI runs typecheck and build only (`npm run verify`).

### `npm run start` does not serve the site.

The project is a static export. Use `npm run build` and then `npm run serve`.
