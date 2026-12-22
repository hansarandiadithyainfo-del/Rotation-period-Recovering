# Rotation periods of GJ 1243 and HIP 33690 from TESS

This repository holds the code for my MSc Astrophysics project (University of Hertfordshire, 2025) and a corrected re-analysis made in December 2026.

The project measures the rotation periods of two stars from NASA TESS light curves with two approaches:

- **Lomb–Scargle periodogram** (astropy, through lightkurve)
- **Wavelet, autocorrelation (ACF) and composite-spectrum analysis** from [star-privateer](https://gitlab.com/sybreton/star_privateer) (Breton et al. 2021). The thesis called this step "ROOSTER"; it is the star-privateer analysis pipeline.

| Star | Other name | TIC | Type | TESS sectors | Published period |
|---|---|---|---|---|---|
| GJ 1243 | KIC 9726699 | 273589987 | M4 dwarf | 14, 15 | 0.5926 ± 0.0005 d (Davenport et al. 2020) |
| HIP 33690 | HD 53143 | 167814656 | G9V | 6, 12, 67, 68, 69 | 9.6 ± 0.1 d (MacGregor et al. 2022) |

## Main results (corrected analysis)

| Method | GJ 1243 (mean of 4 TESS orbits) | HIP 33690 (mean of 3 observing seasons) |
|---|---|---|
| Lomb–Scargle | 0.5933 ± 0.0003 d | 9.48 ± 0.28 d |
| Wavelet | 0.5851 ± 0.0004 d | 9.23 ± 0.32 d |
| ACF | 0.5931 ± 0.0014 d | 9.35 ± 0.12 d |
| Composite spectrum | 0.5889 ± 0.0002 d | 9.34 ± 0.19 d |

- All methods recover both periods within 4% of the published values once the time gaps between TESS sectors are handled correctly.
- Joining the HIP 33690 sectors end to end, with the gaps deleted (as in the original thesis run), shortens the wavelet and ACF periods to 7.3–7.5 d. This is a processing artefact, not a physical change in the star.
- The wavelet and composite-spectrum periods come out 0.6–1.3% short for GJ 1243. This is a property of the method.

## What changed from the thesis

The original thesis notebooks are kept in [`original-thesis-notebooks/`](original-thesis-notebooks/) for the record. They are superseded by the notebooks in [`notebooks/`](notebooks/), except that the joined-sector run in that folder is the source of the artefact shown in Fig. 11 of the paper. The main corrections are:

1. HIP 33690 is analysed one observing season at a time (sector 6, sector 12, sectors 67–69), because the seasons are years apart.
2. For star-privateer, each season or orbit is placed on an evenly spaced time grid that keeps its real dates, with empty bins set to zero, instead of joining sectors end to end.
3. GJ 1243 is analysed per TESS orbit at the native 2-minute cadence, so the ACF is not limited to 30-minute steps.
4. Period errors come from the width of the periodogram peak for one segment, and from the scatter between segments for the mean.

## How to reproduce

See [REPRODUCE.md](REPRODUCE.md). Every notebook runs in Google Colab on the free tier and downloads the TESS data itself, so you need no local install.

## Notebooks

| Notebook | What it gives | Paper item |
|---|---|---|
| `notebooks/01_GJ1243_per_orbit.ipynb` | Lomb–Scargle and star-privateer periods for each TESS orbit | Table 2 |
| `notebooks/02_HIP33690_per_season_LS.ipynb` | Lomb–Scargle period for each season | Table 3 (Lomb–Scargle row) |
| `notebooks/03_HIP33690_per_season_star_privateer.ipynb` | Wavelet, ACF and composite-spectrum periods per season, plus the joined run that shows the artefact | Table 3, Section 4.3 |
| `notebooks/04_HIP33690_amplitude.ipynb` | Rotation amplitude per sector | Section 4.2 |
| `notebooks/05_GJ1243_fold.ipynb` | Phase fold of GJ 1243 at the published period | Fig. 5 |
| `notebooks/06_HIP33690_companion_check.ipynb` | Nearby stars that could fall in the TESS aperture | Section 2.3 |
| `notebooks/07_paper_figures.ipynb` | The light-curve, periodogram, fold and star-privateer figures, with outputs | Figs 3–9 |
| `notebooks/08_HIP33690_fold_per_sector.ipynb` | Phase fold of HIP 33690 for each sector, with outputs | Fig. 10 |

## Paper

A write-up of the corrected analysis is in preparation as a preprint. It has not been peer reviewed.

## Citation

If you use this code, please cite this repository and the tools it relies on: lightkurve, astropy and star-privateer (Breton et al. 2021).

## Acknowledgements

I thank my MSc supervisor, Hugh Jones. This work uses data collected by the TESS mission, obtained from the Mikulski Archive for Space Telescopes (MAST). Funding for the TESS mission is provided by the NASA Explorer Program.

## Licence

MIT Licence. See [LICENSE](LICENSE).
