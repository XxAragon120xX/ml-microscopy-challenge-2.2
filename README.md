# FrameToForce: Si–C interactions in graphene from a STEM movie, checked by DFT

**ML for Microscopy Hackathon 3 · Challenge 2.2 (Graphene Force-Field Discovery) · Team ATLAS**

> Draft README. Sections marked **TODO** are still being filled in during the hackathon.

## The question in one paragraph

The organizers give a 50-frame STEM movie of Si-doped graphene with the position of every atom. The goal is a Si–C interaction law that we can stand behind. The movie alone is not enough. The electron beam moves the atoms and the holes grow, so the motion is **not thermal**, and a model fitted only to the frames would learn beam damage. Our approach goes the other way. We get the interaction from first principles (DFT and a machine-learned potential trained on DFT) and use the movie as an **independent test**. We limit ourselves to sites where the physics is clean: an isolated Si bonded to three C (SiC₃) in an intact part of the lattice, far from edges.

## Key results (so far)

**1. One Si–C distance, four independent methods.** The projected Si–C distance at a clean SiC₃ site:

| Source | Projected Si–C | Si–C (3D) | Si height above its 3 C (Δz) |
|---|---|---|---|
| STEM movie, strict SiC₃ sites (n = 103 sightings, 71 tracks; median, 95 % CI 1.569–1.617 Å) | **1.593 Å** | — | — |
| STEM movie, anchor sites >5 Å from defects (n = 5) | 1.598 Å | — | — |
| DFT, Quantum ESPRESSO (PBE, 4×4) | **1.598 Å** | 1.758 Å | 0.73 Å |
| DFT, GPAW (PBE, 4×4)¹ | **1.597 Å** | 1.766 Å | 0.755 Å |
| MACE-MP-0 (universal ML potential) | 1.581 Å | 1.805 Å | 0.87 Å |
| Published PBE (arXiv 1704.08019) | 1.63 Å | 1.762 Å | 0.67 Å |

Δz is the height of the Si above its three bonded C, not above the far graphene plane. The projection uses Δz: d_proj = √(r_3D² − Δz²). ¹ Same settings as QE (a = 2.467 Å, 16 Å cell height, forces < 0.0257 eV/Å), except Marzari–Vanderbilt smearing 0.01 Ry instead of 0.02 Ry. The projected distance agrees to 0.001 Å, so no rerun was needed.

The movie agrees with DFT to within 0.005 Å. It fixes the equilibrium geometry only. Well depth and stiffness come from DFT, phonons and EELS (point 2). It only agrees because the Si **buckles out of the plane**. A flat Si would project to 1.67 Å, and the full 3D bond to 1.76–1.80 Å. Any interaction law fitted to the 2D distances in the movie has to account for this projection.

**2. The Si–C well is stiff and anharmonic.** DFT scan of the Si moving in the plane toward one C neighbour (QE, frozen lattice, 7 points from −0.24 to +0.24 Å):

- curvature k = 38.3 eV/Å², i.e. ħω = 75.5 meV for the Si vibrating alone (an upper bound, because the neighbours are frozen)
- asymmetric well: at 0.24 Å the energy rises 1.33 eV toward the C but only 0.92 eV away from it. The repulsion is steeper than the pull, so a harmonic U(r) is not enough.
- reference: vibrational EELS measures ~55 meV for this mode (Hage et al., *Science* 2020). Letting the neighbours move brings it down to the measured value. **GPAW finite-difference phonons for the same 13-atom fragment as Hage (Si + 12 C, 78 displaced calculations) give 52.4 meV**, against 52 meV for Hage's fragment and ~55 meV from EELS and full phonons. MACE-MP-0 shows the same trend: 56.6 meV for the Si alone, 48.9 meV with its 3 C neighbours moving.

**3. Data quality matters more than model choice.** Our loader (`frametoforce`) keeps only the parts of the movie that are still crystal:

- frames 1–6 whole, frames 7–32 by patch, frames 33–50 excluded (too much damage)
- the hexagon check needs three closed 6-rings at the atom and its neighbours
- removes 252 of 970 heavy-atom sightings that overlap a C closer than 1.30 Å
- census of the heavy-atom sightings: edges of holes 30 %, SiC₃ 27 %, pairs 26 %, SiC₄ 9 %, clusters 6 %. Only a minority are the clean site that a single pair potential can describe.

C–C after QC: 1.422 Å (σ = 0.069 Å, n = 16 530).

**4. Machine-learned potential.** **TODO (Juan Pablo):** NequIP ensemble (3 seeds) trained on GPAW energies and forces: pristine graphene, SiC₃, SiC₄, Si pair and Si adatom, each relaxed plus 20 rattled snapshots, plus 78 phonon displacements of SiC₃. Validation targets: projected Si–C 1.597 Å, Δz 0.755 Å, in-plane mode ~52–55 meV, and the QE scan (`src/validation/nequip_vs_qe.py`). **TODO:** test errors (including rattles only) and the QE comparison.

**5. The interaction curve.** **TODO:** the final U(r) for Si–C at the SiC₃ site, with its parameters and the checks above.

## Repository map

| Path | What it is |
|---|---|
| `src/frametoforce/` | Safe loader and quality control for the coordinate file: zones, hexagon check, overlap filter, site classification (SiC₃, SiC₄, pair, cluster, edge), tracking, anchors. Runs in about 5 s. |
| `src/validation/` | MACE-MP-0 reference: relaxation, Si–C and C–C scans, in-plane stiffness, comparison with the movie (`run_mace.py`, `scan_relaxed.py`, `data_nn.py`, `fig.py`, `compare_qe.py`). |
| `src/validation/qe/` | Quantum ESPRESSO reference: converged SiC₃ relaxation and the in-plane vibration scan, with settings and results. |
| `notebooks/literature_batch_extraction.ipynb` | Extracts Si–C numbers from 85 papers with the Claude Batch API: one row per configuration, with the location of each number in the paper. |
| `gpaw/` | GPAW (PBE) workflow (Ameyo): relaxation + 20 rattled snapshots for the five structures (pristine, SiC₃, SiC₄, Si pair, Si adatom), exported as training data for the MLIP; `phonon.py`: local phonons of the Si (Si + 12 C, finite differences). Run on Juan Pablo's cluster. |
| `src/validation/nequip_vs_qe.py` | Out-of-sample test of the NequIP potential against the QE reference (a different DFT code, never used in training): in-plane scan, relaxed geometry, forces. |
| **TODO** | NequIP configs, dataset and trained models. |
| `docs/validation_hanan/` | Model-versus-experiment table (geometry kept separate from stiffness), literature notes (Zhou 2012, Chen 2016) and the literature summary. |

## Reproduce

Data: the organizers' files `3DStack13-1-exp.npy` and `3DStack13-1-coord.npy` from the [challenge repository](https://github.com/KalininGroup/2026_ML_for_Microscopy/tree/main/2.%20Physics%20Discovery/2.2%20Graphen%20Force-Field%20Discovery). Put them in `data/`.

```bash
# Quality control of the movie (≈5 s)
cd src
python -m frametoforce.run_qc ../data/3DStack13-1-coord.npy --out ../qc_out

# MACE-MP-0 reference (CPU is fine)
pip install mace-torch ase
python validation/run_mace.py
```

QE: see `src/validation/qe/README.md`. Use QE 7.5 from conda-forge. The Ubuntu package (6.7) crashes at startup on Colab.

**TODO:** exact dependency versions (`requirements.txt`).

## Calibration and caveats

- **Pixel size: 0.157 Å/px (0.0157 nm/px), ~8 nm field of view.** We derived it from the median C–C distance in the movie (9.06 px = 1.42 Å). The Challenge 2.2 lead (A. Raghavan) confirmed it as the consistent calibration for the 512 × 512 `3DStack13-1` files. The 16 nm in the paper refers to the wider dataset, not this stack. Whether these files are a crop of a larger scan is not confirmed. Because the scale comes from C–C, the C–C check is circular. The ratio of projected Si–C to C–C (1.593 / 1.422 = 1.12) does not depend on the scale, and DFT gives the same ratio.
- **Identity of the bright atoms.** The movie labels them "Si", which is consistent with the source paper, but it cannot be checked from the images alone. In the analysis we call them heavy atoms.
- **Beam-driven motion.** Positions over time reflect beam damage, not thermal equilibrium. We use the movie for geometry (distances), not for energies.

## Team

| Member | Contribution |
|---|---|
| Elena Polyakova | Scientific lead: hypotheses, intermediate reports, literature base, organization, video |
| Ameyo Jha | GPAW calculations for the five structures, Manim animations |
| Daniel Aragon Giraldo | Loader and QC, MACE-MP-0 and Quantum ESPRESSO references, vibration scan, literature extraction, repository |
| Juan Pablo Gonzalez Rojas | Ran the GPAW production calculations, NequIP potential |
| Hanan Absike | Validation: model versus experiment, anchor sites, literature notes |
| Ehtesham Anwar | Support for DFT and ML |

## References

- Kalinin, Dyck, Jesse, Ziatdinov, *Sci. Adv.* 7, eabd5084 (2021): source of the movie.
- Chakraborty et al., *J. Appl. Phys.* 127, 224301 (2020): forces from atomic statistics in STEM.
- Hage et al., *Science* 367, 1124 (2020): vibrational EELS of a single Si in graphene.
- Susi et al. (2014): inversion barrier of the buckled Si (1.08 eV).
- Zhou et al., *Phys. Rev. Lett.* 109, 206803 (2012): SiC₃ sp³-like and buckled, SiC₄ planar.
- Batatia et al.: MACE-MP-0 foundation model.

## License

**TODO:** MIT, added before the repository is made public.
