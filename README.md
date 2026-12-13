<h1 align="center">Dassault Simulia Xflow 2024 - CFD Simulation Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-4c9a2a?style=flat" alt="Version v1.0"></p>
​
<p align="center"><i>Dassault Simulia Xflow 2024 - computational fluid dynamics, Lattice Boltzmann solver, GPU-accelerated aerodynamics, particle-based free surface flows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Dassault Simulia Xflow 2024 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup and Launch</h2>

<p align="center">
  <a href="https://ozkanwawan.github.io/dassault-simulia-xflow-2024/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Dassault Simulia Xflow 2024 is a CFD simulation tool built on a Lattice Boltzmann solver for Windows.
* On day one you load a geometry, pick a fluid domain, and launch a GPU-accelerated flow run.
* Press Start and the solver converges in the background while you watch pressure and velocity fields update live.

## First 3 clicks

1. Click File > New Project and choose a template such as External Aerodynamics or Free Surface Flow.
2. Click Geometry > Import and load your CAD or STL file, then set the bounding box in the Domain panel.
3. Click Simulation > Run (or press F5) to start the Lattice Boltzmann solve on your GPU.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New project |
| Ctrl+O | Open project |
| Ctrl+S | Save project |
| Ctrl+Shift+S | Save project as |
| F5 | Start or resume simulation |
| F6 | Pause simulation |
| F7 | Stop simulation |
| Ctrl+G | Open GPU solver settings |
| Ctrl+L | Toggle legend and color map |
| Ctrl+Shift+C | Capture current view to clipboard |

## Next steps

* **Refine the mesh** - open the Lattice settings and raise resolution near walls for sharper boundary layers.
* **Add a probe** - place point monitors on the model to log pressure and velocity during the run.
* **Export results** - write field data to VTK or CSV from the Post-processing tab for external analysis.

## FAQ

### How does the Lattice Boltzmann solver differ from a traditional finite-volume CFD run?
It advances particle distributions on a lattice instead of solving pressure-coupled Navier-Stokes equations, so meshing a complex geometry takes minutes rather than hours.
​
### Can I run Xflow 2024 on a laptop GPU?
Yes, the GPU solver supports consumer NVIDIA cards, though large aerodynamics cases benefit from workstation-class memory.

### What happens if a simulation diverges?
Lower the time step in Solver Settings, check your inlet and outlet boundary conditions, and confirm the domain bounding box fully encloses the geometry.

## Notes

Dassault Simulia Xflow is a trademark of Dassault Systemes Simulia Corp. This page is an independent quick-start reference and is not affiliated with or endorsed by Dassault Systemes.

<!-- m:ed6ef1c28e -->

