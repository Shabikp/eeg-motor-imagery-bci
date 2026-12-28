# Decoding motor imagery from EEG (BCI Competition IV 2a)

The project is decoding motor imagery from EEG using the dataset BCI Competition IV 2a. 
Goal: build a classifier that tells which movement a person is imagining (left hand, right hand, feet or tongue) from 22-channel EEG, the core problem behind BCIs for paralysed patients. 

## Key results (train on day 1 → test on day 2, 9 subjects)
| Method | Left vs right | 4 classes | 4-class kappa |
|---|---:|---:|---:|
| CSP + LDA (8–30 Hz) | 0.783 ± 0.128 | 0.622 ± 0.147 | 0.495 |
| FBCSP + LDA (9 bands, 4–40 Hz) | 0.808 ± 0.162 | 0.659 ± 0.142 | 0.545 |

Competition winner (FBCSP): kappa 0.57, computed differently (best time point per trial), so it is comparable rather than identical.

## Status
- Week 1 ✓: dataset loaded and explored; mu peak (~11.5 Hz) found in the PSD at C3/Cz/C4.
- Week 2 ✓: 8–30 Hz band-pass, epochs (all 6 training runs, 72 trials/class), ERD and time-frequency maps at C3/C4.
- Week 3 ✓: CSP + LDA, 9 subjects, binary and 4-class.
- Week 4 ✓: cross-session T→E, confusion matrices, FBCSP

## Notebooks
- `01_load_explore.ipynb`: 
This notebook contains:
  - the dataset loading
  - the metadata viewing
  - the electrodes head map plotting
  - the 26-channel EEG plotting
  - PSD plotting
- `02_filter_epoch.ipynb`:
This notebook contains:
  - band-pass filtering (8–30 Hz) and its effect on the PSD
  - epoching (0–6 s, EEG channels only)
  - mu ERD at C3 vs C4, two imagery windows
  - time-frequency maps (Morlet) for left- and right-hand imagery
- `03_classify.ipynb`:
This notebook contains:
  - LDA baselines and overfitting
  - CSP + LDA in a Pipeline
  - all 9 subjects
  - 4-class + kappa
- `04_cross_session.ipynb`:
This notebook contains:
  - cross-session T→E
  - confusion matrices
  - FBCSP ; all 9 subjects
  - 4-class + kappa


## Findings 
### Week 1: raw EEG and spectrum
- When the PSD of channels C3, C4, and Cz is plotted against frequency, we could see a peak at about 11.5 Hz, within the mu band (8–13 Hz). Partly confirmed in Week 2 (see below).

### Week 2: filtering, epoching, ERD (subject 1)
- Band-pass 8–30 Hz (FIR, zero-phase), epochs 0–6 s, 22 EEG channels, 288 trials (72/class)
- Mu ERD (8–13 Hz) vs rest (0.5–2 s):

| Hand | Window | C3 (%) | C4 (%) |
|---|---|---:|---:|
| Right | 2.5–4 s | -20.8 | -19.6 |
| Right | 3.5–5 s | -13.6 | -7.8 |
| Left | 2.5–4 s | -6.0 | -9.5 |
| Left | 3.5–5 s | -3.6 | -2.3 |

![Time-frequency map, C3, right hand](figures/tfr_C3_right_hand.png)

**Interpretation:** When the imagery window is shifted, for the right hand, C3 is more negative than C4, but they are close. Moving the window earlier roughly doubled the drop for every hand and channel. For the left hand, C4 is more negative than C3, which is consistent with the textbook. Both hemispheres drop together first, and the drop on the opposite side to the hand outlasts the other. Left-hand mu ERD was weak; the C4 map suggests a possible beta (22–27 Hz) ERD at 3–4.5 s.
*Windows chosen after viewing the data; exploratory only.*

### Week 3: classification (CSP + LDA, session T, 5-fold CV)

| Model (subject 1, left vs right) | Features | Training | CV |
|---|---:|---:|---:|
| log-power C3, C4 + LDA | 2 | 0.590 | 0.598 |
| log-power 22 channels + LDA | 22 | 0.757 | 0.681 |
| CSP + LDA | 4 | 0.889 | 0.875 |

| All 9 subjects | Mean ± SD | Range | Kappa |
|---|---:|---:|---:|
| Left vs right (chance 0.50) | 0.792 ± 0.138 | 0.58–0.98 | 0.584 |
| 4 classes (chance 0.25) | 0.647 ± 0.170 | 0.38–0.86 | 0.529 |

![CSP + LDA, left vs right hand, all 9 subjects](figures/csp_lda_9subjects.png)
![CSP + LDA, 4 classes, all 9 subjects](figures/csp_lda_4class.png)

**Interpretation:** CSP combines all 22 channels into 4 features learned to separate the classes. It keeps the information of the 22-channel model without its overfitting: the gap between training and CV is 1.4 points, compared with 7.6. All subjects beat chance, but performance varies widely. Subjects 3 and 8 are the top two performers. Individual patterns differ: subject 7 loses nothing going to 4 classes (75.0% → 75.4%), while subject 9 drops from 92% to 77%. This suggests the feet and tongue classes are easy to separate for some people and hard for others.
Chance-corrected, the gap is small: kappa 0.58 (binary) vs 0.53 (4-class). The binary model covered 58% of the distance from chance to perfect, and the 4-class model 53%.
*Within-session cross-validation; the cross-session test is in Week 4.*

### Week 4: cross-session test and FBCSP (train session T → test session E)

| Method | Left vs right (mean ± SD) | 4 classes (mean ± SD) | 4-class kappa |
|---|---:|---:|---:|
| CSP + LDA, 8–30 Hz (within-session CV, Week 3) | 0.792 ± 0.138 | 0.647 ± 0.170 | 0.529 |
| CSP + LDA, 8–30 Hz (T → E) | 0.783 ± 0.128 | 0.622 ± 0.147 | 0.495 |
| FBCSP + LDA, 9 bands 4–40 Hz (T → E) | 0.808 ± 0.162 | 0.659 ± 0.142 | 0.545 |

![CSP vs FBCSP on session E](figures/csp_vs_fbcsp_E.png)
![Subject 3, 4-class confusion matrix (T → E)](figures/confusion_s3_E.png)

**Interpretation:**
Testing on a different day lowered mean accuracy by only 0.9 percentage points (binary) and 2.5 points (4-class), which is smaller than I predicted likely because in cross-validation, each model trained on 4/5 of the trials (115). On E, the model trained on all 144, so it had more data to learn from. Also, people get better at motor imagery with practice. Day 2 is like a second attempt at a procedure.
The confusion matrices show that errors are not random: in subject 3, feet trials were mostly classified as tongue, while in subject 2, feet became the "dumping bin" for every class.
FBCSP improved the mean by 2.5 percentage points (binary) and the 4-class kappa from 0.495 to 0.545. The 4-class gain is probably because feet and tongue differ more in frequency than in location, and narrow bands can separate them. However, it made subjects 2 and 6 (binary) and 9 (4-class) worse, possibly because the bands were chosen on session T only: if a subject's informative band shifts between days, the selection overfits day 1.
Overall, FBCSP is not clearly better: a modest average gain with mixed effects across subjects.

**Limitations:** 9 subjects only; one fixed imagery window (2.5–4.5 s); FBCSP band selection uses session T only and can overfit it; no statistical test of CSP vs FBCSP; kappa is computed from mean accuracy, unlike the competition's time-resolved kappa.



## Data
BCI Competition IV dataset 2a (Brunner et al., 2008, Graz University of Technology), loaded via MOABB (BNCI2014_001).

## How to run
1. Create a virtual environment (venv,python 3.13)
2. `pip install -r requirements.txt`
3. Open the notebooks in order (01,02,03 then 04) and click Run All in each.


