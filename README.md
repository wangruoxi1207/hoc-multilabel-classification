# HoC Multi-Label Text Classification

This project builds and evaluates multi-label biomedical text classifiers on the
Hallmarks of Cancer (HoC) dataset. It compares a label-frequency baseline,
TF-IDF with logistic regression, BERT, and PubMedBERT for assigning one or more
cancer hallmark labels to biomedical text snippets.

## Highlights

- Framed HoC as a multi-label classification task.
- Built classical ML and transformer-based baselines.
- Evaluated models with Micro-F1, Macro-F1, precision, and recall.
- Compared qualitative examples where BERT and logistic regression differ.
- Achieved the strongest result with PubMedBERT:
  - Micro-F1: 0.859
  - Macro-F1: 0.728
  - Precision: 0.871
  - Recall: 0.848

## Repository Contents

- `5630 final new.ipynb` - end-to-end experiment notebook.
- `hoc_model_results.csv` - baseline, TF-IDF, and BERT evaluation results.
- `hoc_model_results_with_pubmedbert.csv` - final comparison including PubMedBERT.
- `hoc_qualitative_examples.csv` - examples comparing model predictions.
- `rw763 5630 final.pdf` - final written report.

Large training checkpoint artifacts are intentionally excluded from Git because
they are generated outputs and are too large for a clean GitHub portfolio repo.

## Methods

The notebook loads the HoC dataset from Hugging Face, transforms the labels with
`MultiLabelBinarizer`, and evaluates the following approaches:

1. Label-frequency baseline
2. TF-IDF + one-vs-rest logistic regression
3. `bert-base-uncased` multi-label classifier
4. PubMedBERT multi-label classifier

Transformer models use sigmoid outputs for multi-label prediction and are
evaluated against held-out test labels.

## Results

| Model | Micro-F1 | Macro-F1 | Precision | Recall |
| --- | ---: | ---: | ---: | ---: |
| Label-Frequency Baseline | 0.732 | 0.078 | 0.747 | 0.718 |
| TF-IDF + Logistic Regression | 0.751 | 0.565 | 0.665 | 0.861 |
| BERT | 0.836 | 0.574 | 0.872 | 0.803 |
| PubMedBERT | 0.859 | 0.728 | 0.871 | 0.848 |

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Then open and run:

```bash
jupyter notebook "5630 final new.ipynb"
```

The notebook downloads the HoC dataset through the Hugging Face `datasets`
library.

## Notes

The local `hoc_bert_results/` and `hoc_pubmedbert_results/` directories contain
training checkpoints generated during experimentation. They are ignored by Git
to keep the repository small and suitable for review.
