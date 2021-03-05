# Development plan

## SPECFEM3D_GLOBE
last update: March, 2021


| Feature | Priority | Timeline | Status | Version |
----------|----------|----------|------|-----|
| Mars Sohl&Spoon model B  implementation | medium | Q1 2021 | [10%] :wrench: | version 8.0 |
| ShakeMap PGV/PGA | medium | Q1 2021 | [50%] :wrench: | version 8.0 |
| HIP version | medium | Q1 2021 | [50%] :wrench: | version 8.0 |
| smoothing on GPU     | medium | - | :cloud_with_rain: :thumbsup: |
| add dynamic allocation, remove static compilation | medium | Q2 2021 | :thumbsup: |
| ADIOS complete post-process tools | medium | - | :cloud_with_rain: |
| CUDA improvements: <ul><li>combine R_xz,R_xy,../epsilondev_xx,..;</li><li>comment() for ruby kernels;</li><li>compute_add_sources() without memcpy at each step;</li><li>decrease register usage in crust_mantle_..kernel;</li><li>use 2. compute stream for 2 passes inner/outer elements;</li><li>use event synchronization rather than stream sync;</li><li>use float4 for d.x,d.y,d.z,d.w and use as 3D x/y/z arrays</li></ul> | medium | - | :cloud_with_rain: |
| higher-order time scheme symplectic | low | - | - |

***

| Issue | Priority | Timeline | Status |
----------|----------|----------|------|
| check MPS GPU with simultaneous runs   | medium | - | [0%] :cloud_with_rain: |

***

## Continuous testing

[**Github Actions**](https://github.com/geodynamics/specfem3d_globe/actions)<br>
![Workflow](https://github.com/geodynamics/specfem3d_globe/actions/workflows/CI.yml/badge.svg)
<br>
OS: Linux (Ubuntu-latest 20.04, Ubuntu 16.04), MacOS (v10.15 Catalina)<br>
- for Pull requests: 
  - make

[**Buildbot**](http://specfem3d-globe-buildbot.princeton.edu/waterfall)<br>
OS: Linux (Springdale Linux release 6.10)<br>
compiler: GCC, Intel (v13.0), CUDA (v5.5)

- for Pull requests:
  - make  
  - make --with-mpi  
  - make --enable-double-precision
  - make --with-cuda=cuda5  
  - make (w/ Intel) 

- nightly builds:
  - regional_Greece_small


[**Travis-CI**](https://travis-ci.org/github/geodynamics/specfem3d_globe)<br>
[![Build Status](https://travis-ci.org/geodynamics/specfem3d_globe.svg?branch=devel)](https://travis-ci.org/geodynamics/specfem3d_globe)
<br>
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

[**Code coverage**](https://app.codecov.io/gh/geodynamics/specfem3d)<br>
[![codecov](https://codecov.io/gh/geodynamics/specfem3d_globe/branch/devel/graph/badge.svg)](https://codecov.io/gh/geodynamics/specfem3d_globe)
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
