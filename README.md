# Classifying malignant and benign breast tumors

I built a random forest classifier for breast tumor diagnosis, starting from exploratory data analysis of tumor cell features. It reaches 93% accuracy and 0.95 F1 on a held-out test set.

I did this as a Student Association for Applied Statistics project at UC Berkeley. The design doc is in [Project Design Doc.pdf](Project%20Design%20Doc.pdf).

## Steps

1. EDA with pandas and matplotlib: feature distributions, correlations, class balance.
2. Cleaning and feature selection.
3. StandardScaler preprocessing, then an 80/20 train/test split.
4. Random forest classifier (scikit-learn), evaluated with accuracy, F1 and a confusion matrix.

## Data

`Cancer_Data.csv`, 569 tumor samples with 30 features each. This appears to be the Wisconsin Diagnostic Breast Cancer dataset; confirm the source and add a citation.

## Run it

[Open in Colab](https://colab.research.google.com/github/cristinaiprieto/saas-cancer-random-forest/blob/main/CancerTumours.ipynb), or run `CancerTumours.ipynb` locally with pandas, scikit-learn and matplotlib.
