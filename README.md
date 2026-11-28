# The Hurwitz Stability Dichotomy of Immanant Polynomials over the Hermitian Positive Semidefinite Cone

**Author:** Lluis Eriksson (ORCID: [0009-0006-7494-9040](https://orcid.org/0009-0006-7494-9040), `editor@airr.science`)  
**Repository:** `https://github.com/lluiseriksson/immanant-hurwitz-stability` (`v1.0.0`)  
**Licenses:** Manuscript `CC-BY-4.0` · Verification & plotting code `MIT`

## Contents

- `paper/main.tex`, `paper/references.bib`, `paper/main.pdf`: Full `amsart` manuscript proving Theorems 1–4 and presenting Conjectures A–B.
- `paper/figures/`: Vector PDF figures (`fig1_zero_loci.pdf`, `fig2_phase_diagram.pdf`, `fig3_schur_saturation.pdf`).
- `code/verify_immanant_hurwitz.py`: Deterministic exact symbolic (`sympy`) and rational (`fractions.Fraction`) verification suite plus adversarial numerical stress-tests.
- `code/generate_figures.py`: Reproducible figure generator.
- `tests/test_immanant_hurwitz.py`: `pytest` verification suite.

## Reproducing All Verifications and Figures

```bash
python code/verify_immanant_hurwitz.py
python code/generate_figures.py
pytest -v tests/test_immanant_hurwitz.py
```

Compiling the manuscript from `paper/`:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```
