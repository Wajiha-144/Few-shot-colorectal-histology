# Few-Shot Colorectal Histopathology Classification

**Track A: Research & Development** | **Group ID: F26-04**

## Project Overview

This project investigates few-shot colorectal histopathology image classification using an ImageNet-pretrained ResNet-18 backbone. It compares established few-shot classification approaches with a proposed method, **Dynamic Prototype Adaptation (DPA)**.

The project focuses on evaluating classification performance when only 1, 5, or 10 labelled examples per class are available. It also investigates the contribution of DPA's components through ablation experiments and performs error and performance analysis.

## Research Question

Can Dynamic Prototype Adaptation (DPA), using an ImageNet-pretrained ResNet-18 backbone, improve few-shot colorectal histopathology image classification compared with established few-shot methods and a fine-tuning baseline?

A secondary objective is to examine how prototype-based methods, metric-learning approaches, and fine-tuning compare under the same evaluation episodes.

## Objectives

- Build a reproducible few-shot histopathology classification pipeline.
- Prepare and analyse the colorectal histology dataset.
- Implement and evaluate multiple few-shot classification baselines.
- Develop Dynamic Prototype Adaptation (DPA).
- Investigate the contribution of DPA components through ablation studies.
- Evaluate performance under 1-shot, 5-shot, and 10-shot settings.
- Analyse classification errors, class-wise performance, and experimental limitations.

## Dataset

The project uses the **Colorectal Histology MNIST** dataset available on Kaggle, which mirrors the colorectal histology image tiles introduced by Kather et al. (2016).

- **Dataset:** [Colorectal Histology MNIST – Kaggle](https://www.kaggle.com/datasets/kmader/colorectal-histology-mnist)
- **Reference paper:** Kather, J. N. et al. (2016). *Multi-class texture analysis in colorectal cancer histology.* Scientific Reports, 6, 27988.
- **Images used:** 5,000 RGB histology tiles.
- **Image dimensions:** 150 × 150 pixels.
- **Classes:** 8 tissue categories, with 625 images per class.
- **Model input:** Images are resized to 224 × 224 and normalised using ImageNet statistics.

The eight tissue categories are tumour epithelium, simple stroma, complex stroma, lymphocytes, debris, normal mucosa, adipose tissue, and background.

The project uses tissue-type labels, not genetic mutation labels. Therefore, it addresses few-shot tissue classification rather than mutation prediction.

Raw dataset images are not included in the repository because of their size. Users must obtain the dataset from Kaggle and configure the data path before running the notebooks. The 28 × 28 and 64 × 64 CSV versions are not used in the implemented pipeline.

## Experimental Design

### Class Splits

The dataset contains eight tissue classes. The primary experimental protocol, Split A, divides them into:

- **Base classes:** Four classes used for backbone training and validation.
- **Novel classes:** Four separate classes used for few-shot evaluation.

The base and novel classes do not overlap. A stratified 20% of base-class images is reserved for validation. Novel-class images are excluded from base-class training and validation.

The predefined class splits and saved episode files are used to maintain consistency between methods.

### Few-Shot Evaluation Protocol

The primary evaluation uses:

- **Task:** 4-way classification.
- **Shot settings:** 1-shot, 5-shot, and 10-shot.
- **Queries:** 15 query images per class in each episode.
- **Test episodes:** 600 episodes per shot setting.
- **Primary split:** Split A.

Each episode provides a small labelled support set and evaluates predictions on its query images. The saved evaluation episodes allow methods to be compared on matching tasks.

Where specified by the episode-generation protocol, support sets are nested across shot settings, while query images remain consistent.

## Implemented Methods

The final experimental comparison includes the following methods:

1. **Mean Prototype:** Computes the average feature representation of the labelled support examples for each class and classifies queries based on feature distance.
2. **Matching-style Classifier:** Uses similarities between query features and individual labelled support examples to produce predictions.
3. **Linear Probe (Ridge):** Uses Ridge regression on support features to obtain a few-shot classifier.
4. **Relation Network:** Uses a learned relation-scoring approach to measure the similarity between query features and class representations.
5. **Few-Shot Fine-Tuning:** Adapts the pretrained model using the labelled support examples available in each episode.
6. **Dynamic Prototype Adaptation (DPA):** The proposed method, combining weighted support prototypes and query-conditioned adaptation.

All methods use the ResNet-18 feature representation in the implemented comparison, with the same saved evaluation episodes used where applicable.

**Note:** MAML/ANIL and other methods mentioned in the initial proposal are not included in the final reported comparison.

## Backbone Architecture

The primary feature extractor is an ImageNet-pretrained **ResNet-18** model.

- Input resolution: 224 × 224 pixels.
- Feature dimension: 512.
- Preprocessing: Image resizing and ImageNet normalisation.
- Training: The backbone is fine-tuned on the base classes before novel-class few-shot evaluation.

The extracted feature representations are used by the implemented few-shot classification methods.

## Proposed Method: Dynamic Prototype Adaptation (DPA)

Standard prototype-based methods represent each class using the average of its support-image embeddings. However, atypical or noisy support examples can affect the resulting prototype.

DPA investigates two components:

### 1. Weighted Support Prototype

A learned weighting mechanism assigns different importance to support examples when constructing a class prototype. This allows more representative support examples to contribute more strongly to the class representation.

### 2. Query-Conditioned Adaptation

A lightweight adapter adjusts the class prototype using information from the query embedding. This allows the class representation to be adapted to the query being classified.

### Training Objectives

DPA uses an episodic classification objective together with two additional loss components:

- **Typicality loss:** Encourages the weighting mechanism to favour support examples that are representative of their class.
- **Consistency loss:** Encourages stable prototype representations when synthetic atypical variations are introduced into support examples.

The DPA implementation and its component variations are evaluated through ablation experiments.

## Ablation Study

The DPA ablation study investigates the contribution of its main components by comparing:

- Full DPA.
- DPA without weighted prototypes.
- DPA without the query-conditioned adapter.
- DPA without either component.

The experiments compare these configurations under 1-shot, 5-shot, and 10-shot settings.

The results show that the component-removal variants achieve very similar performance to the full DPA configuration. Therefore, the experiments do not establish a substantial independent contribution from either component under the evaluated protocol.

## Experimental Results

The following table presents the latest fresh comparison results from the primary Split A evaluation. Values represent mean classification accuracy (%).

| Method | 1-Shot | 5-Shot | 10-Shot |
|---|---:|---:|---:|
| Mean Prototype | 47.82 | 65.53 | 70.37 |
| Matching-style | 51.10 | 68.64 | 73.96 |
| Linear Probe (Ridge) | **52.23** | **71.77** | **78.13** |
| Relation Network | 34.67 | 38.88 | 40.11 |
| Few-Shot Fine-Tuning | 44.63 | 63.95 | 69.81 |
| Full DPA | 51.03 | 70.18 | 74.39 |

### DPA Ablation Results

| Configuration | 1-Shot | 5-Shot | 10-Shot |
|---|---:|---:|---:|
| Full DPA | 51.03 | 70.18 | 74.39 |
| Without Weighted Prototype | 51.03 | 70.19 | 74.39 |
| Without Query Adapter | 51.10 | 70.30 | 74.48 |
| Neither Component | 51.10 | 70.29 | 74.47 |

### Key Findings

- Linear Probe (Ridge) achieves the highest accuracy among the compared methods across all three shot settings.
- Matching-style classification and DPA achieve competitive results.
- DPA performs better than the mean prototype and fine-tuning baselines in the reported comparison.
- The Relation Network implementation achieves the lowest accuracy among the compared methods.
- Increasing the number of labelled support examples generally improves classification accuracy.
- DPA ablation results are very close to one another, suggesting that the tested components do not produce a substantial measurable improvement in this experimental setting.

These findings indicate that a relatively simple linear classifier can be highly competitive for few-shot histopathology classification using the learned ResNet-18 feature representations.

## Error and Performance Analysis

The project includes additional analyses to investigate model behaviour beyond overall accuracy.

These include:

- Confusion matrices to identify frequently confused tissue categories.
- Class-wise precision, recall, and F1-score analysis.
- Classification error analysis.
- Comparison of correct and incorrect predictions.
- Analysis of image brightness, contrast, and colour characteristics.
- Visual inspection of selected misclassified examples.
- DPA component and loss ablation analysis.

These analyses help identify class-specific weaknesses and investigate whether image characteristics are associated with classification errors.

## Reproducibility

The project records the following experimental details:

- Dataset source and class distribution.
- Preprocessing and image normalisation.
- Base and novel class assignments.
- Saved training, validation, and test episode files.
- ResNet-18 backbone architecture.
- Few-shot configurations.
- Evaluation episode counts.
- Random seed settings.
- Model and experiment outputs.

The primary reported comparison uses 600 test episodes per shot setting and a global seed of 42.

**Reproducibility limitations:**

- The primary final comparison is based on Split A.
- The reported results use a single primary experimental seed; multiple independent training seeds have not been completed for the entire final comparison.
- Some DPA novel-class results were preserved from earlier evaluations rather than independently rerun during the fresh baseline validation.
- The DPA validation experiment used 100 base-class episodes per shot setting, whereas novel-class evaluation used 600 test episodes per setting.
- Reproducing model evaluations may require the relevant trained checkpoints. The repository includes the DPA checkpoint where available; any missing backbone checkpoint must be regenerated using the training notebook.

These limitations should be considered when interpreting the results.

## Repository Structure

The repository is organised by project phase:

```text
F26-04-Few-Shot-Colorectal-Histology-Classification/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   ├── F26-04_phase 2.ipynb
│   └── F26-04_phase 3, 4 & 5.ipynb
│
├── data/
│   ├── metadata/
│   └── splits/
│
├── models/
│   └── checkpoints/
│       ├── resnet18_base_baseline.pth
│       └── dpa_model.pth
│
├── results/
│   ├── phase2/
│   ├── phase3/
│   ├── phase4/
│   └── phase5/
│
└── docs/
    ├── final_report/
    └── phase_reports/
```

The actual repository contents may include additional supporting CSV files, figures, and experiment outputs within the corresponding folders.

## Installation and Usage

### Requirements

- Python 3.x
- PyTorch
- torchvision
- NumPy
- pandas
- scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- kagglehub

Install the dependencies:

```bash
pip install -r requirements.txt
```

### Dataset Setup

Download the 150 × 150 RGB image dataset from:

https://www.kaggle.com/datasets/kmader/colorectal-histology-mnist

Set the environment variable to the directory containing the extracted dataset:

```bash
export KATHER_DATA=/path/to/colorectal-histology-mnist
```

On Windows PowerShell:

```powershell
$env:KATHER_DATA="C:\path\to\colorectal-histology-mnist"
```

The notebooks use the configured dataset path. Refer to the Phase 2 notebook for dataset discovery and preparation details.

### Running the Notebooks

Run the notebooks in phase order:

1. **Phase 2 – Data Preparation:** Dataset inspection, cleaning, preprocessing, class splits, and episode generation.
2. **Phase 3, 4 & 5 – Model Training, Error and Bias Analysis & Performance Analysis:** Backbone training, few-shot methods, and DPA implementation; model comparison, confusion matrices, and classification error analysis; final performance comparison, confidence intervals, DPA ablations, and reproducibility checks.

Some later-phase evaluations depend on previously generated feature files, episode files, and trained checkpoints. Run the relevant earlier phases before attempting to reproduce those evaluations.

## References

1. Kather, J. N. et al. (2016). *Multi-class texture analysis in colorectal cancer histology.* Scientific Reports, 6, 27988.
2. Shakeri, F. et al. (2022). *FHIST: A Benchmark for Few-shot Classification of Histological Images.* arXiv:2206.00092.
3. [Colorectal Histology MNIST – Kaggle Dataset](https://www.kaggle.com/datasets/kmader/colorectal-histology-mnist)

