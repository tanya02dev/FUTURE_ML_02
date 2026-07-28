# FUTURE_ML_02 - Support Ticket Classification and Prioritization System

## Project Overview

This project uses Natural Language Processing (NLP) and Machine Learning to automatically classify customer support tickets into different categories and assign priority levels.

The system helps support teams organize large numbers of incoming tickets, reduce manual sorting efforts, and improve response efficiency by identifying the type and urgency of each ticket.

## Objective

The objective of this project is to build a machine learning system that can:

- Classify support tickets into appropriate categories based on their text descriptions.
- Automatically assign priority levels to help support teams identify urgent issues.
- Demonstrate how NLP techniques can be applied to real-world customer support automation.

## Dataset

The project uses a real-world support ticket dataset containing ticket descriptions and their corresponding categories.

Dataset features:
- Document: Text description of the support ticket.
- Topic_group: Category assigned to each ticket.

The dataset is used to train a machine learning model that learns patterns from ticket descriptions and predicts categories for new unseen tickets.

## Technologies Used

The following tools and libraries were used to build this project:

- Python
- Pandas for data loading and manipulation
- NumPy for numerical operations
- NLTK for text preprocessing and stopword removal
- Scikit-learn for TF-IDF feature extraction, model training, and evaluation
- Matplotlib and Seaborn for data visualization

## Project Workflow

The project follows the following machine learning workflow:

1. Data Loading and Exploration
   - The support ticket dataset was loaded and analyzed to understand its structure and category distribution.

2. Text Preprocessing
   - Ticket descriptions were cleaned by converting text to lowercase, removing punctuation, and removing common stopwords.

3. Feature Extraction
   - TF-IDF (Term Frequency-Inverse Document Frequency) was used to convert text data into numerical features that can be processed by machine learning algorithms.

4. Model Training
   - A Logistic Regression classifier was trained using the extracted text features to classify tickets into different categories.

5. Model Evaluation
   - The model was evaluated using accuracy, precision, recall, F1-score, and a confusion matrix.

6. Priority Assignment
   - Priority levels were assigned based on predicted ticket categories using a rule-based approach.

## Model Performance

The Logistic Regression classification model achieved the following performance:

- Accuracy: Approximately 85%

Evaluation metrics used:
- Precision
- Recall
- F1-score
- Confusion Matrix

The results show that the model can effectively classify support tickets into different categories from their text descriptions.

## Priority Assignment Approach

Since the dataset did not contain manually labelled priority levels, a rule-based priority assignment approach was implemented.

The priority level is assigned based on the category predicted by the machine learning model:

- High Priority: Access, Administrative rights, and Hardware issues
- Medium Priority: Storage, Internal Project, and Purchase issues
- Low Priority: Miscellaneous issues

This additional layer helps transform ticket classification into a practical support management system by helping teams identify which issues may require faster attention.

## Insights and Business Impact

The project demonstrates how machine learning can improve customer support operations by automatically organizing and prioritizing incoming tickets.

Key insights:

- The model achieved approximately 85% accuracy, showing that text-based classification can effectively identify ticket categories.
- Categories with clearer language patterns achieved stronger classification performance.
- Some categories may be more difficult to distinguish because support issues can share similar terms and descriptions.
- Automated categorization reduces the need for manual ticket sorting.

Business benefits:

- Faster ticket organization and routing.
- Improved support team efficiency.
- Better identification of urgent issues.
- A scalable approach for handling large volumes of support requests.

## How to Run the Project

1. Clone or download this repository.

2. Install the required Python dependencies:

```bash
pip install -r requirements.txt

```

3. Open the Jupyter Notebook located in the `notebook` folder.

4. Ensure the dataset file is available in the `dataset` folder.

5. Run the notebook cells in order to:
   - Load and explore the support ticket dataset.
   - Preprocess and clean the text data.
   - Convert text into numerical features using TF-IDF.
   - Train the Logistic Regression classification model.
   - Evaluate the model performance.
   - Generate ticket priority assignments.
   
## Conclusion

This project demonstrates how Natural Language Processing and Machine Learning can be used to automate support ticket classification and prioritization. By applying text preprocessing, TF-IDF feature extraction, and Logistic Regression, the system can efficiently categorize tickets and assist in identifying priority levels. This approach helps improve support workflow efficiency and provides a scalable solution for handling large volumes of customer requests.

## Author

### **Tanya Balu**<br>
BE Computer Science <br>

This project was completed as part of the Machine Learning Internship at Future Interns. The task involved building a Machine Learning-based Support Ticket Classification and Prioritization System using Natural Language Processing techniques to categorize support tickets and assign priority levels automatically.

 

