# SenseMyCity Pruning Prompt

[Back to README](https://github.com/SJTU-NetSense-Lab/SurfNeHF#readme) · [Input format](https://github.com/SJTU-NetSense-Lab/SurfNeHF/wiki/imple_details#input-format)

Get the public measurements and scene geometry from the [official SkyView website](https://sensemycity.pt/skyview/) and follow its attribution instructions. We do not mirror the dataset. Our preparation consists of scene-shape filtering and format conversion; readers can use the following prompt with their coding agent.

---

Prepare my downloaded SenseMyCity / SkyView dataset for SurfNeHF.

- Scene: `<library / rectory / avenue / intersection / canyon>`
- Download directory: `<local dataset directory>`
- SurfNeHF checkout: `<local repository directory>`

Read the downloaded files and the repository's input contract in `data_loader.py`. Identify delimiters, coordinate units, occupancy labels and scene geometry from the files; ask for any essential missing information rather than guessing it.

1. Put receiver positions and scene geometry into one local East–North–Up frame in meters, recording the geographic origin. Preserve observed SNR and fractional satellite angles. Azimuth must be clockwise from north; elevation must be above the horizon, both in degrees.
2. Filter the measurements using the selected building shape. Exclude receivers inside occupied geometry. Retain receiver-to-satellite rays that intersect the 3D shape or whose horizontal projection crosses its footprint, so relevant LOS rays above the roof remain available. Distinguish a building footprint from a general region boundary; explain if the supplied geometry is insufficient for this rule.
3. Keep observed SNR as the learning target. Do not replace measurements with geometry-derived signal values or add undocumented balancing or SNR thresholds.
4. Write results under the Git-ignored `data/sensemycity/<scene>/`: `<scene>_meas.csv` with `x,y,z,snr,az,el`; `<scene>_msk.csv` with `x_center,y_center,occ` (1 occupied, 0 open); and `<scene>_xyz_origin.csv`. Include both open and occupied cells in the mask.
5. Validate finite values, angular ranges, matching coordinate extents and the shape-filtering rule. Report counts before/after filtering and record the input files, origin and filtering choices. Do not introduce a new train/validation split for the reconstruction runner.
6. Create `config/<scene>.yml` using `config/sjtu.yml` as a structural reference. Set `init.exp_name` to `<scene>`, `init.data_dir` to `data/sensemycity/<scene>`, `init.ds_name` to `<scene>_meas.csv`, and `mask.path` to the prepared mask. Set `mask.spacing_m` to its grid spacing in meters. Set coordinate scale and real-data calibration from the selected scene, without silently copying SJTU-specific values. If compatible evaluation GT is unavailable, state that geometry evaluation is not ready; never fabricate GT.

Preserve the raw downloads and keep prepared public data local. Describe any required real-data calibration separately; use the SJTU configuration as a real-data format reference, with calibration appropriate to this dataset. Return the prepared paths and a short validation summary without starting training.

---

The filtering rule above describes our SurfNeHF preparation. The official website supplies the public dataset and its original attribution.
