# İYTE Computer Engineering Master's Thesis Template (Unofficial)

Clean, ready-to-compile LaTeX and Overleaf starter template matching the **İzmir Institute of Technology (İYTE) Graduate School of Engineering and Sciences** thesis formatting rules (verified against a December 2023 Computer Engineering M.Sc. thesis approval).

Every push to `main` is compiled automatically via TeX Live in GitHub Actions to ensure zero broken packages or undefined macros.

---

## Quick Start

### Option 1 — Use on GitHub + Overleaf
1. Click **Use this template → Create a new repository** at the top of this page (or download the repository as a `.zip` archive).
2. In Overleaf, select **New Project → Upload Project** and drop the `.zip` file.
3. Set the main document in Overleaf menu to `template.tex` with compiler **pdfLaTeX**.

### Option 2 — Local Compilation (`latexmk`)
Requires a standard TeX Live or MiKTeX installation (`newtx`, `booktabs`, `natbib`, `tikz`, `titlesec`):

```bash
latexmk -pdf -interaction=nonstopmode template.tex
```

---

## Repository Structure

```text
├── iyte.cls                  # Document class (A4 margins: 3.5cm left, 2.5cm top/right/bottom, Times/newtx)
├── template.tex              # Starter thesis file (front matter, sample chapters, references, appendix)
├── main.bib                  # Sample BibTeX bibliography
├── ACM-Reference-Format.bst  # Bibliography style
├── pages/
│   ├── title.tex             # Title page layout
│   └── signature.tex         # Examining committee approval page
├── charts/
│   └── sample_pipeline.tex   # Sample TikZ vector figure
├── tables/
│   └── sample_results.tex    # Sample booktabs table
└── images/                   # Drop raster figures (.png, .jpg, .pdf) here
```

---

## Customization Checklist

1. **Title & Author Metadata:** Edit `	hesistitle`, `	urkishthesistitle`, `	hesisauthor`, `	hesisdegree`, `	hesismajor`, and `	hesisdate` at the top of `template.tex`.
2. **Approval Page:** Fill in `\signaturedate`, `	hesiscommitteememberA`–`C` (up to `E` for Ph.D. juries), `	hesissupervisor` (and optional `	hesiscosupervisor`), `	hesisheadofdepartment`, and `	hesisdeanofgraduateschool`.
3. **Turkish Characters in `iyte.cls`:** Both UTF-8 and classic LaTeX accents (`\c{c}`, `\u{g}`, `{\i}`, `\.{I}`, `\"{o}`, `\c{s}`, `\"{u}`) work inside the `ozet` environment and author/committee fields.
4. **Graduate School Regulations:** Always cross-check current semester submission rules published by the [İYTE Graduate School](https://lee.iyte.edu.tr/) before final printing.

---

## Credits & License

Released under the [MIT License](LICENSE). Based on Ronny Majani's 2018 `iyte.cls` foundation, updated and stripped into a reusable starter template by Bekir Ufuk Haman following December 2023 thesis approval.
