# Development plan

## SPECFEM3D_GLOBE
last update: March, 2021


| Feature | Priority | Timeline | Status | Version |
----------|----------|----------|------|-----|
| Mars Sohl&Spoon model B  implementation | medium | Q1 2021 | [10%] :wrench: | version 8.0 |
| ShakeMap PGV/PGA | medium | Q1 2021 | [%50] :wrench: | version 8.0 |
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

status  |legend|
--------|------|
:heavy_check_mark: | done |
:thumbsup: | agree, would be nice to have |
:wrench: | work in progress... |
:cloud_with_rain: | waiting for sunnier days |
:zzz: | hibernating |
