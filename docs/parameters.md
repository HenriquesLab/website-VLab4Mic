# Parameter Reference

Complete reference for all parameters accepted by `image_vsample`, `run_replicates` and `run_parameter_sweep`.

---

## Structure Parameters

| Parameter | Description | Notes |
| --- | --- | --- |
| **structure** | 4-letter PDB ID code, or path to a local structure file | Any PDB/CIF format file |
| **structure_is_path** | Treat `structure` as a local file path rather than a PDB ID (bool, default `False`) | — |
| **structure_axis_euler** | Euler angles `[α, β, γ]` (degrees) to rotate the structure's principal axis before positioning | Default `[0, 0, 0]` |
| **structure_global_normal_orientation** | How surface normals (probe directions) are computed: `"scaling"` (default; direction from the centroid of the target sites, for convex structures), `"local_plane"` (normal of a plane fitted to neighbouring sites, for any surface including flat lattices), `"structure_axis"`, or a vector used for every site | — |
| **structure_format** | File format of the structure (`"CIF"` or `"PDB"`). Inferred from file extension when `structure_is_path` is `True` | Default `"CIF"` |

---

## Probe Parameters

| Parameter | Description |
| --- | --- |
| **probe_template** | Name of a pre-set probe configuration file (filename) |
| **probe_name** | Optional. Alternative name to identify this probe |
| **labelling_efficiency** | Probability that the probe binds a given epitope (float, default `1.0`) |
| **probe_target_type** | Type of target: `"Sequence"` (amino-acid sequence; placed at the average position of the atoms of each exact match), `"Atom_residue"` (residue type and atom name, optionally restricted to residue numbers and chains for site-specific labelling), or `"Primary"` (a primary probe, for secondary labelling) |
| **probe_target_value** | Value for the target type: a sequence string (`"ELAVGSL"`), a dictionary with `"Atom"` and `"Residue"` keys for `"Atom_residue"`, or the name of the primary probe for `"Primary"` |
| **probe_target_option** | Additional option for the probe target; used for secondary epitopes |
| **probe_distance_to_epitope** | Distance from the probe paratope to the epitope along the probe axis, in Å (float) |
| **probe_model** | 4-letter PDB ID for the atomic model of the probe itself |
| **probe_fluorophore** | Fluorophore name for emitters (e.g., `"AF647"`) |
| **probe_paratope** | If `probe_model` is set, the residue anchor point of the probe |
| **probe_conjugation_target_info** | If `probe_model` is set, dictionary specifying emitter conjugation sites |
| **probe_DoL** | Degree of labelling: mean number of fluorophores per probe, drawn from a Poisson distribution per probe. `None` uses every conjugation site; `0` gives probes without fluorophores |
| **probe_secondary_epitope** | Amino acid sequence defining the epitope on a primary antibody model |
| **probe_wobble_theta** | Maximum wobble angle (degrees): the probe axis is drawn uniformly within a cone of this half-angle about the (tilted) normal. Overrides the template value; `0` disables wobble |
| **probe_tilt_theta** | Mean tilt (degrees) between the probe axis and the surface normal, with a random azimuth; wobble is applied about the tilted axis. Overrides the template value (default `0`) |
| **probe_steric_hindrance** | Minimum distance between bound probes, in Å. Default: the largest dimension of the probe model. Each epitope first passes a labelling-efficiency trial, then is kept only if it is at least this far from epitopes already carrying a probe |
| **peptide_motif** | Dictionary specifying motif extraction for probe target sequence |
| **as_primary** | Treat the probe as a primary linker (bool) |

---

## Structural Integrity Parameters

| Parameter | Description |
| --- | --- |
| **structural_integrity** | Fraction of the epitopes kept (float, 0–1; 1 is the complete structure). The rest is removed as whole subunits, in a connected region, before labelling; removal stops within 5% of the requested fraction |
| **structural_integrity_small_cluster** | Distance (Å) within which epitopes are grouped into one subunit. Must be smaller than the spacing between subunits |
| **structural_integrity_large_cluster** | Distance (Å) between subunits within which they are neighbours: the removed region grows through neighbours, and what remains stays connected |

!!! tip "Troubleshooting"
    If structural integrity fails with *no partial disassembly is possible*, the small-cluster distance groups all epitopes into one subunit: use a distance smaller than the spacing between subunits.

---

## Virtual Sample Parameters

| Parameter | Description |
| --- | --- |
| **virtual_sample_template** | Name of the configuration file for a virtual sample template |
| **sample_dimensions** | X, Y, Z field dimensions in nanometers (list of float) |
| **sample_inital_orientation** | Orientation `[x, y, z]` of the particle axis for every particle, applied with or without random orientations (list or `None`) |
| **position_jitter_nm** | Maximum random offset (nm) of every particle, drawn anew for every virtual sample: one value for x and y, or `[x, y, z]`. Places particles at random positions relative to the detector pixels (default `None`) |
| **orientation_tilt_max** | Maximum tilt (degrees): each particle axis is drawn uniformly within this angle of `sample_inital_orientation` (default +z), e.g. structures lying on the coverslip. Combine with `random_rotations` for a random in-plane rotation |
| **number_of_particles** | Number of independent particle copies distributed in the field (int) |
| **particle_positions** | Explicit list of relative particle positions (list of arrays) |
| **random_orientations** | Randomly assign orientations to each particle (bool, default `False`) |
| **orientation_per_particle** | Explicit list of orientations, one per particle |
| **xy_orientations** | List of orientation directions on the XY plane to sample from |
| **xz_orientations** | List of orientation directions on the XZ plane to sample from |
| **yz_orientations** | List of orientation directions on the YZ plane to sample from |
| **axial_offset** | List of Z offsets from the focus plane to sample from |
| **random_placing** | Place particles at random positions (bool, default `False`) |
| **random_rotations** | Apply random 3-D rotations to particles (bool, default `False`) |
| **rotation_per_particle** | Explicit list of rotations, one per particle |
| **rotation_angles** | List of rotation angles to sample from |
| **expansion_factor** | Scale factor applied to the structure coordinates (float, default `1`) |
| **minimal_distance** | Minimum allowed distance between particles (float) |
| **clear_probes** | Clear any probes already added to the experiment before adding new ones (bool, default `False`) |
| **clear_experiment** | Fully reset the experiment object after the simulation (bool, default `False`) |

---

## Modalities Parameters

| Parameter | Description |
| --- | --- |
| **pixelsize_nm** | Image pixel size in nanometers (float or int) |
| **lateral_resolution_nm** | Lateral (XY) resolution in nanometers (float or int) |
| **axial_resolution_nm** | Axial (Z) resolution in nanometers (float or int) |
| **psf_voxel_nm** | Voxel size used to render the PSF in nanometers (float or int, default `10`) |
| **depth_of_field_nm** | Depth of field in nanometers (float or int) |
| **lateral_precision**, **axial_precision** | SMLM localisation precision (standard deviation, nm). Each localisation is displaced once by this precision |
| **nlocalisations** | Mean number of localisations per emitter (Poisson) |
| **rendering_kernel_nm** | Gaussian kernel (standard deviation, nm) used to render localisations. `"precision"` (SMLM default) uses the lateral localisation precision; `0` renders a histogram. Localisations are not convolved with the PSF, and detector noise is not added to the rendered reconstruction |
| **precision_model** | `"fixed"` (default) or `"photon_limited"`: precision from photons per localisation (Mortensen et al. 2010), with `detection_psf_sigma_nm`, `camera_pixelsize_nm`, `background_photons`, `excess_noise_factor`, `axial_precision_ratio` |
| **scanning** | Point-scanning modality: `exp_time` is the pixel dwell time, and each emitter emits for the dwell time times its PSF footprint in pixels (default `False`) |
| **em_gain** | Detector template key: `true` draws a gamma-distributed EMCCD gain (excess noise factor 2); `false` (default) applies the gain deterministically |

Pixel sizes and voxel sizes can be any positive number; the pixel size does not need to be a multiple of the voxel size. Detector noise (quantum efficiency, gain, baseline, readout noise, digitisation) is set in the modality template; the gain is deterministic unless `em_gain: true` (EMCCD).

---

## Multi-Probe Parameters

| Parameter | Description |
| --- | --- |
| **primary_probe** | Probe template name for the primary label in indirect labelling |
| **secondary_probe** | Probe template name for the secondary label in indirect labelling |
| **probe_list** | List of probe configuration dictionaries for adding multiple probes in a single call |
| **as_primary** | Treat this probe as a primary linker target for a secondary probe (bool) |

---

## Reproducibility

| Parameter | Description |
| --- | --- |
| **random_seed** | Integer seed (int or `None`). Seeds every stochastic step; each rebuild of the virtual sample (e.g. each repetition) gets its own seed drawn from it, so realisations are independent and the whole sequence is reproducible |

---

## Acquisition Parameters

| Parameter | Description |
| --- | --- |
| **exp_time** | Exposure time per frame in seconds (pixel dwell time for scanning modalities). Photons per emitter and frame are Poisson with mean `photon_yield × exp_time` (float) |
| **noise** | Include photon and detector noise in the simulation (bool) |
| **nframes** | Number of frames to simulate (int). With a fluorophore `photobleaching_rate` k (per frame) the signal decays as exp(−k·frame); set it with `experiment.set_photobleaching_rate(fluorophore, k)` |

---

## Fluorophore Parameters

| Parameter | Description |
| --- | --- |
| **photon_yield** | Photons per second emitted by each fluorophore (`emission.photon_yield` in the template) |
| **photobleaching_rate** | Per-frame rate k: each emitter stops after an exponentially distributed number of frames, so the signal decays as exp(−k·frame). `0` disables photobleaching. Set with `experiment.set_photobleaching_rate(fluorophore, k)` |

---

## Sweep, Replicate and Distinguishability Options

| Parameter | Function | Description |
| --- | --- | --- |
| **sweep_repetitions** | `run_parameter_sweep` | Independent realisations per parameter combination (default `3`) |
| **structure_normal_orientation** | `run_parameter_sweep` | Normals mode for every structure (`"local_plane"`, `"scaling"`, ...) or a normal vector |
| **default_metrics** | `run_parameter_sweep` | Metrics against the reference image (default `["ssim", "pearson"]`; `[]` to skip) |
| **custom_metrics** | `run_parameter_sweep` | Extra metric functions, e.g. `feature_metrics(["whitened", "brightness"], fov_nm=300)` |
| **use_reference** | `run_parameter_sweep` | Simulate a reference image (default `True`) |
| **n_replicates** | `run_replicates`, `distinguishability_sweep` | Number of independent realisations |
| **export_directory** | `run_replicates` | Write emitter and localisation tables of every realisation (`rep000_...`) |
| **sweep** | `distinguishability_sweep` | `{parameter: values}`; names are `image_vsample` arguments or `"Modality.parameter"` (e.g. `"SMLM.lateral_precision"`, `"STED.pixelsize_nm"`) |
| **features** | `distinguishability` | `"shape"` (default), `"whitened"`, `"aspect_ratio"`, `"radial_profile"`, `"brightness"`, `"pixels"`, or a function |
| **n_splits** | `distinguishability` | Cross-validation folds (default `5`) |
| **n_bootstrap**, **confidence** | `distinguishability` | Bootstrap resamples (default `1000`) and interval level (default `0.95`) |
| **n_permutations** | `distinguishability` | Label permutations for a p-value (default `0`: none) |
| **null_control** | `distinguishability` | Also score two random halves of structure A (default `True`) |
