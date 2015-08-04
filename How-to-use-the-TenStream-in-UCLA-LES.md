### A brief introduction how the TenStream solver is coupled to UCLA-LES

UCLA-LES is available at [www.github.com/uclales/uclales] 
The coupling with the TenStream solver is not in the master branch but available at branch `jakubfabian`  
[www.github.com/uclales/tree/jakubfabian]

#### Quick Install
Download UCLA-LES and checkout `jakubfabian` branch:

    git clone git@github.com:uclales/uclales.git
    cd uclales
    git checkout origin/jakubfabian -b jakubfabian

To build UCLA-LES with TenStream support, you need to supply the TenStream src directory aswell as the buil directory as CMakeVariables :: `TENSTREAM_DIR` and `TENSTREAM_BUILD_DIR` in your config file.  
As an example look at `uclales/config/thunder.tenstr.intel.cmake`

    cat >> config/myconfigfile.cmake <<EOF

    # TENSTREAM LIB for 3D Radiation
    set(TENSTREAM_DIR       "$ENV{HOME}/tenstream/")
    set(TENSTREAM_BUILD_DIR "$ENV{HOME}/tenstream/build/")

    EOF

Then run cmake with TenStream enabled:

    mkdir uclales/build
    cd uclales/build
    cmake   ..   -DSYST=myconfigfile   -DWITH_TENSTREAM=yes
    make -j8

That should pickup the `libtenstream` and PETSc dependencies.

If you run into any problems please consider contributing site-specific installation instructions.

In order to use the 3D radiation-interface, just specify 
   
    iradtyp = 7

in the `NAMELIST` file.

For further details on how to change the solver or solver-parameters, please refer to    
[[How to use the TenStream]].



#### Additional links for site specific configurations:

[[Install instructions for thunder at ZMAW, Hamburg]]