---
hide:
  - toc
---

<div class="hero" markdown>

# VLab4Mic

**A Virtual Laboratory for Microscopy**

Simulate fluorescence microscopy experiments — build virtual samples, apply fluorescent labelling, and image across modalities — before stepping into the microscope room.

[Get Started](getting-started.md){ .md-button .md-button--primary }
[What's New](whats-new.md){ .md-button }
[View on GitHub](https://github.com/HenriquesLab/VLab4Mic){ .md-button }


![VLab4Mic Tutorial](img/Tutorial1.gif)
</div>

---

## Why VLab4Mic?

<div class="grid cards" markdown>

-   :material-dna:{ .lg .middle } **Virtual Samples from Atomic Structures**

    ---

    Build virtual samples directly from PDB/CIF structural models and populate fields of view with particles.

-   :material-tag-multiple:{ .lg .middle } **Realistic Fluorescent Labelling**

    ---

    Model direct and indirect labelling with antibodies, nanobodies, GFP, SNAP-tags and more — including labelling efficiency and steric hindrance.

-   :material-microscope:{ .lg .middle } **Multi-Modality Imaging Simulation**

    ---

    Simulate images of the same virtual sample in widefield, confocal, Airyscan, STED, SMLM and custom modalities, with Gaussian PSFs of a user-set effective resolution and a camera noise model.

-   :material-chart-scatter-plot:{ .lg .middle } **Parameter Sweeps**

    ---

    Systematically test parameter combinations and compare outputs — quantify how labelling efficiency, probe distance, or exposure time affect your images.

-   :material-scale-balance:{ .lg .middle } **Structural Distinguishability**

    ---

    Simulate independent realisations and score how well two candidate structures can be told apart, as a cross-validated ROC AUC with a confidence interval, a permutation test and a null control.

-   :material-ruler:{ .lg .middle } **Single-Particle Measurements & Export**

    ---

    Measure ring radii, corners, breaks and resolved sites, and export emitter and localisation tables for other simulators and analysis software.

</div>

!!! tip "New in VLab4Mic 1.1.0"
    Repeated realisations, structural distinguishability, single-particle measurements, position export, probe tilt, photobleaching and photon-limited SMLM precision. [Take the tour →](whats-new.md)

---

## Quick Start

=== "pip"

    ```bash
    pip install vlab4mic
    ```

=== "pip (with Jupyter)"

    ```bash
    pip install vlab4mic "vlab4micjupyter[local]"
    ```

Then run your first imaging simulation:

```python
from vlab4mic.experiments import image_vsample

images, noiseless, experiment = image_vsample(run_simulation=True)
```

---

## Available Notebooks

| Category | Description | Notebook | Colab |
| --- | --- | --- | --- |
| **Main Interface** | Create virtual samples and simulate image acquisition with multiple imaging modalities | [![Jupyter](https://img.shields.io/badge/jupyter-blue.svg?style=flat&logo=jupyter&logoColor=white)](https://github.com/HenriquesLab/VLab4Mic/blob/main/notebooks/VLab4Mic_main.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://githubtocolab.com/HenriquesLab/VLab4Mic/blob/main/notebooks/VLab4Mic_main.ipynb) |
| **Parameter Sweeps** | Generate and analyze simulations over parameter ranges for optimization | [![Jupyter](https://img.shields.io/badge/jupyter-blue.svg?style=flat&logo=jupyter&logoColor=white)](https://github.com/HenriquesLab/VLab4Mic/blob/main/notebooks/VLab4Mic_parameter_sweeps.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://githubtocolab.com/HenriquesLab/VLab4Mic/blob/main/notebooks/VLab4Mic_parameter_sweeps.ipynb) |
| **Structural Distinguishability** | Score how well imaging methods tell two candidate structures apart, and sweep the parameters that matter | [![Jupyter](https://img.shields.io/badge/jupyter-blue.svg?style=flat&logo=jupyter&logoColor=white)](https://github.com/HenriquesLab/VLab4Mic/blob/main/notebooks/VLab4Mic_distinguishability.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://githubtocolab.com/HenriquesLab/VLab4Mic/blob/main/notebooks/VLab4Mic_distinguishability.ipynb) |

---

## Video Tutorials

| Tutorial | Video |
| --- | --- |
| Tutorial 1 | [![Watch Tutorial 1](https://img.youtube.com/vi/YkbJg9YjsTY/hqdefault.jpg)](https://youtu.be/YkbJg9YjsTY) |
| Tutorial 2 | [![Watch Tutorial 2](https://img.youtube.com/vi/HLtcZQz92EU/hqdefault.jpg)](https://youtu.be/HLtcZQz92EU) |
| Tutorial 3 | [![Watch Tutorial 3](https://img.youtube.com/vi/Sk4gfXF-R-Q/hqdefault.jpg)](https://youtu.be/Sk4gfXF-R-Q) |

---

## Usage Options

| Option | Skills Needed | Best For |
|--------|---------------|----------|
| **Google Colab** | None | Beginners, teaching, quick experiments |
| **Local Jupyter Notebooks** | Basic installation | Smooth widget-based use |
| **Python Scripts** | Comfortable with code | Full flexibility & automation |

---

## Citation

If VLab4Mic helps your research, please cite the preprint:

```bibtex
@article{martinez_2026_vlab4mic,
  title={VLab4Mic: prediction of structural resolvability in super-resolution microscopy},
  author={Mart{\'{i}}nez, Dami{\'{a}}n and Saraiva, Bruno M. and Shakespeare, Tayla and
          Bates, Mark and Owen, Dylan M. and Leterrier, Christophe and
          Del Rosario, Mario and Henriques, Ricardo},
  year={2026},
  journal={bioRxiv},
  doi={10.64898/2026.06.02.729521},
  url={https://www.biorxiv.org/content/10.64898/2026.06.02.729521v1}
}
```

To cite the software release used in your work, cite VLab4Mic 1.1.0 on Zenodo ([doi:10.5281/zenodo.25229805](https://doi.org/10.5281/zenodo.25229805); all versions: [doi:10.5281/zenodo.21888938](https://doi.org/10.5281/zenodo.21888938)):

```bibtex
@software{vlab4mic_1_1_0,
  title={VLab4Mic: a structure-based simulator for assessing structural distinguishability in super-resolution microscopy},
  author={Mart{\'{i}}nez, Dami{\'{a}}n and Saraiva, Bruno M. and Shakespeare, Tayla and
          Del Rosario, Mario and Henriques, Ricardo},
  version={1.1.0},
  year={2026},
  publisher={Zenodo},
  doi={10.5281/zenodo.25229805},
  url={https://github.com/HenriquesLab/VLab4Mic}
}
```
