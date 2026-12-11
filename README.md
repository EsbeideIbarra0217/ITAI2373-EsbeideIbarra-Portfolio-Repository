# Student Portfolio Repository – ITAI 2373
**Esbeide Ibarra** · ITAI 2373: Natural Language Processing

This repository is my portfolio for ITAI 2373. It holds my two major course projects:
the **NewsBot Intelligence System** midterm and the **NewsBot Intelligence System 2.0**
final project, which builds on the midterm. Both projects use Natural Language
Processing (NLP) to analyze BBC news articles and were built in Google Colab with Python.

## Repository Contents

```
ITAI2373-Student-Portfolio-Repository/
├── README.md                     ← you are here
├── ITAI2373-NewsBot-Midterm/
│   ├── README.md
│   └── Midterm_NewsBot_Intelligence_System_student.ipynb
└── ITAI2373-NewsBot-Final/
    ├── README.md
    ├── FP_Presentation_Esbeide_Ibarra_ITAI2373.pptx
    ├── FP_ExecutiveSummary_Esbeide_Ibarra_ITAI2373.pdf
    ├── FP_TechnicalDoc_Esbeide_Ibarra_ITAI2373.pdf
    ├── FP_ReflectiveJournal_Esbeide_Ibarra_ITAI2373.pdf
    └── docs/
        ├── individual_contributions.md
        └── deployment_instructions.md
```

## Projects

### 1. NewsBot Intelligence System (Midterm)
📁 [`ITAI2373-NewsBot-Midterm`](ITAI2373-NewsBot-Midterm)

An NLP pipeline that processes and analyzes news articles from the BBC News dataset.
- Text preprocessing and cleaning
- News category classification with machine learning
- Named entity recognition (people, organizations, locations)
- Sentiment and emotional tone analysis
- TF-IDF, part-of-speech tagging and syntax parsing

**Tools:** Python, Google Colab, pandas, scikit-learn, NLTK, spaCy, Matplotlib

### 2. NewsBot Intelligence System 2.0 (Final Project)
📁 [`ITAI2373-NewsBot-Final`](ITAI2373-NewsBot-Final)

An expanded news intelligence platform that builds on the midterm and adds
language understanding, multilingual support and a conversational interface.
- **Content analysis:** TF-IDF + Logistic Regression classification, VADER sentiment,
  spaCy named entities, and LDA/NMF topic modeling
- **Language understanding:** extractive, transformer and source-grounded summarization,
  plus semantic search with sentence-transformer embeddings and query expansion
- **Multilingual:** language detection and Spanish/French → English translation
- **Conversational interface:** search, filter by category or sentiment, summarize,
  and export results to JSON/CSV

**Results:** 96.18% classification accuracy on 288 held-out test articles, and all 22
automated notebook checks passed.

**Final project deliverables:**
| File | Description |
|------|-------------|
| `FP_Presentation_Esbeide_Ibarra_ITAI2373.pptx` | Final presentation with demo |
| `FP_ExecutiveSummary_Esbeide_Ibarra_ITAI2373.pdf` | Executive summary |
| `FP_TechnicalDoc_Esbeide_Ibarra_ITAI2373.pdf` | Technical documentation |
| `FP_ReflectiveJournal_Esbeide_Ibarra_ITAI2373.pdf` | Reflective journal |
| `docs/individual_contributions.md` | My individual contributions |
| `docs/deployment_instructions.md` | How to run the project |

## Dataset
Both projects use the [BBC News Classification dataset](https://www.kaggle.com/competitions/learn-ai-bbc)
from Kaggle (five categories: business, entertainment, politics, sport, tech).
The dataset is not included in this repository; see the deployment instructions
for how to download it with the Kaggle API.

## About
I completed both projects individually as part of ITAI 2373. Each project folder has
its own README with more details.
# Student-Portfolio-Repository
