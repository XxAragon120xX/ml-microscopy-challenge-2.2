# Validation: model versus experiment (Hanan Absike)

| File | What it is |
|---|---|
| `20261216_Hanan_Model_vs_Experiment_v2.md` | Frozen validation table for the isolated SiC₃ site. The projected Si–C distance from STEM, QE, GPAW, MACE and the Morse projection is kept separate from the stiffness, which comes only from DFT, EELS and phonons. Also lists departures (SiC₄, edges, pairs) and caveats. |
| `20261216_Hanan_SiC3_Morse_Validation_v3.png` (+ `.pdf`) | Figure (v3, supersedes v1–v2): illustrative Si–C Morse curve (r₀ = 1.76 Å, projected with Δz = 0.755 Å → 1.590 Å), next to the projected Si–C from all methods. |
| `20261216_Hanan_SiC3_Morse_curve_v3.csv`, `20261216_Hanan_SiC3_validation_points_v3.csv` | Data behind the figure: U(r) and F(r) of the Morse curve, and the projected distance for each method. |
| `20261216_Hanan_SiC3_Morse_Validation_v3.ipynb` | Notebook that makes the figure and the CSVs. |
| `20261216_Hanan_Valency_Zhou_Chen_notes_v1.md` | Notes on Zhou 2012 (PRL) and Chen 2016 (ACS Nano), found with the Valency MCP literature search, with the figure or page for each number. |
| `20261216_Hanan_Literature_Summary_v1.csv` | Papers with relevance ≥ 2 from the Claude Batch API extraction (`notebooks/literature_batch_extraction.ipynb`). Rows marked "internal team report" are our own notes, not external sources. |
| `20261216_Hanan_Literature_extraction_notebook_v1.ipynb` | Notebook that builds the CSV from the raw extraction JSON. |

The Morse curve from Report 3 is illustrative (shape and r₀ only). Its curvature of 14.5 eV/Å² is not a measured stiffness.

![Model vs experiment](20261216_Hanan_SiC3_Morse_Validation_v3.png)
