# Examples

Ready-to-run example scripts demonstrating common VLab4Mic workflows. Before running, make sure you have [installed VLab4Mic](getting-started.md).

Run any script with:

```bash
python path/to/script.py
```

---

## Available Scripts

| Category | Description | Script |
| --- | --- | --- |
| **Image virtual sample** | Create a virtual sample and simulate its imaging acquisition | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/image_virtual_sample.py) |
| **Parameter sweep** | Set up and run a parameter sweep analysis | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/parameter_sweep.py) |
| **Real vs Simulation** | Create a simulated image based on a real experimental image | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/real_vs_simulation.py) |
| **Custom structure** | Image a virtual sample using a custom local PDB/CIF file | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/custom_structure.py) |

---

## Article Figure Scripts

Scripts used to generate the figures in the VLab4Mic publication. Each script is self-contained and demonstrates a specific feature or validation scenario. Run them all from the repository root with:

```bash
python generate_figures.py              # every script, in order
python generate_figures.py --dry-run    # list the scripts without running them
python generate_figures.py --keep-going # continue after a failure
```

Analyses with repeated realisations read `VLAB4MIC_N_REALISATIONS` (default 100); lower it for a quick run:

```bash
VLAB4MIC_N_REALISATIONS=10 python examples/article_figures/fig2_npc_integrity_distinguishability.py
```

### Fig. 1 — Overview

| Figure | Description | Script |
| --- | --- | --- |
| **Fig. 1** | HIV capsid (3J3Y) imaged across all modalities | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig1_hiv_examples.py) |
| **Fig. 1c** | HIV-1 capsid: labelling efficiency, structural integrity and imaging method | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig1c_hiv_parameters.py) |

### Fig. 2 — Structural distinguishability and measurements

| Figure | Description | Script |
| --- | --- | --- |
| **Fig. 2b–d, S1** | Domed vs flat clathrin lattices: AUC from aspect ratio and brightness, ventral and uniform orientations | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_clathrin_distinguishability.py) |
| **Fig. S1** | Domed vs flat clathrin lattices against PSF width and linkage error | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS1_clathrin_blur_linkage.py) |
| **Fig. 2** | Incomplete vs intact nuclear pore against labelling efficiency | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_npc_integrity_distinguishability.py) |
| **Fig. 2** | Linkage error of each probe and the apparent nuclear pore size, per imaging method | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_npc_label_distinguishability.py) |
| **Fig. 2** | Corner detection on nuclear pores from SMLM localisations | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_npc_corner_detection.py) |
| **Fig. 2e, S2c** | Nuclear pore ring radius for SNAP-tag, nanobody and antibody labels against published values | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS2_npc_three_labels.py) |
| **Fig. 2** | NPC (7R5K) panel with SMLM and quantification | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_npc_panel.py) |
| **Fig. 2** | Under-labelled vs fully labelled PCNA trimer against resolution | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_pcna_labelling_distinguishability.py) |
| **Fig. S4** | Corners detected on PCNA across labelling efficiencies | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS4_pcna_sites.py) |
| **Fig. S5** | Apparent breaks and resolved corners in the nuclear pore | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS5_gaps.py) |
| **Fig. 2** | Break detection in a microtubule against labelling efficiency | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_filament_break_distinguishability.py) |
| **Fig. 2** | Break detection in an actin filament against labelling efficiency | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_filaments_actin.py) |
| **Fig. 2** | Filament diameter measured with three strategies | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_filaments.py) |
| **Fig. S** | Break detection in an experimental 3D SMLM microtubule | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_filaments_MT3D_smlm.py) |
| **Fig. S** | Break detection in an experimental 3D SMLM actin filament | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_filaments_actin3D_smlm.py) |

### Fig. 3 — Parameter sweeps and labelling

| Figure | Description | Script |
| --- | --- | --- |
| **Fig. 3 (A–C)** | Parameter sweep panels for structural comparison | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig3_abc_panels.py) |
| **Fig. 3c** | Labelling efficiency and structural integrity on the HIV capsid | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig3_c_efficiency_integrity.py) |
| **Fig. 3 (D–E)** | Parameter sweep with labelling efficiency | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig3_de_panels.py) |
| **Fig. 3** | Primary antibody alone, and with secondary antibody or nanobody | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig3_primary_secondary.py) |
| **Fig. S7** | HIV-1 capsid response curves: intact vs damaged capsid | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS7_hiv_response.py) |

### Fig. 4 — Clathrin-coated structures

| Figure | Description | Script |
| --- | --- | --- |
| **Fig. 4** | Clathrin-coated structure (CCS) imaging | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig4_ccs.py) |

### Model validation

| Figure | Description | Script |
| --- | --- | --- |
| **Fig. S** | Probe tilt and wobble about the tilted axis; local-plane vs scaling normals | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/FigS_probe_tilt_wobble_normals.py) |
| **Table S1** | Linkage error and steric size of the probe templates | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/tableS1_probe_geometry.py) |
| **Fig. S** | Nuclear pore SMLM: fixed vs photon-limited localisation precision | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_npc_precision_modes.py) |
| **Fig. S** | A single emitter traced through every stage of the imaging pipeline | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_single_emitter_pipeline.py) |
| **Fig. S8** | STED and SMLM simulations exported as emitter/localisation tables | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS8_simulator_handoffs_vlab4mic.py) |
| **Fig. S8** | Handoff of the exported emitters to pySTED (ATTO647N) | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS8_simulator_handoffs_pysted.py) |
| **Table S7** | Run times of the Fig. 2 analysis | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/tableS7_runtimes.py) |

### Nuclear pore quantification vs experimental data

| Figure | Description | Script |
| --- | --- | --- |
| **Fig. S** | NPC ring quantification simulation | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_NPC_quantification.py) |
| **Fig. S** | Widefield: simulated vs experimental nuclear pores | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_NPC_quantification_widefield.py) |
| **Fig. S** | Confocal: simulated vs experimental nuclear pores | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_NPC_quantification_confocal.py) |
| **Fig. S** | AiryScan: simulated vs experimental nuclear pores | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_NPC_quantification_airyscan.py) |
| **Fig. S** | SMLM: simulated vs experimental nuclear pores | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_NPC_quantification_smlm.py) |
| **Fig. S** | Assemble the quantification figure from the per-modality results | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_NPC_quantification_figure.py) |

### Features

| Figure | Description | Script |
| --- | --- | --- |
| **Fig. S — AlphaFold** | Using a locally downloaded AlphaFold model as input structure | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_alphafold_from_localfile.py) |
| **Fig. S — Depth of field** | Effect of depth-of-field parameter on simulated images | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_depth_of_field.py) |
| **Fig. S — Image positioning** | Using a reference image to position epitopes in the virtual sample | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_image_for_positioning.py) |
| **Fig. S — Labelling efficiency & hindrance** | Labelling efficiency and steric hindrance effects | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_LabEff_hindrance.py) |
| **Fig. S — Multicolour** | Two-colour imaging of the same structure with different probes | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_multicolour.py) |
| **Fig. S — Multiple structures** | Imaging multiple different structures in the same field of view | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_multiple_structures.py) |
| **Fig. S — Primary & secondary** | Indirect labelling with primary and secondary antibody models | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_primaryandsecondary.py) |
| **Fig. S — Probe examples** | Gallery of probe templates with tilt, wobble and normals | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_probe_examples.py) |
| **Fig. S — Site-specific labelling** | Site-specific probe conjugation on a defined residue | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_site_specific_labelling.py) |
| **Fig. S — Structural integrity** | Structural integrity parameter effects on NPC and capsid | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_structural_integrity.py) |
| **Fig. S — Structure normals** | Structure normal directions and probe positioning | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_structure_normals_and_probe_positioning.py) |
| **Fig. S — Structure parsing** | Structure parsing, asymmetric units, and multiple targets | [![script](https://img.shields.io/badge/script-grey)](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_structure_parsing_and_targets.py) |

---

## Image Virtual Sample

Demonstrates the core `image_vsample` function. In this example, 10 Nuclear Pore Complexes (NPC, model 7R5K) are labelled at the C-terminal of Nup96 and imaged across multiple modalities.

Key things shown:
- Selecting a structural model from PDB
- Using a pre-configured probe template
- Simulating acquisition across Widefield, Confocal, STED, and SMLM

[View script on GitHub →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/image_virtual_sample.py)

---

## Parameter Sweep

Demonstrates `run_parameter_sweep`. In this example, labelling efficiency and structural integrity are swept across 3 values each (9 combinations total), and each output is compared against a reference image via Pearson correlation.

Key things shown:
- Configuring sweep parameters as lists or ranges
- Running repeated simulations
- Generating heatmap analysis outputs

[View script on GitHub →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/parameter_sweep.py)

---

## Real vs Simulation

Shows how to base a simulated image on the parameters estimated from a real experimental acquisition — useful for validation and benchmarking.

[View script on GitHub →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/real_vs_simulation.py)

---

## Custom Structure

Shows how to load and use a local PDB or CIF file as the structural model, instead of downloading from the PDB database.

[View script on GitHub →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/custom_structure.py)

---

## Domed vs Flat Clathrin Lattices

Can a domed clathrin lattice be told apart from a flat one? Each lattice (models from Zenodo) is simulated with `run_parameter_sweep`, lying on the coverslip with a bounded random tilt, a random in-plane rotation and a random position relative to the pixels. Features are computed inside the sweep and scored with `distinguishability_from_features`.

Key things shown:
- `structure_normal_orientation="local_plane"`, `orientation_tilt_max`, `position_jitter_nm`
- `feature_metrics(["aspect_ratio", "brightness"])` as sweep metrics, giving one feature table for both lattices
- AUC with bootstrap interval, null control and permutation p-value, per imaging method, labelling efficiency and structural integrity
- Re-scoring a saved feature table without simulating: `python fig2_clathrin_distinguishability.py --features features.csv`

[View script on GitHub →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_clathrin_distinguishability.py)

---

## Damaged vs Intact Nuclear Pores

Can an incomplete nuclear pore be told apart from an intact one, and at which labelling efficiency? Incomplete pores come from the structural integrity model, which removes a connected block of subunits. Pores are simulated with `run_parameter_sweep` over labelling efficiency × structural integrity, imaged by SMLM and STED.

Key things shown:
- Measurements from pixels: ring radius, occupied segments of the 8-fold ring (`count_ring_corners`) and the largest azimuthal gap (`angular_gaps`)
- Scoring each feature set alone and together with `distinguishability_from_features`, with null control and p-value

[View script on GitHub →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_npc_integrity_distinguishability.py)

---

## Probe Linkage Error and Nuclear Pore Size

How much does each probe (SNAP-tag, anti-GFP nanobody, GFP + antibody) enlarge the apparent nuclear pore, and in which imaging method can it be seen? Uses `run_replicates`, `ring_measures` and `distinguishability_from_features`, with labelling efficiencies published for the reference dataset.

Key things shown:
- Different probe templates on the same structure
- Ring radius and width from SMLM localisations (`ring_measures`)
- Comparison against published radii ([Fig. 2e, S2c script](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS2_npc_three_labels.py))

[View script on GitHub →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_npc_label_distinguishability.py)

---

## PCNA Trimer: Resolved Sites

Can an under-labelled PCNA trimer (4ZTD, site-specific labels about 6 nm apart) be told apart from a fully labelled one, and at which resolution? Sweeps labelling efficiency × localisation precision with `run_parameter_sweep`, measures resolved sites (`count_resolved_sites`, `count_ring_corners` with `n_corners=3`) and generic shape and brightness features, and scores them with `distinguishability_from_features`. Fig. S4 counts corners per realisation with `ring_corners_from_replicates`.

[View script on GitHub →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_pcna_labelling_distinguishability.py) · [Fig. S4 →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS4_pcna_sites.py)

---

## Breaks in Filaments

Can a break in a microtubule or an actin filament be detected, and at which labelling efficiency? Filaments are simulated with `run_replicates`, measured strip by strip along their axis (`filament_strip_profiles`, `measure_filament_width`) — a run of flat strips between filled ones is an apparent break — and scored with `distinguishability_from_features`. The experimental-data versions apply the same analysis to 3D SMLM datasets.

[Microtubule →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_filament_break_distinguishability.py) · [Actin →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_filaments_actin.py) · [Filament width →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/fig2_filaments.py)

---

## SMLM Precision Modes

Fixed localisation precision (5/5, 5/12.5 and 10/10 nm) against photon-limited precision (Mortensen et al. 2010), swept over photons per localisation. Measures ring radius, width and the separation of the two nuclear pore rings in z.

[View script on GitHub →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_npc_precision_modes.py)

---

## Simulator Handoffs (pySTED)

VLab4Mic stops at emitter positions. These scripts export STED and SMLM simulations with `export_positions` as ThunderSTORM-style tables, build 2-D emitter maps, and pass them to pySTED with the ATTO647N fluorophore.

[VLab4Mic side →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS8_simulator_handoffs_vlab4mic.py) · [pySTED side →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS8_simulator_handoffs_pysted.py)

---

## Single Emitter Through the Pipeline

One emitter traced through every stage of image formation (photons → voxelised sample → convolution → projection → binning → detector noise → bit depth), for several photon yields and exposure times, and checked against `Imager.generate_imaging` with the same seed.

[View script on GitHub →](https://github.com/HenriquesLab/VLab4Mic/blob/main/examples/article_figures/figS_single_emitter_pipeline.py)

