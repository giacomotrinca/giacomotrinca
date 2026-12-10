<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Giacomo Trinca Cintioli — PhD researcher in statistical physics and mathematical physics at Sapienza University of Rome, working on HPC and stochastic optimization">
</p>

<p align="center">
  <a href="https://github.com/giacomotrinca"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-giacomotrinca-181717?logo=github&logoColor=white"></a>
  <a href="mailto:giacomo.trincacintioli@uniroma1.it"><img alt="Email" src="https://img.shields.io/badge/Email-giacomo.trincacintioli%40uniroma1.it-D14836?logo=gmail&logoColor=white"></a>
</p>

I work at the intersection of statistical physics, high-performance computing, and optimization. My PhD, at Sapienza University of Rome, is in statistical physics and mathematical physics; my current research covers vehicle routing under uncertainty and large-scale stochastic optimization. My background is in Monte Carlo simulations, molecular dynamics, and scientific software that runs on clusters.

## Works

<a href="https://github.com/giacomotrinca/isinglass">
  <img src="./assets/readme/isinglass-showcase.webp" width="100%" alt="Three Isinglass wallpapers: ember domain walls, violet critical Ising walls, and blue spin-glass walls">
</a>

[**Isinglass**](https://github.com/giacomotrinca/isinglass) is a GPU Random Field Ising Model that writes 4K wallpapers. One spin per simulated pixel, rendered as light through glass: domain walls, Barkhausen avalanches, and spin-glass textures come from the Monte Carlo state, not from a tiled texture.

Three regimes share one pipeline: finite-temperature Metropolis, T = 0 field ramps, and Edwards–Anderson bonds, with seven presets, 18 color themes, and reproducible seeds.

`Python` · `PyTorch` · `CUDA` · `statistical mechanics` · `MIT`

<a href="https://github.com/giacomotrinca/neo">
  <img src="./assets/readme/neo-hero.svg" width="100%" alt="NEO, a status bar and control center for Hyprland">
</a>

[**NEO**](https://github.com/giacomotrinca/neo) is a Hyprland status bar and control center built in QML with Quickshell. Workspaces, clock, tray, media and system status live in the bar; quick apps, switches, battery health and performance meters live in the control center.

The bar is three flat pills, the palette comes from one TOML file that also themes the rest of the desktop, and the interface follows the system locale in English or Italian.

`QML` · `Quickshell` · `Hyprland` · `MIT`

Other projects are private while they're in progress.

## Research

**Disordered systems & inference**  
Spin glasses and replica symmetry breaking (1RSB and full RSB); random lasers and photon glasses, including their glassy phase; belief propagation and the cavity method. Recent work: large-scale 2+4 p-spin random-laser simulations with parallel tempering, real replicas and finite-size scaling, plus GPU graph coloring on the sparse interaction network.

**Optimization & routing**  
My PhD thesis, *A Parallel Tempering Monte Carlo approach to Solve the Vehicle Routing Problem*, studies an open vehicle routing problem with time windows and compulsory nodes (OVRPTWCN) built from real-world LNG port data. The solver moves directly on routes and is benchmarked against an exact MILP (Gurobi) from 20 to 500 calls; at 500 calls it reaches a cost within about 4% of the certified optimum in roughly one sixtieth of the exact solver's time. The same simulations sample the ensemble of near-optimal plans, not just the best route. Broader work covers large-scale stochastic optimization, MILP, and metaheuristics.

**Scientific computing**  
Monte Carlo, molecular dynamics, and custom HPC pipelines in C/C++/CUDA and Python, with attention to profiling, reproducibility, and builds that survive a cluster.

## How I work

I take a real-world problem → model its dynamics → write code that solves those dynamics. The code should be readable first, reproducible second, and fast third.

## Toolbox

**Languages** — C · C++ · Python · Fortran  
**HPC** — MPI · OpenMP · CUDA · Slurm · CMake · Make · Linux  
**Analysis** — ROOT · matplotlib · R · MATLAB · SciPlot  
**ML & numerics** — PyTorch · JAX  
**Also** — LaTeX · GTK/Qt · TypeScript/npm · Hyprland/Wayland

## Now

- PhD in statistical physics and mathematical physics (Sapienza, 2024–)
- Exploring JAX for automatic differentiation in HPC
- Maintaining my Hyprland/Waybar dotfiles
- Reading about physics-informed hybrid metaheuristics

## Contact

Open to collaborations on VRP, HPC, and scientific software, or a good dotfiles argument.

- GitHub: [github.com/giacomotrinca](https://github.com/giacomotrinca)
- Email: [giacomo.trincacintioli@uniroma1.it](mailto:giacomo.trincacintioli@uniroma1.it)
