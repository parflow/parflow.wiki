# How can I run ParFlow outside of a TCL script?

Example of running Parflow splitting the TCL processing from running the code.  The tcl pfwritedb command will create a pfidb file that can be used to run parflow.  First, edit the TCL script (e.g. default_single.tcl) and change the pfrun command to pfwritedb and skip the post-processing steps:

```bash
...
# remove the pfrun
#pfrun default_single

# Replace with a pfwritedb command
pfwritedb default_single

# Skip the post-processing
exit

pfundist default_single
...
```

Second, run the default_single tcl script to generate input file:

```bash
tclsh default_single.tcl 1 1 1
```

This creates a default_single.pfidb file and Parflow can the be run on this file:

```bash
parflow default_single
```

Note extension is not supplied, Parflow adds the extension.

A parallel run is similar:

```bash
tclsh default_single.tcl 2 2 1
mpirun -n 4 parflow default_single
```

Note the pfidb file contains processor topology (comes from key/value
pairs in tcl script) the pfidb file must be regenerated.

# How can a debug ParFlow with GDB?

For sequential jobs use a normal gdb session running parflow on the pfidb file.  See previous question for creating the pfidb file.

For parallel debugging with MPI gdbserver can be used.  gdbserver is a
utility to enable remote debugging with gdb.  gdbserver starts a
socket connection and a gdb session is attached to enable debugging
the program launched under gdbserver.

Simple example using OpenMPI to debug rank 0.   mpirun is used to launch gdbserver running ParFlow on rank 0 and normal Parflow on ranks 1-3.   Other MPI versions will require different syntax for launching multi-executable runs.

```bash
mpirun -n 1 gdbserver :2000 parflow default_single : -n 3 parflow default_single
```

The gdbserver process in rank 0 will pause until a GDB session is attached.  In a separate Launch GDB :

```bash
gdb $(which parflow)
```

and attach to the gdbserver port:

```bash
(gdb) target remote :2000
```
Multiple ranks can be debugged by launching starting multiple gdbserver instances:

```bash
mpirun -n 1 gdbserver :2000 parflow default_single : \
       -n 1 gdbserver :2001  parflow default_single : \
       -n 1 gdbserver :2002  parflow default_single : \
       -n 1 gdbserver :2003  parflow default_single
```

This will require 4 gdb sessions attached to each of the gdbserver
instances.  A different port is required for each gdbserver.

The [OpenMPI FAQ](https://www.open-mpi.org/faq/?category=debugging) has an alternative method using a while loop to sleep until a gdb session is attached.

# How can a trace a ParFlow run?

When debugging it can be useful to see a function call trace of a run.  ParFlow includes a simple tracing utility called Etrace to facilitate this.    Etrace works with GNU GCC and Intel compilers.   You need to configure CMake with the etrace enabled and debug so symbol information is present:

```
   -DCMAKE_BUILD_TYPE=Debug-DPARFLOW_ENABLE_ETRACE=TRUE
```

When ParFlow is run files with an .etrace suffice will be created that contain entry/exit tags for every function call.   Each MPI rank will create a trace file.   The 'etrace' Python script can parse these files into a human readable format:

```bash
  cd parflow/test
  tclsh default_single.tcl 1 1 1
  $PARFLOW_DIR/bin/etrace $PARBLOW_DIR/bin/parflow default_single.000000.etrace
```
The Etrace files generated are very large and running with Etrace will slow down execution significantly.

http://ndevilla.free.fr/etrace/

# How can I compare two ParFlow input files?

Since the input is in a free form TCL script file, possibly with expressions, conditional logic, and loops, it can be hard to compare input.  A debugging file is generated with the `filename <run-name>.out.pftcl`.   This file has all of the TCL set commands used in input file after all TCL expressions have been evaluated.   The keys are also sorted.  Comparing this file using standard text comparison tools may be easier than comparing the original TCL inputs.

# How can I find errors in my ParFlow TCL key/value pairs?

Currently ParFlow error checking is lacking.   When the TCL script is initially parsed there is no error checking of values or keynames; the pfset command does not do any error checking.   Some error checking is done on key/value pairs when the pfrun is executed.   It is easy to use the wrong key name which is not currently flagged as an error.  A little help is provided in a `<run-name>.out.pftcl` file that is generated when the pfrun is executed.   Key/value pairs which are NOT used are flagged in the `<run-name>.out.pftcl` file with a "# Not used" flag.  Looking at this file will can be used to find keys that may be incorrect.  For example:

```tcl
# Not used
pfset TopoSlopesY.Geom.domain.Value "0.0"
```

# How to run ParFlow tests with a small number of cores

The ParFlow test suite runs a number of parallel tests when you configure with MPI with some of the tests requiring nine MPI Ranks.   If you are running on a laptop or PC you may not have nine cores.   Many MPI implementations will not overcommit cores (run with more ranks than cores) by default.   Usually there is an option to enable overcommitting.  For example OpenMPI has an '--oversubscribe' flag.   You can set extra flags for MPI using the 'PARFLOW_MPIEXEC_EXTRA_FLAGS' environment flag.   For example:

```bash
export PARFLOW_MPIEXEC_EXTRA_FLAGS="--mca mpi_yield_when_idle 1 --oversubscribe"
```

Consult your MPI documentation for the flag required.