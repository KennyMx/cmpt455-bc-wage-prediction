# Predicting High-Wage Employment in British Columbia

**CMPT 455 Final Project**  
**Contributors:** The Vinh Hong and Kenny Mustapha

We use Statistics Canada's Labour Force Survey to predict whether a BC employee earns more than the median hourly wage of $32.78. We also compare clustering, outlier detection, and feature selection methods.

## How to run the project

1. Clone or download this repository. In Jupyter, Colab, or Kaggle, set your working directory to the folder containing `requirements.txt` and `EDA_Preprocessing.ipynb`.
2. Install the dependencies from that folder:

   ```bash
   pip install -r requirements.txt
   ```

   If you run this command in a notebook cell, use `%pip install -r requirements.txt`.

3. Run all cells in `EDA_Preprocessing.ipynb`. If the input files are missing, the notebook downloads the Labour Force Survey data from Statistics Canada and keeps the British Columbia records. It creates `train.csv`, `test.csv`, and `other_months.csv` in `data/processed/`.
4. Open the analysis notebooks (`01_kmeans.ipynb` through `07_gradient_boosting.ipynb`) from the same folder and run their cells from top to bottom.

## Saved results

The `results/` folder contains the August test scores, predicted probabilities, and selected hyperparameters for random forest and histogram gradient boosting.