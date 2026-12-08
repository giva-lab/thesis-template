# ICMC Thesis Template

A LaTeX thesis/dissertation template based on the `icmc` class (`packages/icmc.cls`, built on `abnTeX2`).

## Structure

- `main.tex`: Document entry point, metadata, abstracts, and chapter includes.
- `chapters/`: Individual chapter files (`introduction.tex`, `background.tex`, `related.tex`, `methodology.tex`, `experiments.tex`, `schedule.tex`, `appendix.tex`).
- `bibliography.bib`: BibTeX references.
- `packages/`: ICMC class, ABNT bibliography style, cover PDFs, and fonts.

## Compilation

This project is compiled with **`latexmk`**, **`pdflatex`** and **`bibtex`**.

### From the Command Line
```sh
latexmk -pdf main.tex
```

To clean generated auxiliary files:
```sh
latexmk -C
```
