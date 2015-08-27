# Compile the tenstream algorithm under Ubuntu

    sudo apt-get install gfortran openmpi-bin cmake libhdf5-mpi-dev libopenmpi-dev doxygen libnetcdf-dev libhdf5-openmpi-dev libhdf5-dev

the tenstream-project needs the newest version of petsc, download and install it following this tutorial

https://github.com/tenstream/tenstream/wiki/Install-instructions-for-thunder-at-ZMAW,-Hamburg#install-the-petsc-library

then export the petsc environment variables needed for the cmake build

    export PETSC_DIR=/path/to/petsc/git/directory
    export PETSC_ARCH=debug

Get the tenstream code
    
    git clone https://github.com/tenstream/tenstream.git

Under ubuntu it was necessary for me to directly specify the MPI dependencies, so replace the out-commented part with the MPI dependency (search for *# Set MPI Stuff*) in *tenstream/CMakeLists.txt* with:

    # Set MPI Stuff
    find_package( MPI REQUIRED )
    if(${MPI_Fortran_FOUND})
      add_definitions(${MPI_Fortran_COMPILE_FLAGS})
      include_directories(${MPI_Fortran_INCLUDE_PATH})
      link_directories(${MPI_Fortran_LIBRARIES})
      list (APPEND EXTLIB "${MPI_Fortran_LIBRARIES}" )
      include_directories(${ITAPS_INCLUDES})
      message(STATUS "+++++++ MPI FOUND")
    else(${MPI_Fortran_FOUND})
      message(WARNING "!!!!!!! MPI MISSING")
    endif(${MPI_Fortran_FOUND})
    
then build the tenstream code:

    cd tenstream
    rm -rf build ; mkdir build
    cd build
    cmake .. -DSYST=ubuntu

    # check if NETCDF, HDF5, MPI and PETSC are found correctly, then
    
    make

During make there are some warnings which can be ignored (should be fixed at some point). When you read:
     [100%] Built target test_eddington

everything worked.

