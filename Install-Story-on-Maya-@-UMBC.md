Here is a story of how I installed the needed packages etc on the UMBC Cluster.

It seems that these install documents here are outdated quickly but this might give you a starting point.

### Install Petsc

    cd work
    git clone https://bitbucket.org/petsc/petsc
    cd petsc
  
    export PETSC_DIR=$(pwd)                                                                                                                                                                                                                      
                                                                                                                                                                                                                                               
    export MKL_TARGET_ARCH=intel64
    icc_opt="--with-cc=$(which mpiicc)       \                                                                                                                                                                                                 
    --with-fc=$(which mpiifort)              \                                                                                                                                                                                                 
    --with-cxx=$(which mpiicpc)              \                                                                                                                                                                                                 
    --with-blas-lapack-dir=${MKLROOT}/lib/${MKL_TARGET_ARCH}/"

    base_opt="--with-fortran              \                                                                                                                                                                                                      
      --with-fortran-interfaces           \                                                                                                                                                                                                      
      --with-shared-libraries=1           \                                                                                                                                                                                                      
      --download-hdf5                     \
      --download-metis                    \
      --download-parmetis                 \
      --download-ptscotch"
    
    double_prec_options="--download-ml \
      --download-hypre"
     
    export PETSC_ARCH=debug_icc
    if [ ! -e $PETSC_ARCH ]; then
    ./configure                     \
      $icc_opt                      \
      $base_opt                     \
      $double_prec_options          \
      --download-hdf5=0             \
      --with-debugging=1            \
      COPTFLAGS='-O2 -g' \
      FOPTFLAGS='-O2 -g' \
      && make all test
    fi

    export PETSC_ARCH=prod_single_icc
    if [ ! -e $PETSC_ARCH ]; then
    ./configure                     \
      --with-cc=$(which mpiicc)     \
      --with-fc=$(which mpiifort)   \
      --with-cxx=$(which mpiicpc)   \
      $base_opt                     \
      --with-debugging=0            \
      --with-precision=single       \
      COPTFLAGS='-O3 -mkl' \
      FOPTFLAGS='-O3 -mkl' \
      && make all test
    fi

    # Add Petsc Paths to your bashrc
    echo "export PETSC_DIR=$(pwd)" >> $HOME/.bashrc
    echo "export PETSC_ARCH=prod_single_icc" >> $HOME/.bashrc

### Install CMAKE
This was needed for me to compile a new version of netcdf-fortran bindings because I could not find netcdf-fortran with intel compilers in the module system...

    cd $HOME/work/
    mkdir cmake
    cd cmake
    wget https://cmake.org/files/v3.12/cmake-3.12.4-Linux-x86_64.sh
    bash cmake-3.12.4-Linux-x86_64.sh
    cd cmake-3.12.4-Linux-x86_64/bin/

    # Add the new cmake at the beginning of our PATH variable
    export PATH=$(pwd):$PATH

### Install Netcdf C and Fortran bindings

    # First prerequisite is a recent hdf5... add it to our bashrc and load it immediately
    echo "module load hdf5/1.8.16" >> $HOME/.bashrc
    . $HOME/.bashrc

    cd $HOME/work/
    mkdir netcdf
    cd netcdf
    wget ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-4.6.1.tar.gz
    wget ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-fortran-4.4.4.tar.gz

    cat > build_netcdf.sh <<EOF
    BASEDIR=\$(pwd)
    NCFILE=\$1
    PREFIX=icc
    CC=mpiicc
    FC=mpiifort
    INSTALLDIR=\${BASEDIR}/\${PREFIX}/netcdf-latest
    rm -rf \$(basename \$NCFILE .tar.gz)
    tar -xzf \$NCFILE
    cd \$(basename \$NCFILE .tar.gz)
    mkdir build
    cd build
    cmake .. -DCMAKE_INSTALL_PREFIX=\${INSTALLDIR} -DCMAKE_C_COMPILER=\$CC -DCMAKE_Fortran_COMPILER=\$FC -DnetCDF_DIR=\${INSTALLDIR}/lib/cmake/netCDF/ -DENABLE_TESTS=OFF && make -j && make install
    cd \$BASEDIR
    EOF

    bash build_netcdf.sh netcdf-4.6.1.tar.gz
    bash build_netcdf.sh netcdf-fortran-4.4.4.tar.gz

    # And add this netcdf installation to our paths in bashrc
    cat >> $HOME/.bashrc <<EOF
    export NETCDF=\$HOME/work/netcdf/icc/netcdf-latest
    export LIBRARY_PATH=\$NETCDF/lib64:\$LIBRARY_PATH
    export LD_LIBRARY_PATH=\$NETCDF/lib64:\$LD_LIBRARY_PATH
    export LD_RUN_PATH=\$NETCDF/lib64:\$LD_RUN_PATH
    export PATH=\$NETCDF/bin:\$PATH
    export CPATH=\$NETCDF/include:\$CPATH
    export FPATH=\$NETCDF/include:\$FPATH
    EOF

    # And load it immediately:
    . $HOME/.bashrc
    

Allright... thats it for the pre-requisites for now.
My bashrc looks something like this now:

    export CC_PREFIX=icc

    export PETSC_DIR=$HOME/work/petsc
    export PETSC_ARCH=prod_single_$CC_PREFIX

    export PATH=$HOME/work/cmake/cmake-3.12.4-Linux-x86_64/bin:$PATH

    module load hdf5/1.8.16
    export NETCDF=$HOME/work/netcdf/$CC_PREFIX/netcdf-latest
    export LIBRARY_PATH=$NETCDF/lib64:$LIBRARY_PATH
    export LD_LIBRARY_PATH=$NETCDF/lib64:$LD_LIBRARY_PATH
    export LD_RUN_PATH=$NETCDF/lib64:$LD_RUN_PATH
    export PATH=$NETCDF/bin:$PATH
    export CPATH=$NETCDF/include:$CPATH
    export FPATH=$NETCDF/include:$FPATH

### Install Tenstream
    cd $HOME/work
    git clone https://github.com/tenstream/tenstream.git
    cd tenstream
    mkdir build
    cd build
    # Lets use the compiler setting from lmu_mim.intel ...
    # you can have a look at them in $HOME/work/tenstream/config/lmu_mim.intel
    cmake .. -DSYST=lmu_mim.intel -DENABLE_ALL=ON
    
    # my cmake output looks like:
    -- Compiler ID Intel
    -- Compiler Flags -cpp -traceback -extend_source -g -sox -no-wrap-margin -fp-model source-fp-model strict -warn all -fpe0 -O2 -g -check all -check nopointers -check noarg_temp_created 
    -- Found NetCDF:    TRUE
    -- NetCDF  Includes: /home/jakub/work/netcdf/icc/netcdf-latest/include
    -- NetCDFF Includes: /home/jakub/work/netcdf/icc/netcdf-latest/include
    -- NetCDF  Library : /home/jakub/work/netcdf/icc/netcdf-latest/lib64/libnetcdff.so;/home/jakub/work/netcdf/icc/netcdf-latest/lib64/libnetcdf.so
    -- A library with LAPACK API found.
    -- Using PETSC /home/jakub/work/petsc / prod_single_icc 
    -- Found Petsc:    TRUE
    -- Petsc Includes: /home/jakub/work/petsc/debug_icc/include;/home/jakub/work/petsc/include
    -- Petsc Library : /home/jakub/work/petsc/debug_icc/lib/libpetsc.so
    -- Petsc compiler: /cm/shared/apps/intel/mpi/5.0.3.048/intel64/bin/mpiicc
    -- Petsc VERSION : 
    -- Petsc definiti: -D__INSDIR__=
    -- Could NOT find Doxygen (missing: DOXYGEN_EXECUTABLE) 
    -- Could not find Doxygen to create source code documentation
    -- Installing pfUnit  --  Installation taken from https://github.com/bast/pfunit-demo/blob/master/CMakeLists.txt
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/eddington :: CDIR eddington
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/interpolation :: CDIR     interpolation
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/plexrt_error_growth_tracking :: CDIR plexrt_error_growth_tracking
    -- Found following test files: /home/jakub/tenstream/tests/plexrt_error_growth_tracking/plexrt_error_growth_tracking.f90
    -- FNAMES are: plexrt_error_growth_tracking.f90 :: plexrt_error_growth_tracking :: .f90
    -- Source files determined as :: /home/jakub/tenstream/build/generated/plexrt_error_growth_tracking/plexrt_error_growth_tracking.f90
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/pprts_error_growth_tracking :: CDIR pprts_error_growth_tracking
    -- Found following test files: /home/jakub/tenstream/tests/pprts_error_growth_tracking/pprts_error_growth_tracking.f90
    -- FNAMES are: pprts_error_growth_tracking.f90 :: pprts_error_growth_tracking :: .f90
    -- Source files determined as :: /home/jakub/tenstream/build/generated/pprts_error_growth_tracking/pprts_error_growth_tracking.f90
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/reorder_mpi_comm :: CDIR reorder_mpi_comm
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_ANN :: CDIR test_ANN
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_LUT_3_10 :: CDIR test_LUT_3_10
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_LUT_8_10 :: CDIR test_LUT_8_10
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_LUT_wedge_5_8 :: CDIR test_LUT_wedge_5_8
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_boxmc :: CDIR test_boxmc
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_boxmc_3_10 :: CDIR test_boxmc_3_10
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_boxmc_3_6 :: CDIR test_boxmc_3_6
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_boxmc_3_6_tau_scaling :: CDIR test_boxmc_3_6_tau_scaling
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_boxmc_8_10 :: CDIR test_boxmc_8_10
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_fish_plex :: CDIR test_fish_plex
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_helper_functions :: CDIR test_helper_functions
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_helper_functions_dp :: CDIR test_helper_functions_dp
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_icon_plex_utils :: CDIR test_icon_plex_utils
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_mmap :: CDIR test_mmap
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_netcdfio :: CDIR test_netcdfio
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_petsc_scatterToZero :: CDIR test_petsc_scatterToZero
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_petsc_sort :: CDIR test_petsc_sort
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_plex_solution_vecscale :: CDIR test_plex_solution_vecscale
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_pprts_symmetry :: CDIR test_pprts_symmetry
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_rrtm_lw_sw :: CDIR test_rrtm_lw_sw
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_tenstr_atm :: CDIR test_tenstr_atm
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_twostr :: CDIR test_twostr
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_wedge_boxmc :: CDIR test_wedge_boxmc
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_wedge_boxmc_5_8 :: CDIR test_wedge_boxmc_5_8
    -- Creating Cmake Test wrapper for directory :: /home/jakub/tenstream/build/generated/test_wedge_boxmc_5_8_spherical :: CDIR test_wedge_boxmc_5_8_spherical
    -- Creating example for directory: CDIR=box_cld
    -- Creating example for directory: CDIR=plexrt
    -- Creating example for directory: CDIR=pprts_ex1
    -- Creating example for directory: CDIR=rrtm_lw_sw
    -- Creating example for directory: CDIR=wetterstein_ts
    -- Configuring done
    -- Generating done
    -- Build files have been written to: /home/jakub/tenstream/build

    #Allright, lets build it:

    make -j 8

### Download LookupTables needed for the Tenstream
    cd $HOME/work/
    mkdir TenstreamLUT
    cd TenstreamLUT
    wget https://www.meteo.physik.uni-muenchen.de/~Fabian.Jakub/TenstreamLUT/LUT_3_10.diffuse.tau31.w020.aspect_zx23.g3.ds1000.nc
    wget https://www.meteo.physik.uni-muenchen.de/~Fabian.Jakub/TenstreamLUT/LUT_3_10.direct.tau31.w020.aspect_zx23.g3.phi10.theta10.ds1000.nc
    
    # and add this path to our global config file $HOME/.petscrc
    echo "-lut_basename $HOME/work/TenstreamLUT/LUT" >> $HOME/.petscrc

### Run Tenstream tests
    cd $HOME/work/tenstream/build
    bin/pfunit_test_rrtm_lw_sw

    # It should hopefully compute spectrally integrated fluxes with the Tenstream,
    # First for one core, then it would do the same for two but I did not understand how to use slurm on the system...
    # Anyway, if the output is something like:
          57 edir   346.442202580050      edn   442.721653442565      eup   495.706888324916       6.676927491201412E-002
          58 edir   339.664579003636      edn   432.454325689238      eup   509.430640270865       1.460603716576685E-002
          59 edir   333.050876216655      edn   446.521015778806      eup   523.366127457867      -9.267149987681930E-003
          60 edir   326.620064058614      edn   463.932310256503      eup   530.374999074310      -9.267149987681930E-003

Then this is at least something.
as a next step it would be cool to run it with e.g.:

    salloc -n 9
    ctest -E 'boxmc|LUT'
    
But my allocation always failed with
    salloc: error: Job submit/allocate failed: Invalid account or account/partition combination specified
I tried a couple of combinations with partitions and accounts but I am not sure what goes wrong...
So long. If there are any problems, dont hesitate to ask.