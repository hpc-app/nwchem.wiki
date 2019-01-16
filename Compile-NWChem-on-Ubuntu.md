# Environment
* ROCm
  * 1.9-307 (OK)
  * 2.0.89 (known issue: [[ROCm 2.0] [C] failed to build C code including hip_runtime_api.h](https://github.com/ROCm-Developer-Tools/HIP/issues/846))
* OS
  * Ubuntu 16.04 (OK)
  * Ubuntu 18.04, there are link errors (unknown reason)
```
...
/home/zjunwei/repo/nwchem/src/util/corr_mk_ref.F:244: undefined reference to `ma_push_get_'
/home/zjunwei/repo/nwchem/src/util/corr_mk_ref.F:445: undefined reference to `ma_alloc_get_'
/home/zjunwei/repo/nwchem/src/util/corr_mk_ref.F:449: undefined reference to `ma_alloc_get_'
/home/zjunwei/repo/nwchem/src/util/corr_mk_ref.F:520: undefined reference to `ma_pop_stack_'
/home/zjunwei/repo/nwchem/src/util/corr_mk_ref.F:522: undefined reference to `ma_pop_stack_'
clang-8: error: linker command failed with exit code 1 (use -v to see invocation)
/bin/rm -f nwchem.o stubs.o
```

# install intel MKL and MPI libs
create /etc/apt/sources.list.d/intelproducts.list with content
```
deb https://apt.repos.intel.com/intelpython binary/
deb https://apt.repos.intel.com/mkl all main
deb https://apt.repos.intel.com/ipp all main
deb https://apt.repos.intel.com/tbb all main
deb https://apt.repos.intel.com/daal all main
deb https://apt.repos.intel.com/mpi all main
```

Add the key
```
wget -O- https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS-2019.PUB | sudo apt-key add -
```

install with
```
sudo apt update
sudo apt install intel-mkl-64bit-2018.4-057 intel-mpi-2018.4-057

```
Note, intel-mpi has a known issue since 2019.0-045 and 2019.1-053, that the mpi app would crash. Although there're some workarounds, we sugguest you start with 2018.4-057 instead until the issue has been fixed.

# build ARMCI-MPI
This is required only when you choose ARMCI_NETWORK=ARMCI
```
export ARMCI_ROOT=<path to code>
git clone --depth 10 https://github.com/jeffhammond/armci-mpi.git $ARMCI_ROOT
cd $ARMCI_ROOT
./autogen.sh
mkdir build
cd build
MPI_ROOT=/opt/intel/compilers_and_libraries/linux/mpi/intel64 \
  ../configure MPICC=$MPI_ROOT/bin/mpicc MPIEXEC=$MPI_ROOT/bin/mpirun --prefix=$ARMCI_ROOT/build/install
make install
```

# build nwchem
* Install gfortran
```
sudo apt install gfortran
```
* Run install.sh filled with followings
```
#!/bin/bash

export NWCHEM_TOP=<path to your nwchem dir>
export USE_MPI=y
export MPI_LOC=/opt/intel/compilers_and_libraries/linux/mpi/intel64
export MPI_INCLUDE=$MPI_LOC/include
export MPI_LIB="$MPI_LOC/lib -L$MPI_LOC/lib/release_mt"
export LIBMPI="-lmpifort -lmpi -lmpigi -ldl -lrt -lpthread"

export ARMCI_NETWORK=ARMCI   #Other Option could be MPI-PR
export EXTERNAL_ARMCI_PATH=$ARMCI_ROOT/build/install

export NWCHEM_TARGET=LINUX64
export USE_PYTHONCONFIG=y
export PYTHONVERSION=2.7
export PYTHONHOME=/usr
export MKLROOT=/opt/intel/compilers_and_libraries/linux/mkl
export BLASOPT="-L$MKLROOT/lib/intel64 -lmkl_intel_ilp64 -lmkl_core -lmkl_sequential -lpthread -lm"
export BLAS_SIZE=8
export TCE_HIP=y
export HIP_INCLUDE="-I/opt/rocm/hip/include"
export HIP_LIBS="-L/opt/rocm/hip/lib -lhip_hcc"

cd $NWCHEM_TOP/src
make nwchem_config NWCHEM_MODULES="all python"
make -j24
```

# partial build
```
cd $NWCHEM_TOP/src/tce/ccsd_t
make clean
make
cd $NWCHEM_TOP/src
make link
```

# run test
```
sudo LD_LIBRARY_PATH=/opt/intel/compilers_and_libraries/linux/mkl/lib/intel64:/opt/intel/compilers_and_libraries/linux/mpi/intel64/lib:/opt/intel/compilers_and_libraries/linux/mpi/intel64/lib/release_mt \
PATH=/opt/intel/compilers_and_libraries/linux/mpi/intel64/bin:$PATH \
HCC_LAZYINIT="ON" \
mpirun -np 1 --allow-run-as-root $NWCHEM_TOP/bin/LINUX64/nwchem tce_benene.nw
```
If ARMCI_NETWORK=MPI-PR, it requires np > 1 for each node