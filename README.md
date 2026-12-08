# ICMC Thesis Template

A LaTeX thesis/dissertation template based on the `icmc` class (`packages/icmc.cls`, built on `abnTeX2`).

## Structure

- `main.tex`: Document entry point, metadata, abstracts, and chapter includes.
- `chapters/`: Individual chapter files (`introduction.tex`, `background.tex`, `related.tex`, `methodology.tex`, `experiments.tex`, `schedule.tex`, `appendix.tex`).
- `bibliography.bib`: BibTeX references.
- `packages/`: ICMC class, ABNT bibliography style, cover PDFs, and fonts.

## Compilation

This project is compiled with **VimTeX** using its default backend, **`latexmk`** with **`pdflatex`** and **`bibtex`** (no custom `.latexmkrc` or XeLaTeX/LuaLaTeX configuration is required).

### In Vim / Neovim (VimTeX)
Open `main.tex` and use:
- `\ll` — Start/stop continuous compilation (`latexmk -pdf`)
- `\lv` — Open/focus the compiled PDF
- `\lc` — Clean auxiliary build files

### From the Command Line
```sh
latexmk -pdf main.tex
```

To clean generated auxiliary files:
```sh
latexmk -C
```
