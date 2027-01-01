<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Giacomo Trinca Cintioli, PhD researcher in statistical physics and mathematical physics at Sapienza University of Rome">
</p>

<p align="center">
  <a href="mailto:giacomo.trincacintioli@uniroma1.it"><img alt="Email" src="https://img.shields.io/badge/Email-giacomo.trincacintioli%40uniroma1.it-D14836?logo=gmail&logoColor=white"></a>
  <a href="https://github.com/giacomotrinca/Curriculum/blob/master/dist/cv-academic.pdf"><img alt="Academic CV (PDF)" src="https://img.shields.io/badge/CV-academic-008080?logo=latex&logoColor=white"></a>
  <a href="https://github.com/giacomotrinca/Curriculum/blob/master/dist/cv-industry.pdf"><img alt="Industry resume (PDF)" src="https://img.shields.io/badge/CV-industry-008080?logo=latex&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/giacomo-trinca-cintioli-891a12135"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-profile-0A66C2"></a>
</p>

Hi, I'm Giacomo, a physicist in Rome. I'm finishing a PhD at Sapienza, where I take methods built for disordered magnets and use them on vehicle routing: which ship goes where, in what order, and within which time window.

Most of my days go into Monte Carlo code, in C++ and CUDA when it has to be fast and in Python for the rest. When I'm not simulating spins for research, I turn them into wallpapers, rebuild my desktop, or put a new system on my e-ink tablet.

## Works

<a href="https://github.com/giacomotrinca/boox-aosp">
  <img src="./assets/readme/boox-aosp-showcase.webp" width="100%" alt="Boox AOSP, Onsager kernel 7.4. Three pages of the tablet: the start, with the word Onsager made of spins, the home with an Ising model behind the clock, and a paper underlined and signed by hand">
</a>

### [Boox AOSP](https://github.com/giacomotrinca/boox-aosp)

Android 17, built from Google's sources, for an e-ink tablet that left the factory with Android 11. A generic Android image knows nothing about an e-ink panel, so I rebuilt that part: partial updates, the front light, and ink that follows the pen.

The interface is drawn for paper, with lines, whole pages and no animations. Its main app, Carta, keeps notebooks, PDFs, EPUBs and comics together, and can share a PDF with my signature on it. The picture behind the clock is an Ising model, simulated on the tablet.

The next step is Onsager, a Linux 7.4 kernel with my own drivers for the panel, the pen and the battery, in place of the Linux 4.19 of the factory. Android 17 already starts on it. It is under trial, until Wi-Fi, sound and front light work too.

It runs on one model, the Onyx Boox Max Lumi 2, and it is the system I use on mine.

`Android` · `C++` · `Java` · `Kotlin` · `Apache 2.0`

<a href="https://github.com/giacomotrinca/isinglass">
  <img src="./assets/readme/isinglass-showcase.webp" width="100%" alt="Three Isinglass wallpapers: ember domain walls, violet critical Ising walls, and blue spin-glass walls">
</a>

### [Isinglass](https://github.com/giacomotrinca/isinglass)

Wallpapers made by a physics simulation. Isinglass runs a Random Field Ising Model on the GPU and renders the result as light through glass, so the domain walls, avalanches and spin-glass textures you see are the actual Monte Carlo state.

It comes with seven presets and 18 color themes, and goes up to 4K. A 720p frame takes about a second on an RTX 3060. It also runs on a CPU, if you're patient.

`Python` · `PyTorch` · `CUDA` · `MIT`

<a href="https://github.com/giacomotrinca/neo">
  <img src="./assets/readme/neo-showcase.webp" width="100%" alt="Screenshots of NEO: the Controls and System tabs of the control center, the calendar with the weather, and the power menu">
</a>

### [NEO](https://github.com/giacomotrinca/neo)

The desktop shell I run on my laptop: a status bar and control center for Hyprland, redesigned in December 2026. The bar is three capsules, with workspaces, clock and status. The control center has tabs for controls, media, system and notifications, and Wi-Fi, Bluetooth, calendar and power get their own panels.

All the colors come from one TOML file, which also themes Hyprland, the terminal, fish and KDE apps. The interface is in English or Italian, depending on your locale, and works from the keyboard too.

`QML` · `Quickshell` · `Hyprland` · `MIT`

My other projects are private while I work on them.

## Research

**Vehicle routing as a physics problem**  
My PhD thesis is *A Parallel Tempering Monte Carlo approach to Solve the Vehicle Routing Problem*, supervised by Federico Ricci-Tersenghi. I work on an open routing problem with time windows and compulsory stops, on instances built from real LNG port data, and I want to know what makes an instance hard, beyond its size.

The sampler moves directly on routes. I compare it with an exact solver (a MILP in Gurobi) from 20 to 500 port calls. At 500 calls it gets within about 4% of the certified optimum, in roughly one sixtieth of the time the exact solver needs to prove its answer. The same runs also show what the other near-optimal plans look like, which helps when the best one falls through.

**Spin glasses and random lasers**  
This is where I come from. In a random laser, light modes interact through disorder much like spins in a glass, so the same tools apply: replica symmetry breaking, the cavity method, belief propagation. I started with CUDA simulations for my master's thesis. More recently I have run large 2+4 p-spin simulations with parallel tempering, using graph coloring to update the sparse interaction network on the GPU.

**Before the PhD**  
I spent a year at CNR-Nanotec in Lecce (2022–2023) writing research software for LifeWatch, a European infrastructure for biodiversity and ecosystem research. Earlier, in a nanophotonics lab at Sapienza, I measured single-photon sources and did the Bayesian statistics on the photon counts.

## Toolbox

**Languages:** C, C++, Python, Fortran, Bash, QML  
**HPC:** CUDA, MPI, OpenMP, Slurm, CMake, Make  
**Numerics and ML:** PyTorch, JAX, Gurobi  
**Analysis and plotting:** R, MATLAB, Mathematica, ROOT, matplotlib, SciPlot  
**Desktop and docs:** Linux, Hyprland/Wayland, GTK/Qt, TypeScript, LaTeX

## Now

- Writing up the thesis
- Trying out JAX for automatic differentiation on HPC code
- Living with Boox AOSP every day and fixing what gets in the way
- Polishing NEO after the redesign

## Get in touch

Write to me at [giacomo.trincacintioli@uniroma1.it](mailto:giacomo.trincacintioli@uniroma1.it) about disordered systems, routing problems or scientific code, in Italian or English. For bugs and ideas, open an issue on [Boox AOSP](https://github.com/giacomotrinca/boox-aosp/issues), [Isinglass](https://github.com/giacomotrinca/isinglass/issues) or [NEO](https://github.com/giacomotrinca/neo/issues).

Away from the keyboard: guitar and piano, chess, tennis, cycling, and Dungeons & Dragons. Arguments about dotfiles are always welcome.
