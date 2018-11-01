# 1. Install mpi, Intel MKL, Rocm
In this case, intelmpi is used. Intelmpi, Intel MKL and Rcom are installed at the following location.
* Intelmpi: /work/soft/mpi/intelmpi/2017.4.239/
* Intel MKL: /work/soft/compiler/intel/intel-compiler-2017.5.239/mkl/
* Rocm: /opt/rocm
# 2. Set environment variables for the above library.
Set PATH, INCLUDE, LD_LIBRARY_PATH environment variables for the above libraries.
Usually, the evironment variables are set by three scripts. The following is its content.  
## 2.1 Intelmpi(/work/soft/profile.d/mpi_intelmpi-2017.4.239.sh)
`MPI_HOME=/work/soft/mpi/intelmpi/2017.4.239`  
`export  I_MPI_ROOT=${MPI_HOME}`  
`export  PATH=${MPI_HOME}/intel64/bin:$PATH`  
`export  LD_LIBRARY_PATH=${MPI_HOME}/intel64/lib:$LD_LIBRARY_PATH`  
`export  MANPATH=${MPI_HOME}/man:$MANPATH`  
`export  INCLUDE=${MPI_HOME}/intel64/include:$INCLUDE`  
## 2.2 Intel MKL(/work/soft/profile.d/compiler_intel-compiler-2017.5.239.sh)
`CP_INTEL_DIR=/work/soft/compiler/intel/intel-compiler-2017.5.239`  
`export PATH=${CP_INTEL_DIR}/bin/intel64:$PATH`  
`export LD_LIBRARY_PATH=${CP_INTEL_DIR}/compiler/lib/intel64:${CP_INTEL_DIR}/mkl/lib/intel64:${CP_INTEL_DIR}/tbb/lib/intel64:$LD_LIBRARY_PATH`  
`export LIBRARY_PATH=${CP_INTEL_DIR}/compiler/lib/intel64:${CP_INTEL_DIR}/mkl/lib/intel64:${CP_INTEL_DIR}/tbb/lib/intel64`   
`export INCLUDE=${CP_INTEL_DIR}/mkl/include:$INCLUDE`  
`export FPATH=${CP_INTEL_DIR}/mkl/include:$FPATH`
`export CPATH=${CP_INTEL_DIR}/mkl/include:$CPATH`  
`export MKLROOT=${CP_INTEL_DIR}/mkl`






