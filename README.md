
# AI-Based Email Filtering and Response System

### A Hybrid Machine Learning and Generative AI Approach

**Course:** COMP 5112 – Research Methodology in Computer Science  
**University:** Lakehead University  
**Developed by:** Anirban Paul and Priyanka Rajpal

---

## 1. Project Overview

This project presents an AI-based email filtering and response system that combines traditional Machine Learning with Generative AI.

The system automatically analyzes incoming emails, detects spam, identifies email categories, determines priority, and generates professional draft responses.

The goal is to improve email management efficiency while keeping humans responsible for reviewing and sending messages.

## 2. Research Objective

The main research question is:

**How effectively can a hybrid machine learning and generative AI system support email filtering, categorization, priority prediction, and response drafting?**

The system performs four main tasks:

1. **Spam Detection:** Identifies spam and legitimate emails.
2. **Email Classification:** Assigns one or more email categories.
3. **Priority Classification:** Determines High, Medium, or Low priority.
4. **Response Generation:** Creates professional draft replies using Generative AI.

## 3. System Architecture

The system follows a sequential processing pipeline:

```text
              Incoming Email
              (Subject + Body)
                     |
                     v
              Spam Detection
           TF-IDF + Logistic Regression
                     |
             +-------+-------+
             |               |
            Spam         Legitimate
             |               |
            STOP             v
                     Email Classification
                    TF-IDF + One-vs-Rest
                     Logistic Regression
                             |
                             v
                     Priority Prediction
                       Qwen2.5-1.5B
                             |
                             v
                     Response Generation
                       Qwen2.5-1.5B
                             |
                             v
                       Gradio Interface
                             |
                             v
                         Human Review
```

Spam emails stop at the detection stage. Legitimate emails continue through the remaining stages.

The system does not automatically send emails.

## 4. Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Main programming language |
| Pandas and NumPy | Data processing |
| Scikit-learn | Machine learning classification |
| TF-IDF | Text feature extraction |
| Logistic Regression | Spam and category classification |
| One-vs-Rest | Multi-label email classification |
| Hugging Face | Datasets and pretrained models |
| FLAN-T5 | Baseline response generation |
| Qwen2.5-1.5B-Instruct | Priority and response generation |
| PyTorch | Language model execution |
| Gradio | Interactive user interface |
| Matplotlib | Data visualization |

## 5. Datasets

Two independent datasets were used.

### Email Classification Dataset

**Source:** [imnim/multiclass-email-classification](https://huggingface.co/datasets/imnim/multiclass-email-classification)

- Original records: 2,105
- Unique records after deduplication: 2,104
- Number of categories: 10

### Spam Detection Dataset

**Source:** [bvk/SpamAssassin-spam](https://huggingface.co/datasets/bvk/SpamAssassin-spam)

- Original records: 6,046
- Unique records after deduplication: 5,920
- Legitimate emails: 4,110
- Spam emails: 1,810

The datasets were used separately to train two different classifiers.

## 6. Methodology

### Step 1: Data Collection

The datasets were loaded from Hugging Face.

### Step 2: Data Preprocessing

Email text was cleaned by converting it to lowercase, removing URLs, email addresses, unnecessary characters, and extra spaces.

### Step 3: Train-Test Split

The datasets were divided into:

- 80% training data
- 20% testing data

### Step 4: Feature Extraction

TF-IDF was used to convert email text into numerical features.

### Step 5: Machine Learning Training

Two separate classifiers were trained:

- Binary Logistic Regression for spam detection.
- One-vs-Rest Logistic Regression for multi-label email classification.

### Step 6: Model Evaluation

Models were evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

### Step 7: Generative AI Integration

Pretrained Qwen2.5-1.5B-Instruct was used for priority classification and response generation.

Qwen was used through prompting without additional fine-tuning.

### Step 8: Interface Development

Gradio was used to build an interactive interface connecting all components.

## 7. Experimental Results

| Component | Evaluation Result |
|-----------|-------------------|
| Spam Detection | 97.04% Accuracy |
| Email Classification (0.50 threshold) | 80.09% Micro F1 |
| Email Classification (0.25 threshold) | 82.17% Micro F1 |
| Validation-selected threshold | 0.30 |
| Validation Micro F1 at 0.30 | 84.20% |
| Retrospective Test Micro F1 at 0.30 | 81.69% |
| Priority Classification | 66.67% Accuracy |

**Important Notes:**

The 0.25 threshold result comes from an exploratory test-set comparison.

The validation audit selected 0.30, but the test set had already been inspected during development. Therefore, the retrospective test result is not an unbiased final evaluation.

Priority classification was evaluated using only 15 manually labeled emails.

FLAN-T5 and Qwen were also compared qualitatively. Qwen produced more suitable recipient-side responses in the observed examples, but formal human response-quality ratings remain incomplete.

## 8. Interactive Application

The project uses Gradio to provide a simple interface.

Users can enter an email subject and body and click **Analyze Email**.

The interface displays:

- Spam Status
- Predicted Email Categories
- Email Priority
- Generated Draft Response

The generated response is intended for human review.

**The application does not access a live mailbox or send emails automatically.**

## 9. Repository Structure

```text
Ai-Email-Filtering-Response-System/
|
|-- README.md
|-- requirements.txt
|-- .gitignore
|
|-- notebooks/
|   |-- AI_Email_Filtering_Response_System.ipynb
|
|-- paper/
|   |-- AI_Based_Email_Filtering_and_Response_System_Research_Paper.pdf
|
|-- presentation/
|   |-- Final_Presentation.pptx
|
|-- demonstration/
|   |-- Project_Demonstration.mp4
|
|-- assets/
    |-- gradio_screenshot.png
```

The demonstration video is a large file and should be managed using Git LFS.

## 10. How to Run the Project

The project was developed as a Jupyter notebook and can be executed in Google Colab.

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload the notebook from the `notebooks` folder.
3. Enable a GPU runtime if available.
4. Install the required Python dependencies.
5. Run the notebook cells in order.
6. Launch the Gradio interface.
7. Enter an email to test the system.

The Hugging Face datasets and pretrained language models are loaded during execution. An internet connection is required for downloading them.

The notebook has not been packaged as a standalone production application.

## 11. Project Limitations

The prototype has several limitations:

- Some spam messages may be incorrectly classified.
- Certain legitimate emails may remain Unclassified.
- Priority evaluation was conducted on a small sample.
- Generated replies may contain unsupported commitments.
- Formal human response-quality scoring is incomplete.
- The current prototype does not include live email integration.
- Additional independent testing is required before deployment.

All generated responses should be reviewed before use.

## 12. Future Improvements

Future development may include:

- Improved spam detection and phishing analysis.
- Larger priority evaluation datasets.
- More reliable classification threshold selection.
- Human evaluation of generated responses.
- Safer response generation with explicit user approval.
- Secure integration with Gmail or Outlook.
- Improved error handling and privacy protection.

## 13. Research Paper and Project Demonstration

The repository is intended to include the following academic deliverables:

**Research Paper:** `paper/AI_Based_Email_Filtering_and_Response_System_Research_Paper.pdf`

**Presentation:** `presentation/Final_Presentation.pptx`

**Jupyter Notebook:** `notebooks/AI_Email_Filtering_Response_System.ipynb`

**Demonstration Video:** `demonstration/Project_Demonstration.mp4`

## 14. Conclusion

This project demonstrates how traditional Machine Learning and Generative AI can work together to support email management.

Logistic Regression provides efficient spam detection and email classification, while Qwen supports priority prediction and response drafting.

The integration of these components into a Gradio interface demonstrates the feasibility of a hybrid AI email assistant.

The system is intended as an academic research prototype, with human review remaining essential.

---

**Developed for COMP 5112 — Research Methodology in Computer Science, Lakehead University.**


## Application Screenshots

### Legitimate Email Processing

![Legitimate Email Demonstration](assets/Legitimate.png)

### Spam Detection

![Spam Detection Demonstration](assets/Spam.png)
