<p align="center">
  <img src="https://github.com/alex-rawlings/lanfear/blob/main/logo/lanfear.png" alt="Logo" width="400">
</p>

LANFEAR is an orbit analysis software package for galaxy simulations: SCF/disc potentials, MPI-parallel orbit
integration, frequency analysis, and both deterministic and probabilistic orbit classification.

See the project [README](https://github.com/alex-rawlings/lanfear) for build instructions. Detailed API can be found in the sidebar.

Conventionally, the package is imported as `import lanfear as lf`.
It is divided into four main steps:

1. Load the system through the `ParticleSystem` interface.
2. Construct an analytical representation of the potential.
3. _Independently_ integrate the orbits of the chosen particles in the potential.
4. Classification of orbits using resonances into an orbital class:
* $\pi$-box, 
* boxlet, 
* y-tube, 
* x-tube (inner), 
* x-tube (outer),
* z-tube,
* rosette,
* irregular, 
* unclassified  

These may be condensed further into an orbital family (box, tube, irregular, or unclassified).

For full usage workflow, see the [usage](https://github.com/alex-rawlings/lanfear/wiki/usage) page in the sidebar.