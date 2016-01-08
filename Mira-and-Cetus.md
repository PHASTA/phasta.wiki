## Tau 

### Documentation

[2015 Mira Performance Bootcamp presentation](http://www.alcf.anl.gov/files/TAU_Performance_System.pdf)

[Mira/Cetus/Vesta Tau User Guide](http://www.alcf.anl.gov/user-guides/tuning-and-analysis-utilities-tau)

### Setup

    soft add +tau-latest
    export TAU_MAKEFILE=$TAU/

### Building 

### Running 

Submit the job and run as you would normally.  Optionally, Tau variables can be passed to runjob or qsub to control its behavior.  For example, to merge output and enable call stack tracing pass the following environment settings:

    --envs TAU_PROFILE_FORMAT="merged":TAU_CALLPATH=1
