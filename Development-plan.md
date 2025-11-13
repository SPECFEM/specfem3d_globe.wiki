# Development plan

## SPECFEM3D Globe
last update: November, 2023


| Feature | Priority | Timeline | Status | Version |
----------|----------|----------|------|-----|
| **Models** |
| EMC models | medium | Q4 2023 | [100%] :heavy_check_mark: | version 8.1 |
| Mars Sohl&Spoon model B  implementation | medium | Q1 2022 | [50%] :wrench: |  |
| **Code / Features** |
| ShakeMap PGV/PGA | medium | Q2 2022 | [50%] :wrench: |  |
| add dynamic allocation, remove static compilation | medium | Q1 2022 | [100%] :heavy_check_mark: | version 8.0 |
| adding Sponge ABC layers | medium | Q2 2022 | [100%] :heavy_check_mark: | version 8.0 |
| **I/O** |
| ADIOS complete post-process tools | medium | - | :cloud_with_rain: |
| **Time schemes** |
| higher-order time scheme symplectic | low | - | - |
| **GPU version** |
| HIP version | medium | Q1 2021 | [100%] :heavy_check_mark: | version 8.0 |
| CUDA-aware MPI | medium | Q1 2021 | [100%] :heavy_check_mark: | version 8.0 |
| smoothing on GPU | medium | Q1 2022 | [100%] :heavy_check_mark: | version 8.0
| CUDA improvements: <ul><li>combine R_xz,R_xy,../epsilondev_xx,..;</li><li>comment() for ruby kernels;</li><li>compute_add_sources() without memcpy at each step;</li><li>decrease register usage in crust_mantle_..kernel;</li><li>use 2. compute stream for 2 passes inner/outer elements;</li><li>use event synchronization rather than stream sync;</li><li>use float4 for d.x,d.y,d.z,d.w and use as 3D x/y/z arrays</li></ul> | medium | - | :cloud_with_rain: |

***

| Issue | Priority | Timeline | Status |
----------|----------|----------|------|
| check MPS GPU with simultaneous runs   | medium | - | [0%] :cloud_with_rain: |

***


### Version history
- version 8.1, November 2023:<br>
Daniel Peter, Julien Thurin, Lucas Sawade.
  * adds EMC model support; minor fixes and code improvements; updates ADIOS2 and LIBXSMM calls


- version 8.0, March 2023:<br>
Wolfgang Bangerth, Stephen Beller, Ebru Bozdag, Caio Ciardelli, Congyue Cui, Armando Espindola-Carmona, Rene Gassmoeller, Sunny Gogar, Leopold Grinberg, Quancheng Huang, Elodie Kendall, Wenjie Lei, Amanda McPherson, Yellapragada Meenakshi, Ridvan Orsvuran, Daniel Peter, Norbert Podhorszki, S.T.G. Raghukanth, Eduardo Valero Cano.
  * support for new Earth, Moon & Mars models
  * ADIOS2 file I/O support
  * GLL models for azimuthal anisotropy & Q
  * LDDRK on GPU support
  * Laplacian smoothing 
  * monochromatic source time functions, sponge absorbing boundaries, steady-state kernels 
  * mesh cut-off
  * seismogram down-sampling 
  * non-static compilation



## Continuous testing

[**Github Actions**](https://github.com/SPECFEM/specfem3d_globe/actions)<br>
![Workflow](https://github.com/SPECFEM/specfem3d_globe/actions/workflows/CI.yml/badge.svg)
<br>
OS: Linux (Ubuntu-latest 20.04, Ubuntu 18.04), MacOS (v10.15 Catalina)<br>

- for Pull requests:
  - Intel OneAPI compiler latest (2021.3.0)
  - make
  - make tests


[**Buildbot**](http://specfem3d-globe-buildbot.princeton.edu/waterfall)<br>
OS: Linux (Springdale Linux release 6.10)<br>
compiler: GCC, Intel (v13.0), CUDA (v5.5)<br>

- for Pull requests:
  - make  
  - make --with-mpi  
  - make --enable-double-precision
  - make --with-cuda=cuda5  
  - make (w/ Intel)


- nightly builds:
  - regional_Greece_small


[**Travis-CI**](https://app.travis-ci.com/github/SPECFEM/specfem3d_globe)<br>
[![Build Status](https://app.travis-ci.com/SPECFEM/specfem3d_globe.svg?branch=devel)](https://app.travis-ci.com/SPECFEM/specfem3d_globe)
<br>
Architecture: IBM Power, ARM<br>
OS: Linux (Ubuntu 18.04 Bionic)<br>
- for Pull requests:
  - 19 different tests compile and run a limited number of timesteps
  - tests MPI version
  - tests vectorization
  - tests single & double precision
  - tests NGLL 5 & NGLL 6
  - tests CMTSOLUTION & FORCESOLUTION source
  - tests Newmark & LDDRK time scheme
  - tests OpenMP version
  - tests OpenCL version
  - tests Earth, Mars, Moon setups


[**Azure Pipelines**](https://dev.azure.com/danielpeter22/SPECFEM3D_GLOBE/_build)<br>
[![Azure Status](https://dev.azure.com/danielpeter22/SPECFEM3D_GLOBE/_apis/build/status/geodynamics.specfem3d_globe?branchName=devel)](https://dev.azure.com/danielpeter22/SPECFEM3D_GLOBE/_build/latest?definitionId=2&branchName=devel)<br>
OS: Linux (Ubuntu-latest 20.04, Ubuntu 18.04)<br>
- for Pull requests:
  - compilation tests for GCC 7/9/10
  - compilation tests for CUDA 10/11



[**Code coverage**](https://app.codecov.io/gh/SPECFEM/specfem3d_globe)<br>
[![codecov](https://codecov.io/gh/SPECFEM/specfem3d_globe/branch/devel/graph/badge.svg)](https://codecov.io/gh/SPECFEM/specfem3d_globe)
<br>
  - integrated through travis tests
  - includes only CPU code tests

**Jenkins**<br>
OS: Linux (Ubuntu 16.04.7 LTS)<br>
compiler: GCC (v5.4.0), CUDA (v10.1)<br>
hardware: CPU Intel(R) Xeon(R) CPU E5-2680 v3, GPU Tesla K40c<br>

- for Pull requests:
  - make tests
  - example regional_Greece_small GPU
  - example global_small GPU
  - example mars_regional GPU
  - example ADIOS1 regional_Greece_small GPU
  - example ADIOS1 regional_Greece_small kernel GPU
  - example ADIOS1 regional_Greece_small kernel undo_att GPU
  - example ADIOS2 regional_Greece_small GPU
  - example ADIOS2 regional_Greece_small kernel GPU
  - example ADIOS2 regional_Greece_small kernel undo_att GPU
  - example regional_Greece_small OpenCL
  - example regional_Greece_small LDDRK GPU
  - example regional_sgloberani GPU
  - example moon_global GPU
  - example noise GPU
  - example 2-sources (switched ordering) regional_Greece_small GPU
  - example point_force GPU

***


status  |legend|
--------|------|
:heavy_check_mark: | done |
:thumbsup: | agree, would be nice to have |
:wrench: | work in progress... |
:cloud_with_rain: | waiting for sunnier days |
:zzz: | hibernating |
