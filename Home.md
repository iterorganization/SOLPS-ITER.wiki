Welcome to the SOLPS-ITER wiki!

This page is intended for code users to collate questions, tricks, bug reports, and suggestions for further code improvements or new features.

You will find most of the code documentation, including the Release Notes for new versions, in the $SOLPSTOP/doc folder.

## **Which branch for which code version?**

There are currently 4 versions of the SOLPS-ITER code suite that are supported and maintained by the IO and meant for widespread public use. These are:

* The **3.0.10 master** version: This is the reference code version. Its code base is only updated once or twice a year, when a change in the input file formats triggers a version number change), or to accompany a major change in the IMAS infrastructure, or when a critical major bugfix is implemented. This version is the most suitable for users that want a stable code base for a long period of time while running a large set of related simulations, for example.
* The **3.0.10 develop** version: This is the most current code version. It has a fast moving code base and contains all the latest bug fixes and new feature implementations. Bugs found in this version will be quickly addressed and fixed.
* The **3.1.2** (9-point-stencil) version: This version provides for a 9-point-stencil numerical treatment of all **B2.5** equations, and contains almost all the features of the 3.0.10 version. It is still a work-in-progress, but user experience is welcomed to help debugging the last remaining issues. This version however only supports the SOLPS5.2 physics model.
* The **3.2.1** (wide grids) version: This version relies on the 9-point-stencil numerical treatment and allows for the use of field-aligned unstructured grids, which can extend to cover the entire vacuum vessel. It also only supports the SOLPS5.2 physics model and many code features from the reference version are still being implemented. This version, unlike the others, also contains two **Carre** submodules, one for the original Carre code, and one for the Carre2 version, as it needs both.
When checking out the code for the first time, users are given the 3.0.10 _master_ version. To navigate between those versions, and know which branch belongs with which version, please refer to the table below. The update scripts listed will fetch the corresponding branches and attempt to position the code at their top, if there are no local uncommitted files preventing that operation. If that is successful, the script will then try to compile the main components of the code suite in standard mode. If the script fails the first time, it should be attempted a second time, as the script may have updated itself!

<img width="1187" height="406" alt="image" src="https://github.com/user-attachments/assets/04ace39b-7cf8-4aac-8168-337ea26d426a" />

## Naming conventions for SOLPS-ITER top directory

Because of the way the `debug`, `mpi`, `openmp`, `ig`, etc... scripts work, one should not use the strings "_.debug_", "_.mpi_", "_.openmp_", "_.ig_", "_.tgt_", "_.hess_", or "_.adj_" as part of the name of the SOLPS-ITER top directory.

Also, because of the way some scripts parse the toolchain name, the `HOST_NAME` variable should not contain a period ("`.`") within itself.

## Notes about applying core boundary conditions for drifts cases:

When running cases with drifts, it is recommended to use boundary conditions at the core boundary that allow for some amount of poloidal variation. For density and ion temperature, this means using (`BCCON=21`,`22`,`23` and `BCENI=23`,`24`) for single fluid H/D/T plasmas or (`BCCON=25`,`26`,`27` and `BCENI=26`,`27`) for multifluid plasmas. The poloidal variation of the electron temperature is however neglected. So the recommendation is to use `BCENE=1` to prescribe a poloidally constant electron temperature and/or `BCENE=16` to prescribe the total energy flux through the core boundary with poloidally constant _Te_, both with and without drifts. Both these BCs are compatible with the two sets of `BCCON`'s and `BCENI`'s mentioned above.

All combinations above of `BCCON`'s, `BCENE`'s and `BCENI`'s should, in principle, work with and without drifts, and should not lead to a divergence of the potential equation solver. The difference is in the physical meaning of the obtained solution in a thin layer near the core boundary, where so called 'regular' profiles (i.e. with some poloidal variation) should be transformed somehow to satisfy the chosen boundary condition. The only restriction is the recommendation NOT TO USE `BCCON=BCENE=BCENI=8` WITH DRIFTS, since it usually leads to a divergence. It is recommended to replace `BCCON=BCENE=BCENI=8` with `BCCON=BCENE=BCENI=16` (or `BCCON=BCENI=26`, `BCENE=16`, or `BCCON=22`, `BCENI=24`, `BCENE=16`).

For the potential equation the following boundary conditions are recommended: `BCPOT=11` for the targets, `BCPOT=12` for the core boundary and `BCPOT=13` for the PFR south boundary and north boundary. It can often be numerically preferable to use `BCPOT=2`, `POTPAR=0.0` on the N and S boundaries if sharp gradients near them are observed or if the drift flows lead to plasma fluxes coming into the domain through these boundaries (note: this may still yield a charge source on the core boundary).

## Recommended setting for `NFILE` variable in **Eirene** input file

The `NFILE` variable appears in block 1 of the input, as the fourth integer on the first line of integers. It contains 5 digits, so we make the equivalence `NFILE = JKLMN`. This variable governs the use of binary files _fort.10_ to _fort.15_ by **Eirene**. Please consult the **Eirene** manual for full details, but, as a reminder, here are the most common settings in use for SOLPS-ITER runs:

The unity digit, noted `NFILEN` in the code, rules the _fort.10_ and _fort.11_ files. These files contain data that can be used for **Eirene** diagnostics and data post-processing. If `NFILE=1`, these diagnostics will be written for individual strata as indicated by the flags in block 11. If `NFILE=6`, only the sum over all strata will be written out. However, it has been found that the I/O involved with these files, particularly the _fort.10_ file which can grow to a rather large size, can slow down runs on some systems, so it is recommended to users not to use these optional files by setting `NFILEN=0`.
The tens digit, `NFILEM`, is for the _fort.12_ file, which contains geometry data. This option is not used in SOLPS-ITER, so `NFILEM=0` should be used.
The hundreds digit, `NFILEL`, is for the _fort.13_ file. This file contains information that **Eirene** uses to remember data needed for the BGK neutral-neutral collisions treatment. If your case does not include neutral-neutral collisions, you can set `NFILEL=0`. Recall however that **Uinp** will include neutral-neutral collisions by default if your case includes hydrogenic and/or helium species. Thus, in such cases, **Uinp** will impose a non-zero value. This value used to be `4` if one used the **DivGeo** default (which can be set in the “`Global Eirene Data`” dialog box) or `3` from the default inherent to **Uinp** if it had not been saved from the **DivGeo** file. This discrepancy in the defaults between **Uinp** and **DivGeo** has now been fixed. In addition, and this is not yet reflected in the **Eirene** manual, values of `NFILEL` larger than `5` no longer refer to the files in XDR format, but rather to whether a “short” or “long” format will be used for the _fort.13_ file in **Eirene** stand-alone runs. When running SOLPS-ITER in coupled mode, the BGK virtual species background is always written in the “short” format, and this is enforced by the code. However, for **Eirene** stand-alone runs, values of `NFILEL` smaller than `5` expect the “long” format, which is incompatible. Thus, for consistent treatment between coupled and stand-alone runs, values of `NFILEL` larger than `5` are recommended. In addition, the best value _(mod 5)_ to use is `3`, since this will ensure that the virtual background will be read at the beginning of the first call to **Eirene**, while, for `NFILEL = 4` _(mod 5)_, this is only written at the end of the first **Eirene** call, leading to a subtle restart effect. Therefore, the recommended default for `NFILEL` is now `8`.
The thousands digit, `NFILEK`, is used for the _fort.14_ file, which, in SOLPS-ITER, is used to store the `XMCT` array, containing information relevant for load balancing between MPI processes when the `BALANCED` parallelization strategy (the recommended default when using MPI version 3 or above) is invoked. This is done when `NFILEK = 4` (read-only) or `5` (read and write) (unfortunately, again not reflected yet in the **Eirene** manual). **Uinp** assumes an MPI run, so proposes a `NFILEK = 5` default value, while the **DivGeo** default had `NFILEK = 0` (now changed to match the **Uinp** value). If you are not running with the `BALANCED` MPI parallelization strategy, you can set `NFILEK = 0`.
The myriads digit, `NFILEJ`, is used for the _fort.15_ file. This file contains data related to the “census” array, defined in block 13 of the **Eirene** input file and needed for time-dependent runs. Recall that the presence of a census stratum is governed by the number of associated trajectories, `NPRNLI`, set in **DivGeo** (also in the “`Global Eirene data`” dialog box). If you do not want a census stratum, set that value to `0` in **DivGeo** when building your case. If `NPRNLI <> 0`, then **Uinp** will have `NFILEJ = 3` as its default, to ensure the census stratum data are both written and read on each **Eirene** call, avoiding restart effects.
Therefore, for productions runs, i.e. runs with neutral-neutral collisions, MPI load-balancing, and a census stratum, the recommended (default) value for `NFILE` is `35800`.

## Controlling the amount of output produced by a SOLPS-ITER run

In extreme cases, the amount of output produced by a SOLPS-ITER run can become prohibitively large and cause problems to the file system. To avoid this, here are some tips on how you can minimize the output file size and/or I/O load of your runs:

In coupled runs, set the unit digit of the `NFILE` variable in the **Eirene** input.dat file to `0`. This avoids the production and writing, on every **Eirene** call, of the (often quite large) binary _fort.10_ and _fort.11_ files, which are only needed for some **Eirene** internal diagnostics.
During long production runs, avoid setting the `b2wdat_iout` switch (and other `b2xxxx_iout` switches) to a non-zero value, since this (especially when `b2wdat_iout` is set to `4`) can create a very large number of diagnostic files, accessed at least once per **B2.5** iteration. If you are indeed wanting to diagnose a run, only run it for a few timesteps to obtain a snapshot you can analyze in full detail. For long time-dependent runs, the `b2wdat_iout.eq.2` setting is the most appropriate if really necessary.
The code, by default, will output back the contents of the namelists it read. Depending on your compiler, the format for this may be very cumbersome. You can turn off this output, for each namelist, by setting the `WRITE_NML_XXXX` variable in that namelist to `.FALSE.` (most likely people may want to set `WRITE_NML_BND` to `.FALSE.`).
The frequency at which the tallies are written to the log file is governed by the `b2mndr_tally` switch. The higher its value, the less frequent the output. Setting that switch to `0` suppresses the tally output altogether.
Similarly, the NetCDF tracing files are appended to at frequencies governed by the `b2mndr_b2time` (for _b2time.nc_), `b2mndt_av_ntim_batch` (for _b2batch.nc_), `tallies_netcdf` (for _b2tallies.nc_), and `b2wall_netcdf` (for _b2wall.nc_). Writing of the _balance.nc_ file is controlled by the `balance_netcdf` switch. Again, the output is suppressed if those switches are set to `0`.
The tracing files in the _tracing/_ directory are appended every `ank_tracing` **B2.5** iterations, and will not be written if `ank_tracing` is set to `0`.
Eirene has its own set of tracing output switches, which are specified in block 11 of the **Eirene** input file, and described in the **Eirene** manual.

## Solved problem with DivGeo:

### After I import the equilibrium (_*.equ_) and the single null (SN) topology, the separatrix doesn't appear, only the divertor legs

**Cause:** There is a second X-point somewhere in the topology and DivGeo can't deal with it.

**Solution:** Crop the equilibrium. This can be done in the following fashion:
`cropequ path_to_input_file.equ path_to_output_file.equ`
Press `Enter` and then input the number of cells in the _R_ direction which are to be preserved, the corresponding `Rmin` and `Rmax`, and the same for the _z_ direction. For instance:
`126 0.3 0.8`
`201 -0.36 0.4`
Import the new equilibrium into **DivGeo** and check if you've cut away the secondary X-point. If your secondary X-point is in an area which you can't crop away in this simple manner, or there is another problem, consider importing one of the double-null topologies.

If cropping the equilibrium file is not possible, or there is no additional X-point, and as a general rule, if the standard topology file does not produce the expected separatrix, one should try the other topology files available in the `Import - Topology` drop-down menu.

## Solved problem with Carre:

### When I try to input a refined `pasmin` during _carre -_, it sets the `pasmin` to some strange value, like 10^-20

**Cause:** You may be using a bad form of input and **Carre** can't read the number.

**Solution:** Write `pasmin=1.0e-4`, not `pasmin=1e-4`. To correct an already written value, don't press `Backspace` but `Ctrl+H` to delete one character or `Ctrl+U` to clear the entire line.

## Solved problem with EIRENE triangulation:

### _triang_ complains about having too many wall elements

**Cause:** It has too many wall elements compared to its tolerance limit.

**Solution:** Raise the tolerance limit. Go to _$SOLPSTOP/modules/B2.5/src_ and from the folder _include/_, copy the file _DIMENSIONS.F_ into the folder _include.local/_. Then, in this file, change the line
`#define DEF_NLIM 300`
...say, to `500`. In most cases, **Uinp** will tell you how many walls your model is requiring. **DivGeo** can also tell you the numbers of wall elements it has in its model by selecting

`Window - Statistics`

After changing `DEF_NLIM` to the desired value, recompile `SOLPS`.

This error message also appears if `Commands>Simplify>Merge/Split Elements` is used to reduce the number of wall elements. The unused wall elements will appear in the statistics window (`Window>Statistics`) as "`unused numbers`". This can be easily fixed using:

`Commands>Renumber Elements`

## Solved problem with **DivGeo**:

### When I perform a variable check, IU and OU targets appear as wrong, even though I'm using single null topology

**Cause**: You may have clicked `Variables - Add - Extra targets for DN` by accident.

**Solution**: Click `Variables - Remove - Extra targets for DN`.

## Solved problem with **EIRENE** triangulation:

### Running `t` in _triang_ throws out "self-intersecting structure" and then refuses to produce an output

**Cause**: The line that marks the edges for **Eirene** computation area actually intersects itself.

**Solution**: Look closely at the _*.ps_ file **Eirene** draws - if there's a blue star in it, it may mark the place where the red line intersects itself. To check, plot the line in something that can zoom in, like `gnuplot`. In my case, this problem was initially caused when a part of the **B2.5** mesh versions protruded outside of the tokamak chamber. (Note that tiny extra cells at the end of the mesh outside the chamber are normal, these are the ending, "ghost" cells. My protrusion was bigger and not limited to one cell per row. God knows how it happened.) The triangulation routine couldn't wrap its mind around having plasma outside of the chamber, and it produced a self-intersecting line. The catch was that I couldn't see the mesh error in my _*.dg_ file, because since producing that faulty version of the mesh I had made changes to the _*.dg_ file and produced a new mesh, which didn't have this problem. So what actually needed fixing was _b2ag.dat_ file, which pointed to the earlier version of the mesh. Deleting this file AND _fort.30_ (where the same information is present, but for use by **Eirene**) allowed _triang_ to update the mesh version link and finally resolve the issue.

If you are building the _triang.eir_ file by hand, keep in mind that the list of wall index pairs (or single indices in case of limiter geometries) that are given at the end of the file to be matched to the grid corners must be given in order of increasing poloidal index as you travel along the grid.

## Solved problem with running SOLPS-ITER:

### Running _b2run_ results in an error somewhere within **Eirene**, complaining about transparent edges in triangles

**Cause**: Actually, I had a deliberate error in the _*.dg_ file. Its purpose had been to solve an earlier problem and I had forgotten to fix it. This error was that the region between two divertor targets had the `TRIA-EIRENE` parameter `0`, not `-2` as it should be.

**Solution**: Solving it was simple, I just had to set the parameter to `-2`, rerun _triang_ and run _b2run_ again. The difficult part was finding what the cause was, as the `b2run` error output complained about triangle no. 680 (among others) where I could only see triangles 1-678 in my **Eirene** files. Finally, Ray Chandra somehow extracted the position of the faulty triangles from the _fort.33_ and _fort.34_ files. He found that the triangles were located in the outermost layer of the triangulation grid, in the PFR. I assume that **Eirene** was unhappy that these triangles didn't lean against anything - there was no chamber or structure, just blank space.

All triangle edges in **Eirene** that are part of the outer contour of the grid must also be part of a "non-standard" surface. This is either a physical wall element or an absorbing surface. Otherwise, **Eirene** will return this error. The quickest way to find information about a particular triangle is to use the `(I)nquire` function inside the _triang_ script, where you can input the triangle number and the script will return the location of the triangle vertices and its neighbors.

Solved problem with running SOLPS-ITER: After a successful run, run.log contains complaints about some particles escaping
Cause: The file input.dat was the old version before I performed the triangulation fix described in the previous solved problem.

Solution: Make sure input.dat is up-to-date.

b2ag does not create a b2fgmtry file and seems stuck in an infinite loop
This can happen if the cells near the targets are very thin. One way to get out of the infinite loop is to enforce a stricter matching criterion for cell vertices. This is done by means of the 'b2agfs_geom_match_dist' switch that can be added to the b2ag.dat file. Its default value is 1.0e-6. Choosing smaller values is likely to solve the problem.

The fluxes I see in b2plot are not the same as those I extract from the main code. What is happening?
In the main code, the fluxes are computed on cell faces (left and bottom sides). In b2plot, the fluxes are interpolated to cell centers, to facilitate their plotting with the same algorithm as other plasma quantities.

I am meshing a DDN-up topology and the triangulation fails. The tria.ps file shows strange lines crossing the plasma. What is wrong?
Independent of which X-point is active, in your DG model, for ALL double-null configurations, the ordering of the targets, when filling in the Target configuration table, should ALWAYS be:

Target 1: HFS-down
Target 2: HFS-up
Target 3: LFS-up
Target 4: LFS-down
Grid coarsening with b2ag failed. What went wrong?
It is possible to coarsen the grid produced by Carre in one or both of the radial and poloidal directions, by means of the nx and ny numbers in the b2ag.dat file. However, sometimes you will get the following error message "Cell merging failed because of mismatched types", which means that the code was attempting to merge cells belonging to different topological regions of the grid, like a core and an SOL cell across the separatrix, for instance. Thus, to avoid this error, one must make sure that the coarsening is done using common divisors for the sizes of all grid regions. Remember that coarsening the B2.5 grid means you will also need to rebuild the associated triangular grids for Eirene (fort.33, fort.34, and fort.35), by means of triang script.

