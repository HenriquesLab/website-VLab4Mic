# Methods

VLab4Mic exposes high-level functions for the main workflows: `image_vsample` to create and image a virtual sample, `run_parameter_sweep` to explore parameter combinations, and `run_replicates` to simulate independent realisations. On top of these, the `vlab4mic.analysis` modules score structural distinguishability and measure single particles.

New in 1.1? See [What's New](whats-new.md) for a short tour.

---

## `image_vsample` — Create and Image a Virtual Sample

`image_vsample` creates a virtual sample from a structural model, applies fluorescent labelling, and generates imaging simulations across one or more microscopy modalities.

```python
from vlab4mic.experiments import image_vsample

images, noiseless, experiment = image_vsample()
```

The function returns:

- **`images`** — dictionary of simulated images with noise, keyed by modality name
- **`noiseless`** — dictionary of noiseless simulated images, keyed by modality name  
- **`experiment`** — object containing all modules used to generate the simulation

### Basic Usage

Running with default parameters creates a virtual sample with a default structure and probe:

```python
from vlab4mic.experiments import image_vsample

images, noiseless, experiment = image_vsample(run_simulation=True)
```

### Parameterized Usage

Specify each aspect of the virtual sample and imaging:

```python
from vlab4mic.experiments import image_vsample

modalities = ["Widefield", "Confocal", "AiryScan", "STED", "SMLM"]

images, noiseless, experiment = image_vsample(
    structure="7R5K",              # PDB ID for a Nuclear Pore Complex
    probe_template="Antibody",     # Probe template
    probe_target_type="Sequence",
    probe_target_value="ELAVGSL",  # Epitope sequence
    number_of_particles=10,
    random_rotations=True,
    rotation_angles=None,
    multimodal=modalities,
    STED={"exp_time": 0.01},       # Modality-specific parameters
    expansion_factor=1,            # Scale factor for structure coordinates
    random_seed=42,                # Set for reproducibility
    run_simulation=True,
    clear_experiment=True,
)
```

### Using Structure-Specific Probe Templates

For common structures, pre-configured probe templates are available:

```python
from vlab4mic.experiments import image_vsample

images, noiseless, experiment = image_vsample(
    structure="7R5K",
    probe_templates=["NPC_Nup96_Cterminal_direct"],
    run_simulation=True,
    clear_experiment=True,
)
```

See the [Templates](templates.md) page for the full list of available probes.

### Indirect Labelling (Primary + Secondary Probe)

VLab4Mic supports modelling of conventional primary and secondary probe labelling strategy. In a first step, primary probes are placed on the target structure. Once placed, an epitope site within the probe model will define the spatial location for a secondary probe. Then the secondary probes are placed on the already positioned primary probes. 

When secondary labelling is used, only the fluorophores on the secondary antibodies are included in the simulation.
Example use with high-level function `image_vsample`:

```python
from vlab4mic.experiments import image_vsample
import matplotlib.pyplot as plt
random_seed = 1

# Define parameters for the primary probe, such as the probe template to use.
# Further parameters can be specified; otherwise, defaults are taken from the
# probe template specified.

primary = dict(
    probe_template = "Antibody",
    probe_name="Primary-HIV",
    probe_target_type = "Sequence",
    probe_target_value = "SPRTLNA",
)

secondary_antibody = dict(
    probe_template = "Antibody",
    probe_name="Secondary-antibody",
    probe_target_type = "Primary",
    probe_target_value = "Primary-HIV",
    probe_DoL=4,
)
modalities = ["STED", "SMLM",]
image_outputs1, image_outputs_noiseless1, experiment1 = image_vsample(
    structure = "3J3Y",
    primary_probe = primary,
    secondary_probe = secondary_antibody,
    multimodal=modalities,
    clear_experiment=True,
    run_simulation=True,
    random_seed=random_seed
)
```

```python
# visualise the position of fluorophores relative to the epitope sites
fig = plt.figure(figsize=[10,15])
ax1 = fig.add_subplot(1, 1, 1, projection="3d")
target_colour="#01579D"
experiment1.particle.gen_axis_plot(
    with_sources=True, 
    axis_object=ax1,
    target_colour=target_colour,
    source_plotsize=2, 
    emitter_plotsize=10, 
    source_plotalpha=1,
    xlim=[-200,800],
    ylim=[0,1200],
    zlim=[0,700],
    view_init=[90,0,0])
```

The secondary probe model can be changed in an initialised experiment by removing the probes and clearing the labelled structure.
Note: adding primary and secondary probes with the `add_probe` method requires the flag `as_primary` to be set as `True` for the primary probe.
The rest of the parameters can be passed as keyword arguments.


```python
secondary_nanobody = dict(
    probe_template = "Nanobody",
    probe_name="Secondary-nanobody",
    probe_target_type = "Primary",
    probe_target_value = "Primary-HIV",
    probe_DoL=2,
)
experiment1.remove_probes()
experiment1.clear_labelled_structure()
experiment1.add_probe(as_primary=True, **primary)
experiment1.add_probe(as_primary=False, **secondary_nanobody)
experiment1.build(modules=["particle", "coordinate_field", "imager"])
image_outputs2, noiseless2 = experiment1.run_simulation()

# visualisation can be done similar to example above

```
![Secondary example](img/SecondaryExample.png)



### Displaying Simulation Results

```python
import matplotlib.pyplot as plt

nmods = len(modalities)
fig, axs = plt.subplots(1, nmods)
for i, mod in enumerate(modalities):
    axs[i].imshow(images[mod]["ch0"][0], cmap="magma")  # modality → channel → frames
    axs[i].set_title(mod)
plt.show()
```

---

## `run_parameter_sweep` — Sweep Over Parameter Combinations

`run_parameter_sweep` systematically generates and analyses simulations over combinations of parameter values.

```python
from vlab4mic.sweep_generator import run_parameter_sweep

sweep_gen = run_parameter_sweep(
    output_name="my_sweep",
    return_generator=True,
    save_sweep_images=True,
    save_analysis_results=True,
    run_analysis=True,
)
```

### Specifying Sweep Parameters

Pass parameter values as a **list** of explicit values, or as a **tuple `(start, stop, step)`**, which gives `start, start + step, ...` up to `stop` (included), for any parameter:

```python
from vlab4mic.sweep_generator import run_parameter_sweep

sweep_gen = run_parameter_sweep(
    structures=["7R5K"],
    probe_templates=["NPC_Nup96_Cterminal_direct"],
    sweep_repetitions=20,
    # Parameters to sweep
    labelling_efficiency=(0, 1, 0.25),           # 0, 0.25, 0.5, 0.75, 1
    structural_integrity=(0, 1, 0.25),           # 0, 0.25, 0.5, 0.75, 1
    structural_integrity_small_cluster=[300],    # Single value
    structural_integrity_large_cluster=[600],    # Single value
    exp_time=[0.001, 0.01],                      # Two values
    # Output options
    output_name="my_sweep",
    return_generator=True,
    save_sweep_images=True,
    save_analysis_results=True,
    run_analysis=True,
    random_seed=42,                              # Reproducible sweep
)
```

!!! warning "Combinatorial growth"
    All parameter combinations are tested. Setting 10 values for `labelling_efficiency` and 10 values for `structural_integrity` generates **100 combinations**. Plan accordingly.

### Available Sweep Parameters

The following parameters can be swept (pass `None` to use the default value):

| Category | Parameter |
|----------|-----------|
| **Probe** | `probe_target_type`, `probe_target_value`, `probe_target_option`, `probe_model`, `probe_fluorophore`, `probe_paratope`, `probe_conjugation_target_info`, `probe_secondary_epitope`, `peptide_motif` |
| **Probe geometry** | `probe_distance_to_epitope`, `probe_steric_hindrance`, `probe_DoL`, `probe_wobble_theta`, `probe_tilt_theta` |
| **Labelling** | `labelling_efficiency` |
| **Structural integrity** | `structural_integrity`, `structural_integrity_small_cluster`, `structural_integrity_large_cluster` |
| **Virtual sample** | `sample_dimensions`, `particle_orientations`, `xy_orientations`, `xz_orientations`, `yz_orientations`, `rotation_angles`, `random_orientations`, `random_rotations`, `orientation_tilt_max`, `position_jitter_nm` |
| **Imaging** | `pixelsize_nm`, `lateral_resolution_nm`, `axial_resolution_nm`, `psf_voxel_nm`, `depth_of_field_nm` |
| **Acquisition** | `exp_time` |

!!! note
    `minimal_distance` and `peptide_motif` are accepted but not yet swept (a warning is printed).


### Sweep-Wide Settings and Custom Metrics

Some options apply to every point of a sweep rather than being swept:

```python
from vlab4mic.sweep_generator import run_parameter_sweep
from vlab4mic.analysis.distinguishability import feature_metrics

sweep_gen = run_parameter_sweep(
    structures=["1XI5"],
    probe_templates=["Antibody"],
    probe_target_type=["Sequence"],
    probe_target_value=["EQATETQ"],
    structure_normal_orientation="local_plane",  # normals for flat lattices
    random_orientations=[False],
    random_rotations=[True],
    orientation_tilt_max=[10],                   # lying on the coverslip
    position_jitter_nm=[100],                    # ±100 nm, as in Fig. 2
    labelling_efficiency=[0.5, 0.75, 1.0],
    default_metrics=["ssim", "pearson"],         # [] to skip them
    custom_metrics=feature_metrics(["aspect_ratio", "brightness"], fov_nm=300),
    return_generator=True,
)
```

`custom_metrics` adds columns to the analysis dataframe (`sweep_gen.analysis["dataframes"]`). The [distinguishability feature metrics](#from-a-parameter-sweep-feature-tables) are built this way.

---

## Virtual Sample Geometry

### Probe Tilt and Wobble

Each probe is placed along the surface normal of its epitope. `probe_tilt_theta` sets a mean tilt from that normal, with a random azimuth, and `probe_wobble_theta` then draws the probe axis uniformly within a cone about the tilted axis. Both override the probe template (`binding.tilt`, `binding.wobble_range.theta`).

```python
from vlab4mic.experiments import image_vsample

images, noiseless, experiment = image_vsample(
    structure="3J3Y",
    probe_template="Antibody",
    probe_target_type="Sequence",
    probe_target_value="SPRTLNA",
    probe_tilt_theta=30,     # degrees from the normal
    probe_wobble_theta=10,   # half-angle of the wobble cone; 0 disables wobble
    multimodal=["STED"],
    run_simulation=True,
    random_seed=1,
)
```

### Surface Normals

How normals are computed matters for flat or non-convex structures. Set it with `structure_global_normal_orientation` in the high-level functions, or on an experiment before the particle is built:

| Mode | Normals | Suited to |
| --- | --- | --- |
| `"scaling"` (default) | Direction from the centroid of the target sites | Convex shapes (capsids, pores) |
| `"local_plane"` | Normal of a plane fitted to the nearest target sites | Any surface, including flat lattices |
| `"structure_axis"` | The structure axis for every site | Oriented assemblies |
| a vector, e.g. `[0, 0, 1]` | The same normal for every site (`"global"`) | Custom geometries |

```python
experiment.set_structure_normal_params(mode="local_plane", n_neighbours=10)
experiment.build(modules=["particle", "coordinate_field", "imager"])
```

### Particle Orientation, Tilt and Position Jitter

```python
images, noiseless, experiment = image_vsample(
    structure="1XI5",
    probe_template="Antibody",
    probe_target_type="Sequence",
    probe_target_value="EQATETQ",
    structure_global_normal_orientation="local_plane",
    number_of_particles=5,
    random_orientations=False,
    random_rotations=True,          # random rotation about the particle axis
    sample_inital_orientation=[0, 0, 1],
    orientation_tilt_max=10,        # axis drawn within 10° of +z (ventral geometry)
    position_jitter_nm=[100, 100, 0], # x, y, z offsets drawn anew for every sample
    multimodal=["Confocal", "STED"],
    run_simulation=True,
    random_seed=3,
)
```

The same options can be changed on an existing experiment with `experiment.set_virtualsample_params(orientation_tilt_max=..., position_jitter_nm=...)`.

---

## Imaging Options

VLab4Mic keeps four quantities distinct:

| Quantity | Meaning |
| --- | --- |
| **PSF width** | Standard deviation of the Gaussian PSF of a diffraction-limited method |
| **Effective resolution** | Width of the PSF that you assign to a method, including super-resolution methods; a user input (`lateral_resolution_nm`, `axial_resolution_nm`) |
| **Localisation precision** | Standard deviation of the displacement of each SMLM localisation from its emitter |
| **Rendering kernel** | Gaussian used to display SMLM localisations; by default its standard deviation equals the localisation precision |

For widefield, confocal, Airyscan and STED, emitter positions are discretised, convolved with a 3D Gaussian of the effective resolution, summed over the depth of field about the focal plane (`depth_of_field_nm`) and binned to the detector pixel. For SMLM, each emitter yields a Poisson number of localisations, each displaced once by the localisation precision and rendered without a PSF. Defaults are listed in [Templates → Modalities](templates.md#modalities).

### Photobleaching

Each emitter stops emitting after an exponentially distributed number of frames (mean `1/rate`), so the expected signal decays as `exp(-rate · frame)` for every imaging method. Set the rate in the fluorophore template (`emission.photobleaching_rate`) or on an experiment:

```python
from vlab4mic.experiments import image_vsample

_, _, experiment = image_vsample(
    structure="7R5K",
    probe_template="NPC_Nup96_Cterminal_direct",
    multimodal=["Widefield"],
    random_seed=1,
)
experiment.set_photobleaching_rate("AF647", 0.1)
experiment.set_modality_acq("Widefield", exp_time=0.01, nframes=20)
images, noiseless = experiment.run_simulation()

stack = noiseless["Widefield"]["ch0"]          # (20, ny, nx)
signal = stack.reshape(len(stack), -1).sum(1)  # signal[10] / signal[0] ≈ exp(-1)
```

### SMLM Localisation Precision and Rendering

SMLM simulates localisations: each emitter gives a Poisson number of localisations (`nlocalisations`, mean 5), each displaced once by the localisation precision. The image is a reconstruction: localisations are rendered as Gaussians (`rendering_kernel_nm`, `"precision"` by default) and are not convolved with the PSF.

=== "Fixed precision (default)"

    ```python
    experiment.update_modality(
        "SMLM",
        precision_model="fixed",
        lateral_precision=5,   # nm
        axial_precision=12.5,  # nm
        nlocalisations=5,
    )
    ```

=== "Photon-limited precision"

    The lateral precision follows from the photons per localisation (Mortensen et al. 2010); photons are the fluorophore photon yield × exposure time.

    ```python
    experiment.update_modality("SMLM", precision_model="photon_limited")
    experiment.set_modality_acq("SMLM", exp_time=0.02)  # 2000 photons for AF647
    images, noiseless = experiment.run_simulation()

    record = list(experiment.imager.get_positions("SMLM")["ch0"].values())[0]
    record["parameters"]["lateral_precision_nm"]   # ≈ 3.2 nm
    ```

    Camera and background settings (`detection_psf_sigma_nm`, `camera_pixelsize_nm`, `background_photons`, `excess_noise_factor`, `axial_precision_ratio`) can be passed to `update_modality` in the same way.

=== "Rendering kernel"

    ```python
    experiment.update_modality("SMLM", rendering_kernel_nm="precision")  # default
    experiment.update_modality("SMLM", rendering_kernel_nm=2)            # fixed 2 nm Gaussian
    experiment.update_modality("SMLM", rendering_kernel_nm=0)            # histogram
    ```

### Point Scanning

For confocal-type modalities, `scanning=True` makes `exp_time` the pixel dwell time: each emitter emits for the dwell time multiplied by its PSF footprint in pixels.

```python
experiment.update_modality("Confocal", scanning=True)
experiment.set_modality_acq("Confocal", exp_time=10e-6)  # 10 µs dwell time
```

### Detector Noise and EMCCD Gain

Detector noise is set per modality template: quantum efficiency (binomial), gain, baseline, Gaussian readout noise and analogue-to-digital conversion. The gain is deterministic unless `em_gain` is `true`, which draws a gamma-distributed EMCCD gain (excess noise factor 2):

```yaml title="my_modality.yaml (detector section)"
detector:
  scanning: false
  pixelsize: 100
  noise:
    binomial: 0.9      # quantum efficiency
    gain: 100
    em_gain: true      # EMCCD
    gaussian: {mean: 0, standard_dev: 1}
    baselevel: {mean: 100, standard_dev: 1}
    ADU: 1
```

---

## `run_replicates` — Independent Realisations at Fixed Parameters

Each realisation of a virtual sample draws its own labelling (efficiency, steric exclusion, degree of labelling, wobble and tilt), structural integrity, placement, orientation, and photon and detector noise. `run_replicates` takes the same arguments as `image_vsample` and simulates N realisations. With a `random_seed`, the sequence is reproducible.

```python
from vlab4mic.experiments import run_replicates

results, experiment = run_replicates(
    n_replicates=50,
    structure="7R5K",
    probe_template="NPC_Nup96_Cterminal_direct",
    number_of_particles=1,
    multimodal=["SMLM", "STED"],
    random_seed=1,
    export_directory="outputs",   # optional: write tables, parameters and images
    name="npc",                   # optional: name of the folder and image files
)
```

With `export_directory`, a new folder `<export_directory>/<name>_replicates` is created (the folder used is in `experiment.replicates_directory`). It holds, for every realisation, a parameter file and the emitter and localisation tables (`<date>_rep000_parameters.yml`, `<date>_rep000_SMLM_ch0_AF647_localisations.csv`, ...) and one TIFF stack per modality and channel with the realisations one after the other (`npc_SMLM_ch0.tiff`). Pass `stack_images=False` to write one TIFF per realisation instead.

Each element of `results` is a dictionary:

| Key | Content |
| --- | --- |
| `replicate` | Index of the realisation |
| `images`, `images_noiseless` | `{modality: {channel: array}}` |
| `positions` | `{modality: {channel: {fluorophore: record}}}`; a record holds `emitters` (N×3, nm), `emitter_photons`, and for SMLM `localisations`, `localisation_photons`, `localisation_uncertainty`, plus the `parameters` actually used |
| `field_emitters` | Emitter coordinates of the virtual sample, per fluorophore |

```python
image = results[0]["images"]["SMLM"]["ch0"]
record = list(results[0]["positions"]["SMLM"]["ch0"].values())[0]
localisations = record["localisations"]   # (M, 3) in nm
```

More realisations of an existing experiment can be drawn at any time with `experiment.run_replicates(n_replicates, modality="SMLM")`, for example after changing a modality parameter.

---

## Structural Distinguishability

Structural distinguishability is how well two candidate structures can be told apart under stated parameters, measured as the cross-validated **area under the ROC curve (AUC)**: the probability that a random image of B scores higher than a random image of A. An AUC of 0.5 means the structures cannot be told apart; 1 means every image is assigned correctly.

For each candidate, N independent realisations are simulated, each with its own random labelling, orientation, position and noise. Each image is reduced to features chosen for the question. Features are standardised, decorrelated by PCA retaining 95% of the variance when more than two features are used, and classified by logistic regression under stratified 5-fold cross-validation, so every image is scored by a model that has not seen it. The score is reported with:

- a 95% interval from 1,000 bootstrap resamples of the realisations (`auc_interval`, or `auc_low`/`auc_high` in tables);
- a permutation **p-value** (`n_permutations`; 200 permutations give a smallest possible p of 0.005);
- a **null control** (`null_auc`): two random halves of the realisations of one candidate, expected near 0.5. A null AUC far from 0.5 means too few realisations; increase N. In practice N = 100 per condition gives stable scores.

Accuracy (threshold 0.5) is also returned.

SSIM and Pearson correlation (used by parameter sweeps) measure similarity to a reference image; they do not measure distinguishability.

### From Replicates

```python
from vlab4mic.experiments import run_replicates
from vlab4mic.analysis.distinguishability import distinguishability_from_replicates

common = dict(
    n_replicates=50,
    structure="7R5K",
    probe_template="NPC_Nup96_Cterminal_direct",
    number_of_particles=1,
    multimodal=["SMLM", "STED"],
)
intact, _ = run_replicates(structural_integrity=1.0, random_seed=1, **common)
damaged, _ = run_replicates(structural_integrity=0.6, random_seed=2, **common)

for modality in ["SMLM", "STED"]:
    score = distinguishability_from_replicates(
        intact, damaged, modality=modality, n_permutations=200, random_state=0
    )
    print(modality, score["auc"], score["auc_interval"], score["null_auc"], score["p_value"])
```

### From Any Images

`distinguishability` works on two lists of images, simulated or experimental:

```python
from vlab4mic.analysis.distinguishability import distinguishability

score = distinguishability(images_a, images_b, features="aspect_ratio",
                           pixelsize_nm=15, fov_nm=300)
```

Available feature sets:

| `features` | Invariant to | Use |
| --- | --- | --- |
| `"shape"` (default) | Rotation, brightness | General shape comparison |
| `"whitened"` | Size, elongation, orientation | Curvature (e.g. domed vs flat) |
| `"aspect_ratio"` | Rotation, size, brightness | Elongation |
| `"radial_profile"` | Rotation | Rings; includes brightness |
| `"brightness"` | — | Control: number of labelled sites |
| `"pixels"` | — | Raw normalised pixels |
| a function | — | `image → 1-D feature vector` |

### Across a Parameter Sweep

`distinguishability_sweep` simulates both structures at every combination of the swept values and scores each modality. Modality parameters are swept as `"Modality.parameter"`.

```python
from vlab4mic.analysis.distinguishability import (
    distinguishability_sweep,
    plot_distinguishability_sweep,
)

table = distinguishability_sweep(
    structure_a=dict(structural_integrity=1.0),
    structure_b=dict(structural_integrity=0.6),
    sweep={
        "labelling_efficiency": [0.25, 0.5, 0.75, 1.0],
        "SMLM.lateral_precision": [5, 10, 20],
    },
    modalities=["SMLM"],
    n_replicates=50,
    common=dict(
        structure="7R5K",
        probe_template="NPC_Nup96_Cterminal_direct",
        number_of_particles=1,
    ),
    random_seed=1,
)
# columns: labelling_efficiency, SMLM.lateral_precision, modality, auc, auc_low, auc_high, ...
fig = plot_distinguishability_sweep(table, parameter="labelling_efficiency")
```

`structure_a` and `structure_b` can also be a structure ID or a dictionary with a local model, e.g. `dict(structure="dome.cif", structure_is_path=True)`.

### From a Parameter Sweep (Feature Tables)

For large studies, compute features inside `run_parameter_sweep` with `feature_metrics`, keep the feature table, and score it with `distinguishability_from_features`. Nothing is simulated at scoring time, so other features, controls or conditions can be tried in seconds.

```python
import pandas as pd
from vlab4mic.sweep_generator import run_parameter_sweep
from vlab4mic.analysis.distinguishability import (
    feature_metrics,
    distinguishability_from_features,
    plot_distinguishability_heatmaps,
)

tables = []
for name, integrity, seed in [("intact", [1.0], 1), ("damaged", [0.6], 2)]:
    sweep = run_parameter_sweep(
        structures=["7R5K"],
        probe_templates=["NPC_Nup96_Cterminal_direct"],
        modalities=["SMLM", "STED"],
        labelling_efficiency=[0.25, 0.5, 0.75, 1.0],
        structural_integrity=integrity,
        sweep_repetitions=50,
        custom_metrics=feature_metrics(["whitened", "brightness"], fov_nm=300),
        default_metrics=[],
        use_reference=False,
        save_sweep_images=False,
        analysis_plots=False,
        return_generator=True,
        random_seed=seed,
    )
    table = sweep.analysis["dataframes"].copy()
    table["model"] = name
    tables.append(table)
features = pd.concat(tables, ignore_index=True)   # one row per image

scores = distinguishability_from_features(
    features, "model", ("intact", "damaged"), "whitened",
    by=["modality_name", "labelling_efficiency"],
    controls={"brightness": "brightness"},          # also report brightness_auc
    replicate_column="Replica",
    random_state=1,
)
print(scores[["modality_name", "labelling_efficiency", "auc", "auc_low", "auc_high", "brightness_auc"]])
```

`plot_distinguishability_heatmaps(scores, x=..., y=..., facet="modality_name")` draws the AUC against two parameters, one panel per imaging method, and `feature_ablation` reports the AUC of each group of features alone.

---

## Single-Particle Measurements

`vlab4mic.analysis.particle_measures` measures single particles from localisations, emitters or images. Coordinates are in nm.

### Ring Radius and Width

```python
from vlab4mic.analysis.particle_measures import ring_measures, split_by_midpoint_z

record = list(results[0]["positions"]["SMLM"]["ch0"].values())[0]
locs = record["localisations"]

ring_measures(locs)                        # whole pore seen from above
ring_measures(split_by_midpoint_z(locs))   # one of the two rings
# {'radius': ..., 'width': ..., 'centre': array([...])}
```

### Corners and Apparent Breaks

```python
from vlab4mic.analysis.particle_measures import (
    count_ring_corners,
    ring_corners_from_replicates,
    has_apparent_break,
)

# one particle: eight-fold nuclear pore
count_ring_corners(locs, radius=47, r_min=30, r_max=70, n_corners=8)["n_corners"]

# a gap wider than the 45° subunit spacing appears as a break
has_apparent_break(locs, max_gap_deg=45)

# every realisation of run_replicates at once
table, images, rows = ring_corners_from_replicates(
    results, radius=47, r_min=30, r_max=70, n_corners=8, split_z=True
)
table[["replicate", "n_localisations", "radius_fit", "n_corners"]]
```

### Resolved Sites

```python
from vlab4mic.analysis.particle_measures import sites_resolved, count_resolved_sites

# from localisations: does BIC select 3 Gaussian components? (e.g. a PCNA trimer)
resolved, n_components = sites_resolved(locs, n_sites=3)

# from a rendered image: number of separate peaks
count_resolved_sites(image, pixelsize_nm=2, min_separation_nm=20)
```

### Filaments

```python
from vlab4mic.analysis.particle_measures import measure_filament_width, filament_strip_profiles

width = measure_filament_width(image, pixel_size=2)       # vertical filament, FWHM per row
width["median"], width["fwhm_avg_profile"]

strips = filament_strip_profiles(image, pixel_size=2, strip_length=20, half_width=50)
# flat strips between two filled strips are apparent breaks
```

---

## Exporting Emitter and Localisation Tables

The simulation stops at emitter positions. `export_positions` writes the emitter and localisation coordinates of the last simulation as ThunderSTORM-style CSV tables (`id`, `frame`, `x [nm]`, `y [nm]`, `z [nm]`, `intensity [photon]`, `uncertainty [nm]`), together with a YAML file of all parameters, for raw-frame or STED simulators (e.g. pySTED) and localisation analysis software:

```python
paths = experiment.export_positions("/path/to/output")
# <date>_parameters.yml
# <date>_SMLM_ch0_AF647_emitters.csv
# <date>_SMLM_ch0_AF647_localisations.csv
# <date>_STED_ch0_AF647_emitters.csv
```

Read or write tables directly:

```python
from vlab4mic.utils.io.localisation_table import read_localisation_table, write_localisation_table

table = read_localisation_table(paths[1])          # {column: numpy array}
write_localisation_table("my_points.csv", coordinates, photons=1000, uncertainty=5)
```

---

## Parameters and Provenance

Every output can be traced to the parameters that produced it:

```python
import vlab4mic
vlab4mic.__version__

params = experiment.get_parameters()
# keys: vlab4mic_version, random_seed, structure_id, normals, probes,
#       structural_integrity, virtual_sample, fluorophores,
#       imaging_modalities, acquisition, simulation
params["simulation"]   # values actually used per modality, defaults taken, skipped steps

experiment.save_parameters("/path/to/output", name="npc_run")  # <date>_npc_run_parameters.yml
```

---

## From a Structure to a Distinguishability Estimate

The steps below take you from a structure of interest to an estimate of whether a planned experiment can tell it apart from an alternative. They follow the Supplementary Protocol of the article.

1. **Install.** Use Google Colab, the LabConstrictor desktop app, local Jupyter, or `pip install vlab4mic` ([Getting Started](getting-started.md)).
2. **Choose the structure.** A PDB or mmCIF identifier, an AlphaFold model, or a custom assembly built in software such as ChimeraX (`structure`, `structure_is_path`).
3. **Choose the probe.** Pick a [template](templates.md#probes) or define your own; set the epitope by sequence or residue, the distance to epitope, degree of labelling, tilt and wobble, and check the resulting linkage error against published values for your reagents. Choose how the outward direction at each epitope is computed: from the whole structure (`"scaling"`) or from local plane fits for flat or gently curved surfaces (`"local_plane"`).
4. **Set the labelling.** Labelling efficiency and structural integrity expected for your sample (typical ranges below).
5. **Build the virtual sample.** Number of particles, orientations (fixed, within a cone with `orientation_tilt_max`, or random), in-plane rotation, positions and depth, to match how the structure sits in your sample.
6. **Choose the imaging methods.** Select the methods you are considering and set the effective resolution measured on your own instrument. For point-scanning methods, enable `scanning` and set the exposure time as the pixel dwell time.
7. **Simulate and inspect** the noiseless and noisy images.
8. **Repeat.** Run N independent realisations at fixed parameters (`run_replicates`, or `sweep_repetitions` in `run_parameter_sweep`). N = 100 per condition gives stable scores.
9. **Score distinguishability.** Use `distinguishability` for two sets of images, or `feature_metrics` followed by `distinguishability_from_features` for a sweep. Read the AUC with its confidence interval, and check that the null control is close to 0.5.
10. **Sweep** the parameters that matter for the decision, and identify the conditions where the AUC exceeds what the experiment needs.
11. **Export** emitter or localisation positions (`export_positions`) for other simulators or your own analysis.

### Recommended Parameter Ranges

| Parameter | Physical meaning | Typical range | How to estimate it |
| --- | --- | --- | --- |
| **Labelling efficiency** | Fraction of epitopes that carry a probe | 0.2–0.9 | Count labelled copies on a reference structure of known stoichiometry, such as the eight Nup96 corners of the nuclear pore |
| **Distance to epitope** | Distance from the epitope to the probe paratope; with the probe model, tilt and wobble it sets the linkage error | 1 nm (templates); resulting linkage error 0–17 nm | From structures of the probe bound to its epitope; check the linkage error against the apparent and known size of a reference structure |
| **Wobble** | Angular freedom of the probe about its axis | 0–45° | About 10° for nanobodies and antibodies (template defaults); larger for flexible linkers |
| **Structural integrity** | Fraction of the assembly present | 0.3–1.0 | Electron microscopy, or completeness of a reference structure in the same preparation |
| **Effective resolution** | Width of the PSF a method delivers on your instrument | Per method ([defaults](templates.md#modalities)) | Line profiles across known structures, Fourier ring correlation or image decorrelation analysis |
| **Localisation precision** | Displacement of each SMLM localisation from its emitter | 3–20 nm | From the localisation software, or nearest-neighbour analysis of your data |
| **Photon budget** | Photons detected per localisation | 500–10,000 | From per-localisation photon counts reported by the localisation software |

---

## Model Assumptions and Limitations

VLab4Mic forms images directly from emitter positions, without simulating raw frames, background or reconstruction, so the performance it reports is a **best case**: what an experiment can reach with ideal photophysics and a well-characterised instrument. A pilot experiment remains the final test. In particular:

- STED has no depletion physics, and Airyscan is a narrower Gaussian without pixel reassignment; all PSFs are Gaussian. The effective resolution of each method is a user input.
- Photoswitching kinetics are not modelled, and detector noise follows one camera model for all methods, including point-scanning ones.
- Steric exclusion treats each probe as a sphere of its largest dimension, and bivalent antibody binding is not modelled.
- Structures are rigid, and epitopes are labelled independently of their accessibility.

For raw frames, depletion physics or photobleaching under STED, [export the positions](#exporting-emitter-and-localisation-tables) to a dedicated simulator such as pySTED, or to ThunderSTORM for SMLM.
