# Decoding motor imagery from EEG (BCI Competition IV 2a)

The project is decoding motor imagery from EEG using the dataset BCI Competition IV 2a. 
Goal: build a classifier that tells which movement a person is imagining (left hand, right hand, feet or tongue) from 22-channel EEG, the core problem behind BCIs for paralysed patients. 

## Status
- Week 1 ✓: dataset loaded and explored; mu peak (~11.5 Hz) found in the PSD at C3/Cz/C4.
- Week 2 ✓: 8–30 Hz band-pass, epochs (all 6 training runs, 72 trials/class), ERD and time-frequency maps at C3/C4.
- Week 3 ✓: CSP + LDA, 9 subjects, binary and 4-class.
- Next (Week 4): train on session T → test on session E.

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
subject 9: excellent left/right separation, weaker feet/tongue. Chance-corrected, the gap is small: kappa 0.58 (binary) vs 0.53 (4-class). The binary model covered 58% of the distance from chance to perfect, and the 4-class model 53%.
*Within-session cross-validation; the cross-session test is in Week 4.*

## Data
BCI Competition IV dataset 2a (Brunner et al., 2008, Graz University of Technology), loaded via MOABB (BNCI2014_001).

## How to run
1. Create a virtual environment (venv,python 3.13)
2. `pip install -r requirements.txt`
3. Open the notebooks in order (01,02 then 03) and click Run All in each.


