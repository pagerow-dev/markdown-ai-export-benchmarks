# Markdown & AI Export Benchmarks

A small, neutral benchmark sample for testing how AI chats and local `.md` files convert into **Google Docs**, **Microsoft Word (.docx)**, **PDF**, **Excel / Google Sheets**, and **Mermaid PNG/SVG** — processed locally in the browser with zero document uploads.

- **Web Live Studio:** [markdowntodocs.com](https://markdowntodocs.com/?utm_source=github&utm_medium=referral&utm_campaign=benchmarks)
- **Chrome Extension:** [Chrome Web Store](https://chromewebstore.google.com/detail/markdown-viewer-editor-co/fiabfcimmdnngmdhbgkokbhljffkcffk?utm_source=github&utm_medium=referral&utm_campaign=benchmarks)

## Test Fixture

See [`sample-benchmark.md`](./sample-benchmark.md). It includes:

- **Cities & UTF-8:** `London`, `Berlin`, and `München` (no personal or local data).
- **Leading-zero codes:** `007`, `042`, `019` inside a GFM table.
- **Supported LaTeX:** display `G = (Q4 - Q3) / Q3` and inline `α = √Δ`.
- **Mermaid diagram:** flowchart with parentheses in node labels to test syntax auto-repair.
- **Complex math fallback:** a `pmatrix` environment kept intentionally to verify honest warning behavior.

## Before / After Comparison

| Element | Before (Raw AI Copy-Paste) | After (Converted Output) |
|:---|:---|:---|
| Headings, bold, checklists | Leaves `#`, `**`, and `- [x]` symbols | Clean document styles and real task lists |
| Pipe tables & codes (`007`) | Cramped columns, broken pipes, or garbled characters | Editable tables sized to the page; `007` and `München` preserved in Google Docs |
| Supported math (`G = (Q4 - Q3)/Q3`, `α = √Δ`) | Raw `$...$` / `$$...$$` / `\[...\]` source text | Sharp equation images in Google Docs; editable Word equations in `.docx` |
| Mermaid diagrams | Raw fenced code block or unquoted-label syntax error | Auto-repaired diagram; exports 2x PNG or vector SVG |
| AI citations & dead links | Leaves `[1]`, `:contentReference`, and `sandbox:` URLs | Stripped automatically before formatting |
| Privacy | Often requires manual cleanup or cloud upload | Processed locally in browser memory; zero uploads |

## Honest Limitations

- **Complex Word (`.docx`) equations:** Supported equations (fractions, roots, sums, integrals, sub/superscripts) export as editable Word equations. Complex environments such as matrices (`pmatrix`), `cases`, or multi-line `align` are kept as source text with a warning.
- **Local `file://` auto-viewing is opt-in:** Opening local `.md` files automatically in Chrome or Edge requires manually turning on **Allow access to file URLs** on the extension Details page.
- **Excel / Google Sheets leading zeros:** When pasting numeric ID/ZIP codes such as `007` directly into Excel or Google Sheets, pre-format the target column as **Plain text** so the spreadsheet does not drop leading zeros.

## How to Reproduce

1. Open [markdowntodocs.com](https://markdowntodocs.com/?utm_source=github&utm_medium=referral&utm_campaign=benchmarks) (or the [Chrome Web Store extension](https://chromewebstore.google.com/detail/markdown-viewer-editor-co/fiabfcimmdnngmdhbgkokbhljffkcffk?utm_source=github&utm_medium=referral&utm_campaign=benchmarks)).
2. Paste the contents of `sample-benchmark.md` (or open the file directly).
3. Test **Copy for Google Docs**, **Word (.docx)**, **PDF**, table **Copy for Sheets / Excel**, and Mermaid **PNG / SVG** exports.

## License

MIT — see [`LICENSE`](./LICENSE).
