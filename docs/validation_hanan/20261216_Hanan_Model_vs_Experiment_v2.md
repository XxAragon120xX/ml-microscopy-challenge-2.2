# Model vs Experiment — Si–C validation (ATLAS, Challenge 2.2)  
Author: Hanan Absike (Validation lead)  
Date: 2026-12-16

## 1. Goal  
Validate the **equilibrium projected geometry** of the isolated Si–C₃ site using three independent sources: our QC-filtered STEM movie, the converged QE/PBE reference, and the GPAW cross-check. The movie/STEM constrains projected equilibrium distances only; depth and stiffness require DFT/EELS/phonon data and are reported separately.

Scope agreed with the team: isolated Si–C₃ sites far from holes; no edge modeling. SiC₄, edge sites and Si–Si pairs are reported as departures, not as failures of the Si–C pair curve.

---

## 2. Main validation table — isolated Si–C₃ site

Projection used throughout:

`d_proj = sqrt(r_3D^2 - Δz_neighbour^2)`

where Δz_neighbour is the vertical difference between Si and its three bonded C neighbours — **not** the Si height above the far graphene plane.

| Source | Si–C projected (Å) | Si–C 3D (Å) | Δz_neighbour (Å) | C–C (Å) | Role / status |  
|---|---|---|---|---|---|  
| **STEM strict SiC₃ (Daniel, frames 1–32)** | **1.593** (95% CI 1.569–1.617; 71 atoms / 103 sightings; σ=0.088 Å) | — | — | 1.422 | ✅ Experiment, QC-filtered; ±0.024 Å |  
| **STEM 3-C anchors (Hanan, qc_flags)** | **1.632 mean / 1.618 median** (21 sightings / 16 distinct sites) | — | — | 1.418 | ✅ Experiment, anchors; duplicates merged; 95% CI 1.60–1.67 Å |  
| **STEM anchors clean >5 Å from defects** | **1.598** (n=5; σ=0.079; 95% CI 1.50–1.70, ±0.098 t-dist; bootstrap 1.54–1.66) | — | — | — | ✅ Clean subset (wide CI) |  
| **QE PBE 4×4 (converged SiC₃ reference, Report 4)** | **1.598** | **1.758** | **0.73** | — | ✅ DFT reference |  
| **GPAW PBE 4×4 (Ameyo/Juan Pablo)** | **1.597** | **1.766** | **0.755** | — | ✅ DFT cross-check |  
| **MACE-MP-0 (Daniel)** | 1.581 | 1.805 | 0.87 (height above far plane 1.54) | ~1.42 | ✅ ML potential |  
| **Morse (Report 3, illustrative)** | **≈1.590** using Δz_neighbour=0.755; **1.627** if using far-plane 0.67 (not used) | 1.76 | 0.755 neighbour / 0.67 far plane | 1.42 | ✅ Proposed curve, shape/r₀ only |

**Main conclusion:** the projected Si–C equilibrium distance at the isolated Si–C₃ site converges to **1.59–1.63 Å** across independent methods (QC-filtered STEM, QE, GPAW, MACE, Morse projection). The movie does **not** validate the Morse depth or stiffness.

---

## 3. Stiffness / phonon — reported separately (not from the movie)

| Observable | Frequency | Effective k (eV/Å²) | Note |  
|---|---|---|---|  
| EELS, isolated Si in-plane vibration (Hage 2020) | **55 meV** | **~20** | Experimental reference |  
| GPAW local phonon (Si + 12 C, Juan Pablo) | **52.4 meV** | — | Full local fragment; matches Hage 2020 (52 meV), close to EELS 55 meV |  
| QE frozen-lattice scan (7-point fit) | **75.5 meV** | **~38** | QE-only, upper bound: C neighbours frozen |  
| MACE-MP-0 frozen lattice | **57.8 meV** | **~22.5** | MACE is softer than frozen DFT |  
| Morse with D=2.5 eV, a≈1.7 Å⁻¹ | **~46.5 meV** (for 28 amu Si against fixed neighbours) | **14.5** | Illustrative shape only; not used as measured stiffness |

**Correction:** the Morse curvature `k = 2a²D_e ≈ 14.5 eV/Å²` corresponds to about **46.5 meV** for a 28 amu Si vibrating against fixed neighbours, not 55 meV. To reach 55 meV one needs `k ≈ 20 eV/Å²`. Therefore the Morse curve is kept as an illustrative/literature shape for r₀ and the well shape; the stiffness claim comes from DFT/phonons/EELS, not from the Morse fit and not from the movie.

**Phonon note:** 75.5 meV is the **QE-only** frozen-lattice 7-point fit (upper bound; earlier 75.6 meV superseded). The GPAW local phonon on the Si + 12 C fragment gives **52.4 meV**, matching Hage et al. (2020) 52 meV and close to EELS 55 meV. Use 52.4 meV / EELS 55 meV as the physical Si–C vibration; keep the frozen-lattice 75.5 meV as an upper-bound check.

---

## 4. Other structures — departures from the isolated Si–C₃ curve

| Structure | Model (Å) | STEM (Å) | Reference | Interpretation |  
|---|---|---|---|---|  
| **SiC₄ (double vacancy)** | 1.89 (MACE / DFT) | 1.864 strict (n=4) / 1.85 (Report 3) | Nieman 2017: ±0.2 Å out-of-plane, 0.22 eV lower than flat | Different site; not modeled by the isolated Si–C pair |  
| **Edge sites (2 C neighbours)** | — | ~1.71 median in QC edge class (not a validated bond length) | Chen 2016: pentagon Si–C 1.94 ± 0.10 Å (TEM), 1.93 Å (DFT) | Edge bonds elongate; pair potential does not apply; no edge modeling in this scope |  
| **Si–Si pairs** | 2.23–2.28 Å (MACE) | 2.15 Å (median) | — | Between Si and P ranges; different chemistry |

---

## 5. Caveats (must be stated honestly)

- **C–C 1.418 Å is a circular check:** the pixel scale 0.157 Å/px was derived from the C–C median itself. It verifies that the QC filter is unbiased, not that the absolute scale is correct. The absolute scale still depends on the organizers' confirmation of the field of view (8 nm vs 16 nm; 512-pixel crop hypothesis).  
- **STEM strict CI:** median 1.593 Å, 95% CI 1.569–1.617 Å from bootstrap by atom (71 tracked atoms, 103 sightings); per-sighting σ = 0.088 Å (±0.024 Å). This row carries the argument.  
- **STEM clean >5 Å:** mean 1.598 Å (n=5; σ=0.079 Å; 95% CI 1.50–1.70 Å, ±0.098 t-dist; bootstrap 1.54–1.66 Å). Wide CI; consistent with DFT but not a precise measurement.  
- **Anchor duplicates:** 21 anchor sightings correspond to 16 distinct sites (e.g. 3/9/14, 4/13/17, 5/26 are the same atom). Only 5 are >5 Å from holes and contamination (mean 1.598 Å). Overall anchors: 1.632 Å, 95% CI 1.60–1.67 Å.  
- **Δz definition matters:** the projection must use Δz_neighbour (Si relative to its 3 bonded C neighbours), not the Si height above the far plane. QE/GPAW give Δz_neighbour ≈ 0.73–0.755 Å. Report 3's 0.67 Å is a far-plane/literature value and gives a different projected length if misused.  
- **Depth (D = 2.5 eV) and stiffness (k = 14.5 eV/Å²) are not validated by the movie.** They come from DFT and EELS/phonon data. The Morse k=14.5 gives ~46.5 meV, not 55 meV; stiffness is therefore reported separately from the phonon/EELS table.  
- **SiC₄, edge sites, and pairs are departures**, not failures of the curve: different local chemistry (see Chen 2016, Nieman 2017).  
- **Beam damage:** the movie is a movie of destruction (intact graphene hexagons drop from 89% in frame 1 to 39% in frame 50). Only early frames and QC-filtered sites carry reliable equilibrium information; motion is not thermal.  
- **QE reference:** the converged SiC₃ reference is Elena's Report 4 run. Daniel's earlier `SiG_r2` run was cancelled and must not be cited as the final QE reference.  
- **Computational settings used for comparison:** PBE, 4×4 cell (31 C + 1 Si), a=2.467 Å, cell height 16 Å, 612 eV (45 Ry), 4×4×1 k-points, Marzari–Vanderbilt smearing 0.02 Ry (0.27 eV), force threshold 10⁻³ Ry/bohr (0.0257 eV/Å). GPAW phonon uses MV 0.01 Ry; geometry agrees to 0.001 Å.  
- **Phonons:** GPAW local phonon (Si + 12 C) = **52.4 meV** (matches Hage 2020, 52 meV; close to EELS 55 meV). QE frozen-lattice = 75.5 meV (upper bound). Stiffness is not from the movie.

---

## 6. Literature references  
- Zhou et al., *Phys. Rev. Lett.* 109, 206803 (2012) — SiC₃ = sp³ (~0.5 Å out of plane); SiC₄ = planar sp²d.  
- Chen et al., *ACS Nano* (2016) — edge Si–C elongated: pentagon 1.94 ± 0.10 Å (TEM), 1.93 Å (DFT); near-edge substitutional height 1.20 Å.  
- Nieman et al., *J. Chem. Phys.* (2017) — SiC₄ corrugated ±0.2 Å.  
- Hage et al., *Science* 367, 1124 (2020) — Si in-plane vibration 55 meV (52 meV for 13-atom fragment).  
- Kalosakas et al., *J. Appl. Phys.* 113, 134307 (2013) — C–C Morse parameters.  
- Report 3 (Elena Polyakova, ATLAS) — Morse Si–C parameters.

---

## 7. Files (Drive: Validation_DFT_MLIP/Hanan/)  
- `20261215_Hanan_Validation_Summary_v1.pdf` (3 slides) — **superseded; do not use for the final table**  
- `20261215_Hanan_Morse_Validation_v1.png` — **superseded; old far-plane 0.67 Å projection, do not use**  
- `20261216_Hanan_SiC3_Morse_Validation_v2.png` — **superseded by v3**  
- `20261216_Hanan_SiC3_Morse_curve_v2.csv` — **superseded by v3**  
- `20261216_Hanan_SiC3_validation_points_v2.csv` — **superseded by v3**  
- `20261216_Hanan_SiC3_Morse_Validation_v2.ipynb` — **superseded by v3**  
- `20261216_Hanan_Model_vs_Experiment_v2.md` (this file)  
- `20261216_Hanan_Literature_Summary_v1.csv` (JSON parse)  
- `20261216_Hanan_Valency_Zhou_Chen_notes_v1.md` (literature notes)  
- `20261216_Hanan_Literature_extraction_notebook_v1.ipynb`  
- `20261216_Hanan_SiC3_Morse_Validation_v3.png` (final figure)  
- `20261216_Hanan_SiC3_Morse_Validation_v3.pdf` (final figure, vector PDF for report)  
- `20261216_Hanan_SiC3_Morse_curve_v3.csv` (final curve data)  
- `20261216_Hanan_SiC3_validation_points_v3.csv` (final validation points with exact CIs)  
- `20261216_Hanan_SiC3_Morse_Validation_v3.ipynb` (final notebook)