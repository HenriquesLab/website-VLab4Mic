# Templates

VLab4Mic ships with pre-configured templates for common structures, probes, virtual samples, and imaging modalities. These are ready to use in both notebooks and Python scripts.

---

## Structures

Any atomic structure in PDB or CIF format can be used with VLab4Mic. The package
includes YAML templates and example IDs for the structures below; the
corresponding CIF files are downloaded on first use and cached in
`~/.vlab4mic/structures` unless `VLAB4MIC_STRUCTURE_DIR` is set.

| Structure ID | Description | Database | Format |
| --- | --- | --- | --- |
| **1XI5** | Clathrin D6 coat with auxilin J-domain | RCSB | CIF |
| **7R5K** | Human nuclear pore complex (constricted) | RCSB | CIF |
| **3J3Y** | Atomic-level structure of the entire HIV-1 capsid (186 hexamers + 12 pentamers) | RCSB | CIF |
| **8GMO** | Bacteriophage T4 capsid shell | RCSB | CIF |

---

## Probes

Probes are configuration files that model a specific type of fluorescent labelling. Pass the probe name as `probe_template` in `image_vsample`.

### Structure-Independent Probes

These probes work with any atomic structure. Specify your target using `probe_target_type` and `probe_target_value`.

| Probe name | Description | Probe model |
| --- | --- | --- |
| **NHS_ester** | Direct label targeting lysine (LYS) residues | — |
| **Linker** | Indirect label modelled as a rigid spacer | — |
| **Antibody** | Indirect label based on an IGG antibody (anti-HIV-1) | 1HZH |
| **Nanobody** | Indirect label based on a synthetic nanobody | 7MFV |
| **GFP** | Indirect label based on GFP crystal structure | 6YLQ |
| **GFP_w_nanobody** | Indirect label based on a nanobody–eGFP complex | 6XZF |
| **mMaple** | Indirect label based on the mTFP1 fluorescent protein | 2HQK |
| **SNAP-tag** | Indirect label based on SNAP-tag with conjugated fluorophore | 6Y8P |
| **Halo-tag** | Indirect label based on HaloTag with conjugated fluorophore | 5UXZ |

Probe templates place the paratope 1 nm (10 Å) from the epitope (2 nm for the anti-p24 primary antibody; the Linker is a 20 nm rigid spacer), set the wobble (`binding.wobble_range.theta`: 10° for antibodies and nanobodies, none for SNAP-tag, Halo-tag and fluorescent proteins) and the mean tilt (`binding.tilt`, 0° in all templates). Probe distances (`binding.distance`) are in Å.

Linkage error, the distance from each fluorophore to its epitope, is not an input: it results from the probe model, the distance to epitope, the tilt and the wobble. Steric size is the largest dimension of the probe model.

### Structure-Specific Probes

Pre-configured probes tuned to particular structures.

| Probe name | Description | Target | Probe model | Structure |
| --- | --- | --- | --- | --- |
| **CCP_heavy_chain_Cterminal** | Direct probe for C-terminal of Clathrin Heavy Chain | `EQATETQ` | — | 1XI5 |
| **NPC_Nup96_Cterminal_direct** | Direct probe for C-terminal of Nup96 in the NPC | `ELAVGSL` | — | 7R5K |
| **HIV_capsid_p24_direct** | Direct probe for HIV-1 Capsid monomer (p24) | `SPRTLNA` | — | 3J3Y |
| **anti-p24_primary_antibody_HIV** | Antibody targeting HIV-1 Capsid monomer (p24) | `SPRTLNA` | 1HZH | 3J3Y |

---

## Virtual Sample Templates

| Template name | Description |
| --- | --- |
| **square1x1um_randomised** | Square field of view with a single particle placed in the centre |

---

## Modalities

Defaults as shipped in VLab4Mic 1.1.0.

| Modality | Description | Effective resolution σ, lateral × axial (nm) | PSF voxel (nm) | Pixel size (nm) | Depth of field (nm) |
| --- | --- | --- | --- | --- | --- |
| **Widefield** | Widefield epifluorescence | 130 × 400 | 10 | 100 | 1000 |
| **Confocal** | Laser scanning confocal | 100 × 300 | 10 | 70 | 1000 |
| **AiryScan** | Airyscan, modelled as a narrower Gaussian without pixel reassignment | 60 × 230 | 10 | 40 | 1000 |
| **STED** | 2D STED: depletion in the lateral plane only, confocal-like axial width; no depletion physics | 20 × 300 | 5 | 15 | 100 |
| **SMLM** | Localisation microscopy: localisation precision 5 × 5 nm (fixed) or photon-limited (axial 2.5 × lateral); 5 localisations per emitter, rendered with a Gaussian of the lateral precision, without PSF convolution | 5 × 5 (precision) | 2 | 2 | 100 |
| **Reference** | Idealised reference | 5 × 5 | 5 | 5 | 100 |

The effective resolution is the width of the Gaussian PSF that you assign to a method, a user input: set it to the value measured on your own instrument (line profiles across known structures, Fourier ring correlation or image decorrelation analysis) with `update_modality`. For SMLM the values are localisation precisions, not a PSF. Every modality template has a `detector.scanning` flag (point scanning, `exp_time` is the pixel dwell time) and a `detector.noise.em_gain` flag (EMCCD gain).

---

## Fluorophores

| Fluorophore | Photon yield (photons/s) | Photobleaching rate (per frame) | Notes |
| --- | --- | --- | --- |
| **AF647** | 100 000 | 0 | Default far-red dye |
| **AF488** | 10 000 | 0 | |
| **ATTO647N** | 150 000 | 1 × 10⁻⁵ | Parameters from pySTED (Nat. Mach. Intell. 2024), for STED simulations and simulator handoffs |

Change a probe's fluorophore with `probe_fluorophore="ATTO647N"`, and the photobleaching rate with `experiment.set_photobleaching_rate(...)`.
