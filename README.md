# Emotion Detection NLP Project

This repository contains a Natural Language Processing (NLP) project focused on classifying text into various emotion categories.

## Project Overview

The main objective of this project is to explore and build a machine learning pipeline capable of detecting specific emotions from text data. The project uses a dataset with textual inputs mapped to corresponding emotional states (e.g., sadness, anger, love).

## Files in the Repository

- `NLP 1- Emotion Detection Project.ipynb`: The main Jupyter Notebook where the entire workflow is documented—ranging from data exploration and feature engineering to model building.
- `train.txt`: The dataset containing 16,000 records of text and their assigned emotion labels.

## Text Preprocessing

The notebook demonstrates standard text preprocessing techniques essential for NLP tasks, including:
- **Lowercasing:** Standardizing text to lowercase
- **Punctuation Removal:** Stripping out special characters
- **Number Removal:** Removing numeric digits
- **Emoji Removal:** Filtering out non-ASCII characters
- **Stop Words Removal:** Using the `nltk` library to discard common stop words

## Requirements

To run the notebook locally, you will need the following Python libraries:
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `nltk`

*Note: The notebook also downloads required NLTK corpora (`punkt`, `stopwords`) during execution.*

## How to Use

1. Clone this repository to your local machine:
   ```bash
   git clone https://github.com/k-miftu-h/Emotion-Detection-NLP-Project-1.git
   ```
2. Ensure you have the required libraries installed in your Python environment.
3. Open `NLP 1- Emotion Detection Project.ipynb` using Jupyter Notebook, JupyterLab, or VS Code.
4. Run the cells sequentially to step through the data preprocessing and analysis.
