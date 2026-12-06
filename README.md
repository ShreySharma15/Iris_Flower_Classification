![Iris Flower Classification original project banner](docs/assets/banner.svg)

# Iris Flower Classification

A notebook study of iris species using flower measurements, exploratory plots, scaling and logistic regression.

![Python](docs/assets/badges/python.svg) ![pandas](docs/assets/badges/pandas.svg) ![scikit-learn](docs/assets/badges/scikitlearn.svg)

![Existing Iris notebook exploratory plot](docs/assets/notebook-output.png)

*Historical saved output from the notebook; no training or evaluation was rerun.*

## Dataset and experiment

`IRIS.csv` supplies sepal length, sepal width, petal length, petal width and species. The notebook explores the data, selects sepal length plus the two petal measurements, uses an unseeded 80/20 train/test split, fits `StandardScaler` on training inputs and trains `LogisticRegression`.

![Iris Flower Classification source-based architecture](docs/assets/architecture.svg)

*Diagram reflects the current source, not proposed production infrastructure.*

## Open the notebook

Use Jupyter/Colab with NumPy, pandas, Matplotlib, Seaborn and scikit-learn in an isolated environment. Open `iris_flower_classifier.ipynb`. Its CSV cell currently reads **`/content/IRIS.csv`**: upload the CSV there in Colab, or deliberately adjust the path in a separate local notebook copy for Jupyter. There is no version lock or deployed web service.

The split has no fixed seed, so repeated runs can differ. Existing output is not newly reproduced evidence. The confusion-matrix cell passes predictions before true labels, reversing conventional argument order; do not use its axes as a new correctness claim. No metrics, source cells or stored notebook outputs were changed.


## Attribution and verification

Application source, dependencies, existing assets and licensing are preserved. No new build, model training, dependency installation or provider/database test is claimed by this documentation refresh. [Technology icon notices](docs/assets/badges/THIRD_PARTY_NOTICES.md). No project software licence was added.
