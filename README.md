# Nepali Legal Document Summarization

## About the Project

This project aims to develop a system that automatically generates summaries of Nepali legal documents using transformer-based models.

The main goal is to make lengthy legal judgments easier to read and understand while keeping their important information.

## Dataset

The project uses the [NKP Legal Cases Dataset](https://www.kaggle.com/datasets/arpansapkota/nkp-legal-cases) from Kaggle.

The dataset contains Nepali legal documents and their corresponding summaries.

## Work Completed

### 1. Dataset Collection and Cleaning
- Collected and explored the original and paraphrased legal case datasets.
- Checked missing values, empty records, and duplicate cases.
- Compared documents and summaries using case IDs.
- Removed invalid and duplicate records.
- Prepared a cleaned dataset containing **9,034 legal cases**.

### 2. Dataset Preparation
- Split the dataset into training, validation, and testing sets.
- Used an **80:10:10 ratio** with a fixed random seed of 42.
- Saved the three datasets separately in CSV format.

### 3. Data Analysis
- Analyzed the length of legal documents and their summaries.
- Used the mT5 tokenizer to measure document lengths in tokens.
- Studied how much of each legal document was included in its summary.
- Examined the structure of long legal judgments.

### 4. Headnote Removal
- Found that the original summaries were already included near the beginning of the legal documents.
- Removed these sections from the model input to prevent the model from simply copying existing summaries.
- Developed rules to identify the beginning of the actual judgment.
- Successfully processed most documents, with only 9 documents remaining unparsed.

### 5. Long Document Handling
- Studied different ways to select useful information from long legal documents.
- Found that important information often appears in the court's reasoning and final decision.
- Selected the case type and last 1,024 tokens as the input for the initial model experiment.
- Set the maximum summary length to 512 tokens.

### 6. Initial Model Training
- Selected **mT5-small** for the first summarization experiment.
- Trained the model for 4 epochs using a Kaggle Tesla T4 GPU.
- Monitored training and validation loss after each epoch.
- Generated summaries for 200 validation documents.

### 7. Initial Evaluation

The initial model was evaluated using ROUGE scores.

| Metric | Score |
|---|---:|
| ROUGE-1 | 0.342 |
| ROUGE-2 | 0.250 |
| ROUGE-L | 0.315 |

The model was able to generate Nepali legal summaries and identify important court decisions. However, the generated summaries were shorter than the original summaries.

*Note: These are initial validation results, not final test results.*

## Technologies Used

- **Programming Language:** Python
- **Environment:** Kaggle Notebooks
- **Data Processing:** Pandas, NumPy
- **Visualization:** Matplotlib
- **Machine Learning:** Hugging Face Transformers
- **Model:** Multilingual T5 (mT5)

## Upcoming Work

- Experiment with a stronger pretrained summarization model.
- Improve the handling of long legal documents.
- Improve the length and quality of generated summaries.
- Evaluate the models using ROUGE, BLEU, and BERTScore.
- Test the final model on the untouched test dataset.
- Develop a system for generating Nepali legal summaries.

## Project Status

**Work in Progress** 🚧
