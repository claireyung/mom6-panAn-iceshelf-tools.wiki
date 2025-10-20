## Working ACCESS-rOM3 ice shelf configs: 
- Draft PR for access-om3-configs (NOT SCIENCE-READY!): https://github.com/ACCESS-NRI/access-om3-configs/pull/814
- Current spin up: https://github.com/claireyung/access-om3-configs/tree/dev-MC_4km_jra_ryf%2Bregionalpanan%2Bisf%2Bnofrazilshelf%2Btide
- With `INT_TIDE_DISSIPATION`/`READ_TIDEAMP`: https://github.com/claireyung/access-om3-configs/tree/ice_shelf_panan-nancheck3-150925files-withtidalmix
- Without `INT_TIDE_DISSIPATION`/`READ_TIDEAMP`: https://github.com/claireyung/access-om3-configs/tree/ice_shelf_panan-nancheck3-150925files-notidalmix

**Important**: 
- Removing unconnected cells from both sea ice and ocean is important for stability, otherwise it blows up - see how I did it here https://github.com/claireyung/mom6-panAn-iceshelf-tools/blob/main/generate-draft/process-topo-8k-minimal-topoedited.ipynb
- Sea ice mask should differ from ocean mask (no sea ice under ice shelves), and coverage of sea ice + ice shelf should equal ocean coverage. See also the [MOM6-SIS2 notes](https://github.com/claireyung/mom6-panAn-iceshelf-tools/blob/claire_working/docs/doc-testing-adding-iceshelf.md).

## Copy of how-to-run notes from [PR](https://github.com/claireyung/access-om3-configs/blob/dev-MC_4km_jra_ryf%2Bregionalpanan%2Bisf%2Bdraft/ice_shelf_instructions.md)

Also refer to previous notes on the ACCESS-rOM3 panantarctic with no ice shelves here: https://github.com/claireyung/access-om3-configs/blob/8km_jra_ryf_obc2-sapphirerapid-Charrassin-newparams-rerun-Wright-spinup-accessom2IC-yr9/panantarctic_instructions.md

**Important**: requires small timestep at the start, so running for a month will go over the allowed wall time. Therefore I run the first month in two steps. 

**Also important**: Code changes are required, see https://github.com/ACCESS-NRI/MOM6/issues/29 and branch https://github.com/ACCESS-NRI/MOM6/tree/ice-shelf-dev

**Also important**: If changing files, think carefully about masks and coverage. See Claire's notes/contact her if you have questions. Otherwise you might allow the ocean to talk to the atmos in the ice shelf cavities, or have sea ice grow there... 

# Instructions for starting from rest
### Step 1: run for 5 days from rest
- Remove the restart at the end of config.yaml
- In `MOM_override` set `DT = 150`, `DT_THERM = 150`
- In `input.nml` set `input_filename = 'n'`
- Use the `diag_table` for daily only diagnostics, otherwise this will bite you later since intake will load these NaN filled empty monthly netcdfs: 
`ln -s diagnostic_profiles/diag_table_isf_daily_only diag_table `
- Change coupling timestep at corner of `nuopc.runseq` to also be 150
- Change runtime in `CLOCK` section of `nuopc.runconfig` to be `ndays` and `5` for `stop_n`, `restart_n`, `stop_option`, `restart_option` etc
- do `payu setup`, `payu sweep`, `payu run` etc

### Step 2: run for 26 more days
- Comment out `input.nml` `input_filename = 'n'`
- Change `DT`, `DT_THERM` and coupling timestep to be 400 (should work - otherwise try something in between eg 300)
- Change `CLOCK` runtime in `nuopc.runconfig` to 26 days
- run

### Step 3: run February as normal
- Change `diag_table` to use monthly diagnostics: `ln -s diagnostic_profiles/diag_table_isf diag_table`
- Change runtime in `CLOCK` section of `nuopc.runconfig` to use `nmonths`, and `1` for `stop_n`, `restart_n`, `stop_option`, `restart_option` etc
- Hopefully it runs

# Instructions for starting from a restart
- Use `payu checkout --restart path/to/restart` (this should already be in the config.yaml)
- Jan 1 1901 restart from [this](https://github.com/claireyung/access-om3-configs/tree/ice_shelf_panan-nancheck3-150925files-notidalmix) run is saved here: `/g/data/ol01/cy8964/access-om3/restart/ice_shelf_panan-nancheck3-150925files-v2-notidalmix/restart012` 
- E.g.
```
payu checkout dev-MC_4km_jra_ryf+regionalpanan+isf+draft --restart /g/data/ol01/cy8964/access-om3/restart/ice_shelf_panan-nancheck3-150925files-v2-notidalmix/restart012
```
- Run - ensure diag table is `diag_table_isf`, DT is 400 (ish), input.nml has `input_filename = 'n'` commented out, CLOCK time in nuopc.runconfig is months

# Other tips
- If it crashes, drop the timestep - can check MOM CFL issues in `work/log/ocn.log`
- Might find a resub script helpful - usually it takes about 5 segfaults straight after initialisation until it finally wants to run :( e.g. https://github.com/claireyung/access-om3-configs/blob/8km_jra_ryf_obc2-sapphirerapid-Charrassin-newparams-rerun-Wright-spinup-accessom2IC-yr9/resub.sh and add `    error: resub.sh    run: rm -f resubmit.count` to `userscripts` section of `config.yaml`

## Important:
- Removing unconnected cells from both sea ice and ocean is important for stability, otherwise it blows up - see how I did it here https://github.com/claireyung/mom6-panAn-iceshelf-tools/blob/main/generate-draft/process-topo-8k-minimal-topoedited.ipynb
- For running from cold start, need `input_filename = 'n'` in `input.nml`, and a small timestep (~150) for both MOM and `nuopc.runseq`. Also probbaly need smaller time (e.g. 10 days) since 1 month won't run in the walltime limit with that small a timestep.
- Once running, comment out `input_filename = 'n'`, increase timestep to 300 and run for 21 days.
- Then increase timestep to 450 and run monthly.
- Need custom MOM6 with some hacks: https://github.com/ACCESS-NRI/MOM6/issues/29

# Code changes to MOM6 to make MOM6-NUOPC ice shelves work

See this issue!! https://github.com/ACCESS-NRI/MOM6/issues/29

Diff (including working out etc, and with undesirable making stuff public - [diff](https://github.com/ACCESS-NRI/MOM6/compare/6fcb1c25cbcd3762df9125c59f47f9afcce203dd...claireyung:MOM6:access-nri-iceshelfdev#diff-56453ad5079d638869d5f79424c60541ab82af9b45f062d8960aaea00ceaec06R399))

## 1. FATAL -> WARNING

- Ocean nuopc mesh mask not matching MOM6 ocean mask needs to be allowed, see [here](https://github.com/ACCESS-NRI/MOM6/compare/6fcb1c25cbcd3762df9125c59f47f9afcce203dd...claireyung:MOM6:access-nri-iceshelfdev#diff-68076a5015442fbab97fced84c6d2c139c715798d26b7e0fe0c542bab0b3c1d6R1341). We replace with a warning instead of fatal error.
```
        call MOM_error(WARNING, err_msg)
```

## 2. `So_omask` export in MOM nuopc cap

- Needed to change the `So_omask` export (`omask` variable) in `mom_export` subroutine of `mom_cap_methods.F90`: see [here](https://github.com/ACCESS-NRI/MOM6/compare/6fcb1c25cbcd3762df9125c59f47f9afcce203dd...claireyung:MOM6:access-nri-iceshelfdev#diff-daec6b77da203950f8789b1ce9ceb53ed29d0a2aad70aaafcac4b316f7e18b6aR684)

```
      omask(i,j) =  nint(ocean_grid%mask2dT(ig,jg)) - ceiling(ocean_state%ice_shelf_CSp%ISS%hmask(ig,jg))

```

- Needed to make `ocean_state_type` public in `mom_ocean_model_nuopc.F90` (see [here](https://github.com/ACCESS-NRI/MOM6/compare/6fcb1c25cbcd3762df9125c59f47f9afcce203dd...claireyung:MOM6:access-nri-iceshelfdev#diff-56453ad5079d638869d5f79424c60541ab82af9b45f062d8960aaea00ceaec06R136))

- also needed to make `ice_shelf_CS` contents public (see [here](https://github.com/ACCESS-NRI/MOM6/compare/6fcb1c25cbcd3762df9125c59f47f9afcce203dd...claireyung:MOM6:access-nri-iceshelfdev#diff-1dd219c57b3c7b3d77ec343cc9d8fde73d1d8ec533e5a9fa1d272649ec01a868R89))

- The subroutine `State_SetExport` also usees the ocean grid mask, applying a mask again. Doesn't do anything really, and I didn't need to change it.

- Potentially other places need this mask too. E.g. `So_t` currently has ocean in the cavities.... but it doesn't seem to be a problem because `So_omask` is correct.

## 3. Correctly initialising ice shelf in MOM nuopc cap

- use `initialize_ice_shelf_fluxes` and `initialize_ice_shelf_forces` not just `initialize_ice_shelf`. MOM6 FMS cap just uses the fluxes and forces one but if I did only those I got a segfault. See [here](https://github.com/ACCESS-NRI/MOM6/compare/6fcb1c25cbcd3762df9125c59f47f9afcce203dd...claireyung:MOM6:access-nri-iceshelfdev#diff-56453ad5079d638869d5f79424c60541ab82af9b45f062d8960aaea00ceaec06R399)

## 4. Ensuring timesteps dropped 
-> incl. `DTBT_RESET_PERIOD`
-> sea ice thermodynamic timestep (dropped coupling timestep to 150)



***

# old
Keeping notes of what I try
<img width="1133" height="624" alt="Screenshot 2025-08-27 at 6 14 16 pm" src="https://github.com/user-attachments/assets/e592aa89-9b87-448c-9ead-c8d287c06869" />
^^ want NUOPC to just know about sea ice covered ocean. But NUOPC talks directly to MOM6, unlike FMS->SIS2->MOM6.

**OSIT team meeting:** suggest comment out [line](https://github.com/ACCESS-NRI/MOM6/blob/7d90a4b1a574b651da30f23777af2481f4ed8022/config_src/drivers/nuopc_cap/mom_cap.F90#L1337C1-L1338C1)/make a warning to prevent fatal crash `FATAL from PE     0: ERROR: ESMF mesh and MOM6 domain masks are inconsistent! - MOM n, maskMesh(n), mask(n) =     1189         0         1` when `nuopc.runconfig` `mesh_ocn` doesn't like me giving it a masked version of the full ocean.

I made a new executable (https://github.com/ACCESS-NRI/ACCESS-OM3/pull/142) and then ran the model (https://github.com/claireyung/access-om3-configs/tree/ice_shelf_panan or `/home/156/cy8964/mom6-control/access-rom3/ice_shelf_panan`). It now gets past the "mesh file inconsistent with mask file" issue but ends up crashing with some strange error. I am not really sure of the best path forward.
```
forrtl: error (78): process killed (SIGTERM)
Image              PC                Routine            Line        Source             
libpthread-2.28.s  0000153ADA1D1990  Unknown               Unknown  Unknown
libpthread-2.28.s  0000153ADA1D1990  Unknown               Unknown  Unknown
libuct.so.0.0.0    0000153AD6FBA3A1  Unknown               Unknown  Unknown
libucp.so.0.0.0    0000153AD72253CA  ucp_worker_progre     Unknown  Unknown
libopen-pal.so.40  0000153AD76AD923  opal_progress         Unknown  Unknown
libopen-pal.so.40  0000153AD76ADAD5  ompi_sync_wait_mt     Unknown  Unknown
libmpi.so.40.30.7  0000153ADCCAFC79  ompi_request_defa     Unknown  Unknown
libmpi.so.40.30.7  0000153ADCC638F2  MPI_Wait              Unknown  Unknown
libesmf.so         0000153ADDF5815D  _ZN5ESMCI3VMK8com     Unknown  Unknown
libesmf.so         0000153ADDAC3CC8  _ZN5ESMCI3XXE4exe     Unknown  Unknown
libesmf.so         0000153ADDAC3422  _ZN5ESMCI3XXE4exe     Unknown  Unknown
libesmf.so         0000153ADDAC3422  _ZN5ESMCI3XXE4exe     Unknown  Unknown
libesmf.so         0000153ADDA5E7F2  _ZN5ESMCI11ArrayB     Unknown  Unknown
libesmf.so         0000153ADDA661FA  c_esmc_arraybundl     Unknown  Unknown
libesmf.so         0000153ADDFD7D7A  esmf_arraybundlem     Unknown  Unknown
libesmf.so         0000153ADE1BF2B9  esmf_fieldbundlem     Unknown  Unknown
libesmf.so         0000153ADE71BC83  nuopc_connector_m     Unknown  Unknown
libesmf.so         0000153ADDC02798  _ZN5ESMCI6FTable1     Unknown  Unknown
libesmf.so         0000153ADDC021DC  ESMCI_FTableCallE     Unknown  Unknown
libesmf.so         0000153ADDF418A4  _ZN5ESMCI2VM5ente     Unknown  Unknown
libesmf.so         0000153ADDC02E70  c_esmc_ftablecall     Unknown  Unknown
libesmf.so         0000153ADE141A68  esmf_compmod_mp_e     Unknown  Unknown
libesmf.so         0000153ADE166E89  esmf_cplcompmod_m     Unknown  Unknown
libesmf.so         0000153ADE750FAC  nuopc_driver_mp_r     Unknown  Unknown
libesmf.so         0000153ADE7520CE  nuopc_driver_mp_e     Unknown  Unknown
libesmf.so         0000153ADDEA7AF7  _ZN5ESMCI11Method     Unknown  Unknown
libesmf.so         0000153ADDEA7995  c_esmc_methodtabl     Unknown  Unknown
libesmf.so         0000153ADE038FAB  esmf_attachmethod     Unknown  Unknown
libesmf.so         0000153ADE74F2BB  nuopc_driver_mp_r     Unknown  Unknown
libesmf.so         0000153ADDC02798  _ZN5ESMCI6FTable1     Unknown  Unknown
libesmf.so         0000153ADDC021DC  ESMCI_FTableCallE     Unknown  Unknown
libesmf.so         0000153ADDF418A4  _ZN5ESMCI2VM5ente     Unknown  Unknown
libesmf.so         0000153ADDC02E70  c_esmc_ftablecall     Unknown  Unknown
libesmf.so         0000153ADE141A68  esmf_compmod_mp_e     Unknown  Unknown
libesmf.so         0000153ADE3BD5F9  esmf_gridcompmod_     Unknown  Unknown
libesmf.so         0000153ADE750775  nuopc_driver_mp_r     Unknown  Unknown
libesmf.so         0000153ADE752398  nuopc_driver_mp_e     Unknown  Unknown
libesmf.so         0000153ADDEA7AF7  _ZN5ESMCI11Method     Unknown  Unknown
libesmf.so         0000153ADDEA7995  c_esmc_methodtabl     Unknown  Unknown
libesmf.so         0000153ADE038FAB  esmf_attachmethod     Unknown  Unknown
libesmf.so         0000153ADE74F2BB  nuopc_driver_mp_r     Unknown  Unknown
libesmf.so         0000153ADDC02798  _ZN5ESMCI6FTable1     Unknown  Unknown
libesmf.so         0000153ADDC021DC  ESMCI_FTableCallE     Unknown  Unknown
libesmf.so         0000153ADDF418A4  _ZN5ESMCI2VM5ente     Unknown  Unknown
libesmf.so         0000153ADDC02E70  c_esmc_ftablecall     Unknown  Unknown
libesmf.so         0000153ADE141A68  esmf_compmod_mp_e     Unknown  Unknown
libesmf.so         0000153ADE3BD5F9  esmf_gridcompmod_     Unknown  Unknown
access-om3-MOM6-C  000000000066618D  esmapp                    141  esmApp.F90
access-om3-MOM6-C  0000000000665ACD  Unknown               Unknown  Unknown
libc-2.28.so       0000153AD9E227E5  __libc_start_main     Unknown  Unknown
access-om3-MOM6-C  00000000006659EE  Unknown               Unknown  Unknown
``` 

maybe relevant:
```
    

[cy8964@gadi-login-01 ice_shelf_panan]$ cat work/PET0003.ESMF_LogFile 

20250827 174853.623 ERROR            PET0003 med_methods_mod.F90:2629 ERROR: 11120 nans found in Foxx_evap

20250827 174853.625 ERROR            PET0003 med_methods_mod.F90:2629 ERROR: 11120 nans found in Foxx_sen

20250827 174853.625 ERROR            PET0003 med_methods_mod.F90:2634 ABORTING JOB

20250827 174853.625 ERROR            PET0003 med_phases_prep_ocn_mod.F90:330 Failure  - Passing error in return code

20250827 174853.625 ERROR            PET0003 MED:src/addon/NUOPC/src/NUOPC_ModelBase.F90:2207 Failure  - Passing error in return code

20250827 174853.625 ERROR            PET0003 ESM0001:src/addon/NUOPC/src/NUOPC_Driver.F90:3709 Failure  - Phase 'med_phases_prep_ocn_avg' Run for modelComp 1 did not return ESMF_SUCCESS

20250827 174853.625 ERROR            PET0003 ESM0001:src/addon/NUOPC/src/NUOPC_Driver.F90:3947 Failure  - Passing error in return code

20250827 174853.625 ERROR            PET0003 ESM0001:src/addon/NUOPC/src/NUOPC_Driver.F90:3623 Failure  - Passing error in return code

20250827 174853.625 ERROR            PET0003 ensemble:src/addon/NUOPC/src/NUOPC_Driver.F90:3709 Failure  - Phase 'RunPhase1' Run for modelComp 1 did not return ESMF_SUCCESS

20250827 174853.625 ERROR            PET0003 ensemble:src/addon/NUOPC/src/NUOPC_Driver.F90:3947 Failure  - Passing error in return code

20250827 174853.625 ERROR            PET0003 ensemble:src/addon/NUOPC/src/NUOPC_Driver.F90:3623 Failure  - Passing error in return code

20250827 174853.625 ERROR            PET0003 esmApp.F90:147 Failure  - Passing error in return code

20250827 174853.625 INFO             PET0003  Finalizing ESMF with endflag==ESMF_END_ABORT
```

[`med_phases_prep_ocn_mod`](https://github.com/ACCESS-NRI/CMEPS/blob/aeb81084f338b06b4b9ad94dbb9ee39208f2d74d/mediator/med_phases_prep_ocn_mod.F90): calls [NaN checker](https://github.com/ACCESS-NRI/CMEPS/blob/aeb81084f338b06b4b9ad94dbb9ee39208f2d74d/mediator/med_phases_prep_ocn_mod.F90#L328) in [`med_methods_mod`](https://github.com/ACCESS-NRI/CMEPS/blob/aeb81084f338b06b4b9ad94dbb9ee39208f2d74d/mediator/med_methods_mod.F90#L2606). `med_methods_mod` also has the tools to load the data

Why is it only `Foxx_evap` and `Foxx_sen` that have NaNs? 

Note these [are computed in MED ](https://github.com/ACCESS-NRI/CMEPS/blob/aeb81084f338b06b4b9ad94dbb9ee39208f2d74d/mediator/fd_cesm.yaml#L1007)

Idea: set to zero from MOM side? But sensible flux under ice shelves is nonzero when it melts. evap should be zero, though.

Is this default value thing relevant? It seems like UFS not CESM mode? https://github.com/ACCESS-NRI/CMEPS/blob/aeb81084f338b06b4b9ad94dbb9ee39208f2d74d/ufs/ccpp/data/MED_typedefs.F90#L13

CESM mode: if ustar is zero this could explain why evap and sen are NaNs: https://github.com/ACCESS-NRI/CMEPS/blob/aeb81084f338b06b4b9ad94dbb9ee39208f2d74d/cesm/flux_atmocn/shr_flux_mod.F90#L441

Default maybe set here?     [if (is_local%wrap%comp_present(compocn)) defaultMasks(compocn,:) = 0](https://github.com/ACCESS-NRI/CMEPS/blob/aeb81084f338b06b4b9ad94dbb9ee39208f2d74d/mediator/med_internalstate_mod.F90#L672)


## Try: `mesh_atm`
Tried to replace mesh_atm with the masked mesh instead of no mask
-> now it runs again (as it did when mesh_ocn and mesh_mask were open in the cavities)
but get similar error
```
MOM_forcing_type, forcing_SinglePointPrint: Called from applyBoundaryFluxesInOut (grounding)
MOM_forcing_type, forcing_SinglePointPrint: lon,lat =       6.704E+01     -7.329E+01
MOM_forcing_type, forcing_SinglePointPrint: ustar =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: tau_mag =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: buoy is not associated.
MOM_forcing_type, forcing_SinglePointPrint: sw =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: sw_vis_dir =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: sw_vis_dif =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: sw_nir_dir =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: sw_nir_dif =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: lw =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: latent =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: latent_evap_diag =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: latent_fprec_diag =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: latent_frunoff_diag =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: latent_frunoff_glc_diag =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: sens =             NaN
MOM_forcing_type, forcing_SinglePointPrint: evap =             NaN
MOM_forcing_type, forcing_SinglePointPrint: lprec =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: fprec =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: vprec =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: seaice_melt =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: seaice_melt_heat =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: p_surf =       1.810E+07
MOM_forcing_type, forcing_SinglePointPrint: salt_flux =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: BBL_tidal_dis =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: ustar_tidal =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: lrunoff =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: lrunoff_glc =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: frunoff =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: frunoff_glc =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: heat_content_lrunoff =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: heat_content_lrunoff_glc =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: heat_content_frunoff =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: heat_content_frunoff_glc =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: heat_content_lprec =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: heat_content_fprec =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: heat_content_vprec =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: heat_content_cond =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: heat_content_massout =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: heat_content_evap is not associated.
MOM_forcing_type, forcing_SinglePointPrint: heat_content_massout =             NaN
MOM_forcing_type, forcing_SinglePointPrint: heat_content_massin =             NaN
```
i.e. something wrong with evaporation and sensible flux.

## Try: `MED_attributes:: check_for_nans = .false.`

Initialises, but now crashes with latent also a nan.
 
```
MOM_forcing_type, forcing_SinglePointPrint: Called from applyBoundaryFluxesInOut (grounding)
MOM_forcing_type, forcing_SinglePointPrint: latent_evap_diag =             NaN
MOM_forcing_type, forcing_SinglePointPrint: lon,lat =      -7.796E+01     -7.584E+01
MOM_forcing_type, forcing_SinglePointPrint: ustar =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: latent_fprec_diag =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: latent_frunoff_diag =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: tau_mag =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: latent_frunoff_glc_diag =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: buoy is not associated.
MOM_forcing_type, forcing_SinglePointPrint: sw =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: sens =             NaN
MOM_forcing_type, forcing_SinglePointPrint: evap =             NaN
MOM_forcing_type, forcing_SinglePointPrint: sw_vis_dir =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: sw_vis_dif =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: lprec =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: sw_nir_dir =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: fprec =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: vprec =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: sw_nir_dif =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: lw =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: seaice_melt =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: seaice_melt_heat =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: latent =             NaN
MOM_forcing_type, forcing_SinglePointPrint: latent_evap_diag =             NaN
MOM_forcing_type, forcing_SinglePointPrint: p_surf =       1.420E+07
MOM_forcing_type, forcing_SinglePointPrint: salt_flux =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: latent_fprec_diag =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: latent_frunoff_diag =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: BBL_tidal_dis =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: ustar_tidal =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: latent_frunoff_glc_diag =       0.000E+00
MOM_forcing_type, forcing_SinglePointPrint: lrunoff =       0.000E+00
...
FATAL from PE     0: NaN in input field of reproducing_EFP_sum(_2d).
```
