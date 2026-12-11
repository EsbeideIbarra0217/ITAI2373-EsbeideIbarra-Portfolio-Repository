# Deployment Instructions – NewsBot Intelligence System 2.0

## Requirements
- A Google account (to run the notebook in Google Colab)
- A Kaggle account and API key (`kaggle.json`)
- Python libraries: pandas, numpy, scikit-learn, nltk, matplotlib (preinstalled in Colab)

## Steps to Run in Google Colab
1. Open the NewsBot notebook (`.ipynb`) from this folder in Google Colab.
2. Get your Kaggle API key: go to Kaggle → Settings → API → **Create New Token**.
   This downloads a file called `kaggle.json`.
3. Run the first cell and upload `kaggle.json` when prompted.
4. The notebook downloads and unzips the BBC News dataset with:
   ```
   kaggle competitions download -c learn-ai-bbc
   ```
5. Click **Runtime → Run all** to run every cell in order.
6. Results (data preparation, classification, analysis, and visualizations)
   appear below each cell.

## Running Locally (optional)
1. Clone this repository:
   ```
   git clone https://github.com/EsbeideIbarra0217/ITAI2373-Student-Portfolio-Repository.git
   ```
2. Install the libraries:
   ```
   pip install pandas numpy scikit-learn nltk matplotlib kaggle jupyter
   ```
3. Place `kaggle.json` in `~/.kaggle/`, then open the notebook in Jupyter and run all cells.

