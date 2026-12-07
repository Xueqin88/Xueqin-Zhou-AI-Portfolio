# Small Business Helper

ITAI2377 final group project, with Khalida Bestani. I built the assistant core, the example
interactions, and the evaluation. The full report is FN_KhalidaBestani_AIDataNex_ITAI2377.pdf
(13 pages).

## Problem Statement

A small shop gets the same kinds of questions again and again: prices, shipping, returns,
and stock. The shop owner cannot answer every question by hand. This project builds a small
assistant that answers shop questions from a small knowledge base, so the owner can spend
time on the shop instead of on repeat questions.

## Approach and Methodology

The assistant is retrieval based. It does not generate answers from nothing. It finds the
best matching entry in the knowledge base and answers from that entry.

The flow is:

1. Metadata pre-filter. It first narrows the search to entries that match the question type.
2. TF-IDF cosine retrieval. It ranks the remaining entries by word similarity.
3. A 0.15 boost for the best matching entry.
4. Conflict check. If two entries disagree, the assistant says so instead of guessing.
5. Escalation. If no entry fits well enough, the assistant hands the question to a person.

The knowledge base is shop_kb.csv, with 167 rows of shop questions and answers. The project
has 7 features and 9 worked examples in the report.

## Results and Evaluation

As a group, we tested the assistant using 30 benchmark questions and 10 additional questions. Some asked the same things in different ways, while others were new questions. This helped us see how well the assistant handled different questions and what happened when it couldn't find an answer in the knowledge base. The notebook shows the results in results.json.

The notebook in this folder is the corrected final version. It uses the filter first order:
metadata pre-filter, then TF-IDF retrieval.

## Learning Outcomes

Through this project, I learned that building an AI assistant involves more than just finding information in a knowledge base. Testing different questions helped me understand that the assistant does not always give the right answer, even when the information is available. I also learned that sending a question to a person is sometimes necessary, but doing it too often can make the assistant less useful. This project gave me a better understanding of the challenges involved in building and testing a real AI assistant.

## Requirements and Dependencies

- Python 3
- Google Colab or Jupyter Notebook
- pandas
- numpy
- scikit-learn
- matplotlib
- scipy
- openpyxl

To run the project, open the Jupyter Notebook in Google Colab and run the cells from top to bottom. The required libraries are preinstalled in Google Colab.

## Sample Data

Our sample data files are stored in the `data` folder:

- `shop_kb.csv`: Our shop knowledge base, containing 167 rows.
- `processed_catalog_sample.csv`: A sample of 50 processed product records.
- `processed_queries_sample.csv`: A sample of 50 processed customer questions.

The evaluation results are documented in our final report.
