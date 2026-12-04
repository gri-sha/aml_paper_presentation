# Presentation

Compiler: **XeLaTeX** (fonts are loaded with `fontspec`).

```sh
xelatex -output-directory=out main.tex
```

Output: `out/main.pdf`.

Fonts are bundled in `fonts/` (Fira Sans `.otf`, Fira Code `.ttf`) and loaded by path,
so nothing has to be installed. Compile from the repo root, because the path `fonts/` is
relative to the folder you run `xelatex` in.

Fira Sans and Fira Code are licensed under the SIL Open Font License 1.1, which allows
bundling them. Keep a copy of the license (`fonts/OFL.txt`) next to them.

## Structure

- `main.tex`: preamble, colours, title slide, and one `\input` per part
- `sections/01-introduction.tex`: part 1, introduction and background
- `sections/02-method-part-1.tex`: part 2
- `sections/03-method-part-2.tex`: part 3
- `sections/04-experiments.tex`: part 4, experiments and conclusions
- `fonts/`: font files used by `main.tex`
- `img/`: images (`\graphicspath` points here)
