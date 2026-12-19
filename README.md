# Telecom Customer Churn CCP
Insharah Khan | 02-134241-051

## Dataset and execution
Download `cell2celltrain.csv` from https://www.kaggle.com/datasets/jpacse/datasets-for-churn-telecom and place it beside the notebook or in `data/`. Check the dataset page for its current licence and usage conditions before submission; the CSV is not redistributed here. Expected shape: 51,047 × 58.

Install dependencies with `pip install -r requirements.txt`, open `Churn_Analysis.ipynb` in Jupyter, and Run All. In Colab, upload the CSV beside the notebook. The KNN cross-validation may take several minutes or longer. Figures and results are saved locally.

## Files
- Churn_Analysis.ipynb: audit, cleaning, EDA, preprocessing comparison, models and evaluation.
- requirements.txt: dependencies.
- CCP_Final_Report.pdf: report.

## Reproducibility and attribution
The notebook adapts the supplied Claude-assisted project, with ChatGPT-assisted editing and organization. Saved outputs and report figures originate from the supplied run, not a new execution. The raw CSV was unavailable during editing. Run all cells and check the results before submitting; update the report if values differ. The original model pipeline was retained to minimize changes to results.
