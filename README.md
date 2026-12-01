# News Topic Classification (AG News)

## Project Description
Multi-class classification of news articles into 4 topics: World, Sports, Business and Sci/Tech. We compare a TF-IDF + Logistic Regression baseline with 5 fine-tuned Hugging Face transformer models (BERT-base, DistilBERT, ELECTRA-small, RoBERTa-base and MiniLM). Metrics: accuracy, precision, recall and macro F1.

## Dataset Source
AG News from Hugging Face (fancyzhx/ag_news). We use a fixed documented subset: 6000 train, 1000 validation and 1500 test articles.

## Fair Comparison Settings
- Same train/validation/test split for all models.
- The test set is used only for the final evaluation.
- Random seed 42 for all models.
- Training budget: 1 epoch, batch size 32, max length 64.
- Learning rates: BERT, DistilBERT and RoBERTa 2e-5, MiniLM 5e-5, ELECTRA-small 1e-4.

## Repository Structure
- notebooks/: the shared data/baseline notebook, one notebook per model, and the comparison notebook
- data/: dataset files
- models/: saved models
- docs/: figures used in this README
- requirements.txt

## Setup Instructions
1. Clone the repo.
2. Run: pip install -r requirements.txt
3. Open the notebooks in Google Colab with a GPU runtime (we used a T4).

## How to Run the Notebooks
1. Run notebooks/data_preprocessing.ipynb first. It creates train.csv, val.csv and test.csv.
2. Run the notebook of each model (bert, distilbert, electra, roberta, minilm). Upload the 3 CSV files when asked. Each notebook saves a results json file.
3. Run notebooks/comparison.ipynb and upload all the results json files to get the comparison table and graphs.

## Model Results (test set)
| Model | Accuracy | Precision | Recall | Macro F1 | Size (MB) | Inference (ms/sample) |
|---|---|---|---|---|---|---|
| TF-IDF + LogReg (baseline) | 0.8840 | 0.8829 | 0.8842 | 0.8832 | - | - |
| BERT-base | 0.8940 | 0.8962 | 0.8953 | 0.8940 | 437.9 | 30.6 |
| DistilBERT | 0.8880 | 0.8900 | 0.8892 | 0.8878 | 267.8 | 28.3 |
| ELECTRA-small | 0.8893 | 0.8903 | 0.8902 | 0.8895 | 54.2 | 76.5 |
| RoBERTa-base | 0.9013 | 0.9032 | 0.9027 | 0.9014 | 498.6 | 44.4 |
| MiniLM | 0.8827 | 0.8836 | 0.8837 | 0.8826 | 133.4 | 22.9 |

Best model: RoBERTa-base (macro F1 0.9014), but it is the largest. ELECTRA-small is the smallest (54 MB) with similar accuracy to DistilBERT, but it has the slowest inference. MiniLM is the fastest.

## Performance Graphs
![Comparison](docs/comparison.png)

## Explainability Examples
LIME examples (one correct and one wrong prediction) are inside each model notebook.
![LIME correct](docs/lime_correct.png)
![LIME wrong](docs/lime_wrong.png)

## Saved Models
[Google Drive link]

## Team Roles
- [Name]: [role and model]
- [Name]: [role and model]
- [Name]: [role and model]
- [Name]: [role and model]
- [Name]: [role and model]
