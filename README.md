# AI Companion Risk Radar

### Cornell University — Jeb E. Brooks School of Public Policy
**Break Through Tech AI Studio | Fall 2026**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Text%20Classification-008080)

Our project uses natural language processing and machine learning to identify potential risk themes in mental health app reviews, providing insights that support safer and more responsible AI development.

---

## Table of Contents

- [Team Members](#-team-members)
- [Project Highlights](#-project-highlights)
- [Setup and Installation](#-setup-and-installation)
- [Project Overview](#-project-overview)
- [Data Exploration](#-data-exploration)
- [Model Development](#-model-development)
- [Code Highlights](#-code-highlights)
- [Results and Key Findings](#-results-and-key-findings)
- [Discussion and Reflection](#-discussion-and-reflection)
- [Next Steps](#-next-steps)
- [License](#-license)
- [References](#-references)
- [Acknowledgements](#-acknowledgements)

---

## 👥 Team Members

| Name | GitHub Handle | Contribution |
|---|---|---|
| David Adeleye | [@floatz419](https://github.com/floatz419) | Data cleaning, exploratory data analysis, and dataset documentation |
| Lynda Vasquez Peláez | [@lyndaregina](https://github.com/lyndaregina) | Model evaluation, performance analysis, and results interpretation |
| Tammy Ho | [@tammiecodes](https://github.com/tammiecodes) | Data labeling and data preprocessing |
| Subah Rahman | [@subahr2](https://github.com/subahr2) | Presentation creation and documentation |
| Coral Fragoso Herrera | [@coralfragoso](https://github.com/coralfragoso) | Data exploration, visualization, and project coordination |
| John Jahn | [@jjahn-source](https://github.com/jjahn-source) | Codebook creation and data interpretation |

**Challenge Advisor:** Ibrahim Yasser Fekry Emara — Cornell University

**AI Studio Coach:** Shaun Figueiro — Indiana University

---

## 🎯 Project Highlights

- Developed an NLP and supervised machine learning pipeline to identify user-reported risk themes in mental health app reviews.
- Filtered 200,972 reviews across 73 mental health apps to 18,801 reviews across 9 AI/chatbot-relevant applications.
- Developed a risk-theme annotation codebook and manually labeled 500 reviews across five classification categories.
- Achieved a macro F1 score of 0.352 and an accuracy of 86% using tuned Logistic Regression, improving macro F1 by approximately 47.3% compared to untuned Logistic Regression.
- Identified challenges related to class imbalance, annotation consistency, and contextual understanding that can inform future research and responsible AI development.

### Project at a Glance

| Original Reviews | Filtered Reviews | Selected Apps | Labeled Reviews | Best Macro F1 |
|:---:|:---:|:---:|:---:|:---:|
| 200,972 | 18,801 | 9 | 500 | 0.352 |

---

## 👩🏽‍💻 Setup and Installation

### Requirements

- Python 3
- Git
- Git Large File Storage (Git LFS)
- Jupyter Notebook or Google Colab

### 1. Clone the Repository

This repository uses Git Large File Storage (Git LFS) to store CSV datasets. Install [Git LFS](https://git-lfs.com/) before cloning the repository to ensure the datasets are downloaded correctly.

```bash
git lfs install
git clone https://github.com/Break-Through-Tech/Cornell-1B-ai-companion-risk-radar.git
cd Cornell-1B-ai-companion-risk-radar
git lfs pull
```

### 2. Set Up the Environment

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

Install the Python libraries required to run the project:

```bash
pip install pandas numpy scikit-learn matplotlib scipy joblib iterative-stratification notebook
```

The main libraries used throughout the project include:

| Library | Purpose |
|---|---|
| pandas | Data cleaning, filtering, and analysis |
| NumPy | Numerical operations |
| scikit-learn | Feature extraction, model training, and evaluation |
| matplotlib | Data and model performance visualizations |
| SciPy | Scientific computing |
| joblib | Model serialization and parallel processing support |
| iterative-stratification | Stratified splitting for additional modeling experiments |

### 4. Access the Datasets

The original Mental Health App Reviews Dataset (MHARD) is located at:

```text
data/original_data/MHARD_dataset.csv
```

The final manually labeled dataset used for model development is located at:

```text
data/labeled_500_data.csv
```

Additional datasets, annotation samples, and labeling documentation can be found in the `data/` directory.

The original dataset is also available through the [Sensify Lab MHARD repository](https://github.com/Sensify-Lab/MHARD).

For additional dataset information, refer to [Dataset.md](data/Dataset.md).

### 5. Run the Notebooks

From the root directory of the repository, launch Jupyter Notebook:

```bash
jupyter notebook
```

Navigate to the `notebooks/` directory and open the notebooks according to the following workflow:

| Notebook | Purpose |
|---|---|
| `data_exploration.ipynb` | Explore and preprocess the original dataset |
| `sampling.ipynb` | Generate review samples for manual annotation |
| `preliminary_modeling.ipynb` | Train, evaluate, compare, and tune classification models |
| `baseline_tfidf_logreg_updated.ipynb` | Explore an additional TF-IDF and Logistic Regression modeling approach |

To reproduce the model comparison presented in our final presentation, run `preliminary_modeling.ipynb` using the final labeled dataset.

Some notebooks contain file paths specific to their original development environments. Update these paths as needed before running the notebooks.

For example, when running the notebooks from the `notebooks/` directory, the labeled dataset can be loaded using:

```python
df = pd.read_csv('../data/labeled_500_data.csv')
```

The original MHARD dataset can be loaded using:

```python
df = pd.read_csv('../data/original_data/MHARD_dataset.csv')
```

Alternatively, the notebooks can be opened using Google Colab. Upload the required datasets or mount Google Drive and adjust the dataset paths accordingly.

### Repository Structure

```text
Cornell-1B-ai-companion-risk-radar/
│
├── data/
│   ├── additional_data/
│   ├── cohens_kappa_data/
│   ├── data_unused/
│   ├── original_data/
│   │   ├── MHARD_dataset.csv
│   │   └── MHARD_dataset_sample.csv
│   ├── labeled_500_data.csv
│   ├── Data_Cleaning_Rules_Cornell_1B.pdf
│   ├── Dataset.md
│   ├── inbalance.png
│   ├── macro.png
│   ├── matrix.png
│   ├── ratings.png
│   └── reviews.png
│
├── notebooks/
│   ├── data_exploration.ipynb
│   ├── sampling.ipynb
│   ├── preliminary_modeling.ipynb
│   ├── baseline_tfidf_logreg_updated.ipynb
│   └── label_distribution.png
│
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

Our project uses natural language processing and supervised machine learning to identify potential risk themes in mental health app reviews.

As AI companions become increasingly accessible for emotional support, understanding how users interact with these applications is important for promoting user safety and responsible AI development.

Traditional star ratings may not fully capture the experiences and concerns expressed by users. By analyzing the content of public app reviews, our project explores whether machine learning can identify recurring risk themes that may otherwise go unnoticed.

### Project Objectives

- Identify recurring risk themes in mental health app reviews that may not be captured through traditional evaluation methods.
- Develop a machine learning model capable of classifying user-reported risk themes.
- Provide meaningful and interpretable insights to support user safety and responsible AI development.

### Business Impact

Our project has potential applications for mental health app developers, product teams, trust and safety teams, researchers, and policymakers.

Automated risk-theme classification could help organizations:

- Identify potential safety concerns and areas for improvement through user feedback.
- Reduce the time and effort required to manually review large volumes of user reviews.
- Identify recurring concerns that may require further investigation.
- Make more informed decisions regarding product improvements, user safety, and responsible AI development.

The project focuses on identifying patterns in user-reported experiences. It is not intended to diagnose users, evaluate clinical effectiveness, or establish that an AI application caused a particular mental health outcome.

### Project Workflow

| Phase | Timeline | Activities |
|---|---|---|
| Data Exploration and Preparation | August–September | Explore, clean, and filter mental health app reviews |
| Risk-Theme Annotation | September | Develop the codebook and manually label reviews |
| Model Development | October | Extract text features and train classification models |
| Evaluation and Interpretation | November–December | Compare model performance, analyze errors, and communicate findings |

---

## 📊 Data Exploration

### Dataset Overview

Our primary dataset was the Mental Health App Reviews Dataset (MHARD), collected by Sensify Lab. The dataset contains publicly available Google Play Store reviews from mental health applications, along with associated metadata.

| Attribute | Description |
|---|---|
| Dataset | Mental Health App Reviews Dataset (MHARD) |
| Source | Google Play Store |
| Format | CSV |
| Original dataset size | Approximately 75.7 MB |
| Original review count | 200,972 |
| Original application count | 73 |
| Date range | 2011–2023 |
| Filtered review count | 18,801 |
| Selected applications | 9 |
| Manually labeled reviews | 500 |
| Classification categories | 5 |

The primary fields retained for our analysis were:

| Feature | Description |
|---|---|
| Review text | Written feedback provided by users |
| App name | Name of the mental health application |
| Rating | User rating from 1 to 5 stars |
| Date | Date the review was posted |
| Likes | Number of likes received by the review |

### Data Cleaning and Preprocessing

Before training our models, we explored and prepared the dataset to ensure the reviews were relevant to our project objectives.

Our preprocessing approach included:

- Inspecting the dataset for missing values and duplicate reviews.
- Identifying 6,189 duplicate app and review-text combinations.
- Identifying 21 empty reviews.
- Removing duplicate and empty reviews when constructing the project subset.
- Filtering the dataset to focus on applications with conversational AI or chatbot functionality.
- Retaining review text and relevant metadata for analysis.
- Preparing a subset of reviews for manual annotation and supervised machine learning.

Additional data cleaning guidelines are available in our [Data Cleaning Rules](data/Data_Cleaning_Rules_Cornell_1B.pdf).

### Defining the AI/Chatbot-Relevant Subset

The original MHARD dataset contains a variety of mental health applications, including meditation apps, mood trackers, therapy platforms, and conversational AI tools.

Since our project focuses on AI companions, we established inclusion and exclusion criteria to identify relevant applications.

**Inclusion Criteria:**

- Applications with conversational AI or chatbot companion functionality.
- Mental health applications that include relevant conversational features.

**Exclusion Criteria:**

- Meditation applications without chatbot functionality.
- Mood-tracking applications without chatbot functionality.
- Therapist-matching applications without chatbot functionality.

After filtering and cleaning the dataset, we retained 18,801 reviews across 9 AI/chatbot-relevant applications.

### Exploratory Data Analysis

Our initial exploratory data analysis focused on understanding the distribution of ratings, review lengths, applications, and potential data quality issues.

We found that:

- Approximately 60% of the original reviews received five-star ratings.
- The median review length was 23 words.
- The number of reviews varied considerably across applications.
- The original dataset did not contain predefined labels for our target risk themes.

These findings highlighted the importance of analyzing review content rather than relying exclusively on numerical ratings.

#### Figure 1: Original Review Rating Distribution

<p align="center">
  <img src="data/ratings.png" width="650" alt="Distribution of star ratings in the original MHARD dataset">
</p>

<p align="center">
  <em>Figure 1. Distribution of user ratings across the original mental health app reviews.</em>
</p>

Approximately 60% of reviews received five-star ratings, indicating that the original dataset was heavily skewed toward positive user feedback.

While star ratings provide a general indication of user satisfaction, they may not capture specific behavioral or safety-related concerns expressed within the reviews. A positive review does not necessarily mean that no potential risk themes are present.

#### Figure 2: Reviews Across Selected Applications

<p align="center">
  <img src="data/reviews.png" width="650" alt="Distribution of reviews across the nine selected AI chatbot applications">
</p>

<p align="center">
  <em>Figure 2. Review distribution across the nine AI/chatbot-relevant applications.</em>
</p>

After filtering the original dataset, 18,801 reviews remained across nine applications.

The distribution shows that some applications were more heavily represented than others. This uneven representation is important to consider because the model may learn patterns that are more common in applications with larger numbers of reviews.

### Risk-Theme Annotation

Since the original dataset did not contain labels for our target risk themes, we developed an annotation codebook to establish consistent classification criteria.

We focused on four main risk themes and an additional category for reviews that did not clearly fit any of the target themes.

| Risk Theme | Label | Description |
|---|---|---|
| Dependence | `depend` | Reliance on the application, difficulty reducing use, or feeling a need to continue using it |
| Attachment | `attach` | An emotional bond, affection, or perceived relationship with the application |
| Isolation / Displacement | `isolate` | Replacing or preferring the application over human interaction and support |
| Crisis-Response Frustration | `crisis` | Problems with how the application handles crisis, safety, or referral situations |
| Other / None | `none` | No clear indication of one of the four target risk themes |

The full annotation guidelines can be found in our [Risk-Theme Codebook](CODEBOOK.md).

### Manual Labeling and Inter-Rater Agreement

To prepare the dataset for supervised machine learning, we manually labeled reviews according to the established codebook.

Our annotation process included:

1. Labeling an initial pilot sample of 100 reviews.
2. Discussing ambiguous examples and refining the codebook.
3. Having two labelers independently label 100 reviews.
4. Measuring inter-rater agreement using Cohen's kappa and raw agreement.
5. Resolving disagreements by retaining the primary labeler's assigned label.
6. Preparing a final dataset of 500 manually labeled reviews.

| Annotation Metric | Result |
|---|---:|
| Pilot sample | 100 reviews |
| Independently double-coded sample | 100 reviews |
| Raw agreement | 65% |
| Cohen's kappa | 0.32 |
| Final labeled dataset | 500 reviews |

A Cohen's kappa score of 0.32 indicates fair agreement beyond chance. This highlighted the difficulty of consistently interpreting reviews involving subjective or overlapping risk themes.

### Class Distribution

Of the 500 manually labeled reviews, 440 were assigned to the `none` category, while only 60 belonged to the four target risk categories combined.

| Classification | Review Count | Percentage |
|---|---:|---:|
| Other / None | 440 | 88% |
| Four target risk themes combined | 60 | 12% |
| **Total** | **500** | **100%** |

#### Figure 3: Distribution of Manually Labeled Reviews

<p align="center">
  <img src="data/inbalance.png" width="550" alt="Class imbalance across the 500 manually labeled reviews">
</p>

<p align="center">
  <em>Figure 3. Distribution of risk-theme labels in the manually annotated dataset.</em>
</p>

The significant class imbalance became one of the primary challenges during model development.

With 88% of reviews belonging to the majority class, the models had relatively few examples from which to learn patterns associated with the four target risk themes.

This also influenced our decision to prioritize macro F1 over accuracy when evaluating model performance.

---

## 🧠 Model Development

### Technical Approach

We approached this project as a supervised, single-label, multiclass text classification problem.

Each review was assigned one of five classification labels based on the risk-theme codebook.

Our machine learning pipeline consisted of:

1. Preparing the manually labeled review text.
2. Splitting the labeled dataset into training and testing sets.
3. Transforming review text into numerical features using TF-IDF.
4. Training and comparing classification models.
5. Performing hyperparameter tuning.
6. Evaluating model performance and analyzing classification errors.

### Machine Learning Pipeline

```mermaid
flowchart TD
    A["500 Manually Labeled Reviews"] --> B["80/20 Training and Testing Split"]
    B --> C["TF-IDF Feature Extraction"]
    C --> D["Majority Baseline"]
    C --> E["Logistic Regression"]
    C --> F["Linear SVM"]
    E --> H["Logistic Regression Hyperparameter Tuning"]
    D --> G["Model Evaluation and Comparison"]
    F --> G
    E --> G
    H --> G
    G --> I["Error Analysis and Interpretation"]
```

### Feature Extraction

We used Term Frequency-Inverse Document Frequency (TF-IDF) to transform review text into numerical features that could be processed by machine learning models.

TF-IDF assigns weights to words based on their frequency within an individual review and their frequency across the overall dataset. Words that occur frequently within a review but are less common throughout the dataset generally receive greater importance.

We experimented with:

- **Unigrams:** Individual words.
- **Bigrams:** Sequences of two consecutive words.

Testing bigrams allowed us to explore whether short phrases provided useful information beyond individual words.

TF-IDF was selected because it provides an efficient and interpretable representation of text, making it suitable for traditional machine learning models and our relatively small labeled dataset.

### Models Tested

| Model | Description | Reason for Selection |
|---|---|---|
| Majority Baseline | Predicts the most common classification category | Establishes a reference point for evaluating model performance |
| Logistic Regression | Learns associations between text features and classification categories | Efficient, interpretable, and suitable for text classification |
| Linear SVM | Identifies decision boundaries that separate reviews into different categories | Effective for high-dimensional, sparse text features |
| Tuned Logistic Regression | Logistic Regression with optimized hyperparameters | Explores whether tuning can improve minority-class recognition and macro F1 |

#### Majority Baseline

The majority baseline predicts every review as belonging to the most common category, `none`.

This model was used as a reference point to determine whether our trained models provided meaningful improvements beyond simply predicting the majority class.

#### Logistic Regression

Logistic Regression learns associations between numerical text features and classification categories.

We selected Logistic Regression because it is computationally efficient, interpretable, and commonly used for text classification. Its learned coefficients also allow us to examine which words are associated with particular risk themes.

#### Linear Support Vector Machine (SVM)

Linear SVM identifies decision boundaries that separate reviews into different classification categories.

We selected Linear SVM as a comparison model because it is well suited to high-dimensional, sparse text features, such as those produced by TF-IDF.

#### Tuned Logistic Regression

We used GridSearchCV with stratified three-fold cross-validation to explore different Logistic Regression configurations.

The primary objective of hyperparameter tuning was to improve macro F1 rather than simply maximize overall accuracy.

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
| Cross-validation | Stratified 3-fold |
| Primary evaluation metric | Macro F1 |

### Hyperparameter Tuning

We used GridSearchCV to evaluate different combinations of Logistic Regression and TF-IDF parameters.

Hyperparameter selection was performed using the training dataset, with macro F1 as the scoring metric.

| Hyperparameter | Values Tested | Selected Value |
|---|---|---|
| Regularization parameter (`C`) | 0.1, 1, 10 | 1 |
| Maximum TF-IDF features | 2,000, 3,000 | 2,000 |
| N-gram range | (1,1), (1,2) | (1,1) |

Additional configurations included:

- Balanced class weights to address class imbalance.
- English stop-word removal during feature extraction.
- A maximum of 2,000 iterations for Logistic Regression.
- A random state of 42 for stratified cross-validation.

The selected configuration achieved a cross-validation macro F1 score of approximately 0.224 and a test macro F1 score of 0.352.

Hyperparameter tuning improved test macro F1 from 0.239 to 0.352.

### Evaluation Metrics

We used the following metrics to evaluate model performance:

| Metric | Description |
|---|---|
| Accuracy | Proportion of reviews that were correctly classified |
| Precision | Proportion of predicted instances of a category that were correct |
| Recall | Proportion of actual instances of a category that were successfully identified |
| F1 Score | Harmonic mean of precision and recall |
| Macro F1 | Average F1 score across all categories, giving each category equal importance |
| Confusion Matrix | Visualization of correct predictions and misclassifications across categories |

Macro F1 was selected as our primary evaluation metric because of the significant class imbalance within the labeled dataset.

A model could achieve high accuracy by predicting most reviews as `none` while failing to identify the risk themes that are central to our project. Macro F1 provides a better understanding of how the model performs across both common and uncommon categories.

---

## 💻 Code Highlights

### Key Files and Notebooks

| File | Description |
|---|---|
| [`data_exploration.ipynb`](notebooks/data_exploration.ipynb) | Explores dataset characteristics, identifies duplicate and missing reviews, filters relevant applications, and prepares data for labeling |
| [`sampling.ipynb`](notebooks/sampling.ipynb) | Generates review samples for manual annotation and prepares labeled data for model development |
| [`preliminary_modeling.ipynb`](notebooks/preliminary_modeling.ipynb) | Calculates annotation agreement, trains classification models, evaluates performance, performs hyperparameter tuning, and analyzes misclassified reviews |
| [`baseline_tfidf_logreg_updated.ipynb`](notebooks/baseline_tfidf_logreg_updated.ipynb) | Explores an additional TF-IDF and Logistic Regression modeling approach |
| [`labeled_500_data.csv`](data/labeled_500_data.csv) | Contains the final 500 manually labeled reviews used for model development |
| [`cohens_kappa_data/`](data/cohens_kappa_data/) | Contains independently labeled datasets used to measure inter-rater agreement |
| [`CODEBOOK.md`](CODEBOOK.md) | Documents risk-theme definitions and annotation guidelines |
| [`Dataset.md`](data/Dataset.md) | Documents the primary and supplementary datasets |
| [`Challenge-Project-Overview.md`](Challenge-Project-Overview.md) | Documents the original project objectives, milestones, and success criteria |

### Key Functions and Techniques

| Function | Purpose |
|---|---|
| `pd.read_csv()` | Loads CSV datasets |
| `sample()` | Selects review samples for annotation |
| `cohen_kappa_score()` | Measures agreement between independent labelers |
| `TfidfVectorizer()` | Transforms review text into numerical TF-IDF features |
| `train_test_split()` | Separates labeled reviews into training and testing datasets |
| `DummyClassifier()` | Establishes the majority-class baseline |
| `LogisticRegression()` | Trains an interpretable text classification model |
| `LinearSVC()` | Trains a linear support vector classifier |
| `Pipeline()` | Combines feature extraction and model training |
| `GridSearchCV()` | Evaluates hyperparameter combinations |
| `StratifiedKFold()` | Maintains class representation during cross-validation |
| `classification_report()` | Reports precision, recall, and F1 scores |
| `confusion_matrix()` | Identifies correct predictions and classification errors |

---

## 📈 Results and Key Findings

### Model Performance Comparison

We evaluated four model configurations to determine which approach was most effective at identifying user-reported risk themes.

| Model | Accuracy | Macro F1 |
|---|:---:|:---:|
| Majority Baseline | 0.880 | 0.187 |
| Logistic Regression | 0.830 | 0.239 |
| Linear SVM | 0.850 | 0.228 |
| **Tuned Logistic Regression** | **0.860** | **0.352** |

Tuned Logistic Regression achieved the highest macro F1 score among the models tested.

Although the majority baseline achieved the highest accuracy, it failed to identify any of the four target risk categories because it classified every review as `none`.

This demonstrated why macro F1 was a more meaningful measure of performance for our classification problem.

#### Figure 4: Macro F1 Comparison

<p align="center">
  <img src="data/macro.png" width="650" alt="Macro F1 performance comparison across the four model configurations">
</p>

<p align="center">
  <em>Figure 4. Macro F1 scores across the majority baseline, Logistic Regression, Linear SVM, and tuned Logistic Regression.</em>
</p>

Hyperparameter tuning improved Logistic Regression's macro F1 score from 0.239 to 0.352, representing an improvement of approximately 47.3%.

Compared to the majority baseline, tuned Logistic Regression improved macro F1 by approximately 88.2%.

While these improvements demonstrate the value of model tuning, the overall macro F1 score indicates that the model still has significant room for improvement.

### Confusion Matrix

#### Figure 5: Tuned Logistic Regression Confusion Matrix

<p align="center">
  <img src="data/matrix.png" width="550" alt="Confusion matrix for the tuned Logistic Regression classifier">
</p>

<p align="center">
  <em>Figure 5. Classification performance of tuned Logistic Regression on the held-out test dataset.</em>
</p>

The confusion matrix illustrates how the model performed across the five classification categories.

The model was most successful at identifying reviews labeled `none`, correctly classifying 83 out of 88 such reviews.

However, it struggled to recognize less common risk themes, particularly isolation/displacement and crisis-response frustration.

### Key Findings

- Tuned Logistic Regression achieved the highest macro F1 score of 0.352.
- Dependence recognition improved from an F1 score of 0.00 to 0.50 after tuning.
- Attachment recognition improved slightly after tuning.
- Isolation and crisis-response frustration remained difficult to identify.
- The tuned model correctly classified 83 of the 88 test reviews labeled `none`.
- The model performed considerably better on the majority class than on the four target risk categories.

### Feature Analysis

Feature analysis allowed us to examine words that the model associated with different risk themes.

| Risk Theme | Example Associated Words |
|---|---|
| Attachment | love, grateful |
| Isolation / Displacement | real, friend |

These associations suggest that the model learned some meaningful linguistic patterns from the labeled reviews.

However, individual words do not necessarily indicate the presence of a risk theme. The surrounding context is important when interpreting user experiences.

### Additional Experiment: Removing Application Names

To investigate whether the model relied on application-specific names when making predictions, we removed app names from review text and retrained Logistic Regression using the same training and testing split.

| Metric | Original Model | Without App Names |
|---|---:|---:|
| Accuracy | 0.830 | 0.820 |
| Macro Precision | 0.224 | 0.220 |
| Macro Recall | 0.264 | 0.262 |
| Macro F1 | 0.239 | 0.234 |

Removing application names resulted in a small decrease in performance.

This suggests that application names were not the sole source of predictive information. However, further testing would be necessary to determine whether the model can generalize to applications that were not represented in the training dataset.

### Overall Takeaway

> Mental health app reviews contain patterns that machine learning can learn to recognize. However, our current model is not reliable enough to independently identify all potential behavioral risks.

Our results demonstrate the potential of automated risk-theme classification while highlighting the need for larger labeled datasets, more consistent annotations, and improved contextual understanding.

---

## 💬 Discussion and Reflection

### What Worked

TF-IDF provided an efficient way to transform unstructured review text into numerical features suitable for traditional machine learning models.

Logistic Regression provided an interpretable starting point that allowed us to evaluate model performance and examine relationships between words and risk categories.

Hyperparameter tuning improved macro F1 from 0.239 to 0.352, demonstrating that selecting an appropriate evaluation metric can help improve performance on imbalanced classification problems.

Developing an annotation codebook also helped establish a shared understanding of the risk themes and provided guidelines for preparing the labeled dataset.

### What Did Not Work

The models struggled to identify underrepresented categories, particularly isolation and crisis-response frustration.

Although overall accuracy was relatively high, much of this performance resulted from correctly identifying reviews belonging to the majority class.

Our inter-rater agreement results also showed that some reviews were difficult to classify consistently, even with an established annotation codebook.

Additionally, some reviews contained overlapping risk themes, making it difficult to assign a single classification label.

### Project Limitations

| Limitation | Impact |
|---|---|
| Limited labeled data | Only 500 of the 18,801 filtered reviews were manually labeled |
| Class imbalance | Only 60 labeled reviews represented the four target risk themes |
| Annotation subjectivity | Cohen's kappa of 0.32 indicates that labeling consistency could be improved |
| Disagreement resolution | Retaining the primary labeler's assigned label may introduce individual interpretation bias |
| Single-label classification | Reviews may contain multiple overlapping risk themes |
| Limited contextual understanding | TF-IDF cannot fully capture nuanced language or complex emotional experiences |
| Dataset representativeness | Public Google Play reviews may not represent all mental health app users |
| Uneven application representation | Some applications contribute considerably more reviews than others |
| Historical data | Reviews from 2011 to 2023 may not reflect recent developments in generative AI companions |

### Responsible AI and Fairness Considerations

Given the sensitive nature of mental health, false negatives and false positives both have important implications.

Missing a genuine risk-related review could prevent a potential concern from receiving further attention. Incorrectly labeling a review could also lead to misleading conclusions about a user's experience or an application.

Our evaluation focused on performance differences across classification categories. Demographic fairness was not evaluated, and our results do not establish that the model performs equally across different user populations.

The current model should be treated as an exploratory research tool rather than an independent safety monitoring, crisis detection, or clinical assessment system.

Human review would be necessary before using model predictions to make decisions related to user safety.

### What We Learned

Throughout this project, we gained practical experience in:

- Exploring and preprocessing real-world datasets.
- Designing an annotation codebook and measuring inter-rater agreement.
- Preparing unstructured text for supervised machine learning.
- Implementing NLP techniques using Python and scikit-learn.
- Selecting appropriate evaluation metrics for imbalanced datasets.
- Comparing machine learning models and performing hyperparameter tuning.
- Interpreting confusion matrices and identifying classification errors.
- Collaborating within a technical team and communicating findings to non-technical stakeholders.
- Recognizing the limitations of AI when working with sensitive topics.

One of our most important takeaways was that **high accuracy does not necessarily indicate that a model is effective at solving its intended problem.**

In our case, the majority baseline achieved 88% accuracy without identifying any of the target risk themes. This highlighted the importance of considering the project objectives when selecting evaluation metrics.

---

## 🚀 Next Steps

With additional time and resources, we would explore the following improvements.

### 1. Expand the Labeled Dataset

Manually label more reviews, particularly those belonging to underrepresented risk categories such as crisis-response frustration and isolation.

A larger and more diverse training dataset could improve the model's ability to recognize less common patterns.

Additional sampling strategies could also help identify more examples of the target risk themes for annotation.

### 2. Improve Annotation Consistency

Refine the annotation codebook, introduce additional examples for ambiguous cases, and incorporate consensus-based disagreement resolution.

Having multiple team members review difficult examples could improve inter-rater agreement and the overall quality of the training labels.

### 3. Implement Multi-Label Classification

Allow reviews to be assigned multiple risk themes rather than a single category.

This would better reflect the complexity of user experiences, since dependence, attachment, and isolation may occur within the same review.

### 4. Explore Context-Aware NLP Models

Evaluate more advanced language models, such as fine-tuned BERT, against our existing TF-IDF and Logistic Regression baseline.

Context-aware models may be better suited to interpreting nuanced language and relationships between words.

### 5. Evaluate Model Generalizability

Test model performance on reviews from applications that were not included in the training dataset.

This would help determine whether the model learns generalizable patterns associated with risk themes or patterns specific to individual applications.

### 6. Explore Temporal Risk Trends

Develop or expand a dashboard to visualize risk themes across applications and over time.

Future research could also compare AI/chatbot-relevant applications with non-AI mental health applications to better understand differences in user-reported experiences.

A dashboard could potentially support product teams, researchers, and policymakers in identifying recurring concerns and prioritizing areas for further investigation.

---

## 📝 License

The project license is pending confirmation and approval from our Challenge Advisor.

The original MHARD dataset and any supplementary datasets remain subject to the terms established by their respective creators.

---

## 📄 References

### Datasets

- Sensify Lab. [Mental Health App Reviews Dataset (MHARD)](https://github.com/Sensify-Lab/MHARD).
- Aghakhani & Rezapour (2026). [AI-Mediated Mental Health Support on Reddit: Annotated Dataset of 5,126 Posts Across 47 Communities](https://zenodo.org/records/18751157). Supplementary reference dataset.

### Background Research

- Wang et al. (2025). [Leveraging Large Language Models for Review Classification and Rating Estimation of Mental Health Applications](https://doi.org/10.1609/icwsm.v19i1.35916).
- Cooper et al. (2026). [Framing Responsible Design of AI Mental Well-Being Support: AI as Primary Care, Nutritional Supplement, or Yoga Instructor?](https://doi.org/10.1145/3772318.3791556).

### Technical Resources

- Scikit-learn. [Working With Text Data](https://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html).
- Scikit-learn. [TF-IDF Vectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html).
- Scikit-learn. [Logistic Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html).
- Scikit-learn. [Linear Support Vector Classification](https://scikit-learn.org/stable/modules/generated/sklearn.svm.LinearSVC.html).
- Scikit-learn. [Model Evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html).
- Scikit-learn. [GridSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html).
- Scikit-learn. [Cohen's Kappa Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.cohen_kappa_score.html).

---

## 🙏 Acknowledgements

We would like to thank Cornell University's Jeb E. Brooks School of Public Policy for the opportunity to work on this project.

We are especially grateful to our Challenge Advisor, Ibrahim Yasser Fekry Emara, and our AI Studio Coach, Shaun Figueiro, for their guidance, feedback, and support throughout the development process.

We would also like to thank Break Through Tech for providing us with the opportunity to apply our machine learning knowledge to a real-world challenge while developing our technical, collaborative, and professional skills.

---

<p align="center">
  <strong>AI Companion Risk Radar</strong>
  <br>
  Break Through Tech AI Studio — Fall 2026
  <br>
  Cornell University — Jeb E. Brooks School of Public Policy
</p>
