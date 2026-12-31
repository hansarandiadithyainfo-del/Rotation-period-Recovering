# How to reproduce the results

This guide lets anyone repeat the corrected analysis and check the numbers in the paper. You need only a Google account and a web browser. No local install is needed.

## Before you start

- Each notebook installs what it needs in its first cell (`pip install lightkurve star-privateer` and so on).
- Each notebook downloads the TESS light curves from MAST itself. The data are public.
- The package versions were not pinned when the paper's numbers were produced. Later versions of lightkurve, astropy or star-privateer may change the last digit of a result. Differences larger than the quoted errors would be worth reporting as an issue.
- The code of notebooks 01–05 was run again on 31 December 2026 with the versions listed in [requirements.txt](requirements.txt), reading the same SPOC light-curve files from MAST's public copy on AWS. It gave the same periods and amplitudes as the saved outputs.

## Step 1: open a notebook in Colab

1. Open [Google Colab](https://colab.research.google.com).
2. Choose **File > Open notebook > GitHub**, paste this repository's address, and pick a notebook from the `notebooks/` folder.
3. Choose **Runtime > Run all**. The free tier is enough.

## Step 2: check the data that was downloaded

Every notebook prints the TESS sectors it found. You should see:

- GJ 1243 (TIC 273589987): sectors 14 and 15, SPOC 2-minute cadence.
- HIP 33690 (TIC 167814656): sectors 6, 12, 67, 68 and 69, SPOC 2-minute cadence.

If a sector is missing, MAST may be busy. Run the notebook again later.

## Step 3: what each notebook does

All notebooks use the PDCSAP flux, remove missing points and normalise each sector.

**GJ 1243 (`01_GJ1243_per_orbit.ipynb`)**

1. Flares are clipped: points more than 3 robust standard deviations above the median are removed.
2. The data are split into the four TESS orbits (about 13 days and 22 rotations each).
3. Lomb–Scargle runs on each orbit (periods 0.2–2 d, linear frequency grid, 50 samples per peak). The error is the half width at half maximum of the peak.
4. Each orbit is placed on an even 2-minute grid over its real dates, with empty bins set to zero, and star-privateer's `analysis_pipeline` runs on it.
5. The final period is the mean over the four orbits, with the error on the mean from the scatter between orbits.

**HIP 33690 (`02_...` and `03_...`)**

1. Points beyond 5 standard deviations are removed.
2. The data are split into three observing seasons: sector 6, sector 12, and sectors 67–69. The seasons are years apart, so they are not joined.
3. Lomb–Scargle runs on each season (periods 1–20 d), as above.
4. Each season is placed on an even 30-minute grid over its real dates, with empty bins set to zero, and star-privateer runs on it.
5. The final period is the mean over the three seasons.
6. Notebook `03` also repeats the original thesis method, with all sectors joined end to end and the gaps deleted, to show the artefact it causes.

## Step 4: compare with the expected results

**GJ 1243 (notebook 01), published period 0.5926 ± 0.0005 d**

| Method | Orbit 1 | Orbit 2 | Orbit 3 | Orbit 4 | Mean |
|---|---|---|---|---|---|
| Lomb–Scargle | 0.594 ± 0.012 | 0.592 ± 0.012 | 0.594 ± 0.015 | 0.594 ± 0.015 | 0.5933 ± 0.0003 |
| Wavelet | 0.584 ± 0.085 | 0.585 ± 0.085 | 0.586 ± 0.085 | 0.586 ± 0.084 | 0.5851 ± 0.0004 |
| ACF | 0.5931 | 0.5931 | 0.5931 | 0.5931 | 0.5931 ± 0.0014 (one grid step) |
| Composite spectrum | 0.589 ± 0.058 | 0.589 ± 0.059 | 0.589 ± 0.061 | 0.589 ± 0.061 | 0.5889 ± 0.0002 |

**HIP 33690 (notebooks 02 and 03), published period 9.6 ± 0.1 d**

| Method | Sector 6 | Sector 12 | Sectors 67–69 | Mean |
|---|---|---|---|---|
| Lomb–Scargle | 9.0 ± 1.7 | 10.0 ± 1.7 | 9.40 ± 0.57 | 9.48 ± 0.28 |
| Wavelet | 8.7 ± 2.6 | 9.8 ± 2.0 | 9.2 ± 1.5 | 9.23 ± 0.32 |
| ACF | 9.19 | 9.58 | 9.29 | 9.35 ± 0.12 |
| Composite spectrum | 9.0 ± 1.0 | 9.7 ± 1.2 | 9.3 ± 1.1 | 9.34 ± 0.19 |

The joined run in notebook 03 should give wavelet and ACF periods of about 7.3–7.5 d, and a composite-spectrum period of about 7.4 d. This is the artefact described in Section 4.3 of the paper.

**HIP 33690 amplitude (notebooks 04 and 08)**

The peak-to-peak rotational amplitude changes from sector to sector while the period stays the same within the errors. Notebook 04 folds each sector at its own Lomb–Scargle period and gives about 1.0–1.7%. Notebook 08 folds every sector at one common period of 9.43 d and gives about 1.0–1.8%.

## Step 5: try it on another star

To test the method on a star of your own, change the TIC number, the sector list and the period range at the top of notebooks 01–03. Keep each segment on an even grid that covers its real dates, and do not join sectors that are far apart in time.

## If your numbers differ

Please open an issue and include the numbers you got, the package versions (`pip show lightkurve star-privateer astropy`) and the date of your run.
