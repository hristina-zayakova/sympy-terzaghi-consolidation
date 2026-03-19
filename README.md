# A SymPy Approach to Terzaghi's Consolidation Theory
 
Symbolic and numerical treatment of Terzaghi's one-dimensional consolidation
equation using Python and SymPy.
 
## Overview
 
Terzaghi's 1D consolidation theory describes how saturated soils settle over
time under load, as excess pore water pressure gradually dissipates. This
notebook presents the full mathematical derivation of the governing PDE —
from Darcy's law and continuity principles through to the Fourier series
solution — and then implements two approaches in Python: a direct numerical
computation and a SymPy-based symbolic derivation using separation of variables.
Both solutions are used to plot pore pressure distribution across the soil
stratum at multiple time steps.
 
## Technologies
 
- Python 3.x
- SymPy — symbolic mathematics
- NumPy — numerical computation
- Matplotlib — visualization
 
## Project Structure
 
```
notebooks/   - main Jupyter notebook with derivation and implementation
images/      - consolidation schematic (boundary conditions diagram)
```
 
## What the Notebook Covers
 
- Derivation of the consolidation PDE from first principles (Darcy flux,
  porosity, void ratio)
- Analytical solution via separation of variables and Fourier sine series
- Direct numerical implementation of the pore pressure function u(t, z)
- SymPy-based symbolic approach: solving the ODE system, applying boundary
  and initial conditions, computing Fourier coefficients
- Comparison of results from both approaches
- Pore pressure vs. depth plots at t = 0, 10, 30, 100 and 365 days
 
## Notes
 
Completed as part of the Math Concepts for Developers course at SoftUni.  
The project bridges classical geotechnical theory with contemporary Python
data science tooling.
