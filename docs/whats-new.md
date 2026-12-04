# What's New

VLab4Mic **1.1** is the revision release of the manuscript. It adds repeated realisations, structural distinguishability, single-particle measurements and position export, and makes the labelling and imaging models more realistic. This page is a quick tour with short examples; each section links to the full guide in [Methods](methods.md).

!!! tip "Installing 1.1"
    Until 1.1 is published on PyPI, install it from GitHub:

    ```bash
    pip install "git+https://github.com/HenriquesLab/VLab4Mic.git@revisions_update"
    python -c "import vlab4mic; print(vlab4mic.__version__)"   # 1.1.0
    ```

    Once released, `pip install --upgrade vlab4mic` is enough.

---

## New Analyses

<div class="grid cards" markdown>

-   :material-repeat:{ .lg .middle } **Repeated realisations**

    ---

    `run_replicates` simulates N independent realisations at fixed parameters, each with its own labelling, orientation, placement and noise.

    [run_replicates →](methods.md#run_replicates-independent-realisations-at-fixed-parameters)

-   :material-scale-balance:{ .lg .middle } **Structural distinguishability**

    ---

    Accuracy and ROC AUC, with bootstrap intervals, for telling two structures apart, from images, from replicates, across a sweep or from a feature table.

    [Distinguishability →](methods.md#structural-distinguishability)

-   :material-ruler:{ .lg .middle } **Single-particle measurements**

    ---

    Ring radius and width, apparent breaks, corner detection, resolved sites and filament widths.

    [Measurements →](methods.md#single-particle-measurements)

-   :material-file-export:{ .lg .middle } **Emitter and localisation export**

    ---

    ThunderSTORM-style CSV tables plus a YAML file of every parameter, for other simulators and localisation software.

    [Export →](methods.md#exporting-emitter-and-localisation-tables)

</div>

### Repeated realisations

```python
from vlab4mic.experiments import run_replicates

results, experiment = run_replicates(
    n_replicates=50,
    structure="7R5K",
    probe_template="NPC_Nup96_Cterminal_direct",
    number_of_particles=1,
    multimodal=["SMLM"],
    random_seed=1,
)
image = results[0]["images"]["SMLM"]["ch0"]
```

### Is a damaged nuclear pore distinguishable from an intact one?

```python
from vlab4mic.experiments import run_replicates
from vlab4mic.analysis.distinguishability import distinguishability_from_replicates

common = dict(
    n_replicates=50,
    structure="7R5K",
    probe_template="NPC_Nup96_Cterminal_direct",
    number_of_particles=1,
    multimodal=["SMLM"],
)
intact, _ = run_replicates(structural_integrity=1.0, random_seed=1, **common)
damaged, _ = run_replicates(structural_integrity=0.6, random_seed=2, **common)

score = distinguishability_from_replicates(intact, damaged, modality="SMLM")
print(score["auc"], score["auc_interval"])  # 0.5: indistinguishable, 1: always told apart
```

### Ring radius of a nuclear pore

```python
from vlab4mic.analysis.particle_measures import ring_measures

record = list(results[0]["positions"]["SMLM"]["ch0"].values())[0]
ring_measures(record["localisations"])  # {'radius': ..., 'width': ..., 'centre': ...}
```

### Export for other tools

```python
experiment.export_positions("/path/to/output")   # emitters.csv, localisations.csv, parameters.yml
```

---

## More Realistic Models

<div class="grid cards" markdown>

-   :material-angle-acute:{ .lg .middle } **Probe tilt**

    ---

    `probe_tilt_theta` tilts each probe away from the surface normal; the wobble is applied about the tilted axis.

-   :material-layers-outline:{ .lg .middle } **Structures on the coverslip**

    ---

    `orientation_tilt_max` keeps particles flat with a bounded random tilt; `position_jitter_nm` moves them relative to the pixels.

-   :material-vector-line:{ .lg .middle } **Local-plane normals**

    ---

    `"local_plane"` normals are correct on flat and non-convex structures such as clathrin lattices.

-   :material-weather-sunset-down:{ .lg .middle } **Photobleaching**

    ---

    A per-frame photobleaching rate for every imaging method.

-   :material-target:{ .lg .middle } **Photon-limited SMLM precision**

    ---

    Localisation precision from the photons per localisation (Mortensen et al. 2010).

-   :material-scan-helper:{ .lg .middle } **Point scanning and EMCCD**

    ---

    Pixel dwell time for confocal-type modalities and an optional gamma-distributed EMCCD gain.

</div>

### Clathrin lattices lying on the coverslip

```python
from vlab4mic.experiments import image_vsample

images, noiseless, experiment = image_vsample(
    structure="1XI5",
    probe_template="Antibody",
    probe_target_type="Sequence",
    probe_target_value="EQATETQ",
    probe_tilt_theta=30,                                 # mean tilt from the normal (degrees)
    probe_wobble_theta=10,                               # wobble cone about the tilted axis
    structure_global_normal_orientation="local_plane",   # normals for flat surfaces
    random_orientations=False,
    random_rotations=True,                               # random in-plane rotation
    orientation_tilt_max=20,                             # tilt up to 20° from +z
    position_jitter_nm=50,                               # random offset relative to pixels
    multimodal=["STED"],
    run_simulation=True,
    random_seed=3,
)
```

### Photobleaching over a frame series

```python
experiment.set_photobleaching_rate("AF647", 0.1)       # per frame
experiment.set_modality_acq("Widefield", exp_time=0.01, nframes=20)
images, noiseless = experiment.run_simulation()        # signal decays as exp(-0.1 * frame)
```

### Photon-limited SMLM precision

```python
experiment.update_modality("SMLM", precision_model="photon_limited")
experiment.set_modality_acq("SMLM", exp_time=0.02)    # AF647: 100 000 ph/s × 0.02 s = 2000 photons
images, noiseless = experiment.run_simulation()       # lateral precision ≈ 3.2 nm
```

See [Methods → Imaging options](methods.md#imaging-options) for scanning, EMCCD gain and the SMLM rendering kernel.

---

## Behaviour Changes to Know About

These changes can alter results from scripts written for 0.1.x.

| Area | Now |
| --- | --- |
| **Labelling order** | Each epitope gets a labelling-efficiency trial **before** the steric check against already-bound probes; epitopes that fail the trial do not block others |
| **Steric size** | Default is the largest dimension of the probe model |
| **Probe wobble** | The wobble set in the probe template is applied (10° for antibodies and nanobodies) |
| **SMLM images** | Localisations are rendered as Gaussians of their precision (`rendering_kernel_nm: precision`) instead of being convolved with the modality PSF; detector noise is not added to the reconstruction |
| **SMLM photons** | Photons per localisation follow the fluorophore brightness and the exposure time |
| **Realisations** | Every rebuild of a virtual sample is a new realisation, reproducible from `random_seed` |
| **Detector gain** | Deterministic, unless `em_gain: true` (EMCCD) |
| **STED default** | 2D STED: 20 nm lateral, 300 nm axial (previously 20 nm axial) |
| **AiryScan default** | 60 nm lateral (previously 61 nm) |
| **Sweep tuples** | `(start, stop, step)` with `stop` included, for every parameter (previously `(min, max, nsteps)`) |
| **SSIM** | Computed on 2-D images |

The full list, including bug fixes, is in the [Changelog](changelog.md).

---

## New Article Scripts

Over twenty new scripts reproduce the revised figures: distinguishability of clathrin domes and flat lattices, damaged and under-labelled nuclear pores, PCNA trimers, filament breaks in microtubules and actin, nuclear pore ring radius for three labels, SMLM precision modes, handoffs to pySTED, and run times. Run them all with:

```bash
python generate_figures.py
```

[Browse all scripts →](examples.md#article-figure-scripts)
