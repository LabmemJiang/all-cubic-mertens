# Failure of the Mertens inequality in every cubic number field

**Kenan Jiang** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/all-cubic-mertens)

For every cubic field $K$, the upper limit of $|M_K(x)|/\sqrt{x}$ exceeds one. The proof treats both signatures with the same discriminant cutoff of 4,096. Below the cutoff, the computation uses integral bases, finite sums and certified sums over zeros for nine discriminants.

## Reproduce the calculations

Use Python with [python-flint 0.9.0](https://pypi.org/project/python-flint/0.9.0/). Keep both scripts in the same directory. The first checks the enumeration and finite witnesses. The second computes the zero sums. Run from the repository root.

```sh
python -B cubic_fields.py
python -B cubic_zeros.py
```

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
