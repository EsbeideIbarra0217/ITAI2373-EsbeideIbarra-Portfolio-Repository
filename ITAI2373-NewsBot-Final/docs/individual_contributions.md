# Individual Contributions – Esbeide Ibarra
ITAI 2373 – NewsBot Intelligence System 2.0 (Final Project)

I completed this project individually, so I was responsible for every part of
NewsBot 2.0, from collecting the data to presenting the final results.

## 1. Data Collection
- Set up the Kaggle API in Google Colab by uploading my `kaggle.json` key.
- Downloaded the BBC News dataset (`learn-ai-bbc`) and unzipped it in Colab.
- Loaded `BBC News Train.csv` into a pandas DataFrame.

## 2. Data Preparation
- Kept the `Text` and `Category` columns and removed rows with missing values.
- Sampled up to 2,000 articles to keep processing fast.
- Renamed the columns to `content` and `category` and saved the cleaned data
  as `newsbot_dataset.csv`.

## 3. NLP Pipeline and Analysis
- Built the text preprocessing steps (cleaning, tokenization, and normalization).
- Converted the text into numerical features for modeling.
- Built, trained, and evaluated the models and analysis features in the notebook,
  and interpreted the results.

## 4. Presentation and Demo
- Created the 17-slide final presentation and wrote the speaker notes.
- Recorded a screen demo of the notebook running in Google Colab.

## 5. Documentation
- Wrote the README, these contribution notes, and the deployment instructions.

## Reflection
Working alone meant I had to handle every stage of the project myself, which was
challenging, but it helped me understand how all the parts of an NLP system connect,
from raw data to final results.
