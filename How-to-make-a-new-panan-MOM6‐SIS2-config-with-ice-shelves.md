_Steps used to make a MOM6-SIS2 1/12th degree ice shelf panan._

Some notes at the outset:
- It is helpful to save all your input files for a config in one folder, especially because some of the have fixed names that you wouldn't want to get confused with other configs.
- Generally we've tried to add metadata to netcdf files that explain the commands used to make them, often this is automatic e.g. for nco tools

## 1. Grid
The first step is to generate a supergrid. We used the [ocean_model_grid_generator](https://github.com/ACCESS-NRI/ocean_model_grid_generator). Something like the following would generate a global grid at 1/12th resolution with a transition from Mercator to fixed latitude at 75S and no shifted South Pole. These can require a lot of memory so a PBS or interative PBS job is a good idea:

```
python ocean_grid_generator.py -r 12 --no_south_cap --ensure_nj_even --bipolar_lower_lat 65 --mercator_lower_lat -75 --mercator_upper_lat 65 --match_dy so --shift_equator_to_u_point --south_ocean_lower_lat -86.5 --lower-lon -280.0 -f /scratch/x77/cy8964/grids/ocean_hgrid_025_ext.nc
```

Discussion: https://github.com/claireyung/mom6-panAn-iceshelf-tools/issues/7

## 2. Topography
We used the [Charrassin et al. 2025](https://www.nature.com/articles/s41598-024-81599-1) bathymetry and ice products, since GEBCO didn't have the required data (see [this discussion](https://github.com/claireyung/mom6-panAn-iceshelf-tools/issues/2)). However, we still need the topography where Charrassin data is not available (it's on the EPSG:3051 polar stereographic grid). So, using the topography generation pipeline is still needed. Something like this [make_OM3_025deg_topo](https://github.com/ACCESS-NRI/make_OM3_025deg_topo) but [WITHOUT the topo edits](https://github.com/ACCESS-NRI/make_OM3_025deg_topo/blob/main/gen_topo.sh#L50) which are hardcoded for the 0.25deg config. This will generate a GEBCO topography for a global context with NaNs beneath the Antarctic ice sheet.

The next step is to generate topography and ice thickness files for the new product. Similar steps are used if you want to use BedMachine. This is done in a few steps, explained in [this notebook](https://github.com/claireyung/mom6-panAn-iceshelf-tools/blob/main/generate-draft/Generate-Charrassin-bathy.ipynb)
1. Download the data from https://datadryad.org/dataset/doi:10.5061/dryad.rbnzs7hkc
2. Read the polar stereographic data and assign lat/lon values to each point using pyproj, and save the file as a netcdf with lat and lon variables
3. Use the ESMF regridder in a PBS job to create regridding weights from the polar grid to the model grid
```
qsub -I -P x77 -q hugemem -l ncpus=192,mem=5880G,walltime=05:00:00,storage=gdata/hh5+gdata/ik11+gdata/x77+gdata/vk83
module load esmf/8.6.1 openmpi/4.1.7


mpirun -np 192 ESMF_RegridWeightGen -p none -i --ignore_degenerate -s /g/data/x77/cy8964/Charrassin2025_Data/BED_ANTGG2022_lat_lon.nc -d /g/data/x77/ahg157/inputs/mom6/global-8km/topog.nc -w /g/data/x77/cy8964/mom6/input/input-8km/Regridd_Charrassin_to_8km_global_grid_Bilinear.nc -m bilinear --netcdf4 --src_regional --check
```
4. Open the topography file you generated for the global grid
5. Regrid the polar depth data to the global grid, using precalculated weights. This will look something like the following
<img width="949" height="526" alt="image" src="https://github.com/user-attachments/assets/9ded6652-e77e-4e16-bdbe-bd3542cddd76" />

6. Where data is not available in this regridded polar grid, fill with GEBCO topography we already generated
7. Save file and add metadata, maybe check if there is a discontinuity at the join.
8. Repeat for the variables `ICE_THICKNESS` and `SURFACE` (and maybe `WATER_HEIGHT`); skip the step with joining to existing topography because that doesn't exist.
This will leave you with topography files on the new grid including in ice shelf cavities. It also has it for all of Antarctica, not just the ocean bits; this allows you to run the model with a vanished ocean and dynamic ice sheet if you so desire.

## 3. Initial Conditions and Salt Restoring
We generate initial conditions by regridding ACCESS-OM2-01 data from January of the second year of output after being spun up from WOA13, see [this notebook](https://github.com/claireyung/mom6-panAn-iceshelf-tools/blob/main/initial-conditions/ACCESSOM2_IC_into_8km_grid.ipynb). Alternatives could be WOA data, but one must be careful about which temperature/salinity variable you use. We also apply some weighting to avoid leakage of warm water into the Weddell Sea, since we are extrapolating values into the cavities so simply extrapolating south is not good.

<img width="408" height="333" alt="Screenshot 2025-08-23 at 1 07 13 pm" src="https://github.com/user-attachments/assets/06dac288-4d37-4ba6-8530-f0f20b208ae2" />


Salt restoring [used a similar method](https://github.com/claireyung/mom6-panAn-iceshelf-tools/blob/main/initial-conditions/salt-restoring.ipynb) and data based on WOA13.

*Ensure your E-W boundaries are correct! And make sure your files don't have a NaN fill value of NaN, this can cause problems.*

Discussion: https://github.com/claireyung/mom6-panAn-iceshelf-tools/issues/3 and https://github.com/claireyung/mom6-panAn-iceshelf-tools/issues/13

## 4. Boundary Conditions
We generated boundary conditions at our chosen boundary latitude using the same method as the COSIMA panan using [this script](https://github.com/claireyung/mom6-panAn-iceshelf-tools/blob/main/generate-obcs/ACCESS-OM2_panan_boundary_forcing_8km.ipynb). This script uses daily output from the second year of ACCESS-OM2-01 output, potential temperature and practical salinity, to be consistent with the initial conditions. **Didn't work with recent conda environments, so may need a code update**

## 5. Truncating files
If our files were on a global grid, then we need to truncate them to the pan-Antarctic domain. We need to ensure this is consisent with all the files. We can use `nco` as an efficient `netcdf` chopper.
```
module load nco/5.0.5
module load netcdf
```
You can use `ncdump -h XX.nc` to check what the y coordinate name and size are. To crop the domain to approximately 37.5 degrees S, we did trial and error to get the right index. For `ocean_hgrid.nc` it is on a supergrid so has twice the number of points (ish) as the other variables.

```
ncks -d nyp,0,2884 -d ny,0,2883 ocean_hgrid.nc ocean_hgrid_cropped.nc
ncdump -v "y" ocean_hgrid_cropped.nc | tail -5
```

Note `nyp` number is one larger than `ny` number. The output of the second command will tell you the latitude it finishes at, adjust the nyp and ny numbers until satisfied.

Now we do the same for the smaller netcdf files, noting ny in `ocean_hgrid`=2 times ny in other files. These numbers do need to work out!
As before, this is a global grid so we truncate to get the desired grid size. I chose the top boundary to be so the top `nyp` `y` value is -37.4627.

We do the same for `topog` with the different smaller numbers since it's not on the supergrid (and same for other files as necessary)
```
ncks -d ny,0,1441 topog.nc topog_cropped.nc
```

I copied the vertical grid from the 25km model.
```
cp ../input-25km/ocean_vgrid_cropped.nc .
```

## 5. FMS input
We need to provide the coupler with a mesh mask of where to apply coupling between atmosphere - sea ice - ocean. We can use [these instructions](https://github.com/COSIMA/mom6-panan/wiki/Preparing-inputs-for-a-new-configuration). I cloned https://github.com/NOAA-GFDL/FRE-NCtools/tree/main into `/scratch` and then did the following
```
module load intel-compiler 
module load openmpi 
module load netcdf 
module load nco

autoreconf -i ./configure make make install
```

I got an error but it made executables for the files in `src` which is all I needed. I did `cd src` and copied the files I needed, which are `ocean_hgrid.nc` and `topog.nc` on the desired pan-Antarctic grid. Firstly I needed to add a variable to the topo file:

```
ncap2 -s 'defdim("ntiles",1)' -A topog.nc topog.nc
```

Then I made the mosaics

```
./make_solo_mosaic --num_tiles 1 --dir . --mosaic_name ocean_mosaic  --tile_file ocean_hgrid.nc --periodx 360
./make_quick_mosaic --input_mosaic ocean_mosaic.nc --mosaic_name grid_spec  --ocean_topog topog.nc 
```

which generated `ocean_mask.nc`, `land_mask.nc`, exchange files `atmosX...` and `landX...` and `gridspec.nc`

I skipped the `check_mask` step which makes a layout file/computational mask, see [here](https://github.com/COSIMA/mom6-panan/wiki/Preparing-inputs-for-a-new-configuration).

> [!IMPORTANT]
> When we run the model for real, we need to make sure the **sea ice** topography is used for making the exchange grid (i.e. the topography file but with 0s or NaNs in the ice shelf cavities, since we don't want sea ice or atmospheric fluxes in there). For now it doesn't really matter, since we will regenerate the file later.

Copy these files to your input directory.

## 6. Set up config

The easiest place to start is by cloning an existing config, e.g. https://github.com/COSIMA/mom6-panan

You can use `payu` to do this, for example
```
module use /g/data/vk83/modules
module load payu
payu clone --new-branch expt --branch panan-01 https://github.com/COSIMA/mom6-panan panan-01
```
Then `cd` into `panan-01`, which should have all the config files. We need to make some modifications:
- `config.yaml`: update project, shortpath, input file paths to the topography, boundary conditions, etc., possibly also change the ncpus
- `data_table`: remove the runoff line (** Though maybe you want to change the runoff file for iceberg fluxes ** )
- `diag_table`: add some ice shelf diagnostics
```
"ice",          1,"days", 1, "days", "time"
"ice_shelf_model","melt","melt_rate","ice","all",.false.,"none",2
"ice_shelf_model","thermal_driving","thermal_driving","ice","all",.false.,"none",2
"ice_shelf_model","haline_driving","haline_driving","ice","all",.false.,"none",2
"ice_shelf_model","tfreeze","tfreeze","ice","all",.false.,"none",2
"ice_shelf_model","ustar_shelf","ustar_shelf","ice","all",.false.,"none",2
```
- `MOM_input`: Remove `mask_table..X..` if not using it, might need to comment out (`!`) `LAYOUT` and `IO_LAYOUT` too. Change number of points
```
Add the following; we are just going to run with ocean everywhere to generate an area file.
```
WRITE_GEOM = 1


```

## 7. Quick run to get area

## 8. Make ice draft

## 9. Ice shelf config
- `input.nml`: Ensure that in `&MOM_input_nml` there is a line `input_filename = 'n'`. Also add the name of your `MOM_override_IS` as another parameter filename.
- `MOM_override_IS`

## 10. Layer run to get grounding line

For some reason, in my experience of this config, ALE mode requires no grounded ocean to initialise (i.e. ocean thickness always finite; it is odd since this is not requirement in idealised models). So, we initialise with layer mode to look at the output and determine where the cavity is grounded or not.
We add the following to `MOM_override_IS`, which we will remove later
```
!Turn on layer mode
#override USE_REGRIDDING = False
#override ENERGETICS_SFC_PBL = False
#override BULKMIXEDLAYER = True
#override MIXEDLAYER_RESTRAT = True
#override HMIX_MIN = 10.0
#override SAVE_INITIAL_CONDS = True
```


## 11. File making, again

## 12. Run for real!

## 13. Debugging