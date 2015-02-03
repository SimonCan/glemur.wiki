# Introduction
GLEMuR is a finite difference Lagrangian code which uses mimetic differential operators and runs on Nvidia GPUs. GLEMuR stands for Gpu-based Lagrangian mimEtic Magnetic Relaxation. Its main purpose is to study the relaxation of magnetic relaxation in environments of zero resistivity and viscosity.

GLEMuR is not a general purpose equation solver, neither are the full magnetohydrodynamics equations implemented. For such problem refer to other numerical codes.


# Quick Start
### Requirements
* Nvidia graphic cards with computing capability [3.0 or higher](https://developer.nvidia.com/cuda-gpus)
* [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads)
* C++ compiler
* Fortran compiler
* Make

optional, but strongly recommended:
* Python
* Paraview
* Bash

### Setup the code
1. Obtain GLEMuR from its repository:
`git clone ssh://git@github.com/SimonCan/glemur.git`
This creates the directory `glemur` with its source files.

2. Add the binary and python diroctories to your PATH and PYTHONPATH environmental variable:
`export PATH=$PATH:glemur/bin`,
`export PATH=$PYTHONPATH:glemur/python`
If you are using anything else then bash add the paths accordingly.

3. Compile the GLEMuR within the `glemur/src` directory by simply typing `make`.

4. Create the directory `data`.

5. Run the code with `./glemur`


# Advanced setup and visualization
* Tidy up your simulation directory structure.
* Simulation parameters.
* Creating own the initial conditions.


# Code internals
* Time stepping.
* Boundary conditions.
* Mimetic operators.

