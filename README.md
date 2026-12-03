AI-Based Email Filtering and Response System
A hybrid Machine Learning and Generative AI prototype for smarter email management.

Course: COMP 5112 — Research Methodology in Computer Science

Institution: Lakehead University

Developed by: Priyanka Rajpal and Anirban Paul

Project overview
This project combines traditional machine learning with pretrained language models to:
- Detect spam before further processing.
- Assign one or more categories to legitimate emails.
- Predict email priority (High, Medium, or Low).
- Generate a professional draft reply for human review.
The application does not send emails automatically or connect to an active inbox.
How the system works
Email subject + body (Gradio)
            |
            v
   Spam detection (TF-IDF + Logistic Regression)
            |
            +---- Spam ------> Stop (no reply)
            |
       Legitimate
            v
   Email categories (TF-IDF + One-vs-Rest Logistic Regression)
            |
            v
   Priority classification (Qwen2.5-1.5B-Instruct)
            |
            v
   Draft response generation (Qwen2.5-1.5B-Instruct)
            |
            v
   Gradio results --> Human reviews draft
Qwen is used through prompting, not fine-tuning. Its draft-generation function takes the subject, body, and predicted categories; the predicted priority is not passed to that function.
Repository files
Folder / file	Contents
[](notebooks/)	Main Jupyter notebook: preprocessing, model training, evaluation, and Gradio app
[](paper/)	Final IEEE-format research paper (main.pdf)
[](presentation/)	Final PowerPoint presentation (.pptx)
[](demonstration/)	Project demonstration video (.mp4, stored with Git LFS)
[](assets/)	Application screenshot and supporting images
requirements.txt	Python dependencies, subject to checking against the notebook's working environment


Tools and datasets
Python • pandas • scikit-learn • TF-IDF • Logistic Regression • Hugging Face Transformers • PyTorch • Gradio
- Email categories: imnim/multiclass-email-classification — 2,104 unique emails after deduplication.
- Spam detection: bvk/SpamAssassin-spam — 5,920 unique emails after deduplication.
- Generative model: Qwen2.5-1.5B-Instruct.
- Response baseline: FLAN-T5 Base.
The two datasets train separate classifiers; they are not merged.
Experimental results
Component	Reported result
Spam detection	97.04% accuracy on 1,184 test emails
Email category classification	80.09% Micro F1 at baseline threshold 0.50
Exploratory category threshold	82.17% Micro F1 at threshold 0.25, evaluated on the test set
Validation threshold audit	84.20% validation Micro F1 at selected threshold 0.30; 81.69% on a previously inspected test set
Priority prediction	66.67% accuracy on 15 manually labeled emails
Response generation	Qualitative FLAN-T5/Qwen comparison; formal human ratings remain incomplete


Interpretation: The threshold comparison originally used test data, and the later validation audit is retrospective. These results do not establish an unbiased final test score or production readiness.
How to run the prototype
1. Open the notebook under notebooks/ in Google Colab or an appropriately configured Jupyter environment.
2. Follow its setup cells to install dependencies, then select a GPU runtime if available for model inference.
3. Run cells in order to load datasets, train classifiers, load pretrained models, and launch Gradio.
4. Enter a fictional email subject and body and select Analyze Email.
5. Review the four outputs: spam status, categories, priority, and draft reply.
An initial run requires internet access to fetch public datasets and pretrained models. The notebook's saved outputs are not a substitute for a clean-run reproducibility check.
Limitations and responsible use
Spam detection can miss malicious messages or incorrectly flag legitimate emails. Priority prediction was evaluated on a small sample, and generated drafts can introduce unsupported commitments. This is a research prototype, not a production email-security service. Use fictional examples, do not enter private correspondence, and review every generated draft before using it.
Demonstration and paper
The demonstration/ folder contains the video recording (tracked with Git LFS because it exceeds GitHub's regular file size limit). The paper/ and presentation/ folders contain the written report and presentation. The course's D2L submission requirements may also require these files to be uploaded separately.
License
No open-source license is provided for the project code. Dataset and model rights belong to their respective owners.
