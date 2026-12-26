# Breast carcinoma classification using tissue images paired with aligned or displaced nuclear masks

This repository provides the code, training histories and aggregate results for the study of nuclear mask alignment in breast histopathology. The experiments compare classifiers trained with aligned and displaced masks and examine how a fitted classifier responds when only the mask moves. The study uses BACH for model development and BRACS for external evaluation.

## Download and verify the code

[Download the complete code supplement](https://github.com/drhashimali/breast-carcinoma-mask-alignment/raw/refs/heads/main/BSPC_Code_Supplement.zip) (414,019 bytes). The archive contains 185 files, including a detailed README and a SHA-256 manifest.

**SHA-256** `c0dcc80303bf89669d96989faa85c0409015b271fcfe229f9f6289c0636b95c8`

Use Python 3.11 or later in a fresh virtual environment. From the directory containing the downloaded archive, run the following commands.

```sh
unzip BSPC_Code_Supplement.zip
cd BSPC_Code_Supplement
python3 -m pip install -r requirements.txt
python3 -B replay.py
python3 -B code/cost.py
python3 -B check_regrouping.py
```

After dependency installation, the checks run offline without a GPU or access to the microscopy images. The checks cover file integrity, all 4,250 epoch records, checkpoint selection, aggregate calculations and selected operations on synthetic inputs. These commands do not retrain the models.

## Contents of the extracted folder

| Path | Contents |
| --- | --- |
| `README.md` | Instructions for refitting, inference, statistical analysis and figure generation |
| `code/` | Preprocessing, spatial controls, training, inference and analysis scripts |
| `data/histories/` | Training and validation histories for 75 binary and 10 four-class fits |
| `expected/` | Aggregate results for internal and external evaluation |
| `protocol/` | Experiment definitions and checks |
| `figures/` | Scripts for study diagrams and quantitative figures |
| `SHA256SUMS` | Checksums for the 184 accompanying files |

## Data access and limits

Obtain the [BACH images](https://iciar2018-challenge.grand-challenge.org/Dataset/) and [BRACS regions](https://www.bracs.icar.cnr.it/download/) directly from the providers under their respective terms. The supplement includes stain reference statistics. The original reference image, microscopy images, segmentation masks, patient and slide keys, individual predictions and fitted weights are excluded.

Recalculating patient-cluster bootstrap intervals requires the region scores, labels and patient linkage. Aggregate results alone cannot reproduce those intervals. Keep locally generated images, identifiers, scores and checkpoints private.
