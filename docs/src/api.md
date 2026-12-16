# API Reference

## Package Overview

```@docs
LingXiaoIO
```

## Event Scheduling

```@docs
EventSchedule
should_trigger!
next_event_time
```

## Diagnostic & Output Callbacks

```@docs
SummaryCallback
VTKCallback
CheckpointCallback
PlotfileCallback
CallbackSet
LogWriter
write_log!
SimulationController
process_outputs!
initialize_callbacks!
run_callbacks!
finalize_callbacks!
```

## SWMF `.out` & Crustal Table I/O

```@docs
write_swmf_out
read_crustal_coefficients
```

## Weak-Dependency Extensions

```@docs
save_checkpoint
load_checkpoint
write_vtk_rectilinear
write_pvtr_rectilinear
paraview_collection
read_vtk_rectilinear
mpi_reduce_swmf_arrays!
write_amrex_plotfile
write_amrex_plotfile_hdf5
write_amrex_swmf_out
save_amr_hierarchy
restore_amr_hierarchy!
write_level_mfs!
read_level_mfs!
```
