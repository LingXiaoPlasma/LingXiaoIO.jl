<img align="right" src="docs/src/assets/logo.svg" alt="LingXiaoPlasma logo" width="110">

# LingXiaoIO.jl

[![Stable](https://img.shields.io/badge/docs-stable-blue.svg)](https://lingxiaoplasma.github.io/LingXiaoIO.jl/stable)
[![Dev](https://img.shields.io/badge/docs-dev-blue.svg)](https://lingxiaoplasma.github.io/LingXiaoIO.jl/dev)
[![CI](https://github.com/LingXiaoPlasma/LingXiaoIO.jl/actions/workflows/CI.yml/badge.svg?branch=main)](https://github.com/LingXiaoPlasma/LingXiaoIO.jl/actions/workflows/CI.yml?query=branch%3Amain)
[![Coverage](https://codecov.io/gh/LingXiaoPlasma/LingXiaoIO.jl/branch/main/graph/badge.svg)](https://codecov.io/gh/LingXiaoPlasma/LingXiaoIO.jl)
[![Aqua QA](https://raw.githubusercontent.com/JuliaTesting/Aqua.jl/master/badge.svg)](https://github.com/JuliaTesting/Aqua.jl)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Shared simulation output scheduling, zero-allocation diagnostic/output callbacks, SWMF/BATSRUS `.out` ASCII & binary writers, BATSRUS `ModUserMars` crustal spherical-harmonic coefficient reader, and optional weak-dependency extensions for `AMReX`, `JLD2`, `MPI`, `WriteVTK`, and `ReadVTK` across the **LingXiaoPlasma** (**灵鸮 / 凌霄**, *Língxiāo*) suite.

## Key Features

- **Event Scheduling (`EventSchedule`, `should_trigger!`)**: Cadence descriptor firing every `dn > 0` steps and/or every `dt > 0` simulation time units with `O(1)` time-jump catchup, `Inf` handling, and `0 B` heap allocations.
- **Zero-Allocation Callbacks (`CallbackSet`)**: Concrete `LingXiaoBase.AbstractCallback` wrappers (`SummaryCallback`, `VTKCallback`, `CheckpointCallback`, `PlotfileCallback`) bundled into a tuple-unrolled `CallbackSet` with lifecycle hooks (`initialize_callbacks!`, `run_callbacks!`, `finalize_callbacks!`).
- **SWMF / BATSRUS `.out` Writers (`write_swmf_out`)**: Pure-Julia 1D, 2D, and 3D rectilinear `.out` snapshot writers supporting `:ascii`, `:real4`, and `:real8` Fortran unformatted record layouts readable by `Batsrus.jl` and `flekspy`.
- **Crustal Coefficient Reader (`read_crustal_coefficients`)**: Fast zero-overhead parser for BATSRUS `ModUserMars` / C++ FLEKS crustal spherical-harmonic tables returning `n_max × n_max` `(C, D)` matrices compatible with `MagnetostaticsCore.SphericalHarmonicField` and `LingXiaoPIC.CrustalField`.
- **Optional Package Extensions**: Heavy I/O and parallel backends live in `[weakdeps]` and activate on demand without bloating core precompilation:

| Extension | Trigger Package | Exported Functions |
|---|---|---|
| `LingXiaoIOJLD2Ext` | `JLD2` | `save_checkpoint`, `load_checkpoint` |
| `LingXiaoIOVTKExt` | `WriteVTK` | `write_vtk_rectilinear`, `write_pvtr_rectilinear`, `paraview_collection` |
| `LingXiaoIOReadVTKExt` | `ReadVTK` | `read_vtk_rectilinear` |
| `LingXiaoIOMPIExt` | `MPI` | `mpi_reduce_swmf_arrays!` |
| `LingXiaoIOAMReXExt` | `AMReX` | `write_amrex_plotfile`, `write_amrex_plotfile_hdf5`, `write_amrex_swmf_out`, `save_amr_hierarchy`, `restore_amr_hierarchy!`, `write_level_mfs!`, `read_level_mfs!` |

## Installation

```julia
using Pkg
Pkg.add("LingXiaoIO")
```

Or for local development inside the `LingXiaoPlasma` workspace:

```julia
using Pkg
Pkg.develop(path = "/path/to/LingXiaoIO.jl")
```

## Usage

```julia
using LingXiaoBase, LingXiaoIO

struct DemoSim <: LingXiaoBase.AbstractPlasmaSimulation
    step::Int
    time::Float64
end

xs = 0.5:1.0:3.5
rho = Float64[1, 2, 3, 4]

callbacks = CallbackSet(
    SummaryCallback(
        s -> @info "step=$(s.step) t=$(s.time)";
        schedule = EventSchedule(; dn = 5),
    ),
    VTKCallback(
        (s, prefix) -> write_swmf_out(
            "$(prefix)_$(s.step).out",
            (xs,),
            ["rho" => rho];
            step = s.step,
            time = s.time,
            format = :real4,
        );
        prefix = "snap",
        schedule = EventSchedule(; dt = 0.5),
    ),
)

run_callbacks!(callbacks, DemoSim(0, 0.0))
```

## Documentation

Quick-start examples, testing instructions, file format specifications, extension details, and the API reference are available in the [documentation](https://lingxiaoplasma.github.io/LingXiaoIO.jl/dev).

## License

`LingXiaoIO.jl` is licensed under the [MIT License](LICENSE).
