# Overview

This (example) project focused on benchmarking GPU OpenMP-offloading performance, using a variety of preexisting benchmarks. This project used a variety of:
* [Benchmarks](https://github.com/taflynn/test_wiki/wiki/OpenMP-Offloading#benchmarks)
* [Compilers](https://github.com/taflynn/test_wiki/wiki/OpenMP-Offloading#compilers)
* [Compute systems](https://github.com/taflynn/test_wiki/wiki/OpenMP-Offloading#compute-systems)
* [Deployment](https://github.com/taflynn/test_wiki/wiki/OpenMP-Offloading#deployment)

# Benchmarks
This work used 6 benchmarking applications, all of which support OpenMP-offloading, whilst others offer also CUDA and HIP versions.

## [BabelStream](https://github.com/UoB-HPC/BabelStream)
A GPU port of the STREAMS benchmark

## [XSBench](https://github.com/ANL-CESAR/XSBench)
A neutron scattering kernels

## [RSBench](https://github.com/ANL-CESAR/RSBench)
A neutron scattering kernels

## [SU3Bench](https://gitlab.com/NERSC/nersc-proxies/su3_bench)
SU(3) kernels from QCD code

## [miniBUDE](https://github.com/UoB-HPC/miniBUDE)
Kernels from the BUDE protein simulation code

## [miniQMC](https://github.com/QMCPACK/miniqmc)
Kernels from the QMCPACK, quantum Monte Carlo code

# Compilers
## ARCHER2 - AMD
ARCHER2 is a Cray built system and so makes use of the Cray programming environment and so, along with it's AMD architecture has two current OpenMP-offload enable compilers:
* AMD
* Cray
## Cirrus - Nvidia
Cirrus supports several Nvidia GPU V100 nodes and so the OpenMP-offload enabled compilers are:
* Nvidia compilers (`nvc`, `nvc++`, `nvfortran`) - supplied via the Nvidia HPC-SDK (Software Developer Kit)
* GCC compilers
## EIDF - Nvidia
* Nvidia compilers (`nvc`, `nvc++`, `nvfortran`) - supplied via the Nvidia HPC-SDK (Software Developer Kit) [container image](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/nvhpc)

# Compute systems
This project relied on two traditional HPC systems Cirrus and ARCHER2, and a cloud platform: the Edinburgh International Data Facility (EIDF)
## [ARCHER2](https://docs.archer2.ac.uk/)
The UK National supercomputing service

## [Cirrus](https://docs.cirrus.ac.uk/)
An older Tier-2 system, which has a substantial number of Nvidia V100 GPUs.

## [EIDF](https://epcced.github.io/eidf-docs/)
A cloud platform focused on machine learning applications, with a GPU service that consists of both Nvidia A100 and H100 GPUs

# Deployment
## [SLURM](https://slurm.schedmd.com/documentation.html)
One of the traditional schedulers for submitting jobs to HPC systems.

## [Kubernetes](https://kubernetes.io/docs/home/)
Kubernetes is a system for managing cloud resources and deploying containerised applications. It is notorious for having a steep learning curve for beginners; however, for getting started on the EIDF GPU service, there are useful [getting started examples](https://epcced.github.io/eidf-docs/services/gpuservice/training/L1_getting_started/).
