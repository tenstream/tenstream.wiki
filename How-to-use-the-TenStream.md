General hints on how to start using the solver from a users perspective.

After you installed the library and a host-model which actually uses the solver, you probably wonder what will happen if you start it?

### Look-Up-Tables
Before we can compute any Radiative Transfer, we need the Look-Up-Tables for the voxel radiation-transport coefficients. Computing the LUT's is a lenghty business and has to be done for each `dx/dy`, solar zenith and azimuth angle that you wish to use.

No worries, the necessary will be computed automatically if they are not available.
The solver will search for the LUT's in the location where the `lut_basename` variable points to.
This is by default set to the local directory.
It is a good idea to pick a single location so that you don't compute the same LUT for every simulation that you want to do.
You can set the the lut_basename via commandline options e.g.:

    mpirun  ./mymodel   -lut_basename  /globally/reachable/LUT

or just put the option into your `$HOME/.petsrc`

If you want to compute the LUT independently, you may run:

    mpirun   ~/tenstream/build/createLUT_8_10  -dx 50  -sza 0

which will compute the LUT for 8 direct and 10 diffuse streams for a horizontal resolution of 50m and a zenith angle of 0 degrees. For further details look into the code....

Following are some basenames to share the LUT's at specific sites:

* Meteorological Institute Munich, LMU ::  
`-lut_basename /home/opt/cosmo_tica_lib/tenstream/optpropLUT/LUT`

* Thunder, MPI, Hamburg ::  
`-lut_basename /scratch/mpi/mpiaes/m300362/tenstream_LUT/LUT`

* Blizzard, DKRZ, Hamburg ::  
`-lut_basename /scratch/b/b380246/tenstream_LUT/LUT`

* Mistral, DKRZ, Hamburg ::  
`-lut_basename /scratch/b/b380246/tenstream_LUT/LUT`
 
There is currently no global repository for these LUT's but if someone has the capacity to host these, please get in touch!


### The solver options
The radiation solver is primarily configured by command line options, these can be given at the program call or be placed in the options file at `$HOME/.petscrc` while commandline options get preference over those specified in `.petscrc`
For a detailed description of the PETSc options, please refer to the excellent PETSc documentation.
Here, we just give some examples of switches concerning the overall RT solvers.

For all current TenStream options, run the solver with `-show_options`

#### Examples

Calculate only 2-stream solution with delta-eddington:

     ./model -twostr_only

Compute solar radiation with twostream and thermal part with schwarzschild

     ./model -twostr_only -schwarzschild

Use Neighboring-Column-Approximation (C.Klinger) for the thermal computations with a schwarzschild solution as source term and 3D TenStream for the solar part

     ./model -schwarzschild -calc_nca

Print runtime statistics at the end of a run (see where the time is spent) and show used options (to find typos in options):

    ./model -log_summary -options_left

### Matrix solver
The default behaviour of the TenStream is to use a BiConjugateGradient iterative solver and as preconditioner an incomplete-LU factorization with a fill-level of 1 on each processor without overlap.

This is a very cheap preconditioner but fails to scale for high resolution and highly parallel runs -- there it might be better to use a multigrid preconditioner.
The solver is entirely configured using command-line options.

#### Examples for solver options:
The direct and the diffuse solvers have the respective prefixes `-dir_` and `-diff_`

Show options for Krylov-Sub-Space solver:

    -dir_ksp_view -diff_ksp_view

Print why solver has converged and how many iterations were needed:

    -dir_ksp_converged_reason

Monitor convergence rate of solver with preconditioned residual (or true residual):

    -dir_ksp_monitor     (-diff_ksp_monitor -diff_ksp_monitor_true_residual)


The default solver:  
BCGS with ILU (fill-level 1) on each process independently (block-jacobi):

     -diff_ksp_type bcgs 
     -diff_pc_type bjacobi 
     -diff_sub_pc_type ilu 
     -diff_sub_pc_factor_levels 1


Multigrid preconditioning with GAMG:  
Use flexible GMRES with algebraic multigrid preconditioning. Use unsmoothed aggregation and drop coefficients below .2. On each coarse level use 5 iterations of SOR. Will coarsen problem until it solves it with direct LU on single processor... 

     -diff_ksp_type fgmres
     -diff_pc_type gamg
     -diff_pc_gamg_type agg 
     -diff_pc_gamg_agg_nsmooths 0
     -diff_pc_gamg_threshold .2     # [.01-.2]
     -diff_pc_gamg_sym_graph true
     -diff_mg_levels_ksp_type richardson
     -diff_mg_levels_ksp_max_it 5   # [1-8]
     -diff_mg_levels_pc_type sor
     
You may play around a bit with the numbers in brackets to suite your network and/or problem.
For further options to change the solver, run with `-help` (very verbose).

