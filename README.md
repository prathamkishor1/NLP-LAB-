# NLP Lab 1 · Working with the Brown Corpus

[Open the notebook](nlp-lab-1.ipynb) to follow four experiments in English text processing.

| Exercise | What to look for |
| --- | --- |
| Tokenization | Compare the original sentences with the words left after cleaning and stop-word removal. |
| Word forms | Compare Porter stems and WordNet lemmas side by side. |
| Spelling correction | See how Levenshtein distance ranks candidate words from the NLTK vocabulary. |
| News language | Compare the most frequent words, two-word sequences and three-word sequences in Brown news text. |

## Run locally

From the repository root, run the following in a Python environment.

```bash
python -m pip install jupyterlab kagglehub nltk numpy pandas matplotlib
python -m jupyterlab nlp-lab-1.ipynb
```

Run the cells in order. The first run needs internet access for the NLTK downloads. The spelling exercise can take longer because it compares each misspelling with many vocabulary entries.
