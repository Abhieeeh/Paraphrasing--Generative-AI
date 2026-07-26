# Paraphrasing & Grammar Correction Model

A Python-based NLP pipeline built in a Jupyter Notebook (`ParaphrasingModel.ipynb`) that takes an input text, corrects its grammar and spelling, paraphrases the text, and evaluates the quality of the paraphrase using both statistical and semantic metrics.

---

## Features

- **Grammar & Spelling Correction**: Automatically cleans up and corrects input text grammatical errors.
- **Context-Preserving Paraphrasing**: Rewrites the text in a fresh style while preserving original meaning.
- **Multi-Metric Evaluation**:
  - **ROUGE Score**: Computes ROUGE-1, ROUGE-2, and ROUGE-L scores to measure overlapping n-grams.
  - **Cosine Similarity**: Uses sentence embedding models to calculate the semantic similarity between the original sentence and the paraphrased output.

---

## Models & Technologies Used

- **Grammar Correction Model**: [grammarly/coedit-large](https://huggingface.co/grammarly/coedit-large) (Hugging Face)
- **Paraphrasing Model**: [google/flan-t5-small](https://huggingface.co/google/flan-t5-small) (Hugging Face)
- **Semantic Analysis Model**: [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) (Sentence Transformers)
- **Evaluation Utilities**: `rouge-score` & `scikit-learn` (for Cosine Similarity)

---

## Getting Started

### Prerequisites

Make sure you have Python 3.8+ and the following packages installed:

```bash
pip install torch transformers sentence-transformers rouge-score scikit-learn
```

### Running the Notebook

1. Clone or navigate to the repository directory:
   ```bash
   cd "Paraphrasing Model"
   ```
2. Launch Jupyter Notebook or open the project folder in VS Code / Google Colab.
3. Open [ParaphrasingModel.ipynb](file:///c:/Users/Abhishek%20k/codes%20learning/projects/weather%20website/Praphrasing%20Model/ParaphrasingModel.ipynb).
4. Run all cells sequentially.
5. Provide a text/phrase when prompted to see the outputs and evaluation metrics!
