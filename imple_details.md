# Implementation Details

[Back to README](https://github.com/SJTU-NetSense-Lab/SurfNeHF#readme)

Run all commands from the repository root; code and data paths below are relative to that root.

<a id="configuration"></a>
## Configuration

Choose a scene configuration from `config/`. Shared defaults are omitted from these files: BRDF output channels `1`, spatial encoding `10` frequency bands with base `2`, BRDF learning rate equal to `train.lr`, gradient clipping `1.0`, and mask coordinates normalized with occupied labels equal to `1`. Sionna scenes train jointly; SJTU retains its BRDF-only, NeHF-only and joint phases. Set `init.device` to your CUDA device and `init.exp_name` to a new output directory name. Keep `train.auto_resume: false` for a fresh run; use `--resume CHECKPOINT` to restore a trained model. Training refuses to overwrite an existing checkpoint directory. Inference requires a checkpoint.

| Setting | Meaning |
|---|---|
| `train.T_max` | Cosine scheduler period in optimizer steps, default `3000`. |
| `mask.spacing_m` | Footprint grid spacing in meters: `0.5` for Sionna, `2.0` for SJTU. |
| `train.epochs` | Total training epochs; the phase schedule does not extend this total. |
| `model.NeHF.output_scale` | Multiplier applied to the unbounded SIREN output, in normalized height units; it is not a height cap. |
| `model.BRDF.spatially_varying` | Encode surface intersection positions alongside angular BRDF inputs. Enabled by default. |
| `model.source_power.learnable` | Learn an independent incident-power offset for each source. Enabled by default. |
| `model.source_power.initial_amplitude` | Initial incident amplitude, default `1e-3`. |
| `train.mask_loss_weight` | Normalized footprint-loss control, default `0.2`. |
| `model.render.signal_eps` | Numerical amplitude epsilon inside the logarithm, default `6e-5`. |

Resume restores the checkpoint's optimizer and scheduler, including its saved `T_max`. Mid-epoch resume reshuffles observations; it preserves the total iteration budget but is not a bitwise replay of an uninterrupted run.

Source-power offsets start at zero in dB. Incident amplitude is `initial_amplitude * 10**(offset_db / 20)`; it is not an absolute transmitter power in dBm. The source table is saved in checkpoints, and `source_powers.csv` records learned values. Set `learnable: false` for fixed-power experiments. See [source identities](#input-format) when observed angles contain noise.

The mask penalty sums the mean hinge error on occupied cells and the mean hinge error on open cells, using normalized heights. The footprint-loss contribution is `raw_mask_loss * (mask_loss_weight / 0.2) * 1e5`. The reference scale is `1e5`; the normalized default weight is `0.2`.

Sionna configurations use a -110 dBm noise reference and SIREN initialization frequency 30. SJTU uses -100 dBm, frequency 5 and a 160 m coordinate scale. Calibrate new datasets explicitly.

The A-frame configuration uses 191,309 observations, 748 iterations per epoch at batch size 256, six epochs, and 10,000 footprint-initialization steps. Signal test mode evaluates these reconstruction observations. Changing batch size changes the iteration count. Spatial and angular-only BRDF configurations require compatible checkpoint shapes.

<a id="input-format"></a>
## Input format

SurfNeHF consumes an **already-pruned dataset**. Run your scene/ROI, indoor and unreliable-observation filtering before training. The training command does not repeat pruning or split the supplied reconstruction observations into a new train/validation dataset.

Each measurement CSV needs `x,y,z,snr,az,el`: positions are local ENU meters; azimuth is clockwise from north, elevation above the horizon, both in degrees. Fractional angles are retained. All data, footprint masks and ground truth must share a geographic origin and coordinate convention. `init.world_scale` normalizes the input positions.

Optional `source_az,source_el` columns identify the incoming source independently of measurement angle noise. If omitted, the observed `az,el` define the source. The model uses one learnable effective incident-power offset per unique source direction (rounded to 0.0001 degrees); it does not identify satellites by PRN. For continuous noisy traces, supply stable source identities rather than creating a new power parameter for every observation. Inference and resume must use the same source table; unseen sources raise an error.

The footprint CSV needs `x_center,y_center,occ`, with occupied cells 1 and open cells 0. Include both classes. Coordinates are in meters, matching the observations. The packaged Sionna CSVs and masks satisfy this contract. The included Sionna training observations use SNR levels of 20 and 50.

SJTU data are included in `data/sjtu`. Their world scale is 160 m and their GT is semicolon-delimited; see [SJTU data](#sjtu-data). `config/sjtu.yml` sets the -100 dBm noise reference and SIREN initialization frequency 5. Other real-data calibrations must be set explicitly.

Public SenseMyCity measurements should be downloaded from the official source, then prepared locally using [the preparation prompt](https://github.com/SJTU-NetSense-Lab/SurfNeHF/wiki/smc_prune_prompt). We do not redistribute those public measurements.

<a id="geometry-evaluation"></a>
## Geometry evaluation

### Real measurements

`python main.py --mode eval --config config/sjtu.yml --resume CHECKPOINT` evaluates reconstructed geometry. For SJTU it reads the semicolon-delimited GT and shared geographic origin. GT codes 2/3 are occupied; other codes are open. The prediction uses these height rules: below 4 m, compare reconstructed height to 4 m; otherwise compare to the sample height minus 2 m plus the evaluator threshold. The reported `accuracy` is balanced accuracy, the mean of occupied and open recall.

### Mesh geometry

Use the installed environment:

```bash
python utils/eval_geometry.py --pred predicted.ply --gt ground_truth.ply \
  --bounds -15 -18 -2 15 13 16 --voxel-size 2 --subdivisions 5 \
  --output metrics.json
```

The bounds above are an example; choose the ROI for your scene. Supply a **fixed shared ROI in world meters**, chosen consistently for every method. Both meshes must use the same origin, orientation and scale and must be watertight for volume evaluation.

- Equation 19: mean nearest-neighbor **L1** distance from sampled prediction to GT, plus the reverse mean, without dividing by two. Default: 100,000 uniformly sampled surface points per mesh, seed 42. Independent samples can yield a nonzero distance even for identical mesh surfaces; increasing samples reduces this sampling effect.
- Equation 20: a voxel is occupied when more than half its volume lies inside the solid. The implementation approximates volume fraction with a regular grid of subvoxel midpoints (5 per axis by default). This is not a voxel-center or triangle-intersection label. Increase `--subdivisions` to check convergence near boundaries.
- Output: precision, recall, Balanced Accuracy, F1, IoU and TP/FP/TN/FN, together with settings and mesh hashes. Undefined metrics are JSON null.

`--surface-only` permits open meshes and returns only Chamfer distance. A visual scene mesh containing ground planes or open decorative surfaces is not automatically a valid solid GT. Do not interpret surface-only evaluation as voxel accuracy.

<a id="mesh-reconstruction"></a>
## Point-cloud and mesh export

`utils/export_pcd.py` exports roof and bottom points in world meters using gradient-adaptive sampling using `mask.spacing_m` from the scene configuration. `utils/export_mesh.py` exports a mesh using the same sampled surface and Open3D Poisson reconstruction. Each tool can start directly from a checkpoint; exporting a point-cloud file first is optional.

Use the configuration belonging to the checkpoint. The mesh exporter downsamples at 0.15 m, derives roof normals from NeHF gradients, sets bottom normals downward and supplies outward-facing footprint boundary wall points. It runs Screened Poisson at depth 9, removes degenerate and non-manifold primitives, then simplifies to a target of 50,000 triangles. `--target-triangles 0` disables simplification. All operations leave the learned height field unchanged.

For both checkpoint export commands, `--num-points` controls the number of roof samples (bottom points are added separately) and `--resolution` controls the sampling grid. Both default to CPU; the point-cloud exporter also accepts `--device`.

The mesh JSON report records settings and manifold/watertight checks. Inspect it and the mesh before volume evaluation. Omitting the checkpoint uses geometric normal estimation, which can misorient closely spaced roof/bottom surfaces; use the checkpoint-aware path for SurfNeHF outputs. Poisson interpolates surfaces and may slightly overshoot their bounds. It does not add measured geometry.

Reference: [Open3D surface reconstruction](https://open3d.org/docs/release/tutorial/geometry/surface_reconstruction.html).

<a id="sjtu-data"></a>
## SJTU data

This release contains our original SurfNeHF SJTU experiment dataset (`sjtu`). The measurement file is ready for training.

| File | Rows | Contents |
|---|---:|---|
| `sjtu_meas.csv` | 12,429 | GNSS observations used for training. |
| `sjtu_msk.csv` | 25,600 | Footprint mask, including occupied and open cells. |
| `sjtu_gt.csv` | 20,059 | Georeferenced voxel ground truth. |
| `sjtu_xyz_origin.csv` | 1 | Common geographic origin. |

The measurement file contains receiver `x,y,z` in local East–North–Up meters, `snr`, and satellite `az,el` in degrees. Azimuth is clockwise from north; elevation is above the horizon. Geographic `lat,lon,alt` columns are retained. The file additionally contains reference LOS/NLOS classification and filtering notes; its observed SNR remains the learning target.

The mask uses `x_center,y_center,occ`, with `occ=1` for occupied footprint and `occ=0` for open space. Extra annotation columns are preserved. The original experiment uses a coordinate scale of 160 m.

**The GT file is semicolon-delimited**, unlike the other comma-delimited files. Its columns are `loc_id,lat,lon,height,ground_truth,building_name`; the included snapshot contains `ground_truth=0` and `ground_truth=2`. Preserve these original codes when loading it rather than assuming a binary 0/1 encoding. Convert its geographic coordinates using `sjtu_xyz_origin.csv` to compare it with local measurements.

Checksums and row counts are in [the dataset manifest](https://github.com/SJTU-NetSense-Lab/SurfNeHF/blob/main/data/manifest.json). The root README provides the SurfNeHF citation. Use `config/sjtu.yml` to train and evaluate this dataset.
