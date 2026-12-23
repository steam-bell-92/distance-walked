# Distance Walked Prediction

## Problem Statement

Health and lifestyle indicators can be used to estimate daily walking distance, but the data require cleaning and regression comparison.

## Solution

**Problem:** Multiple health features make walking-distance prediction difficult to compare across models.

**Solution:** The project prepares the dataset and compares Linear Regression, polynomial SVR, and Random Forest regression models.

## Project Structure

```text
distance-walked/
├── code/
│   ├── model.ipynb
│   └── model.py
├── data/
│   ├── Health_dataset.csv
│   └── images/
│       └── model_metrics_comparison.png
├── .gitignore
├── LICENSE.md
├── README.md
└── requirements.txt
```

## Tech Stack

- Python, pandas
- scikit-learn
- matplotlib, seaborn

## Usage

```bash
python -m pip install -r requirements.txt
python code/model.py
```

Open `code/model.ipynb` in Jupyter for the notebook version:

```bash
jupyter notebook code/model.ipynb
```

## License

Licensed under the MIT License. See [LICENSE.md](LICENSE.md).
