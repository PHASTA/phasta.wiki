## Tau 

### Documentation

[2015 Mira Performance Bootcamp presentation](http://www.alcf.anl.gov/files/TAU_Performance_System.pdf)

[Mira/Cetus/Vesta Tau User Guide](http://www.alcf.anl.gov/user-guides/tuning-and-analysis-utilities-tau)

### Setup
Run the following commands in each terminal/session.

    soft add +tau-latest
    export TAU_MAKEFILE=$TAU/

### Building 

### Running 

Submit the job and run as you would normally.  Optionally, Tau variables can be passed to qsub (can't get it working with runjob....) to control its behavior.  For example, to merge profile data into a single file (strongly recommended) pass the following environment setting to qsub:

    --env TAU_PROFILE_FORMAT="merged"

### Analysis
paraprof will report out of memory errors if it is run on a cetus/mira front end node on data from a 64K process case.  Copy the tauprofile.xml file, ~260MB compressed for 64K processes, to a local system and run paraprof.

 