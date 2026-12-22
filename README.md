# Classifying malignant and benign breast tumors

I built a random forest classifier for breast tumor diagnosis, starting from exploratory data analysis of tumor cell features. On a held-out test set of 143 tumors it reaches 93% accuracy, with an F1 of 0.90 for malignant tumors (precision 0.94, recall 0.87) and 0.95 for benign.

I did this as a Student Association for Applied Statistics project at UC Berkeley. The design doc is in [Project Design Doc.pdf](Project%20Design%20Doc.pdf).

## Steps

1. EDA with pandas and matplotlib: feature distributions, correlations, class balance.
2. Cleaning and feature selection.
3. StandardScaler preprocessing, then an 80/20 train/test split.
4. Random forest classifier (scikit-learn), evaluated with accuracy, F1 and a confusion matrix.

## Data

`Cancer_Data.csv` is the Breast Cancer Wisconsin (Diagnostic) dataset: 569 tumors (357 benign, 212 malignant), each with 30 features computed from digitized images of fine needle aspirates. It is licensed CC BY 4.0.

> Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). Breast Cancer Wisconsin (Diagnostic) [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B

## Run it

[Open in Colab](https://colab.research.google.com/github/cristinaiprieto/saas-cancer-random-forest/blob/main/CancerTumours.ipynb), or run `CancerTumours.ipynb` locally with pandas, scikit-learn and matplotlib.
