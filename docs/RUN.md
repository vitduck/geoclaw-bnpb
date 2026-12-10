# Running the Chile 2010 benchmark

The benchmark is the GeoClaw Chile 2010 tsunami case with the SGN Boussinesq solver, packed as a Linux input bundle. It uses `bin/xgeoclaw` built from this repository (see [README](../README.md)).

## Bundle

Unpacked in `build`, next to `geoclaw-bnpb`, by the [README](../README.md) build:

```
geoclaw_chile2010_sgn_linux_benchmark/
├── README.html
├── Makefile
├── build.sh                 # build bin/xgeoclaw
├── prepare_inputs.sh        # write the .data input files (Python only)
├── run_case.sh              # run one case with MPI
├── plot_case.sh             # plots with VisClaw
├── data/
│   ├── etopo10min120W60W60S0S.asc
│   └── dtopo_usgs100227.tt3
├── common/
│   ├── setrun_base.py       # Chile SGN settings, data paths of the bundle
│   └── setplot.py
├── env/
│   ├── setenv_sgn_linux.sh
│   ├── petscMPIoptions
│   ├── requirements.txt
│   └── install_ubuntu.sh
└── cases/
    ├── original/
    ├── r20/
    ├── r30/
    ├── r60/
    └── r120/
```

## Inputs

Python writes the `.data` input files of each case; the build and the run do not use it.

### Data and cases

| File | Use |
|---|---|
| `data/etopo10min120W60W60S0S.asc` | bathymetry and topography, 10 arc-minutes |
| `data/dtopo_usgs100227.tt3` | sea-floor deformation of the earthquake (USGS) |
| `cases/<case>/32412_notide.txt` | observed sea level at DART buoy 32412, for comparison |

The five cases differ only in the refinement ratio from level 2 to level 3:

| Case | `refinement_ratios` | Level 3 spacing | Simulated time |
|---|---|---|---|
| `original` | `[2, 6]` | 1/6° = 10′ | 32,400 s |
| `r20` | `[2, 20]` | 1/20° = 3′ | 32,400 s |
| `r30` | `[2, 30]` | 1/30° = 2′ | 32,400 s |
| `r60` | `[2, 60]` | 1/60° = 1′ | 32,400 s |
| `r120` | `[2, 120]` | 1/120° = 0.5′ | 32,400 s |

Shared by all cases:

```
domain          lon/lat [-120, -60] x [-60, 0]
base grid       30 x 30, AMR up to level 3
equations       SGN (bouss_equations = 2), num_eqn = 5
solver          PETSc (bouss_solver = 3), bouss_min_depth = 20 m
gauge           32412
output          18 frames + initial frame = 19
```

### Input files

Python environment with NumPy and Matplotlib:

```
conda create -n geoclaw python numpy matplotlib -y
conda activate geoclaw
```

Link the Python packages of this repository, once after cloning:

```
cd geoclaw-bnpb/clawpack
for p in clawutil visclaw amrclaw geoclaw; do ln -s ../$p/src/python/$p $p; done
cd ../..
```

Environment of the bundle, with the environment of the [README](../README.md) build:

```
cd geoclaw_chile2010_sgn_linux_benchmark
source env/setenv_sgn_linux.sh
```

Input files of all cases:

```
./prepare_inputs.sh
```

## Run

From the bundle, with the environment of the [README](../README.md) build:

```
cd geoclaw_chile2010_sgn_linux_benchmark
source env/setenv_sgn_linux.sh
```

Run, with an unlimited stack (`r20` crashes at the 8 MB default):

```
ulimit -s unlimited
BOUSS_MPI_PROCS=1 OMP_NUM_THREADS=15 ./run_case.sh original
```

Start with `original`, then `r20`. `r60` and `r120` are much more expensive; run one case at a time.

## Settings

| Variable | Default | Can change | Condition |
|---|---|---|---|
| `BOUSS_MPI_PROCS` | `2` | yes | number of MPI ranks; no rebuild needed |
| `OMP_NUM_THREADS` | `1` | yes | OpenMP threads per rank |
| `MPIEXEC_EXTRA_ARGS` | empty | yes | extra launcher options, e.g. `--hostfile /path/to/hostfile` |
| `CLAW_MPIEXEC` | `mpiexec` | yes | launcher of the MPI that PETSc was built with |
| `PETSC_OPTIONS` | `env/petscMPIoptions` | no | solver options; changing them changes the results |

Rank 0 runs GeoClaw with `OMP_NUM_THREADS` threads; the other ranks only take part in the PETSc solve.

Multi-node, oneAPI (Intel MPI), 4 nodes × 8 ranks:

```
export BOUSS_MPI_PROCS=32
export MPIEXEC_EXTRA_ARGS="-f /path/to/hostfile -ppn 8"
./run_case.sh r20
```

```
node01
node02
node03
node04
```

Multi-node, Open MPI (AOCC), 4 nodes × 8 ranks:

```
export BOUSS_MPI_PROCS=32
export MPIEXEC_EXTRA_ARGS="--hostfile /path/to/hostfile -x PETSC_OPTIONS -x OMP_NUM_THREADS"
./run_case.sh r20
```

```
node01 slots=8
node02 slots=8
node03 slots=8
node04 slots=8
```

## Placement on a NUMA node

Single-node runs only: the placement and the `bind.sh` wrapper below were optimized and tested on one node; multi-node runs keep the binding of the MPI library.

Each time step alternates two kinds of work. Rank 0 advances the grids (stepgrid), builds the matrix and writes the output with its OpenMP threads, while the other ranks wait in MPI; then all ranks solve the linear system in PETSc (`-mpi_linear_solver_server` in `env/petscMPIoptions`), and rank 0 waits.

![One time step: rank 0 and the PETSc solver ranks take turns](figures/timestep_sequence.svg)

Both parts are limited by memory bandwidth, and a waiting solver rank still busy-polls its core. They run best in separate NUMA domains: rank 0 and its threads alone in one domain, one solver rank per core in the others.

Example: a node with 4 NUMA domains × 16 cores.

### Default allocation

`run_case.sh` starts every rank with the same `OMP_NUM_THREADS` and no core list; the MPI library splits the node evenly among the ranks:

![Default allocation: 8 ranks, OMP_NUM_THREADS=8, 8 cores per rank](figures/allocation_default.svg)

With 8 ranks × 8 threads, each rank gets a block of 8 cores. Rank 0 runs 8 threads, but each solver rank is single-threaded and leaves 7 of its 8 cores idle: the node holds only 7 solver ranks. More solver ranks would shrink every block, rank 0's included.

### Optimized allocation

A small wrapper pins each rank before it starts `xgeoclaw`; it works with Intel MPI, MPICH and Open MPI, on a single node only:

![Optimized allocation: rank 0 x 16 threads in domain 0, 8 solver ranks in each other domain](figures/allocation_optimized.svg)

Rank 0 gets a whole domain, so `OMP_NUM_THREADS` can rise to 16, one thread per core. The solver ranks take one core each, so 24 solver ranks fit in the other three domains instead of 7.

Save as `bind.sh` in the bundle directory:

```
#!/bin/bash
# bind one mpi rank to its cores, then run the program; any mpi, single node only
# usage: mpiexec -n <np> bind.sh <program> [args]
# needs R0_CORES SRV_CORES (cpu lists such as 0-14 or 15-19,30-34) and OMP_NUM_THREADS for rank 0

# rank from intel mpi / mpich or open mpi
RANK=$PMI_RANK
if [ -z "$RANK" ]; then
    RANK=$OMPI_COMM_WORLD_RANK
fi
if [ -z "$RANK" ]; then
    echo "bind.sh: no rank variable (PMI_RANK or OMPI_COMM_WORLD_RANK)"
    exit 1
fi
if [ -z "$R0_CORES" -o -z "$SRV_CORES" ]; then
    echo "bind.sh: R0_CORES and SRV_CORES must be set"
    exit 1
fi

if [ $RANK -eq 0 ]; then
    # rank 0: geoclaw and its openmp threads
    CORES=$R0_CORES
else
    # server rank k: k-th core of the server list, one thread
    LIST=""
    for PART in ${SRV_CORES//,/ }; do
        LIST="$LIST $(seq ${PART%-*} ${PART#*-})"
    done
    CORES=$(echo $LIST | cut -d' ' -f$RANK)
    if [ -z "$CORES" ]; then
        echo "bind.sh: rank $RANK has no core in SRV_CORES=$SRV_CORES"
        exit 1
    fi
    export OMP_NUM_THREADS=1
fi

# record and run
echo "bind.sh: rank $RANK cores $CORES threads $OMP_NUM_THREADS"
exec taskset -c $CORES "$@"
```

```
chmod +x bind.sh
```

Example: four NUMA domains × 16 cores (check with `lscpu` or `numactl -H`):

```
NUMA node0 CPU(s):   0-15
NUMA node1 CPU(s):   16-31
NUMA node2 CPU(s):   32-47
NUMA node3 CPU(s):   48-63
```

Rank 0 with 16 threads in domain 0, 8 solver ranks in each of domains 1–3, 25 ranks in all:

```
export R0_CORES=0-15
export SRV_CORES=16-23,32-39,48-55
export OMP_NUM_THREADS=16
export OMP_PROC_BIND=close
export OMP_PLACES=cores
export I_MPI_PIN=off
```

`I_MPI_PIN=off` keeps Intel MPI from overriding the wrapper; with Open MPI, add `--bind-to none` to the launcher instead.

Run, from the case directory, as `run_case.sh` does but through the wrapper:

```
cd cases/r20
ulimit -s unlimited
mpiexec -n 25 ../../bind.sh ../../bin/xgeoclaw > run.log 2>&1
echo $? > run.rc
```

`run.log` starts with one `bind.sh:` line per rank with its cores. The same layout was the fastest for `r20` on the test system (4 domains × 15 cores, rank 0 with 15 threads): the solve gained little beyond 8 solver ranks per domain, and rank-0 threads in domain 0 beat placing solver ranks there. On another node, a short scan of the solver ranks per domain is worth the time.

## Output

`cases/<case>/`:

| File | Content |
|---|---|
| `run.log` | solver log |
| `run.rc` | exit code of the solver |
| `run_started.txt`, `run_finished.txt` | start and end time |
| `fort.t0000` … `fort.t0018` | time and grid count of each frame |
| `fort.q0000` … `fort.q0018` | solution of each frame, every grid patch (ASCII) |
| `gauge32412.txt` | time series at the DART buoy |
| `timing.txt`, `timing.csv` | wall and CPU time per part and per frame |
| `fort.amr`, `fort.geo`, `fort.parameters` | AMR log and run parameters |
| `fort.nplot` | number of the last frame |
| `fort.chk*`, `fort.tck*` | checkpoints |

Size: `original` 93 MB, `r20` 1.0 GB.

## Plots

From the bundle, in the environment of the inputs:

```
conda activate geoclaw
source env/setenv_sgn_linux.sh
```

Patch the gauge column in `setplot.py`:

```
sed -i 's/plotitem.plot_var = 3  # eta/plotitem.plot_var = 5  # eta/' cases/original/setplot.py
```

Plot, from the case directory:

```
cd cases/original
python -m clawpack.visclaw.plotclaw . _plots setplot.py
```

`_plots/` holds `frame0000fig0.png` … `frame0018fig0.png`, `gauge32412fig300.png` and `_PlotIndex.html`.

### Sea surface

`original`, 2, 4, 6 and 8 hours after the earthquake (`frame0004fig0.png`, `frame0008fig0.png`, `frame0012fig0.png`, `frame0016fig0.png`):

<p>
<img src="figures/original_frame0004.png" width="49%" alt="Sea surface at 2 hours">
<img src="figures/original_frame0008.png" width="49%" alt="Sea surface at 4 hours">
</p>
<p>
<img src="figures/original_frame0012.png" width="49%" alt="Sea surface at 6 hours">
<img src="figures/original_frame0016.png" width="49%" alt="Sea surface at 8 hours">
</p>

### Gauge 32412

GeoClaw against the DART observation (`gauge32412fig300.png`):

![Sea surface at gauge 32412, GeoClaw against observed](figures/original_gauge32412.png)

## Check

A complete run has `run.rc` 0, 19 frames and `0.32400000E+05` as the time in `fort.t0018`; the last command prints nothing:

```
cd cases/original
cat run.rc
ls fort.q* | wc -l
head -1 fort.t0018
grep -iwE "nan|inf|diverg|zero pivot|too many dt" run.log
```

Reference output of `original`, one rank × 15 threads, without checkpoints, delivered separately as `geoclaw_chile2010_original_reference.tar.gz`; unpacked, from the bundle, `fort.t*` match exactly:

```
tar -xzf geoclaw_chile2010_original_reference.tar.gz
diff original/fort.t0018 cases/original/fort.t0018
```

## Run record

Example, `original` on one rank × 15 threads:

```
hostname:          bnpb01
OS:                Rocky Linux 8.10
CPU model:         Intel Xeon E7-8890 v2 @ 2.80GHz, 4 sockets
logical CPUs:      60
memory:            93 GiB
source:            geoclaw-bnpb m4
PETSc:             3.25.1, PETSC_ARCH=icc-avx
case:              original
BOUSS_MPI_PROCS:   1
OMP_NUM_THREADS:   15
start:             2026-12-10T15:15:21+09:00
end:               2026-12-10T15:16:11+09:00
total time:        49.2 s (timing.txt)
linear solve:      40.9 s
exit code:         0
```
