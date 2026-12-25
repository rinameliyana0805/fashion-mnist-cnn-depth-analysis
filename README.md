# Fashion-MNIST CNN Depth Analysis

## Research Overview

This research investigates the effect of convolutional neural network architecture depth on fashion product image classification using the Fashion-MNIST dataset.

## Dataset

Fashion-MNIST by Zalando Research contains 70,000 grayscale images with a resolution of 28 × 28 pixels, representing 10 fashion categories.

Dataset source:
https://www.kaggle.com/datasets/zalando-research/fashionmnist

Original repository:
https://github.com/zalandoresearch/fashion-mnist

## Data Preprocessing

- Missing value inspection
- Removal of 43 duplicate training records
- Pixel normalization to the range of 0–1
- Image reshaping to 28 × 28 × 1
- Stratified training and validation split

| Dataset | Samples |
|---|---:|
| Training | 47,965 |
| Validation | 11,992 |
| Testing | 10,000 |

## Model Architectures

| Model | Convolutional Layers | Parameters |
|---|---:|---:|
| Baseline | 0 | 50,890 |
| Proposed CNN | 2 | 411,690 |
| Variation 1 | 1 | 402,442 |
| Variation 2 | 3 | 420,938 |

## Experimental Configuration

- Optimizer: Adam
- Learning rate: 0.001
- Batch size: 64
- Epochs: 10
- Random seed: 42
- Loss function: Sparse Categorical Crossentropy

## Experimental Results

| Model | Accuracy | Precision | Recall | Macro-F1 |
|---|---:|---:|---:|---:|
| Baseline | 0.8803 | 0.8792 | 0.8803 | 0.8786 |
| Proposed CNN | 0.9032 | 0.9103 | 0.9032 | 0.9044 |
| Variation 1 | 0.9171 | 0.9173 | 0.9171 | 0.9169 |
| Variation 2 | 0.9090 | 0.9100 | 0.9090 | 0.9089 |

Variation 1 achieved the highest validation macro-F1 and the highest test macro-F1 in this experiment.

## Environment

- Google Colab
- Python 3.13.18
- TensorFlow 2.22.0
- GPU-enabled runtime

Other library versions are listed in requirements.txt.

## How to Reproduce

1. Download the Fashion-MNIST dataset from the provided Kaggle link.
2. Extract fashion-mnist_train.csv and fashion-mnist_test.csv.
3. Create a folder named UAS_Deep_Learning in Google Drive.
4. Upload both CSV files into the folder.
5. Download UAS_Deep_Learning_Fashion_.ipynb from this repository.
6. Open the notebook using Google Colab.
7. Use a GPU runtime if available.
8. Check the installed library versions against requirements.txt.
9. Run all notebook cells sequentially.
10. Experimental outputs will be saved in the hasil_eksperimen folder.

Training times and numerical results may vary depending on the hardware and software environment.

## Repository Contents

- UAS_Deep_Learning_Fashion_.ipynb: Experimental notebook.
- requirements.txt: Library versions.
- results/: Experimental results and training histories.
- figures/: Model diagrams and evaluation visualizations.

## Research Status

Deep Learning final examination research project.
Academic draft, not peer-reviewed.
