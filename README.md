# RoBERTa Fine-Tuned for Insurance Question Answering

Notebooks from my experiment in fine-tuning a RoBERTa model to answer questions about insurance documents. The idea is simple: insurance PDFs are long and dense, so I wanted a model that can take a question plus a passage from the policy and point to the part of the text that answers it.

## What is in here

- **`Final_Fine_Tune_on_Insurance_PDF.ipynb`** — the main notebook. It loads a pre-trained RoBERTa question-answering model (`deepset/roberta-base-squad2`, through the Hugging Face `transformers` library) and fine-tunes it on insurance material.
- **`Final_Run.ipynb`** — the companion notebook for running the fine-tuned model and asking it questions.

Both notebooks were written to run in Google Colab, with the working files kept in Google Drive, which is where the insurance PDFs and the training data lived.

## Tech stack

- Python in Jupyter notebooks (Google Colab)
- Hugging Face `transformers` with a RoBERTa base model fine-tuned on SQuAD 2.0
- PyTorch underneath, via `transformers`

## Running the notebooks

The smoothest path is Colab, since that is where I ran them:

1. Open `Final_Fine_Tune_on_Insurance_PDF.ipynb` in Google Colab.
2. Mount your Google Drive when the notebook asks, and adjust the Drive paths so they point at your own insurance PDFs and data — the paths in the notebook point at my Drive layout.
3. Run the cells in order to fine-tune the model.
4. Open `Final_Run.ipynb` to load the result and try questions against it.

Running locally works too if you install the dependencies the notebooks import (`transformers` and friends) and replace the Drive paths with local ones.

## Notes

- The fine-tuned model weights and the insurance documents themselves are not in this repository — only the notebooks are.
- This was an experiment in adapting a general question-answering model to one document domain, so treat the answers as a starting point and check them against the policy wording.
