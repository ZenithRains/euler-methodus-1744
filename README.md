# Euler · *Methodus inveniendi* (1744)

**English** · [中文](README.zh-CN.md)

LaTeX retypesetting and TikZ vector figures for Leonhard Euler's 1744 founding treatise on the calculus of variations, *Methodus inveniendi lineas curvas maximi minimive proprietate gaudentes sive solutio problematis isoperimetrici latissimo sensu accepti* (Eneström **E65**), prepared by Ruiyi Zhang.

This repository covers the Latin edition only (a Chinese translation is maintained separately and is still in progress). The text and figures were transcribed and redrawn from the 1744 first-edition scan with AI assistance. Treat this as a **working draft** rather than an independently proofread critical edition—errata reports and pull requests checked against the original print are welcome.

## Downloads & Original Scans

- **Latin PDF (212 pages)**: [GitHub Release (`v0.1.0-latin-draft`)](https://github.com/ZenithRains/euler-methodus-1744/releases/tag/v0.1.0-latin-draft) · [Direct mirror](https://zenithrains.github.io/files/euler-e65-latin-working-draft.pdf)
- **Project notes**: [Typesetting Euler's E65](https://zenithrains.github.io/notes/2026/09/euler-e65/)
- **1744 first-edition scan**: [Euler Archive E65](https://scholarlycommons.pacific.edu/euler-works/65/) (primary transcription source, 331-page PDF; SHA-256 recorded in `sources/source-manifest.json`)
- **High-resolution copy**: [ETH-Bibliothek Zürich, Rar 4999](https://doi.org/10.3931/e-rara-1490) (source for the title-page copperplate ornament)

## Scope & Typography

- **Contents**: All six chapters and two appendices (440 numbered sections: 66 / 71 / 47 / 42 / 76 / 25 / 97 / 16), plus the original table of contents and Latin/French binder's notices.
- **Figures**: All 49 numbered plates redrawn in TikZ (21 main-text figures and 28 appendix figures, keeping both numbering series and placed at the back of the book), plus the vectorized ETH title ornament.
- **Typesetting**: EB Garamond for text, Garamond-Math for equations, warm paper tint `#FAF6ED`, with original page-number marginalia and section numbers preserved.

## Repository Layout

| Path | Description |
| --- | --- |
| `tex/e65-complete.tex` | Main entry point for the full book |
| `tex/chapters/` | Transcribed chapter and appendix sources |
| `tex/figures/` | 49 TikZ figures (`fig01`–`fig21`, `addfig01`–`addfig28`) and title ornament |
| `editorial/` | Transcription notes, print queries (`errata-and-queries.md`), and QA logs |
| `ocr/` | Raw, unedited Tesseract Latin OCR (`full-raw.txt`) and per-page manifest (reference only) |
| `sources/` | Source/font checksums, ETH title-page images, and metadata |
| `scripts/` | Build, verification, OCR, and ornament-tracing scripts |

For full source provenance, rights boundaries, and publication scope, see [PROVENANCE.md](PROVENANCE.md), [RIGHTS.md](RIGHTS.md), and [PUBLICATION.md](PUBLICATION.md) (currently in Chinese).

## Building Locally

Requires TeX Live (verified on TeX Live 2026 / LuaHBTeX 1.24.0), LuaLaTeX, and the EB Garamond and Garamond-Math fonts. The original scan PDF is **not** required to build:

```sh
sh scripts/build-complete.sh
```

The output PDF is written to `output/pdf/Methodus inveniendi lineas curvas maximi minimive proprietate gaudentes.pdf`, with build logs under `tmp/build/`.

To run the structural and content checks:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python3 scripts/check-complete.py
```

If you have downloaded the Euler Archive scan locally and want to verify its checksum as well, pass `--require-source`.

<details>
<summary>Optional tools: re-running OCR and tracing the title ornament</summary>

- **OCR**: Requires Python 3, Poppler (`pdftoppm`), and Tesseract with Latin language data (`lat`). Run `python3 scripts/ocr.py --workers 4 && python3 scripts/assemble_ocr.py`. Existing page outputs are skipped automatically.
- **Ornament tracing**: The build uses the committed `tex/figures/title-ornament.pdf` directly. Re-tracing from `sources/e-rara/` additionally requires Pillow, NumPy, and Potrace.

</details>

## Contributing & Errata

Corrections to the Latin text, formulas, print anomalies, or figures are welcome—see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines (please include the original page number, section number, and scan reference).

## Credits & Licensing

- **Original work & fonts**: Euler's 1744 Latin text is in the public domain; the title ornament is from ETH-Bibliothek Zürich (Public Domain Mark); EB Garamond and Garamond-Math are licensed under SIL OFL 1.1.
- **Template**: Adapted from [Foadsf/vintage-latex](https://github.com/Foadsf/vintage-latex) (commit `5590119`), under CC BY-SA 4.0.
- **AI assistance**: Transcription, formula checking, and retypesetting were assisted by GPT-6, with earlier inventory and draft work assisted by GPT-5.6 Luna.
- **This repository**: Modern editorial notes, layout, and original figure code are licensed under [CC BY-SA 4.0](LICENSE); standalone scripts in `scripts/` are licensed under [MIT](LICENSES/MIT.txt). See [RIGHTS.md](RIGHTS.md) for details.
