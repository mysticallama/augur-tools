# Augur negotiation and resource analysis tools

- `docs/index.html` is the website. GitHub Pages serves it from the `docs` folder.
- `writeup/tools.tex` is the LaTeX writeup. It compiles with XeLaTeX.

## Build the writeup

With Anaconda:

    conda env create -f environment.yml
    conda activate augur-tools
    cd writeup
    tectonic tools.tex

With a TeX distribution (MacTeX or MiKTeX):

    cd writeup
    latexmk tools.tex

The PDF lands in `writeup/build/`. The writeup uses Charter and Inter if they are installed, and falls back to TeX Gyre fonts otherwise.

## Preview the website

    cd docs
    python -m http.server 8000

Then open http://localhost:8000.
