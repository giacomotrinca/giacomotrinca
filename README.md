<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Giacomo Trinca Cintioli — PhD researcher in statistical physics and mathematical physics at Sapienza University of Rome, working on HPC and stochastic optimization">
</p>

<p align="center">
  <a href="https://github.com/giacomotrinca"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-giacomotrinca-181717?logo=github&logoColor=white"></a>
  <a href="mailto:giacomo.trincacintioli@uniroma1.it"><img alt="Email" src="https://img.shields.io/badge/Email-giacomo.trincacintioli%40uniroma1.it-D14836?logo=gmail&logoColor=white"></a>
  <a href="https://github.com/giacomotrinca/Curriculum"><img alt="Curriculum vitae" src="https://img.shields.io/badge/CV-academic%20%26%20industry-008080?logo=latex&logoColor=white"></a>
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
My research centers on spin glasses and replica symmetry breaking, from 1RSB to full RSB, and on random lasers and photon glasses, where the same glassy physics appears in a photonic setting. Belief propagation and the cavity method are the tools I use for both. Recently I have run large 2+4 p-spin random-laser simulations with parallel tempering, real replicas and finite-size scaling, using GPU graph coloring on the sparse interaction network.

**Optimization & routing**  
My PhD thesis, *A Parallel Tempering Monte Carlo approach to Solve the Vehicle Routing Problem*, studies an open vehicle routing problem with time windows and compulsory nodes (OVRPTWCN), on instances built from real-world LNG port data. The solver moves directly on routes and checks each proposal against the time windows; I benchmark it against an exact MILP (Gurobi) from 20 to 500 calls. At 500 calls it comes within about 4% of the certified optimum in roughly one sixtieth of the time the exact solver needs to prove its answer, and the same runs describe the ensemble of near-optimal plans, not only the best route. My broader interests are large-scale stochastic optimization, MILP and metaheuristics.

**Scientific computing**  
Most of this work becomes code: Monte Carlo and molecular dynamics, custom HPC pipelines in C/C++/CUDA and Python, profiling, reproducibility, and builds that survive a cluster.

## How I work

I start from a real-world problem, model its dynamics, and write the code that solves it. Readable first, reproducible second, fast third.

## Toolbox

**Languages** — C · C++ · Python · Fortran  
**HPC** — MPI · OpenMP · CUDA · Slurm · CMake · Make · Linux  
**Analysis & plotting** — ROOT · matplotlib · R · MATLAB · SciPlot  
**ML & numerics** — PyTorch · JAX  
**Desktop & docs** — LaTeX · GTK/Qt · TypeScript/npm · Hyprland/Wayland

## Now

- PhD in statistical physics and mathematical physics, Sapienza University of Rome (2024–)
- Writing up my thesis on parallel tempering for vehicle routing
- Exploring JAX for automatic differentiation in HPC
- Maintaining NEO and my Hyprland/Waybar setup

## Contact

Open to collaborations on disordered systems, vehicle routing, HPC, and scientific software. Dotfiles arguments welcome.

- GitHub: [github.com/giacomotrinca](https://github.com/giacomotrinca)
- CV: [github.com/giacomotrinca/Curriculum](https://github.com/giacomotrinca/Curriculum) — academic CV and one-page industry resume
- Email: [giacomo.trincacintioli@uniroma1.it](mailto:giacomo.trincacintioli@uniroma1.it)
