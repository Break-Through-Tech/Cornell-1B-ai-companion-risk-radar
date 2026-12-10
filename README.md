# AI Companion Risk Radar | Cornell Brooks School of Public Policy

Break Through Tech AI Studio — Fall 2026

---

## 👥 Team Members

| Name | GitHub Handle | Contribution |
|---|---|---|
| David Adeleye | @floatz419 | Data cleaning, exploratory data analysis, and dataset documentation |
| Lynda Vasquez Peláez | @lyndaregina | Model evaluation, performance analysis, and results interpretation |
| Tammy Ho | [@tammiecodes] | Data labeling, data preprocessing |
| Subah Rahman | [subahr2] | Presentation creation, documentation |
| Coral Fragoso Herrera | @coralfragoso | Data exploration, visualization, and project coordination |
| John Jahn | [jjahn-source] | Code book creation, data interpretation |

---

## 🎯 Project Highlights

- Developed a natural language processing (NLP) pipeline to identify user-reported risk themes in mental health app reviews.
- Narrowed an original dataset of 200,972 reviews across 73 mental health apps to 18,801 reviews across 9 AI/chatbot-relevant applications.
- Created a risk-theme annotation codebook and manually labeled 500 reviews for supervised machine learning.
- Achieved a macro F1 score of 0.352 and an accuracy of 86% using tuned Logistic Regression, improving macro F1 by approximately 47.3% compared to untuned Logistic Regression.
- Identified limitations related to class imbalance, annotation consistency, and minority-class recognition that can inform future research and responsible AI development.

---

## 👩🏽‍💻 Setup and Installation

### Requirements

- Python 3
- Jupyter Notebook or Google Colab
- Git
- pandas
- NumPy
- scikit-learn
- matplotlib

### 1. Clone the Repository

```bash
git clone https://github.com/Break-Through-Tech/Cornell-1B-ai-companion-risk-radar.git
cd Cornell-1B-ai-companion-risk-radar
```

### 2. Set Up the Environment

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment:

Windows:

```bash
venv\Scripts\activate
```

macOS/Linux:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib notebook
```

### 4. Access the Dataset

The original Mental Health App Reviews Dataset (MHARD) is publicly available through the Sensify Lab GitHub repository:

https://github.com/Sensify-Lab/MHARD

Download `MHARD_dataset.csv` if needed and place it in the `data/` directory.

The project's processed and labeled datasets should be accessed through the repository's `data/` directory.

### 5. Run the Notebooks

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Navigate to the `notebooks/` directory and execute the notebooks in the following workflow order:

1. Data exploration and preprocessing
2. Data annotation and label preparation
3. Feature extraction and model training
4. Model evaluation and hyperparameter tuning

Alternatively, open the notebooks using Google Colab and run the cells in order. Ensure that the dataset paths match the location of the downloaded files.

### Repository Structure

```text
Cornell-1B-ai-companion-risk-radar/
├── data/
├── notebooks/
├── CODEBOOK.md
├── Challenge-Project-Overview.md
├── Getting-Started-for-Fellows.md
├── requirements.txt
├── README.md
├── .gitattributes
└── .gitignore
```

---

## 🏗️ Project Overview

AI Companion Risk Radar was developed as part of the Fall 2026 Break Through Tech AI Studio program in collaboration with Cornell University's Jeb E. Brooks School of Public Policy.

Our project uses natural language processing and supervised machine learning to identify potential risk themes in mental health app reviews. As AI companions become increasingly accessible for emotional support, understanding how users interact with these applications is important for promoting user safety and responsible AI development.

Traditional star ratings may not fully capture the experiences and concerns expressed by users. By analyzing the content of public app reviews, our project explores whether machine learning can identify recurring risk themes that may otherwise go unnoticed.

### Project Objectives

- Identify recurring risk themes in mental health app reviews.
- Develop a machine learning model capable of classifying user-reported risk themes.
- Provide meaningful and interpretable insights to support user safety and responsible AI development.

### Business and Societal Impact

Our project has potential applications for mental health app developers, trust and safety teams, researchers, and policymakers.

Automated review classification could help organizations:

- Identify potential safety concerns and areas for improvement through user feedback.
- Reduce the time and effort required to manually review large volumes of reviews.
- Prioritize recurring concerns for further investigation.
- Make more informed decisions regarding responsible AI development and user safety.

The project focuses on identifying patterns in user-reported experiences. It is not intended to diagnose users, evaluate clinical effectiveness, or establish that an AI application caused a particular mental health outcome.

---

## 📊 Data Exploration

### Dataset Overview

Our primary dataset was the Mental Health App Reviews Dataset (MHARD), collected by Sensify Lab.

| Attribute | Description |
|---|---|
| Source | Google Play Store |
| Format | CSV |
| Original review count | 200,972 |
| Original application count | 73 |
| Date range | 2011–2023 |
| Filtered review count | 18,801 |
| Selected applications | 9 |
| Manually labeled reviews | 500 |
| Classification categories | 5 |

The dataset contains publicly available user reviews from mental health applications, along with associated metadata.

The primary fields retained for our analysis were:

- Review text
- Application name
- Star rating
- Review date
- Number of likes

### Data Cleaning and Preprocessing

Before training our models, we explored and prepared the dataset to ensure that the reviews were relevant to our project objectives.

- Identified 6,189 duplicate app and review-text combinations.
- Identified 21 empty reviews.
- Removed duplicate and empty reviews when constructing our project subset.
- Filtered the dataset to focus on applications that included conversational AI or chatbot functionality.
- Retained review text and relevant metadata for analysis.
- Prepared a manually labeled subset for supervised machine learning.

Applications without conversational AI or chatbot functionality, such as standalone meditation, mood-tracking, and therapist-matching applications, were excluded.

### Exploratory Data Analysis

Our initial exploration revealed that the original dataset was heavily skewed toward positive ratings. Approximately 60% of reviews received five stars, and the median review length was 23 words.

This highlighted the importance of examining review content rather than relying exclusively on numerical ratings.

#### Figure 1: Original Review Rating Distribution

![Review Rating Distribution](images/rating_distribution.png)

The distribution shows that five-star reviews make up the majority of the original dataset. While ratings provide a general indication of user satisfaction, they do not necessarily communicate specific behavioral or safety-related concerns.

#### Figure 2: Reviews Across Selected Applications

![Reviews per Selected App](images/reviews_per_app.png)

After filtering the original dataset, 18,801 reviews across 9 AI/chatbot-relevant applications remained. Review counts varied between applications, meaning that some applications were more heavily represented than others.

### Risk-Theme Annotation

Since the original dataset did not contain labels for our target risk themes, we developed an annotation codebook to establish consistent classification criteria.

| Category | Label | Description |
|---|---|---|
| Dependence | `depend` | Reliance on the application, difficulty reducing use, or a perceived need to continue using it. |
| Attachment | `attach` | An emotional bond, affection, or perceived relationship with the application. |
| Isolation / Displacement | `isolate` | Replacement of or preference over human interaction and support. |
| Crisis-Response Frustration | `crisis` | Dissatisfaction with how the application handles crisis, safety, or referral situations. |
| Other / None | `none` | No clear indication of one of the four target risk themes. |

Additional annotation guidelines can be found in [CODEBOOK.md](CODEBOOK.md).

### Manual Labeling and Inter-Rater Agreement

To improve consistency in the annotation process, we conducted a pilot labeling exercise and evaluated agreement between two independent labelers.

- Initially labeled 100 reviews and discussed ambiguous examples to refine the codebook.
- Independently double-coded 100 reviews.
- Achieved a raw agreement of 65%.
- Obtained a Cohen's kappa score of 0.32, indicating fair agreement beyond chance.
- Resolved disagreements by retaining the primary labeler's assigned label.
- Produced a final dataset of 500 manually labeled reviews.

The agreement results highlighted the subjective nature of interpreting user-reported experiences, particularly when reviews contained overlapping or ambiguous risk themes.

### Class Distribution

Of the 500 manually labeled reviews:

| Classification | Review Count | Percentage |
|---|---:|---:|
| Other / None | 440 | 88% |
| Four target risk themes combined | 60 | 12% |
| Total | 500 | 100% |

![Label Distribution](images/label_distribution.png)

The significant class imbalance became one of the primary challenges during model development. With relatively few examples of the four target risk categories, the models had limited opportunities to learn patterns associated with those themes.

---

## 🧠 Model Development

### Technical Approach

We approached the project as a supervised, single-label, multiclass text classification problem.

Each review was assigned one of five classification labels based on the risk-theme codebook.

Our machine learning pipeline consisted of:

1. Preparing manually labeled review text.
2. Transforming text into numerical features using TF-IDF.
3. Training and comparing classification models.
4. Evaluating model performance using accuracy, macro F1, and confusion matrices.
5. Performing hyperparameter tuning and error analysis.

### Feature Extraction

We used Term Frequency-Inverse Document Frequency (TF-IDF) to transform review text into numerical representations that could be processed by machine learning models.

TF-IDF assigns weights to words based on their frequency within individual reviews and their frequency across the overall dataset.

We experimented with:

- Unigrams: individual words.
- Bigrams: sequences of two consecutive words.

Including bigrams allowed us to explore whether short phrases provided useful information beyond individual words.

TF-IDF was selected because it provides an efficient and interpretable representation of text, making it suitable for traditional machine learning models and a relatively small labeled dataset.

### Models Tested

#### Majority Baseline

The majority baseline predicts every review as belonging to the most common category, `none`.

This model was used as a reference point to determine whether our trained models provided meaningful improvements beyond predicting the majority class.

#### Logistic Regression

Logistic Regression learns associations between numerical text features and classification categories.

We selected Logistic Regression because it is computationally efficient, interpretable, and commonly used for text classification. Its coefficients also allow us to explore which words are associated with particular risk themes.

#### Linear Support Vector Machine (SVM)

Linear SVM identifies decision boundaries that separate reviews into different classification categories.

It was selected as a comparison model because linear SVMs are well suited to high-dimensional, sparse text features such as those produced by TF-IDF.

#### Tuned Logistic Regression

We used GridSearchCV with three-fold cross-validation to explore different Logistic Regression settings and improve classification performance.

The primary objective of tuning was to improve macro F1 rather than simply maximize overall accuracy.

### Training and Evaluation

| Training Configuration | Value |
|---|---|
| Total labeled reviews | 500 |
| Training split | 80% (400 reviews) |
| Testing split | 20% (100 reviews) |
| Number of classes | 5 |
| Feature extraction | TF-IDF |
| Features tested | Unigrams and bigrams |
| Hyperparameter tuning | GridSearchCV |
| Cross-validation | 3-fold |
| Primary evaluation metric | Macro F1 |

### Evaluation Metrics

We used the following metrics to evaluate model performance:

- **Accuracy:** The proportion of reviews that were correctly classified.
- **Precision:** The proportion of predicted instances of a category that were correct.
- **Recall:** The proportion of actual instances of a category that were successfully identified.
- **Macro F1:** The average F1 score across all five categories, giving each category equal importance.
- **Confusion Matrix:** A visualization of correct predictions and misclassifications across categories.

Macro F1 was selected as our primary evaluation metric because of the significant class imbalance within the labeled dataset.

A model could achieve high accuracy by predicting most reviews as `none` while failing to identify the risk themes that are central to our project.

---

## 💻 Code Highlights

The project uses Python and scikit-learn to implement the data preparation, modeling, and evaluation pipeline.

| File or Directory | Description |
|---|---|
| `data/` | Contains datasets used throughout data preparation and model development. |
| `notebooks/` | Contains Jupyter notebooks for exploratory data analysis, preprocessing, modeling, and evaluation. |
| `CODEBOOK.md` | Defines the risk-theme categories and annotation guidelines used during manual labeling. |
| `Challenge-Project-Overview.md` | Documents the original challenge, project objectives, milestones, and success criteria. |
| `requirements.txt` | Intended to document the Python dependencies required to run the project. |
| `README.md` | Provides project documentation, setup instructions, methodology, and findings. |

### Key Libraries and Functions

| Library or Function | Purpose |
|---|---|
| `pandas` | Loading, filtering, cleaning, and analyzing review data. |
| `NumPy` | Numerical operations and data manipulation. |
| `TfidfVectorizer` | Transforming review text into numerical TF-IDF features. |
| `train_test_split` | Separating labeled reviews into training and testing datasets. |
| `LogisticRegression` | Training an interpretable text classification model. |
| `LinearSVC` | Training a linear support vector classifier. |
| `GridSearchCV` | Exploring hyperparameter configurations through cross-validation. |
| `classification_report` | Evaluating precision, recall, and F1 scores. |
| `confusion_matrix` | Analyzing correct predictions and misclassifications. |
| `matplotlib` | Visualizing data distributions and model performance. |

---

## 📈 Results & Key Findings

### Model Performance Comparison

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Majority Baseline | 0.880 | 0.187 |
| Logistic Regression | 0.830 | 0.239 |
| Linear SVM | 0.850 | 0.228 |
| **Tuned Logistic Regression** | **0.860** | **0.352** |

Tuned Logistic Regression achieved the highest macro F1 score among the models tested.

Although the majority baseline achieved the highest accuracy, it failed to identify any of the four target risk categories because it classified every review as `none`.

This demonstrated why macro F1 was a more meaningful measure of performance for our classification problem.

### Macro F1 Comparison

![Model Performance Comparison](images/model_comparison.png)

Hyperparameter tuning improved Logistic Regression's macro F1 score from 0.239 to 0.352, representing an improvement of approximately 47.3%.

Compared to the majority baseline, tuned Logistic Regression improved macro F1 by approximately 88.2%.

### Confusion Matrix

![Tuned Logistic Regression Confusion Matrix](images/confusion_matrix.png)

The following confusion matrix summarizes the performance of our tuned Logistic Regression model on the 100-review test set.

Rows represent actual labels, and columns represent predicted labels.

| Actual / Predicted | Attach | Crisis | Depend | Isolate | None |
|---|---:|---:|---:|---:|---:|
| Attach | 2 | 0 | 0 | 0 | 3 |
| Crisis | 0 | 0 | 0 | 0 | 2 |
| Depend | 0 | 0 | 1 | 0 | 1 |
| Isolate | 1 | 0 | 0 | 0 | 2 |
| None | 4 | 0 | 1 | 0 | 83 |

### Key Findings

- Tuned Logistic Regression achieved the highest macro F1 score of 0.352.
- Dependence recognition improved from an F1 score of 0.00 to 0.50 after tuning.
- Attachment recognition improved slightly, while isolation and crisis-response frustration remained difficult to identify.
- The tuned model correctly classified 83 of the 88 test reviews labeled `none`.
- Only 3 of the 12 test reviews belonging to the four target risk themes were correctly classified into their specific categories.
- The model did not correctly identify any isolation or crisis-response frustration reviews in the test set.

### Feature Analysis

Feature analysis allowed us to explore words that the model associated with different risk themes.

For example:

| Risk Theme | Example Associated Words |
|---|---|
| Attachment | love, grateful |
| Isolation / Displacement | real, friend |

These associations suggest that the model learned some meaningful linguistic patterns. However, individual words do not necessarily indicate the presence of a risk theme without additional context.

### Overall Takeaway

Mental health app reviews contain patterns that machine learning can learn to recognize. However, our current model is not reliable enough to independently identify all potential behavioral risks.

The results demonstrate the potential of automated risk-theme classification while highlighting the need for larger labeled datasets, more consistent annotations, and improved contextual understanding.

---

## 💬 Discussion & Reflection

### What Worked

TF-IDF provided an efficient way to transform unstructured review text into features suitable for traditional machine learning models.

Logistic Regression provided an interpretable starting point that allowed us to evaluate model performance and examine relationships between words and risk categories.

Hyperparameter tuning improved macro F1, demonstrating that optimization based on an appropriate evaluation metric can produce better results for imbalanced classification problems.

### What Did Not Work

The models struggled to identify underrepresented categories, particularly isolation and crisis-response frustration.

Although overall accuracy was relatively high, much of this performance resulted from correctly identifying reviews belonging to the majority class.

Our inter-rater agreement results also showed that some reviews were difficult to classify consistently, even with an established annotation codebook.

### Limitations

- **Limited labeled data:** Only 500 of the 18,801 filtered reviews were manually labeled.
- **Class imbalance:** Only 60 labeled reviews represented the four target risk themes combined.
- **Annotation subjectivity:** Cohen's kappa of 0.32 indicates that labeling consistency could be improved.
- **Single-label classification:** Reviews may contain multiple overlapping risk themes, but our current approach assigns only one label per review.
- **Limited contextual understanding:** TF-IDF cannot fully capture nuanced language, sarcasm, or complex emotional experiences.
- **Dataset representativeness:** Public Google Play reviews may not represent the experiences of all mental health app users.
- **Historical data:** The original dataset covers reviews from 2011 to 2023 and may not reflect newer developments in generative AI companions.

### Responsible AI Considerations

Given the sensitive nature of mental health, false negatives and false positives both have important implications.

Missing a genuine risk-related review could prevent a potential concern from receiving further attention. Incorrectly labeling a review could also lead to unnecessary or misleading conclusions.

The current model should be treated as an exploratory research tool rather than an independent safety monitoring or clinical assessment system.

Our evaluation focused on performance across risk categories. It does not establish demographic fairness or clinical validity.

### What We Learned

Throughout this project, we gained practical experience in:

- Designing annotation guidelines and measuring inter-rater agreement.
- Preparing unstructured text for supervised machine learning.
- Implementing NLP techniques using scikit-learn.
- Selecting evaluation metrics appropriate for imbalanced datasets.
- Performing model comparison, hyperparameter tuning, and error analysis.
- Communicating technical findings and limitations to non-technical stakeholders.

One of our most important takeaways was that high accuracy does not necessarily indicate that a model is effective at solving its intended problem.

---

## 🚀 Next Steps

With additional time and resources, we would explore the following improvements:

### Expand the Labeled Dataset

Manually label more reviews, particularly those belonging to underrepresented risk categories such as crisis-response frustration and isolation.

A larger and more diverse training dataset could improve the model's ability to recognize less common patterns.

### Improve Annotation Consistency

Refine the annotation codebook, introduce additional examples for ambiguous cases, and incorporate consensus-based disagreement resolution.

This could improve inter-rater agreement and the overall quality of the training labels.

### Implement Multi-Label Classification

Allow reviews to be assigned multiple risk themes rather than a single category.

This would better reflect the complexity of user experiences, since dependence, attachment, and isolation may occur within the same review.

### Explore Context-Aware NLP Models

Evaluate more advanced language models, such as fine-tuned BERT, against our existing TF-IDF and Logistic Regression baseline.

Context-aware models may be better suited to interpreting nuanced language and relationships between words.

### Explore Temporal Risk Trends

Develop or expand a dashboard to visualize risk themes across applications and over time.

Future research could also compare AI/chatbot-relevant applications with non-AI mental health applications to better understand differences in user-reported experiences.

---

## 📝 License

The project license is pending confirmation and approval from our Challenge Advisor.

The original MHARD dataset remains subject to the terms established by its respective creators.

---

## 📄 References

### Datasets

- Sensify Lab. [Mental Health App Reviews Dataset (MHARD)](https://github.com/Sensify-Lab/MHARD).

### Background Research

- Wang et al. (2025). [Leveraging Large Language Models for Review Classification and Rating Estimation of Mental Health Applications](https://doi.org/10.1609/icwsm.v19i1.35916).

- Cooper et al. (2026). [Framing Responsible Design of AI Mental Well-Being Support: AI as Primary Care, Nutritional Supplement, or Yoga Instructor?](https://doi.org/10.1145/3772318.3791556).

### Technical Resources

- Scikit-learn. [Working With Text Data](https://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html).
- Scikit-learn. [TF-IDF Vectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html).
- Scikit-learn. [Logistic Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html).
- Scikit-learn. [Model Evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html).

---

## 🙏 Acknowledgements

We would like to thank Cornell University's Jeb E. Brooks School of Public Policy for the opportunity to work on this project.

We are especially grateful to our Challenge Advisor, Ibrahim Yasser Fekry Emara, and our AI Studio Coach, Shaun Figueiro, for their guidance, feedback, and support throughout the development process.

We would also like to thank Break Through Tech for providing the opportunity to apply our machine learning knowledge to a real-world challenge and further develop our technical, collaborative, and professional skills.

---

*Developed as part of Break Through Tech AI Studio — Fall 2026.*
