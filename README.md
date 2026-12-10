# geoclaw-bnpb

An unofficial, performance-optimized version of **GeoClaw** (Clawpack 5.14.0) with its SGN Boussinesq solver for dispersive tsunami propagation, prepared in a collaboration between KISTI (Korea Institute of Science and Technology Information) and BNPB (Badan Nasional Penanggulangan Bencana, Indonesia).

This is not the official release and is not maintained by the original authors. The model, its equations and the code it is built on are theirs:

- Berger, M. J., George, D. L., LeVeque, R. J., Mandli, K. T. (2011): The GeoClaw software for depth-averaged flows with adaptive refinement. *Advances in Water Resources*, 34, 1195–1206.
- Berger, M. J., LeVeque, R. J. (2023): Implicit adaptive mesh refinement for dispersive tsunami propagation. Preprint: https://arxiv.org/abs/2307.05816
- Original software and documentation: https://www.clawpack.org

## Requirements

- Fortran compiler and MPI: Intel oneAPI (`ifx`, `icx`, Intel MPI, MKL), AMD AOCC (`clang`, `flang`) with AOCL and Open MPI, or gfortran with Open MPI
- PETSc 3.23 or later, built with the same MPI (tested with 3.25.1)
- Python 3 with NumPy, to write the input files (see [docs/RUN.md](docs/RUN.md))
- git, make, pkg-config

## Build

All steps start from one directory, `build`:

```
mkdir build
cd build
```

### CPU targets

Vectorization flags, for PETSc and `xgeoclaw` alike:

| Toolchain | CPU | Flags |
|---|---|---|
| oneAPI | AVX (Ivy Bridge) | `-xAVX` |
| oneAPI | AVX2 (Haswell and later) | `-xCORE-AVX2` |
| oneAPI | AVX-512 (Skylake-SP and later Xeon) | `-xCORE-AVX512 -qopt-zmm-usage=high` |
| AOCC | Zen 3, AVX2 | `-march=znver3` |
| AOCC | Zen 4, AVX-512 | `-march=znver4` |
| AOCC | Zen 5, AVX-512 | `-march=znver5` |

### PETSc

#### Get the source code

```
git clone --branch v3.25.1 https://gitlab.com/petsc/petsc.git
cd petsc
```

#### Configure with oneAPI

```
./configure \
    PETSC_ARCH=intel-avx512 \
    --with-cc=mpiicx --with-cxx=mpiicpx --with-fc=mpiifx \
    --with-debugging=0 \
    --with-blaslapack-lib="-L$MKLROOT/lib/intel64 -lmkl_intel_lp64 -lmkl_sequential -lmkl_core" \
    --with-scalapack-include=$MKLROOT/include \
    --with-scalapack-lib="-L$MKLROOT/lib/intel64 -lmkl_scalapack_lp64 -lmkl_blacs_intelmpi_lp64" \
    --with-x=0 \
    COPTFLAGS="-O3 -xCORE-AVX512 -qopt-zmm-usage=high" \
    CXXOPTFLAGS="-O3 -xCORE-AVX512 -qopt-zmm-usage=high" \
    FOPTFLAGS="-O3 -xCORE-AVX512 -qopt-zmm-usage=high"
```

#### Configure with AOCC and AOCL

With Open MPI built by AOCC; `$AOCL_ROOT` is the AOCL install directory (not tested):

```
./configure \
    PETSC_ARCH=aocc-zen4 \
    --with-cc=mpicc --with-cxx=mpicxx --with-fc=mpif90 \
    --with-debugging=0 \
    --with-blaslapack-lib="-L$AOCL_ROOT/lib -lflame -lblis" \
    --with-scalapack-lib="-L$AOCL_ROOT/lib -lscalapack" \
    --with-x=0 \
    COPTFLAGS="-O3 -march=znver4" CXXOPTFLAGS="-O3 -march=znver4" FOPTFLAGS="-O3 -march=znver4"
```

#### Build

With oneAPI:

```
make PETSC_DIR=$PWD PETSC_ARCH=intel-avx512 all
make PETSC_DIR=$PWD PETSC_ARCH=intel-avx512 check
cd ..
```

### xgeoclaw

#### Get the source code

```
git clone https://github.com/vitduck/geoclaw-bnpb.git
```

#### Configure with oneAPI

From `build`:

```
export CLAW=$PWD/geoclaw-bnpb
export PETSC_DIR=$PWD/petsc
export PETSC_ARCH=intel-avx512
export CLAW_MPIFC=mpiifx
export MODULE_FLAG="-module "
export FFLAGS="-O3 -xCORE-AVX512 -qopt-zmm-usage=high -qopenmp"
export LFLAGS="-Wl,-rpath,$PETSC_DIR/$PETSC_ARCH/lib"
```

#### Configure with AOCC

From `build` (not tested):

```
export CLAW=$PWD/geoclaw-bnpb
export PETSC_DIR=$PWD/petsc
export PETSC_ARCH=aocc-zen4
export CLAW_MPIFC=mpif90
export MODULE_FLAG="-J"
export FFLAGS="-O3 -march=znver4 -fopenmp"
export LFLAGS="-Wl,-rpath,$PETSC_DIR/$PETSC_ARCH/lib"
```

#### Build

With the build script of the input bundle, delivered separately as `geoclaw_chile2010_sgn_linux_benchmark.tar.gz`, which writes `bin/xgeoclaw`:

```
tar -xzf geoclaw_chile2010_sgn_linux_benchmark.tar.gz
cd geoclaw_chile2010_sgn_linux_benchmark
chmod +x build.sh prepare_inputs.sh run_case.sh plot_case.sh env/*.sh
./build.sh
```

## Run

Input, run command, settings, output and a test case: [docs/RUN.md](docs/RUN.md).

## Licence

BSD 3-Clause, as in the original source (see `LICENSE`). The copyright of the original code stays with the Clawpack Developers. The changes in this repository are released under the same licence and are marked by the commit history: each commit names what it changes and when.
