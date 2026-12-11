---
name: design-doc
description: Build a printable document — report, memo, proposal, letter, one-pager — as one self-contained HTML file that prints cleanly to A4 or Letter. Read before making any document deliverable.
---
# Document

A document is read sequentially and printed on paper. Both facts constrain the layout: a single measure of text, real page breaks, and nothing that depends on hover.

## Decide pagination first

- **Flowing** (default) — one continuous text flow; the browser's print engine splits it across pages. Right for reports, memos, letters, essays, anything whose length you don't control.
- **Fixed pages** — explicit `<section class="page">` blocks, one per sheet. Right when the page count is the design: a one-page resume, a two-sided flyer, a certificate, a poster.

If the person asked for "two pages", they mean fixed. If they asked for "a report", they mean flowing. When it's genuinely unclear, ask — building the wrong one wastes the whole document.

## Geometry

Link the token file in `<head>`, plus `components.css` if the document uses its components, and use its variables for colour, type and space. The rules below are paper geometry only:

```css
@page { size: A4; margin: 0; }        /* or: size: letter; */
body  { margin: 0; background: white; }
.page { width: 210mm; min-height: 297mm; padding: 24mm 22mm; box-sizing: border-box; }
.page + .page { break-before: page; }

@media screen {
  body { background: gainsboro; padding: 32px 0; }
  .page { margin: 0 auto 24px; box-shadow: 0 2px 24px color-mix(in srgb, black 12%, transparent); }
}
```

For flowing documents (the default), drop the fixed `.page` and use `reference/readable.css` as-is — it already has its print rules. Paper size: A4 unless the person is clearly American, Letter if so. If they gave a size, use theirs.

## Type & look (readability first)

Default style = `reference/readable.css` (inline it in a `<style>` tag). Screen-first, prints fine. Copy it, don't reinvent:

- **System sans** (`-apple-system, Inter, Roboto…`), never serif body. Body 16px, line-height 1.6, near-black `#0f172a` on soft `#f8fafc` background.
- **Sizes in px**: h1 30px, subtitle 16px muted, h2 20px with 40px top space, h3 15px, tables 14px, small labels 12px uppercase.
- **Container** max-width 1040px; prose stays readable because content sits in cards, tables and grids, not one long wall.
- **Chunk everything**: `.card` (white, 1px border, 12px radius), `.grid-2` for side-by-side comparisons, `.callout` / `.callout-warn` for the key takeaway, `.badge-*` (delete/modify/create/keep) for status, `.flow` nodes + arrows for sequences.
- **Tables**: bordered + rounded, grey uppercase header, 10px 14px cell padding.
- **Colour carries meaning only** (red = risk/before, green = good/after, amber = warn, blue = accent) and always paired with a word or badge so greyscale print still reads.
- Header block: `.eyebrow` pill (topic/category) → h1 → subtitle. End with a muted `footer`.

## Structure

- Real semantic elements: `h1`–`h3`, `p`, `ul`, `table`, `figure`, `blockquote`. Not styled divs.
- Page numbers via `@page` counters if the document runs past two pages:
  ```css
  @page { @bottom-center { content: counter(page); } }
  ```
  Support is partial — a footnote-style number on each fixed page is a reliable fallback.
- Tables: right-align numbers, left-align text, thin rules rather than full borders, header repeated across breaks with `thead { display: table-header-group }`.
- Avoid `break-inside: avoid` on anything taller than a third of a page.
- Figures get a caption. No caption, no figure.

## Content

Keep the person's words. You may cut and reorder when asked; you may not paraphrase. If a section is empty because they haven't written it, leave a clearly marked gap rather than inventing text.

No stock photography, and no generated image that is only decoration. When the document needs a real image, generate it with the FLUX tools if they are available; otherwise use a placeholder box with a monospace note saying what belongs there.

## Finishing

Run `design-verify` at print width and read the screenshot:

```
node ~/.config/opencode/lib/design/verify.mjs "design/Report.html" \
  --width 900 --height 1200 --full --out design/.verify/report.png
```

Check for: text clipped at page edges, a heading orphaned at the bottom of a page, tables splitting badly, and any horizontal overflow — which in print means content lost off the right edge.

Then print to PDF yourself once (Cmd-P, Save as PDF) to confirm the page count and that nothing shifts at real paper size.
