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