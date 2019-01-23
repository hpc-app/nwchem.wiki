# 1. Install mpi, Intel MKL, Rocm
In this case, intelmpi is used. Intelmpi, Intel MKL and Rcom are installed at the following location.
* Intelmpi: /work/soft/mpi/intelmpi/2017.4.239/
* Intel MKL: /work/soft/compiler/intel/intel-compiler-2017.5.239/mkl/
* Rocm: /opt/rocm
# 2. Set environment variables for the above library.
Set PATH, INCLUDE, LD_LIBRARY_PATH environment variables for the above libraries.
Usually, the evironment variables are set by three scripts. The following is its content.  
## 2.1 Intelmpi (/work/soft/profile.d/mpi_intelmpi-2017.4.239.sh)
`MPI_HOME=/work/soft/mpi/intelmpi/2017.4.239`  
`export  I_MPI_ROOT=${MPI_HOME}`  
`export  PATH=${MPI_HOME}/intel64/bin:$PATH`  
`export  LD_LIBRARY_PATH=${MPI_HOME}/intel64/lib:$LD_LIBRARY_PATH`  
`export  MANPATH=${MPI_HOME}/man:$MANPATH`  
`export  INCLUDE=${MPI_HOME}/intel64/include:$INCLUDE`  
## 2.2 Intel MKL (/work/soft/profile.d/compiler_intel-compiler-2017.5.239.sh)
`CP_INTEL_DIR=/work/soft/compiler/intel/intel-compiler-2017.5.239`  
`export PATH=${CP_INTEL_DIR}/bin/intel64:$PATH`  
`export LD_LIBRARY_PATH=${CP_INTEL_DIR}/compiler/lib/intel64:${CP_INTEL_DIR}/mkl/lib/intel64:${CP_INTEL_DIR}/tbb/lib/intel64:$LD_LIBRARY_PATH`  
`export LIBRARY_PATH=${CP_INTEL_DIR}/compiler/lib/intel64:${CP_INTEL_DIR}/mkl/lib/intel64:${CP_INTEL_DIR}/tbb/lib/intel64`   
`export INCLUDE=${CP_INTEL_DIR}/mkl/include:$INCLUDE`  
`export FPATH=${CP_INTEL_DIR}/mkl/include:$FPATH`
`export CPATH=${CP_INTEL_DIR}/mkl/include:$CPATH`  
`export MKLROOT=${CP_INTEL_DIR}/mkl`
## 2.3 Rocm (/work/soft/profile.d/rocm-1.8.5.sh)
`export PATH=/opt/rocm/bin:/opt/rocm/hcc/bin:/opt/rocm/hip/bin${PATH:+:${PATH}}`  
`export PATH=/opt/rh/devtoolset-7/root/usr/bin${PATH:+:${PATH}}`  
`export MANPATH=/opt/rh/devtoolset-7/root/usr/share/man:${MANPATH}`  
`export INFOPATH=/opt/rh/devtoolset-7/root/usr/share/info${INFOPATH:+:${INFOPATH}}`  
`export PCP_DIR=/opt/rh/devtoolset-7/root`  
`export PERL5LIB=/opt/rh/devtoolset-7/root//usr/lib64/perl5/vendor_perl:/opt/rh/devtoolset-7/root/usr/lib/perl5:/opt/rh/devtoolset-7/root//usr/share/perl5/vendor_perl${PERL5LIB:+:${PERL5LIB}}`  
`rpmlibdir=$(rpm --eval "%{_libdir}")`  
`export LD_LIBRARY_PATH=/opt/rh/devtoolset-7/root$rpmlibdir$rpmlibdir32${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
pythonvers=2.7`  
`export PYTHONPATH=/opt/rh/devtoolset-7/root/usr/lib64/python$pythonvers/site-packages:/opt/rh/devtoolset-7/root/usr/lib/python$pythonvers/site-packages${PYTHONPATH:+:${PYTHONPATH}}`  
`export LDFLAGS="-Wl,-rpath=/opt/rh/devtoolset-7/root/usr/lib64 -Wl,-rpath=/opt/rh/devtoolset-7/root/usr/lib"`  
`export C_INCLUDE_PATH=/opt/rh/devtoolset-7/root/usr/include/c++/7:$C_INCLUDE_PATH`  
`export C_INCLUDE_PATH=/opt/rh/devtoolset-7/root/usr/include/c++/7/x86_64-redhat-linux:$C_INCLUDE_PATH`  
`export CPLUS_INCLUDE_PATH=$C_INCLUDE_PATH`  

`#rocblas`  
`export LD_LIBRARY_PATH=/opt/rocm/rocblas/lib/:$LD_LIBRARY_PATH`  
`export C_INCLUDE_PATH=/opt/rocm/rocblas/include:$C_INCLUDE_PATH`  
`export CPLUS_INCLUDE_PATH=$C_INCLUDE_PATH`  
# 3. Prepare environment variables for NWChem.
NWChem uses mpi, blase, scalapack libraries. The following file(nwchem-env.sh) is used to set the relative variables.  
The content of **nwchem-env.sh**.  
NWCHEM_TOP is the top directory where the NWChem source stores.  
MPI_LOC is the location where the mpi is installed.  
These two variables need to change according to the location.  
`export NWCHEM_TOP=**/home/nwchem-6.8.1-gfortran**`  
`export NWCHEM_TARGET=LINUX64`  

`export ARMCI_NETWORK=MPI-PR`  
`export USE_MPI=y`  
`export USE_MPIF=y`  
`export USE_MPIF4=y`  
`export MPI_LOC=**/work/soft/mpi/intelmpi/2017.4.239/intel64**`  
`export MPI_INCLUDE=$MPI_LOC/include`  
`export MPI_LIB="$MPI_LOC/lib -L$MPI_LOC/lib/release_mt"`  
`export LIBMPI="-lmpifort -lmpi -lmpigi -ldl -lrt -lpthread"`  

`export NWCHEM_MODULES=all`  
`export USE_NOIO=TRUE`  

`export USE_SCALAPACK=y`  
`export SCALAPACK="-L$MKLROOT/lib/intel64 -lmkl_scalapack_ilp64 -lmkl_gf_ilp64 -lmkl_core -lmkl_sequential -lmkl_blacs_intelmpi_ilp64 -lpthread -lm"`  
`export SCALAPACK_SIZE=8`  
`export BLAS_SIZE=8`  
`export BLASOPT="-L$MKLROOT/lib/intel64 -lmkl_gf_ilp64 -lmkl_core -lmkl_sequential -lpthread -lm"`  

`export TCE_HIP=y`  
`export HIP_INCLUDE="-I/opt/rocm/hip/include"`  

`export FC=gfortran`  
`export CC=gcc`  
# 4 Compile NWChem
`source /work/soft/profile.d/compiler_intel-compiler-2017.5.239.sh`  
`source /work/soft/profile.d/mpi_intelmpi-2017.4.239.sh`  
`source /work/soft/profile.d/rocm-1.8.5.sh`  
`cd src`  
`make` 





