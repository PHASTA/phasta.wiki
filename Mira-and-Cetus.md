## Tau 

### Documentation

[2015 Mira Performance Bootcamp presentation](http://www.alcf.anl.gov/files/TAU_Performance_System.pdf)

[Mira/Cetus/Vesta Tau User Guide](http://www.alcf.anl.gov/user-guides/tuning-and-analysis-utilities-tau)

### One-time Setup
Run the the following command *once* to setup PerfExplorer.

    perfdmf_configure --create-default

### Setup
Run the following commands in each terminal/session.

    soft add +tau-latest
    export TAU_MAKEFILE=$TAU/

### Building 

### Running 

Submit the job and run as you would normally.  Optionally, Tau variables can be passed to runjob or qsub to control its behavior.  For example, to merge output and enable call stack tracing pass the following environment settings:

    --envs TAU_PROFILE_FORMAT="merged":TAU_CALLPATH=1

### Analysis
Combine the profile.*.* files from your run directory.  Note, paraprof will report out of memory errors if it tries to pack 64K files.  Use

    cd ####-procs_case
    paraprof --pack --range 0-256 0_512.ppk