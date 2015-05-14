__TOC__

'''The following instructions are for execution on the Babbage Phi/MIC only; the host processors are not used.'''

See the Babbage page for system details
https://www.nersc.gov/users/computational-systems/testbeds/babbage/

=Build=

==Setup the environment==

<pre>
module swap impi/5.0.update1 impi/2016.beta_5.1.0
module swap intel/15.0.update1 intel/2016.beta 
module load cmake
export I_MPI_CC=icc
export I_MPI_CXX=icpc
export I_MPI_FC=ifort
</pre>

==Create a toolchain file==

Create 'BabbagePhi.cmake' with the following contents

<pre>
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_C_COMPILER icc)
set(CMAKE_CXX_COMPILER icpc)
set(CMAKE_Fortran_COMPILER ifort)
set(CMAKE_AR /usr/bin/ar CACHE STRING "" FORCE)

set(d "/opt/intel/parallel_studio_xe_2015_update2/compilers_and_libraries_2016.0.042/linux")
set(compilermic "${d}/compiler/lib/mic")
set(mklmic "${d}/mkl/lib/mic")

set(CMAKE_C_FLAGS -mmic CACHE STRING "" FORCE)
set(CMAKE_CXX_FLAGS 
    "-mmic -Wl,-rpath-link=${compilermic} -Wl,--as-needed "
    CACHE STRING "" FORCE)
set(CMAKE_Fortran_FLAGS -mmic CACHE STRING "" FORCE)
set(CMAKE_FIND_ROOT_PATH 
    /usr/linux-k1om-4.7/linux-k1om/usr/lib64/
    /usr/linux-k1om-4.7/linux-k1om/usr/
    ${d}/mpi/mic/lib/release_mt
    ${d}/mpi/mic/lib/
    ${d}/mpi/mic/)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
</pre>

==Create a build directory==

<pre>
mkdir buildPhi
cd buildPhi
</pre>

==Run CMake==

<pre>
cmake \
  -DCMAKE_TOOLCHAIN_FILE=../BabbagePhi.cmake \
  -DCMAKE_BUILD_TYPE=Debug \
  -DPHASTA_INCOMPRESSIBLE=OFF \
  -DPHASTA_COMPRESSIBLE=ON \
  ..
</pre>

==Build==

<pre>
make VERBOSE=1
</pre>

=Run=

==Setup the environment==

see above

==Create a run script==

Create 'runPhi.sh' with the following contents

<pre>
#!/bin/bash 
#Force use of the rendezvous protocol to reduce memory usage.
export I_MPI_EAGER_THRESHOLD=0
export I_MPI_INTRANODE_EAGER_THRESHOLD=0
export MIC_I_MPI_EAGER_THRESHOLD=0
export MIC_I_MPI_INTRANODE_EAGER_THRESHOLD=0

get_micfile 
mpirun.mic -n <totalProcesses> -hostfile micfile.$PBS_JOBID -ppn <processesPerMIC> ./myexe.mic  
</pre>

==Submit the job==

Note, '-n' specifies the total number of host processes.  Since we are not running on the host processes we will set '-n' to equal the number of nodes; a value of zero is not valid.

<pre>
cd path/to/case/directory # should contain a N-procs_case sub-directory
qsub -l nodes=numNodes -l walltime=HH:MM:SS ./runPhi.sh
</pre>