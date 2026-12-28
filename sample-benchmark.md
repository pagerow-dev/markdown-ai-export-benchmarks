# Q4 Engineering & Revenue Summary

> [!TIP]
> Neutral benchmark document for testing Markdown and AI chat conversion into **Google Docs**, **Word (.docx)**, **PDF**, **Excel / Google Sheets**, and **Mermaid PNG/SVG** — processed 100% locally in your browser.

## 1. Regional Table & Leading-Zero Check

| Region | City | Account Code | Q3 Revenue | Q4 Revenue | Status |
|:---|:---|---:|---:|---:|:---|
| Western Europe | London | 007 | €120,000 | €148,000 | On Track |
| Central Europe | Berlin | 042 | €96,000 | €114,500 | On Track |
| Central Europe | München | 019 | €84,000 | €98,200 | Exceeded |

Notes:
- **Account codes** (`007`, `042`, `019`) verify leading-zero preservation.
- **City names** (`München`) verify UTF-8 umlauts and accents.

## 2. Supported Math Formulas

Display growth formula:

$$
G = \frac{Q4 - Q3}{Q3}
$$

Inline scaling factor: $\alpha = \sqrt{\Delta}$.

## 3. Mermaid Diagram (Syntax Repair Check)

Labels include parentheses to test automatic quoting of AI-generated Mermaid syntax:

```mermaid
flowchart LR
  A["Raw AI Chat (v1)"] --> B["Clean & Repair (Local)"]
  B --> C["Google Docs (Tables + Math)"]
  B --> D["Word (.docx) Editable Math"]
```

## 4. Review Checklist

- [x] Verify headings, **bold**, *italic*, and lists render without `#` or `**`
- [x] Check table columns fit the page width without mid-word breaks
- [ ] Export to Word (`.docx`) and click the growth equation to edit it

## 5. Complex Math Fallback Test (Honest Edge Case)

The matrix below intentionally tests fallback handling — in Word (`.docx`) export, complex environments such as `pmatrix` are kept as source text with a warning rather than silently broken:

$$
\begin{pmatrix}
1 & 2 \\
3 & 4
\end{pmatrix}
$$
