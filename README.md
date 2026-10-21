# Machine Learning Notebooks and TinyML Model Export

A collection of Python notebooks for clustering, classification, regression, and neural-network compression. The exercises explore preprocessing, model selection, and evaluation on several tabular datasets. A larger classification notebook predicts ADHD and sex labels from metadata and functional-connectome features, while a TinyML notebook compresses an MNIST model and exports its TensorFlow Lite bytes as C++ source.

## Notebooks and files

| File | What it contains |
| --- | --- |
| [Clustering Project.ipynb](Clustering%20Project.ipynb) | K-means, hierarchical clustering, and DBSCAN on synthetic blobs, Iris, and customer data; scaling, PCA, and clustering metrics. |
| [Clustering Exercise.ipynb](Clustering%20Exercise.ipynb) | Credit-card data exploration and comparison of K-means, agglomerative clustering, and DBSCAN. |
| [classification3.ipynb](classification3.ipynb) | Metadata/connectome preprocessing, imputation, outlier handling, feature selection, SMOTENC, and multi-output classifiers for `ADHD_Outcome` and `Sex_F`. Compares KNN, random forests, logistic regression, decision trees, naive Bayes, XGBoost, and neural-network models. |
| [Exercise5_Logistic_Regression.ipynb](Exercise5_Logistic_Regression.ipynb) | Heart-data classification, scaling, logistic regression, confusion matrices, and performance curves. |
| [KNN Exercise.ipynb](KNN%20Exercise.ipynb) | Sonar classification with scaling, a KNN pipeline, grid search, and classification metrics. |
| [Exercise10.ipynb](Exercise10.ipynb) | Random-forest classification and grid search on banknote-authentication data. |
| [Regression Task.ipynb](Regression%20Task.ipynb) | Ames sale-price prediction using linear regression and degree-2 polynomial features with Ridge regularization. |
| [lab7.ipynb](lab7.ipynb) | MNIST teacher/student distillation, structured pruning, weight clustering, quantization-aware training, INT8 conversion, and evaluation. |
| [model.cc](model.cc), [model.h](model.h) | Exported `mnist_model` byte array and declarations; the array contains 14,720 bytes of TensorFlow Lite model data. |

## Requirements and opening notebooks

Use Python and Jupyter Notebook or another notebook environment. The general tabular exercises import NumPy, pandas, Matplotlib, seaborn, scikit-learn, SciPy, and, in the clustering project, plotnine.

From the repository root:

```bash
python -m pip install notebook numpy pandas matplotlib seaborn scikit-learn scipy plotnine
python -m notebook
```

Open a notebook and run its cells in order after supplying its input files. For `classification3.ipynb`, the additional imports and Excel inputs require:

```bash
python -m pip install openpyxl imbalanced-learn xgboost joblib tensorflow keras-tuner
```

There is no common requirements file or environment lockfile. `lab7.ipynb` contains its own setup cells specifying `tensorflow==2.17.*`, `numpy>=1.23,<2.0`, and `tensorflow-model-optimization`, plus a separate `ml_dtypes>=0.5` installation cell. These cells are not a verified dependency lock and may require compatibility adjustments. The notebook also uses `gdown` and imports `google.colab`; use Colab or adapt that import for a local run.

## Input data

The tabular datasets are **not committed**. The notebooks read these filenames relative to their working directory:

| Notebook | Required input files |
| --- | --- |
| Clustering Project | `Customer_data.csv`; synthetic blobs and Iris are generated/loaded through scikit-learn. |
| Clustering Exercise | `CC_GENERAL.csv` |
| Logistic Regression | `heart.csv` |
| KNN Exercise | `sonar.all-data.csv` |
| Exercise10 | `data_banknote_authentication.csv` |
| Regression Task | `AMES_Final_DF.csv` |
| classification3 | Training and test metadata/connectome files listed below. |

The classification notebook expects:

```text
TRAINING_SOLUTIONS.xlsx
TRAIN_CATEGORICAL_METADATA_new.xlsx
TRAIN_QUANTITATIVE_METADATA_new.xlsx
TRAIN_FUNCTIONAL_CONNECTOME_MATRICES_new_36P_Pearson.csv
Data Dictionary.xlsx
TEST_CATEGORICAL.xlsx
TEST_FUNCTIONAL_CONNECTOME_MATRICES.csv
TEST_QUANTITATIVE_METADATA.xlsx
```

Its commented alternative paths refer to a `widsdatathon2025` Kaggle input directory. Supply the matching files and update paths for your environment; the repository does not include a dataset download script for them.

The TinyML notebook loads MNIST through `keras.datasets.mnist.load_data()` and downloads `teacher_weights.h5` using a Google Drive URL in its code. The weights are not included, and execution depends on access to that file. Teacher training code is also present inside a disabled multiline block.

## Results and generated outputs

The notebooks preserve figures, tables, model comparisons, classification reports, and regression errors, so their recorded work can be inspected without the missing tabular datasets. Saved outputs describe earlier runs rather than newly reproduced results.

`lab7.ipynb` records **97.90%** test accuracy for its final INT8 model on 10,000 MNIST test images. It generates `model.tflite`, `model.cc`, and `model.h`; only the C++ source and header are committed. These files store a model, not a standalone inference application: firmware integration still requires a TensorFlow Lite-compatible runtime and input/output handling. No firmware project or C++ build entry point is included.

The classification notebook writes model files such as `knn_model.pkl`, `random_forest_model.pkl`, and `keras_model.h5`, plus a prediction CSV. These generated artifacts are not included in the repository. Running the TinyML export cells also overwrites the local `model.cc` and `model.h` files.

## Tech stack and references

Python, Jupyter, NumPy, pandas, SciPy, Matplotlib, seaborn, plotnine, scikit-learn, imbalanced-learn, XGBoost, TensorFlow/Keras, Keras Tuner, TensorFlow Model Optimization, and TensorFlow Lite model data in C++.

Library references: [scikit-learn](https://scikit-learn.org/), [TensorFlow Lite guide](https://www.tensorflow.org/lite), [pandas](https://pandas.pydata.org/), and [NumPy](https://numpy.org/doc/stable/).

## Author

Abdelrahman Darwish ([GitHub @darwish012](https://github.com/darwish012)).
