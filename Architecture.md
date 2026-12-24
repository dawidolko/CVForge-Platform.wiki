# Architecture

```text
src/
  lib/          model, edits, templates, pagination, history, imports, exports
  lib/check/    rules, words, advert match
  components/   cv/ (the sheet), editor/, ui/ (controls), pages
  content/      texts in both languages, example CVs, guides
  app/          two root layouts (en, pl), pages, sitemap
scripts/        fonts, portraits, pictures
tests/          unit tests, export check, browser walk-through
```

- **One sheet.** `components/cv/Sheet.tsx` draws every template. The pages use it with plain text and the editor with editable text, so content pages never load editor code.
- **One place for edits.** `lib/ops.ts` holds every edit as a pure function on a path. The canvas, the forms and the check all use it.
- **Pages.** `Paper.tsx` measures the blocks and `lib/paginate.ts` decides which move to the next page, on screen and in print alike.
- **The check.** Rules live in `lib/check/rules.ts`, their words in `texts.ts`, and each has a test. The result is a count of rules met per area, never one score.
- **Fonts.** Each font is one file with Latin and Polish letters, because split files would break words inside the PDF.
