# Architecture

CVForge is a client-only app. Next.js prerenders `/` and `/pl/` to static files; all state lives in the browser.

## Folder structure

```text
CVForge-Platform/
├── .github/workflows/deploy.yml
├── docs/                          # README images and screenshots
├── scripts/copy-pdfjs.mjs         # copies pdf.js build files into public/vendor/pdfjs
├── public/                        # CNAME, icons, sw.js, pwa.js, a11y panel, sitemap
└── src/
    ├── app/
    │   ├── (en)/  (pl)/pl/        # English and Polish routes
    │   ├── csp.ts                 # Content Security Policy (meta tag)
    │   └── globals.css            # tokens, the A4 sheet, print rules
    └── components/
        ├── Builder.tsx            # single owner of CV state: tabs, autosave, print, import/export
        ├── ResumeForm.tsx         # stateless form (data + updater)
        ├── FormFields.tsx         # labelled field primitives
        ├── ResumePreview.tsx      # the A4 sheet, scaling, zoom, page-break markers
        ├── TemplateGallery.tsx    # thumbnails rendered from the live templates
        ├── templates/             # the six layouts + shared types
        ├── AtsPanel.tsx           # ATS tab UI
        ├── atsCheck.ts            # eleven rules and keyword extraction (pure functions)
        ├── importPdf.ts           # pdf.js text extraction, contact field detection
        ├── previewWindow.ts       # opens the sheet alone in a new tab
        ├── storage.ts             # localStorage guard, JSON import/export with validation
        ├── resume.ts              # types, demo CV, date formatting
        └── content.ts             # all strings, EN and PL
```

## Data flow

```mermaid
flowchart LR
  F[ResumeForm] -->|updater| B[Builder state]
  P[PDF file] -->|importPdf + pdf.js| B
  J[JSON file] -->|storage.import| B
  B -->|autosave| L[(localStorage cvforge:resume / cvforge:settings)]
  B --> V[ResumePreview + template]
  B --> A[atsCheck rules]
  V -->|window.print| PR[A4 print / PDF]
  V -->|previewWindow| W[Standalone tab / HTML download]
```

## Why preview matches print

The `.sheet` element keeps its 210 mm width and is only scaled with `transform: scale()` on screen. When printing, `@page { size: A4; margin: 0 }` applies, the UI is hidden and the transform is reset. See the [README section](https://github.com/dawidolko/CVForge-Platform/blob/main/README.md#-why-the-preview-matches-the-print).

pdf.js is loaded from `/vendor/pdfjs/` with a dynamic `import()` only when the user imports a PDF, because it needs its worker as a separate URL.
