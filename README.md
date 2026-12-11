# Approximating a Hanging String by Infinitely Many Pendulums

📄 **[Read the full document (PDF)](infinite-pendulums-continuum-approximation.pdf)**

*Original title: Aproximación de una cuerda por infinitos péndulos de longitud infinitesimal.*

**Authors:** Cesc Barrera Serra and Ernest J. Redolat

**From a chain of $n$ coupled pendulums to the continuous hanging string: Lagrangian mechanics, the continuum limit, Bessel functions and numerical simulation.**

Course project for the Engineering Physics degree at UPC (April 2026).

## Contents

- **The discrete system:** $n$ pendulums of mass $M/n$ and length $L/n$, connected end to end, the first one fixed, with no friction. The equations of motion come from the Lagrangian formalism.
- **The continuum limit** $n \to \infty$, which describes a continuous string with mass and finite length. The equation of motion is derived from the principle of least action.
- **Solving the PDE:** separation of variables leads to Bessel functions. The work then covers the normal modes, the orthogonality of the solutions and the determination of the coefficients.
- **Practical implementation:** numerical interpolation and differentiation.
- **Simulations of the discrete system:**
  - the linear case (small angles), with normal modes;
  - the nonlinear case, with equilibrium analysis, Poincaré sections, KAM tori and the onset of disorder.

## Authorship

Joint work by **Cesc Barrera Serra** and **Ernest J. Redolat**.

- Cesc Barrera: Lagrangian formulation, continuum limit and analytical solution with Bessel functions.
- Ernest J. Redolat: MATLAB simulations (the code is included in the appendix of the document).

## Repository structure

| Path | Content |
|---|---|
| `infinite-pendulums-continuum-approximation.pdf` | Full document (in Spanish) |
| `src/main.tex` | LaTeX source, with the MATLAB code in the appendix |
| `src/*.png`, `src/*.jpg` | Figures |

## Building the PDF

From `src/`:

```bash
pdflatex main.tex
pdflatex main.tex
```
