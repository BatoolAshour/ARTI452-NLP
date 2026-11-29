# ARTI452 – Natural Language Processing (NLP) Labs

This repository holds my solutions to the lab assignments of a university **Natural Language Processing (NLP)** course. Each lab is a Jupyter notebook. The notebooks go through the lab material and then solve the lab tasks with **my own solutions**.

The labs start with classic text processing (regular expressions, n-grams, TF-IDF) and build up to deep learning, Transformers, Large Language Models and retrieval for RAG.

There is also an interactive **[Midterm Revision website](https://batoolashour.github.io/ARTI452-NLP/)** that I built to study for the midterm exam.

## Contents

| Lab | Topic | What it covers | Main tools |
|-----|-------|----------------|------------|
| [Lab 2](Lab2/) | Text Pre-processing & Regular Expressions | Regex functions (`search`, `match`, `findall`, `sub`, `compile`, `split`), tokenization, lowercasing, stemming (Porter vs. Snowball), lemmatization, stop-word removal, tokenization with spaCy | `re`, NLTK, spaCy |
| [Lab 3](Lab3/) | N-Grams | Unigram, bigram and trigram models, padding, Maximum Likelihood Estimation, perplexity, generating tweets with an n-gram model | NLTK |
| [Lab 4](Lab4/) | Classification & Evaluation | Sentiment analysis on Amazon phone reviews: preprocessing, train/test split, TF-IDF features, Naive Bayes classifier, evaluation metrics and confusion matrix | scikit-learn, NLTK |
| [Lab 5](Lab5/) | Text Representation | Embeddings, TF-IDF, cosine similarity, training Word2Vec on Simpsons script lines | scikit-learn, Gensim |
| [Lab 6](Lab6/) | Deep Learning for NLP | Sentiment classification of Yelp reviews with a feed-forward neural network on TF-IDF and Word2Vec features, trying a different network architecture | PyTorch, Gensim |
| [Lab 7](Lab7/) | Large Language Models (LLMs) | The three Transformer families: decoder-only (GPT-style text generation), encoder–decoder (text-to-text) and encoder-only (sentiment classification) | Hugging Face Transformers |
| [Lab 8](Lab8/) | Part-of-Speech (POS) Tagging | POS tags in NLTK and spaCy, coarse- vs. fine-grained tags, visualizing POS, extracting words by tag | NLTK, spaCy |
| [Lab 9](Lab9/) | Named Entity Recognition (NER) | NER with spaCy, entity visualization, training a custom NER model | spaCy |
| [Lab 10](Lab10/) | Machine Translation | Neural machine translation with an LSTM encoder–decoder, understanding the model layers | TensorFlow / Keras |
| [Lab 11](Lab11/) | Attention with RNNs | Building and training an RNN with attention on a Q&A dataset, visualizing attention weights | PyTorch |
| [Lab 12](Lab12/) | Transformers | Tokenization, embeddings and self-attention, classification with a Transformer, exploring the layers and attention heads of `bert-base-uncased` | Hugging Face Transformers, PyTorch |
| [Lab 13](Lab13/) | Information Retrieval for RAG | Building a document collection, sparse retrieval with TF-IDF, top-k search, sparse vs. dense retrieval, writing and improving a search function | scikit-learn |
| [Midterm_Revision](Midterm_Revision/) | Midterm study website | Guided lessons, live demos, mind maps, essay questions, flashcards and self-tests in English and Arabic. See its [README](Midterm_Revision/README.md) | HTML, CSS, JavaScript |

## Repository structure

```text
ARTI452-NLP/
├── Lab2/ … Lab13/        # One folder per lab, each with its notebook
│   └── dataset/          # Datasets that ship with the lab (Labs 5, 6 and 11)
├── Midterm_Revision/     # Interactive midterm revision website
└── .github/workflows/    # Deploys the revision website to GitHub Pages
```

## Running the notebooks

The notebooks were written for **Google Colab**, and that is the easiest place to run them: open a notebook on GitHub and choose **Open in Colab**, or upload it at [colab.research.google.com](https://colab.research.google.com).

To run them on your own computer, you need Python 3 and Jupyter, plus the libraries the lab uses:

```bash
pip install jupyter numpy pandas matplotlib scikit-learn nltk spacy gensim emoji torch tensorflow transformers kagglehub
```

```bash
python -m spacy download en_core_web_sm
```

Some labs download their datasets from Kaggle with `kagglehub`, and the Transformer labs download pretrained models from Hugging Face, so you need an internet connection the first time you run them.

## Note

These are my own solutions, shared for learning and reference. If you are taking the same course, please try the tasks yourself first.
