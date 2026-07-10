# Movie Review Sentiment Classifier

A beginner-friendly Natural Language Processing (NLP) project that classifies movie reviews as either **Positive** or **Negative**. This project demonstrates how to use state-of-the-art Transformer models (DistilBERT) and traditional machine learning techniques to understand text sentiment.

## 🚀 Project Overview
This project was designed for individuals with little to no coding experience to understand the end-to-end workflow of an AI project:
1.  **Data Preparation**: Formatting text data for machine learning.
2.  **Tokenization**: Converting words into numerical representations.
3.  **Model Training**: Fine-tuning a pre-trained DistilBERT model using the Hugging Face `transformers` library.
4.  **Inference**: Testing the model with custom movie reviews.

## 🛠️ Tech Stack
- **Language**: Python
- **Environment**: Google Colab / Jupyter Notebook
- **Libraries**:
  - `Hugging Face Transformers`: For the DistilBERT model.
  - `Datasets`: For efficient data handling.
  - `PyTorch`: Deep learning backend.
  - `Scikit-learn`: (Used for comparison with traditional ML methods like Naive Bayes).

## 📋 How to Use
1.  **Open in Google Colab**: Upload the `.ipynb` file to your Google Drive and open it with Colab.
2.  **Install Dependencies**: Run the first code cell to install `transformers`, `datasets`, and `accelerate`.
3.  **Run All Cells**: Execute the notebook cells sequentially (Shift + Enter).
4.  **Predict**: Navigate to the "Test It Yourself" section to input your own movie reviews and see the AI's prediction.

## 📊 Results
The model utilizes `distilbert-base-uncased-finetuned-sst-2-english`, providing high accuracy for sentiment analysis tasks right out of the box while being lightweight and fast.

## 📜 License
Distributed under the MIT License. See `LICENSE` for more information.
