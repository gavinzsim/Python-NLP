# Python NLP

This repo is a collection of my LING 380 NLP labs. It is mostly notebook work using books and survey responses to practice different parts of a text-analysis workflow: getting data, cleaning it, exploring it, and then trying a few NLP and machine-learning methods.

Most of the early labs use Project Gutenberg books. The later ones compare the texts in different ways, including sentiment, writing style, entities, and n-grams.

## Labs

- Lab 2: web scraping books from Project Gutenberg — `lab2-Web Scraping/lab2.ipynb`
- Lab 3: basic text analysis, token counts, and frequency distributions — `lab3-Text Analysis/lab3completed.ipynb`
- Lab 4: cleaning text files with regex — `lab4-Data Cleaning Regex/lab4completed.ipynb`
- Lab 5: working with text statistics in pandas, including lexical diversity — `lab5-Pandas Data Frame + Lexical Diversity/lab5completed.ipynb`
- Lab 6: named entity recognition with spaCy — `lab6-Entity Recognition with spaCy/Ling380_lab6.ipynb`
- Lab 8: classifying names with NLTK decision trees and maximum entropy — `lab8-Machine Learning Classifiers with NLTK (decision trees & maximum entropy)/Ling380_lab8.ipynb`
- Lab 9: n-grams and basic text generation — `lab9-Generative AI (ngrams)/Ling380_lab9.ipynb`
- Lab 10: sentiment analysis with VADER — `lab10-Sentiment Analysis/Ling380_lab10.ipynb`
- Lab 11: authorship and style comparison — `lab11-Authorship Attribution and Style Analysis/Ling380_lab11.ipynb`
- Lab 12: cleaning survey responses and making word clouds — `lab12-Survey Response Data and Word Clouds/Ling380_lab12.ipynb`

## Tools used

The notebooks use Jupyter, NLTK, pandas, NumPy, matplotlib, spaCy, and wordcloud. Requests is used for the web-scraping lab.

To run everything locally:

```bash
pip install jupyter nltk pandas numpy matplotlib spacy wordcloud requests
python -m nltk.downloader punkt punkt_tab stopwords names vader_lexicon
python -m spacy download en_core_web_sm
jupyter notebook
```

Open the notebook you want to run and go through the cells in order. The notebooks expect their data to be in the `data` folders inside each lab, so it is easiest to leave the folder structure as it is.

## Data

The book data mostly comes from [Project Gutenberg](https://www.gutenberg.org/). Lab 12 uses the included `cora-cdem-2022_F1.csv` survey dataset. Some folders also have output files from the analysis, like the entity CSVs in Lab 6.

This is coursework and notebook-based exploration, not a Python package.






