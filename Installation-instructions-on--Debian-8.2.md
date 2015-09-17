Following are some experiences installing the solver on a fresh Debian 8.2
Here just very brief step by step instructions -- for a more detailed explanation of the individual steps, consult one of the other installation instructions.

#### First get some needed packages

    apt-get install gcc g++ gfortran cmake valgrind openmpi-bin libopenmpi-dev libblas-dev liblapack-dev
    apt-get install ncview libnetcdf-dev libhdf5-dev libhdf5-serial-dev

#### Install PETSc

    cd $HOME
    git clone https://bitbucket.org/petsc/petsc

    export PETSC_DIR=$HOME/petsc
    export PETSC_ARCH=debug

    cd $PETSC_DIR
    ./configure                           \
      --with-cc=$(which mpicc)            \
      --with-fc=$(which mpif90)           \
      --with-cxx=$(which mpicxx)          \
      --with-shared-libraries=0           \
      --with-fortran                      \
      --with-fortran-interfaces           \
      --with-cmake=$(which cmake)         \
      --with-valgrind                     \
      --with-netcdf                       \
      --download-hdf5                     \
      \
      && make all test
 
#### Install Tenstream lib

    cd $HOME
    git clone git@github.com:tenstream/tenstream.git

    mkdir $HOME/tenstream/build
    cd tenstream/build
    cmake .. -DSYST=ubuntu
    make -j
    
##### Now try to download LUT from server

    export LUTdir=$HOME/tenstream/LUT
    echo "-lut_basename $LUTdir/LUT" >> $HOME/.petscrc
    mkdir $LUTdir
    cd $LUTdir

    python $HOME/tenstream/misc/update_LUT_fromweb.py None -list

That should provide a list of ready LUTs (computing them yourself may take a considerable while) 
If you are however missing the python-netCDF4 package, install it via pip:

    apt-get install python-pip python-numpy
    
    pip install --user netCDF4

If this complains that it can not find HDF5 headers, I solved this by editing nc-config....  
include hdf5 headers in ``/bin/nc-config`` as:

    h5include=/usr/include/hdf5/serial
    cflags=" -I${includedir} -I${h5include} -DgFortran"

Then download LUTs from server and run example:

    cd $LUTdir
    for LUT in $( python $HOME/tenstream/misc/update_LUT_fromweb.py None -list) 
    do  
      python $HOME/tenstream/misc/update_LUT_fromweb.py $i
    done

    cd $HOME/tenstream/build/
    make -j && mpirun -np 2 bin/Cwrapper_test