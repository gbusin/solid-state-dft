# Density-functional theory in practice with DFTK

Companion material for **Section 4.17 – Density-functional theory and the Kohn–Sham idea** of the
*Solid State Theory* lecture, used with **Problem sheet 9**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gbusin/solid-state-dft/blob/main/dft_with_dftk.ipynb)

The notebook `dft_with_dftk.ipynb` runs real Kohn–Sham calculations with the Julia package
[DFTK](https://docs.dftk.org):

| Part | Physics | Problem |
|------|---------|---------|
| A | Kohn–Sham loop for silicon: energy budget, total energy vs. eigenvalue sum, mixing, convergence | H1 |
| B | Born–Oppenheimer energy landscape (lattice constant, bulk modulus), Kohn–Sham band gap, switching off E_xc | H2 |
| C | Aluminium as a nearly free-electron metal, Thomas–Fermi screening length, charge sloshing | H3 |

## Running the notebook

### Option 1: Google Colab (nothing to install)
1. Click the *Open in Colab* badge above.
2. **Runtime → Change runtime type → Julia**.
3. **Runtime → Run all.** The first cell installs and compiles DFTK in its own environment. On Colab's
   free machines this takes about 15 minutes, so start it right away; the later cells are fast.
   After a runtime restart, run the first two cells again.

### Option 2: Your own computer
Install Julia ≥ 1.10 (e.g. with [juliaup](https://github.com/JuliaLang/juliaup)), then
```bash
git clone https://github.com/gbusin/solid-state-dft.git
cd solid-state-dft
julia --project=. -e "using Pkg; Pkg.instantiate()"
julia --project=. -e "using IJulia; notebook(dir=pwd())"
```
Alternatively, open the folder in VS Code with the Julia and Jupyter extensions.
The first cell of the notebook detects the `Project.toml` and uses this environment.

## Contents
```
dft_with_dftk.ipynb   the notebook (Julia kernel)
Project.toml          pinned Julia environment for local use
```
The problem sheet and the tutor solutions are distributed separately as PDFs.

## Notes
* Hartree atomic units throughout (1 Ha = 27.211 eV, 1 bohr = 0.529 Å).
* Pseudopotentials: GTH LDA (`cp2k.nc.sr.lda.v0_1.largecore.gth` from PseudoPotentialData.jl),
  4 valence electrons for Si and 3 for Al. They are downloaded automatically on first use.
* The default parameters are chosen so that the whole notebook runs in roughly 15 minutes on Colab
  (after the one-time installation).
  Converged production calculations need larger cutoffs and denser k-grids; problem H1.3 explores this.

## Credits
Notebook, problem sheet and solutions created with the assistance of Claude Opus 5.5 (Anthropic).
The calculations use [DFTK](https://docs.dftk.org) by the JuliaMolSim community.
