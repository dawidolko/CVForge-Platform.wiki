# CVForge

CVForge turns a form into a finished CV. You fill in your details, pick a template and print an A4 sheet that looks exactly like the on-screen preview. A separate tab reviews the CV the way an applicant tracking system (ATS) would and explains each finding.

There is no backend, no account and no upload. The site is a static Next.js export on GitHub Pages; the CV is saved in your browser's `localStorage` and leaves the device only when you export it.

**Live site:** https://cvforge.dawidolko.pl

## Features

- One `.sheet` element (210 mm x 297 mm) is scaled on screen and printed at true size, so the preview is the print.
- Six templates on one data model: Classic, Sidebar, Minimal, Timeline, Compact and Modern. Switching layouts never drops a field.
- ATS check with eleven rules (contact block, job title, summary length, dates, bullets, numbers, action verbs, skill count, layout, length, risky characters) plus a keyword match against a pasted job advert.
- PDF import: text is extracted in the browser with pdf.js and contact fields are filled in automatically.
- Open the finished CV alone in a new tab, print it or save it as one self-contained HTML file.
- Autosave to `localStorage`, JSON export and import to move a CV between computers.
- A +/-10% type-size slider, six accent colours, light and dark themes.
- English at `/`, Polish at `/pl/`; installable as a PWA; accessibility panel on every page.

## Tech stack

| Package | Version (package.json) |
| --- | --- |
| Next.js | 16.4.2 (App Router, `output: 'export'`) |
| React / React DOM | 19.2.8 |
| TypeScript | ^5.7.2 |
| Tailwind CSS | ^4.3.3 (via `@tailwindcss/postcss`) |
| pdfjs-dist | 6.5.438 (PDF import, loaded on demand) |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT, see [LICENSE](https://github.com/dawidolko/CVForge-Platform/blob/main/LICENSE).
