# CVForge

![CVForge: a picture of the project above a band with its logo, its name and cvforge.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/CVForge-Platform/images/banner.jpg)

A CV editor that works on the sheet itself. Click a line to rewrite it, drag any part, add a photo, check it and print it. There is no separate form and preview: the text you click is the text on the paper.

**Live site:** https://cvforge.dawidolko.pl

There is no backend, no account and no upload. Your CV stays in your browser until you export it.

![The CVForge editor: outline, sheet and templates](https://raw.githubusercontent.com/dawidolko/CVForge-Platform/main/docs/screenshots/editor.webp)

## Features

- 25 templates in seven groups on one document model, so changing a template never loses a field
- Editing in place, dragging of sections, entries and points, the same with Alt and the arrow keys
- Photo cropping, 12 open fonts with Polish letters, A4 or US Letter, fit on one page
- 21 kinds of sections, from certificates to a QR code and a signature
- A check with 86 written-down rules in Polish and English, each with a reason and a place on the sheet
- Matching to a job advert, with the place that proves each requirement
- Import from PDF, DOCX, LinkedIn's data export and JSON Resume; export to PDF, DOCX, TXT, PNG and JSON
- Several CVs, named versions, undo for everything, a cover letter in the same design
- 24 example CVs and ten guides

![Findings of the check beside the marked sheet](https://raw.githubusercontent.com/dawidolko/CVForge-Platform/main/docs/screenshots/check.webp)

![Cropping a photo in the editor](https://raw.githubusercontent.com/dawidolko/CVForge-Platform/main/docs/screenshots/photo.webp)

![The gallery of CV templates by group](https://raw.githubusercontent.com/dawidolko/CVForge-Platform/main/docs/screenshots/templates.webp)

## Tech stack

Next.js 16 (static export), React 19, TypeScript 5, Tailwind CSS 4, pdf.js, fflate and uqr.

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture|Architecture]]
- [[Deployment|Deployment]]
- [[FAQ|FAQ]]
- [[Support|Support]]

Licence: [MIT](https://github.com/dawidolko/CVForge-Platform/blob/main/LICENSE)
