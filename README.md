[README.md](https://github.com/user-attachments/files/36599224/README.md)
# Korean multi-task speech dataset for Alzheimer's and Parkinson's disease: analysis code

This repository contains the code for the Data Descriptor "A Korean multi-task speech dataset for classifying Alzheimer's disease and Parkinson's disease" by Sangha Sung and Sangjin Kim.

The notebook computes the acoustic measures from the released audio files and reproduces Figures 1–8, Tables 6–7 and the statistics reported in the text.

## Files

| File | Description |
|---|---|
| `technical_validation.ipynb` | Feature extraction, statistics, figures and tables |
| `requirements.txt` | Python packages and versions |

The audio files are **not** stored here.

## Data

The recordings are available from Zenodo under controlled access: https://doi.org/10.5281/zenodo.22260230

The dataset contains 7,440 WAV files (7.9 h) from 155 participants: 75 healthy controls (HC), 33 patients with Alzheimer's disease (AD) and 47 patients with Parkinson's disease (PD). Each participant has 48 files.

| Files | Task |
|---|---|
| `DDK01–08.wav` | Syllable repetition: /pʰʌ/, /tʰʌ/, /kʰʌ/, /pʰʌtʰʌkʰʌ/, two trials each |
| `Word01–30.wav` | Word reading |
| `Sentence01–10.wav` | Passage reading, one sentence per file |

Folder names give the group, number, sex and age of the participant. For example, `N_001_F_68` is HC participant 1, female, 68 years old (N: HC, A: AD, P: PD). Ages of 90 years or older are given as 90.

## How to run

The code was tested with Python 3.12 on Windows 11.

1. Download this repository and install the packages:

   ```
   pip install -r requirements.txt
   ```

2. Put the `VoiceData` folder from Zenodo next to the notebook, or set `DATA_DIR` in the first code cell to its location:

   ```
   technical_validation.ipynb
   requirements.txt
   VoiceData/
   ├── NM/   (HC)
   ├── AD/
   └── PD/
   ```

3. Open `technical_validation.ipynb` in Jupyter and run all cells.

Figures (PNG, PDF) and tables (CSV) are saved in `results/`. Acoustic features are computed once and stored in `results/file_features.csv`; delete this file to compute them again. The eGeMAPS features are optional and can be turned on with `EXTRACT_EGEMAPS = True`.

## Citation

If you use the data or code, please cite the dataset:

> Sung, S.-H. & Kim, S. Korean multi-task speech database of Alzheimer's disease, Parkinson's disease and healthy older adults. Zenodo https://doi.org/10.5281/zenodo.22260230 (2026).
