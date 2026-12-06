# Decoding motor imagery from EEG (BCI Competition IV 2a)

The project is decoding motor imagery from EEG using the dataset BCI Competition IV 2a. 
Goal: build a classifier that tells which movement a person is imagining (left hand, right hand, feet or tongue) from 22-channel EEG, the core problem behind BCIs for paralysed patients. 

## Status
- Week 1 of 4: the dataset is loaded. Its metadata is read. Subject 1, session 0train, run 0 (48 trials) is selected, and power spectral density is plotted for the channels C3, C4, and Cz. 
- Next: filter and epoch the data, then compare mu power at C3 vs C4 for left- vs right-hand imagery. 

## Notebooks
- `01_load_explore.ipynb`: 
This notebook contains:
  - the dataset loading
  - the metadata viewing
  - the electrodes head map plotting
  - the 26-channel EEG plotting
  - PSD plotting

## Findings so far
- When the PSD of channels C3, C4, and Cz is plotted against frequency, we could see a peak at about 11.5 Hz, within the mu band (8–13 Hz). To be confirmed in Week 2 by checking whether it drops during contralateral hand imagery.  

## How to run
1. Create a virtual environment (venv,python 3.13)
2. `pip install -r requirements.txt`
3. Open `01_load_explore.ipynb` in VS Code or Jupyter and click Run All