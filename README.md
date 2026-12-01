# Weighted KNN for Imbalanced Classification

A MATLAB implementation of the weighted K-Nearest Neighbors approach from
**Zang et al., "An Improved KNN Algorithm Based on Minority Class Distribution for Imbalanced Dataset"** (2016 International Computer Symposium), tested on seven imbalanced benchmark datasets.

**Author:** [Raghda Al-Taei](https://www.linkedin.com/in/raghda-merry-al-taei-030738120) · M.Sc. Computer Engineering (AI), Amirkabir University of Technology

## The problem

Standard KNN takes a majority vote among the nearest neighbors. On imbalanced data, the majority class wins most votes, so minority samples, often the ones that matter (fraud, disease, faults), get misclassified.

## The approach

Each neighbor's vote is weighted so that the minority class counts more:

1. **Class weights:** inverse class frequency in the training set.
2. **Distance weights:** inverse Euclidean distance to the test point, so closer neighbors count more.
3. **Weighted vote:** each neighbor's vote = distance weight × class weight, and the class with the larger weighted sum wins.

Everything (distances, neighbor search, weighting and voting) is written from scratch in MATLAB, with no toolbox classifier.

## Results

80/20 hold-out split, k = 5.

| # | Dataset | Accuracy (%) |
|---|---|---|
| 1 | ecoli1 | 97.73 |
| 2 | glass0 | 69.05 |
| 3 | glass1 | 97.62 |
| 4 | iris0 | 100.00 |
| 5 | pima | 71.24 |
| 6 | wisconsin | 97.06 |
| 7 | yeast1 | 78.04 |

![Accuracy by dataset](results/WKNN_Classification_Accuracies.png)

The full method, implementation notes and discussion are in the [implementation report](docs/implementation-report.pdf). The [original paper](docs/original-paper-Zang-2016.pdf) is included for reference.

## Repository structure

```
step1_read_data.m       # parse the comma-separated .dat files into .mat
step2_convert_data.m    # convert categorical labels into a numeric matrix
step3_wknn_classify.m   # weighted KNN classification and accuracy per dataset
data/                   # raw .dat files and the converted .mat files
docs/                   # implementation report and original paper
results/                # accuracy chart
```

## How to run

Open the repository folder in MATLAB, then run the scripts in order:

```matlab
step1_read_data
step2_convert_data
step3_wknn_classify
```

The converted `.mat` files are already in `data/`, so you can run `step3_wknn_classify` on its own.

## Possible extensions

- Report minority-class metrics (recall, F1, G-mean, AUC) alongside accuracy, since accuracy alone can hide poor minority-class performance.
- Compare against standard KNN and SMOTE + KNN on the same splits.
- Tune k with cross-validation.

*Originally a final project for the Machine Learning course at Amirkabir University (2017), revisited and documented in 2024.*
