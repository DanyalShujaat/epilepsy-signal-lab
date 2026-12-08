# Epilepsy Signal Lab

Explore 150 EEG recordings across interictal, preictal, and ictal stages. The browser shows segments of actual waveforms and compares six features calculated from the full recordings.

[Open Signal Lab](https://danyalshujaat.github.io/epilepsy-signal-lab/)

## Explore the recordings

Select a stage and recording to inspect a waveform. Compare mean amplitude, standard deviation, range, root-mean-square amplitude, zero-crossing rate, and average absolute change between consecutive samples.

## Run locally

Run this from the repository root, then open <http://localhost:8000>.

```sh
python -m http.server 8000
```

The browser reads [data.json](data.json), which contains display traces and derived features. See the [original EEG study](https://journals.physiology.org/doi/full/10.1152/jn.00055.2024) for research context. The raw CSV recordings are separate from this repository. To rebuild the JSON with your own copy, place the CSVs in the `Interictal`, `Preictal`, and `Ictal` subfolders of a source directory.

```sh
python prepare_data.py --source /path/to/CSV
```

## Run the classifier

[train_model.py](train_model.py) fits a logistic regression model on the six features and prints a classification report and confusion matrix.

```sh
python -m pip install scikit-learn
python train_model.py
```

The script tests on recordings held out by file. It provides no patient-level validation and is intended for learning, separate from the browser explorer.
