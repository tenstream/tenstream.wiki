# Install instructions for thunder at ZMAW, Hamburg

This page tries to walk you through all necessary install steps on the thunder linux cluster at MPI, Hamburg.

## Load modules:
This install uses following modules:

    module load intel
    module load intel_mpi
    module list


Here, this looks like this:

    Currently Loaded Modulefiles:
     1) jdk/1.8.0_45       7) gmt/default       13) mathematica/9.0.1 
     2) intel/default      8) grads/2.0.a9      14) cdo/default       
     3) pgi/default        9) matlab/default    15) default           
     4) r/default         10) ncl/default       16) intel_mpi/4.1     
     5) sun/12.2          11) idl/default       
     6) ferret/default    12) inspector/2013   

Additionally use netcdf and hdf5 from:

    export NETCDFCROOT=/sw/squeeze-x64/netcdf-4.3.3.1-static/
    export NETCDFFROOT=/sw/squeeze-x64/netcdf_fortran-4.2-static-intel15/
    export HDF5ROOT=/sw/squeeze-x64/hdf5-latest-static/
    export SZIPROOT=/sw/squeeze-x64/szip-latest-static/

I had problems with netcdf-latest.
First of all latest does not point to the latest versions.
Secondly, I had no luck with the most current versions either.... I could not resolve some issues with intel_memmove.  
For now, please just use those listed above

You may put your custom libraries wherever, but lets use `$HOME/libs` here...

    export MYLIBS=$HOME/libs
    mkdir -p $MYLIBS


## Install CMAKE
Depending on your version of Cmake, you may need to install cmake first.  
The TenStream solver needs at least CMAKE version > 2.8.10:  
In order to check your version, try:

    cmake --version

Here follows a short description on how to install a recent version of cmake:

First download source code and unpack it (look at the webpage for the current version of CMAKE):
    
    cd $MYLIBS
    wget http://www.cmake.org/files/v3.1/cmake-3.1.0.tar.gz
    tar -xzf cmake-3.1.0.tar.gz
    ln -s cmake-3.1.0 cmake-latest
    cd cmake-3.1.0

Then build cmake with the `$(current_dir/install)` as prefix:
    cat > configure_command.sh << EOF
    ./configure --prefix=$(pwd)/install
    EOF

    bash configure_command.sh && make install


Finally expand your `$PATH` variable to recognize it as the default cmake:

    export PATH=$MYLIBS/cmake-latest/install/bin:$PATH


## Install the PETSc library:

Download the master branch:

    cd $MYLIBS
    git clone https://bitbucket.org/petsc/petsc

We will create several installations for the PETSc Library:

One with debugging statements for development and to be sure that everything works.  
Another one for the actual runs, that will use considerably less memory and computational resources.

We may just put this into a config file:

    cat > petsc_configure_command.sh << EOFCONF

    export MKL=$(dirname $(which icc))/../mkl

    export PETSC_DIR=$(pwd)

    export PETSC_ARCH=debug
    make clean
    ./configure                           \
      --with-cc=$(which mpiicc)           \
      --with-fc=$(which mpiifort)         \
      --with-cxx=$(which mpiicpc)         \
      --with-shared-libraries=0           \
      --with-blas-lapack-dir=$MKL         \
      --with-fortran                      \
      --with-fortran-interfaces           \
      --with-cmake=$(which cmake)         \
      --with-valgrind-dir=/usr            \
      --with-netcdf-dir=$NETCDFCROOT      \
      --with-hdf5-dir=$HDF5ROOT           \
      LIBS="-LSZIPROOT/lib -lsz "
      COPTFLAGS='-O0 -mkl' \
      FOPTFLAGS='-O0 -mkl' \
      \
      && make all test

    export PETSC_ARCH=fast_single
    make clean
    ./configure                           \
      --with-cc=$(which mpiicc)           \
      --with-fc=$(which mpiifort)         \
      --with-cxx=$(which mpiicpc)         \
      --with-shared-libraries=0           \
      --with-blas-lapack-dir=$MKL         \
      --with-fortran                      \
      --with-fortran-interfaces           \
      --with-cmake=$(which cmake)         \
      --with-debugging=0                  \
      --with-precision=single             \
      --with-valgrind-dir=/usr            \
      --with-netcdf-dir=$NETCDFCROOT      \
      --with-hdf5-dir=$HDF5ROOT           \
      LIBS="-LSZIPROOT/lib -lsz "
      COPTFLAGS='-O3 -no-prec-div -mkl -fno-omit-frame-pointer' \
      FOPTFLAGS='-O3 -no-prec-div -mkl -fno-omit-frame-pointer' \
      \
      && make all test
    EOFCONF

And run it -- (this may take a while):

    bash ./petsc_configure_command.sh

Check if PETSc works:

    cd $PETSC_DIR 
    make streams NPMAX=8

Dont worry if that complains about a missing scheduler, just run it interactively:

    cd $PETSC_DIR/src/benchmarks/streams
    mpirun -np 8 ./MPIVersion

Which may output something like this:

    Number of MPI processes 8 Processor names  thunder4 ... thunder4 
    Triad:        75026.0685   Rate (MB/s) 

    


### Let's put the paths and variables into a init file:
 
    cat > $HOME/.init_tenstr_env << EOFINIT
    
    export MYLIBS=$HOME/libs
    
    module load intel
    module load intel_mpi

    export NETCDFCROOT=/sw/squeeze-x64/netcdf-latest-static-intel15/
    export NETCDFFROOT=/sw/squeeze-x64/netcdf_fortran-latest-static-intel15/
    export HDF5ROOT=/sw/squeeze-x64/hdf5-latest-static/
    export SZIPROOT=/sw/squeeze-x64/szip-latest-static/

    export PETSC_DIR=$MYLIBS/petsc
    export PETSC_ARCH=debug

    export PATH=$MYLIBS/cmake-latest/install/bin:$PATH

    EOFINIT

You may also call that on login:

    cat >> $HOME/.bashrc << EOF

    # If this is a interactive shell, load tenstream environment 
    if [ -n "$BASH" -a -n "$PS1" ];then
      source ~/.init_tenstr_env
    fi
    
    EOF

You may want to copy the environment script to scratch/work -- as we can not read $HOME from cluster jobs.


## Install the TenStream lib:

Download and compile the sources:

    cd $HOME
    git clone git@github.com:tenstream/tenstream.git

    mkdir tenstream/build
    cd tenstream/build
    
    cmake .. -DSYST:STRING=thunder.intel

This should find the necessary libraries...
If not please do not hesitate to contact me.

You should be ready to compile with:

    make -j 8

The site specific installation procedure ends here and you may head on to the more general part on how to use the TenStream solver.

Just one more thing...  
You may not yet know why you would want to use already pre-existing Lookuptables (see general install instructions) but for the thunder cluster, 
please add the following line to your `$HOME/.petscrc`:

    -lut_basename /scratch/mpi/mpiaes/m300362/tenstream_LUT/LUT





    
