# Implementation and Fine-Tuning of a BERT Model for Sentiment Analysis

## Aim
To implement and fine-tune a pre-trained BERT model for sentiment analysis of product reviews using Natural Language Processing.

## Overview
Sentiment Analysis is an NLP technique used to identify the emotional tone of text as positive or negative.

This experiment uses a pre-trained BERT (Bidirectional Encoder Representations from Transformers) model and fine-tunes it on Flipkart product reviews to classify customer sentiments.

## Technologies Used
- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Google Colab

## Libraries Used
| Library | Purpose |
|---|---|
| Transformers | Loading and fine-tuning BERT |
| Datasets | Loading and processing datasets |
| PyTorch | Deep learning operations |
| Scikit-learn | Model evaluation |
| Pandas | Dataset handling |
| NumPy | Numerical operations |
| Matplotlib | Visualization |
| Seaborn | Confusion matrix visualization |
| RE | Text preprocessing |

## Model Architecture

1. **BERT Tokenizer:** Converts text into tokens and generates input IDs and attention masks.
2. **BERT Model:** Extracts contextual information from text using bidirectional attention.
3. **Classification Layer:** Classifies reviews into positive or negative sentiment.
4. **Fine-Tuning:** Updates the pre-trained BERT model weights using the product review dataset.
5. **Prediction:** Generates sentiment predictions for test reviews.

## Implementation Workflow

1. Install and import required libraries.
2. Load the Flipkart Reviews dataset.
3. Explore training and testing datasets.
4. Clean and preprocess review text.
5. Remove neutral reviews.
6. Convert positive and negative sentiments into numerical labels.
7. Load the pre-trained BERT tokenizer.
8. Tokenize and pad input sequences.
9. Load the BERT sequence classification model.
10. Fine-tune BERT using the training dataset.
11. Generate sentiment predictions.
12. Evaluate the model using classification metrics.
13. Visualize results using a confusion matrix.

## Dataset
- Dataset: Flipkart Reviews Dataset
- Source: Hugging Face Datasets
- Training samples after preprocessing: 28,622
- Testing samples after preprocessing: 9,653
- Sentiment classes: Positive and Negative
- Neutral reviews: Removed

## Training Configuration

| Parameter | Value |
|---|---|
| Pre-trained Model | bert-base-uncased |
| Model Type | BERT Sequence Classification |
| Number of Classes | 2 |
| Maximum Sequence Length | 128 |
| Learning Rate | 2e-5 |
| Epochs | 2 |
| Training Batch Size | 8 |
| Testing Batch Size | 16 |
| Weight Decay | 0.01 |
| Random Seed | 42 |

## Evaluation Metrics

- **Accuracy:** Measures overall prediction correctness.
- **Precision:** Measures correctly predicted positive samples.
- **Recall:** Measures correctly identified actual positive samples.
- **F1-Score:** Harmonic mean of precision and recall.
- **MCC:** Measures the overall quality of binary classification.
- **Z-Score:** Compares accuracy against a 50% chance baseline.

## Results

The fine-tuned BERT model successfully classified Flipkart product reviews into positive and negative sentiments.

| Metric | Score |
|---|---:|
| Accuracy | 98.75% |
| Precision | 99.23% |
| Recall | 99.31% |
| F1-Score | 99.27% |
| MCC | 0.9477 |
| Z-Score | 95.7866 |

## Visualization
A confusion matrix is generated using Seaborn to visualize the actual and predicted sentiment classifications.

## Conclusion
The pre-trained BERT model was successfully fine-tuned for sentiment analysis using Flipkart product reviews. The model achieved 98.75% accuracy and demonstrated effective classification of positive and negative customer sentiments.
